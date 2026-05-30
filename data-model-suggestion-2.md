# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Predictive Maintenance Platform · Created: 2026-05-22

## Philosophy

This model treats every state change in the system as an immutable event appended to an event store. The event store is the single source of truth: sensor readings arrive as `SensorReadingRecorded` events, anomaly detections as `AnomalyDetected` events, alert state transitions as `AlertAcknowledged` / `AlertResolved` events, and work order lifecycle changes as `WorkOrderCreated` / `WorkOrderCompleted` events. Materialized read models (projections) are built from the event stream to serve dashboard queries, health scores, and RUL displays.

This approach is inspired by how financial trading platforms and aerospace flight data recorders work: nothing is ever deleted or overwritten, every transition is recorded with a timestamp, and any past state can be reconstructed by replaying events up to a point in time. In the predictive maintenance domain, this is particularly powerful because it enables temporal queries ("what was the health score of Pump-01 at the moment the work order was issued?"), complete audit trails for regulatory compliance (ISO 55001 requires demonstration of asset management decision-making), and the ability to retrain ML models by replaying historical sensor events with updated feature engineering.

The CQRS (Command Query Responsibility Segregation) pattern separates the write path (event append) from the read path (materialized views). High-frequency sensor data streams through the write path into the event store; read models are projected asynchronously and optimized for specific query patterns (fleet health dashboard, single-asset timeline, failure mode analytics).

**Best for:** Deployments requiring complete audit trails, temporal queries, ML model retraining on historical data, or regulatory environments (nuclear, aerospace, pharmaceutical) where every decision must be traceable to its data inputs.

**Trade-offs:**
- (+) Complete, immutable audit trail — every state change is preserved forever
- (+) Temporal queries are trivial: replay events to any point in time to reconstruct past state
- (+) ML retraining can replay historical events with updated feature extraction logic
- (+) Natural fit for streaming architectures (Kafka, Pulsar) already common in IIoT
- (-) Higher storage requirements: raw events + materialized read models = data duplication
- (-) Eventual consistency between event store and read models; dashboards may lag by seconds
- (-) More complex infrastructure: requires event store, projection engine, and read model database
- (-) Schema evolution on events requires versioning and upcasting strategies
- (-) Debugging requires understanding event replay mechanics, not just "look at the table"

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 13374 | The six functional blocks map naturally to event types: DataAcquired (DA), FeatureExtracted (DM), StateDetected (SD), HealthAssessed (HA), PrognosticComputed (PA), AdvisoryGenerated (AG) |
| ISO 13381-1 | RUL events carry P10/P50/P90 percentiles; temporal replay allows comparing RUL predictions against actual failure timestamps |
| ISO 55000/55001 | Complete decision audit trail: every alert acknowledgement, work order decision, and maintenance action is an event with user attribution |
| ISO 14224 | Failure mode codes embedded in FailureModeClassified and WorkOrderCompleted events |
| MIMOSA OSA-CBM | Event types mirror OSA-CBM processing blocks; events carry the same semantic content as OSA-CBM data exchange messages |
| OPC UA (IEC 62541) | Sensor events carry OPC UA quality codes and namespace-qualified node identifiers |
| IEC 62443 | Immutable event log provides tamper-evident audit record required by security zone compliance |

---

## Event Store

```sql
-- =============================================================
-- CORE EVENT STORE
-- The single source of truth. All state is derived from events.
-- =============================================================

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,          -- Aggregate root ID (asset_id, alert_id, work_order_id, etc.)
    stream_type     VARCHAR(50) NOT NULL,    -- 'Asset','Sensor','Alert','WorkOrder','Model','Tenant'
    event_type      VARCHAR(100) NOT NULL,   -- 'SensorReadingRecorded','AnomalyDetected','AlertCreated', etc.
    event_version   INTEGER NOT NULL,        -- Schema version of this event type (for upcasting)
    sequence_number BIGINT NOT NULL,         -- Per-stream monotonic sequence
    tenant_id       UUID NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL,    -- When the event actually happened
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- When it was written to the store
    actor_id        UUID,                    -- User or system that caused the event
    actor_type      VARCHAR(30) NOT NULL DEFAULT 'system',  -- 'user','system','ml_model','integration'
    payload         JSONB NOT NULL,          -- Event-specific data (see examples below)
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- Example metadata: {"correlation_id":"...","causation_id":"...","source":"opcua_ingestor","model_version":"v2.3"}
    UNIQUE(stream_id, sequence_number)
) PARTITION BY RANGE (recorded_at);

-- Partitioned by month for manageability
-- CREATE TABLE event_store_2026_05 PARTITION OF event_store
--     FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

CREATE INDEX idx_event_stream ON event_store(stream_id, sequence_number);
CREATE INDEX idx_event_type ON event_store(event_type, occurred_at DESC);
CREATE INDEX idx_event_tenant_type ON event_store(tenant_id, event_type, occurred_at DESC);
CREATE INDEX idx_event_occurred ON event_store(occurred_at DESC);

-- =============================================================
-- HIGH-FREQUENCY SENSOR EVENT STORE (separate for volume)
-- Sensor readings generate millions of events per day.
-- Kept in a dedicated table for performance isolation.
-- =============================================================

CREATE TABLE sensor_event_store (
    event_id        UUID DEFAULT gen_random_uuid(),
    sensor_id       UUID NOT NULL,
    asset_id        UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    event_type      VARCHAR(50) NOT NULL DEFAULT 'SensorReadingRecorded',
    occurred_at     TIMESTAMPTZ NOT NULL,
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    value           DOUBLE PRECISION NOT NULL,
    quality         SMALLINT NOT NULL DEFAULT 192,
    unit            VARCHAR(30),
    operating_context JSONB,
    -- Example: {"speed_rpm": 1475, "load_percent": 82.3, "ambient_temp_c": 28.5}
    PRIMARY KEY (occurred_at, event_id)
) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_sensor_event_sensor ON sensor_event_store(sensor_id, occurred_at DESC);
CREATE INDEX idx_sensor_event_asset ON sensor_event_store(asset_id, occurred_at DESC);
```

---

## Event Type Catalogue

Below are the key event types and their payload structures. Each event is self-describing — the payload contains everything needed to project read models.

```sql
-- =============================================================
-- EVENT TYPE REGISTRY (documentation / schema validation)
-- =============================================================

CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    category        VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,    -- JSON Schema for validation
    current_version INTEGER NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Example event type registrations:
/*
INSERT INTO event_type_registry (event_type, category, description, payload_schema, current_version)
VALUES
-- Asset Lifecycle
('AssetRegistered',       'asset',     'New asset added to the system', '{"type":"object","properties":{"asset_tag":{"type":"string"},"name":{"type":"string"},"site_id":{"type":"string"},"equipment_class_code":{"type":"string"},"manufacturer":{"type":"string"},"serial_number":{"type":"string"},"criticality":{"type":"string"}}}', 1),
('AssetDecommissioned',   'asset',     'Asset taken out of service',   '{"type":"object","properties":{"reason":{"type":"string"},"decommission_date":{"type":"string"}}}', 1),
('SensorInstalled',       'sensor',    'Sensor bound to an asset',     '{"type":"object","properties":{"sensor_tag":{"type":"string"},"sensor_type":{"type":"string"},"asset_id":{"type":"string"},"mounting_point":{"type":"string"},"opcua_node_id":{"type":"string"},"mqtt_topic":{"type":"string"}}}', 1),

-- Data Acquisition (ISO 13374 Block 1)
('SensorReadingRecorded', 'reading',   'Single sensor measurement',    '{"type":"object","properties":{"value":{"type":"number"},"unit":{"type":"string"},"quality":{"type":"integer"}}}', 1),
('OperatingContextCaptured','context', 'PLC/VFD operating parameters', '{"type":"object","properties":{"speed_rpm":{"type":"number"},"load_percent":{"type":"number"},"power_kw":{"type":"number"},"operating_mode":{"type":"string"}}}', 1),

-- Feature Extraction (ISO 13374 Block 2)
('FeatureExtracted',      'feature',   'Computed feature from raw data','{"type":"object","properties":{"feature_code":{"type":"string"},"value":{"type":"number"},"window_start":{"type":"string"},"window_end":{"type":"string"}}}', 1),

-- State Detection (ISO 13374 Block 3)
('AnomalyDetected',       'detection', 'ML model detected anomaly',    '{"type":"object","properties":{"anomaly_type":{"type":"string"},"severity":{"type":"string"},"confidence":{"type":"number"},"sensor_values":{"type":"object"},"model_id":{"type":"string"},"model_version":{"type":"string"}}}', 1),
('ThresholdBreached',     'detection', 'Static threshold exceeded',    '{"type":"object","properties":{"sensor_id":{"type":"string"},"parameter":{"type":"string"},"threshold_value":{"type":"number"},"actual_value":{"type":"number"},"zone":{"type":"string"}}}', 1),

-- Health Assessment (ISO 13374 Block 4)
('HealthAssessed',        'health',    'Asset health score computed',   '{"type":"object","properties":{"overall_score":{"type":"number"},"status":{"type":"string"},"contributing_factors":{"type":"array"},"model_version":{"type":"string"}}}', 1),

-- Prognostic Assessment (ISO 13374 Block 5)
('RULPredicted',          'prognostic','Remaining useful life estimate','{"type":"object","properties":{"component_id":{"type":"string"},"failure_mode_code":{"type":"string"},"rul_hours_p10":{"type":"number"},"rul_hours_p50":{"type":"number"},"rul_hours_p90":{"type":"number"},"confidence":{"type":"number"},"failure_probability_30d":{"type":"number"}}}', 1),
('FailureModeClassified', 'prognostic','Failure mode identified',      '{"type":"object","properties":{"failure_mode_code":{"type":"string"},"failure_mechanism":{"type":"string"},"confidence":{"type":"number"},"explanation":{"type":"string"}}}', 1),

-- Advisory Generation (ISO 13374 Block 6)
('AlertCreated',          'alert',     'Alert generated for human review','{"type":"object","properties":{"severity":{"type":"string"},"priority":{"type":"integer"},"title":{"type":"string"},"description":{"type":"string"},"recommended_action":{"type":"string"},"ai_narrative":{"type":"string"}}}', 1),
('AlertAcknowledged',     'alert',     'Alert acknowledged by user',    '{"type":"object","properties":{"acknowledged_by":{"type":"string"},"notes":{"type":"string"}}}', 1),
('AlertResolved',         'alert',     'Alert resolved',                '{"type":"object","properties":{"resolved_by":{"type":"string"},"resolution_notes":{"type":"string"},"was_false_positive":{"type":"boolean"}}}', 1),
('AlertEscalated',        'alert',     'Alert escalated due to timeout','{"type":"object","properties":{"escalated_to":{"type":"string"},"reason":{"type":"string"}}}', 1),

-- Work Order Lifecycle
('WorkOrderCreated',      'work_order','Maintenance work order created','{"type":"object","properties":{"wo_number":{"type":"string"},"wo_type":{"type":"string"},"priority":{"type":"integer"},"title":{"type":"string"},"description":{"type":"string"},"alert_id":{"type":"string"},"failure_mode_code":{"type":"string"}}}', 1),
('WorkOrderScheduled',    'work_order','Work order scheduled',          '{"type":"object","properties":{"planned_start":{"type":"string"},"planned_end":{"type":"string"},"assigned_to":{"type":"string"}}}', 1),
('WorkOrderStarted',      'work_order','Technician began work',         '{"type":"object","properties":{"actual_start":{"type":"string"},"technician_id":{"type":"string"}}}', 1),
('WorkOrderCompleted',    'work_order','Work completed',                '{"type":"object","properties":{"actual_end":{"type":"string"},"findings":{"type":"string"},"failure_cause":{"type":"string"},"repair_action":{"type":"string"},"downtime_hours":{"type":"number"},"parts_replaced":{"type":"array"}}}', 1),
('WorkOrderSyncedToCMMS', 'work_order','WO pushed to external CMMS',   '{"type":"object","properties":{"cmms_type":{"type":"string"},"external_id":{"type":"string"},"sync_status":{"type":"string"}}}', 1),

-- ML Model Lifecycle
('ModelTrained',          'ml_model',  'ML model training completed',  '{"type":"object","properties":{"model_type":{"type":"string"},"algorithm":{"type":"string"},"version":{"type":"string"},"metrics":{"type":"object"},"training_data_range":{"type":"object"}}}', 1),
('ModelDeployed',         'ml_model',  'Model deployed for inference',  '{"type":"object","properties":{"target_assets":{"type":"array"},"deployment_mode":{"type":"string"}}}', 1),
('ModelRetired',          'ml_model',  'Model taken out of service',    '{"type":"object","properties":{"reason":{"type":"string"},"replacement_model_id":{"type":"string"}}}', 1)
;
*/
```

---

## Materialized Read Models (Projections)

These tables are projected from the event store and can be rebuilt at any time by replaying events. They are the "query side" of CQRS.

```sql
-- =============================================================
-- READ MODEL: Current Asset State
-- Projected from: AssetRegistered, AssetDecommissioned, SensorInstalled, HealthAssessed
-- =============================================================

CREATE TABLE rm_asset (
    asset_id            UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    site_id             UUID NOT NULL,
    asset_tag           VARCHAR(100) NOT NULL,
    name                VARCHAR(255) NOT NULL,
    equipment_class_code VARCHAR(50),
    manufacturer        VARCHAR(255),
    serial_number       VARCHAR(255),
    criticality         VARCHAR(20),
    operating_status    VARCHAR(30),
    -- Denormalized from latest HealthAssessed event
    current_health_score DECIMAL(5,2),
    current_health_status VARCHAR(20),
    last_health_assessed_at TIMESTAMPTZ,
    -- Denormalized from latest RULPredicted event
    current_rul_hours_p50 DECIMAL(10,1),
    last_rul_predicted_at TIMESTAMPTZ,
    -- Denormalized sensor count
    active_sensor_count  INTEGER DEFAULT 0,
    -- Denormalized from latest alert
    open_alert_count    INTEGER DEFAULT 0,
    highest_alert_severity VARCHAR(20),
    last_event_at       TIMESTAMPTZ,
    projection_version  BIGINT NOT NULL DEFAULT 0,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_asset_tenant ON rm_asset(tenant_id);
CREATE INDEX idx_rm_asset_health ON rm_asset(tenant_id, current_health_status);
CREATE INDEX idx_rm_asset_score ON rm_asset(tenant_id, current_health_score);

-- =============================================================
-- READ MODEL: Current Alert State
-- Projected from: AlertCreated, AlertAcknowledged, AlertResolved, AlertEscalated
-- =============================================================

CREATE TABLE rm_alert (
    alert_id            UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    asset_id            UUID NOT NULL,
    asset_tag           VARCHAR(100),      -- Denormalized
    asset_name          VARCHAR(255),      -- Denormalized
    site_name           VARCHAR(255),      -- Denormalized
    severity            VARCHAR(20) NOT NULL,
    priority            SMALLINT NOT NULL,
    title               VARCHAR(500) NOT NULL,
    description         TEXT,
    recommended_action  TEXT,
    ai_narrative        TEXT,
    status              VARCHAR(30) NOT NULL DEFAULT 'open',
    assigned_to         UUID,
    assigned_to_name    VARCHAR(255),      -- Denormalized
    acknowledged_at     TIMESTAMPTZ,
    resolved_at         TIMESTAMPTZ,
    resolution_notes    TEXT,
    was_false_positive  BOOLEAN,
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    projection_version  BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_rm_alert_tenant_status ON rm_alert(tenant_id, status);
CREATE INDEX idx_rm_alert_asset ON rm_alert(asset_id);
CREATE INDEX idx_rm_alert_open ON rm_alert(tenant_id, created_at DESC) WHERE status IN ('open', 'acknowledged');

-- =============================================================
-- READ MODEL: Current Work Order State
-- Projected from: WorkOrderCreated through WorkOrderCompleted
-- =============================================================

CREATE TABLE rm_work_order (
    work_order_id       UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    asset_id            UUID NOT NULL,
    asset_tag           VARCHAR(100),
    wo_number           VARCHAR(100) NOT NULL,
    wo_type             VARCHAR(50) NOT NULL,
    priority            SMALLINT NOT NULL,
    status              VARCHAR(30) NOT NULL DEFAULT 'planned',
    title               VARCHAR(500) NOT NULL,
    description         TEXT,
    alert_id            UUID,
    failure_mode_code   VARCHAR(50),
    assigned_to         UUID,
    assigned_to_name    VARCHAR(255),
    planned_start       TIMESTAMPTZ,
    planned_end         TIMESTAMPTZ,
    actual_start        TIMESTAMPTZ,
    actual_end          TIMESTAMPTZ,
    findings            TEXT,
    downtime_hours      DECIMAL(8,2),
    external_cmms_id    VARCHAR(255),
    external_cmms_type  VARCHAR(50),
    created_at          TIMESTAMPTZ NOT NULL,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    projection_version  BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_rm_wo_tenant_status ON rm_work_order(tenant_id, status);
CREATE INDEX idx_rm_wo_asset ON rm_work_order(asset_id);

-- =============================================================
-- READ MODEL: Asset Health Timeline
-- Projected from: HealthAssessed events
-- Enables time-series charting of health scores
-- =============================================================

CREATE TABLE rm_health_timeline (
    id                  BIGSERIAL,
    asset_id            UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    assessed_at         TIMESTAMPTZ NOT NULL,
    overall_score       DECIMAL(5,2) NOT NULL,
    status              VARCHAR(20) NOT NULL,
    model_version       VARCHAR(50),
    PRIMARY KEY (assessed_at, id)
) PARTITION BY RANGE (assessed_at);

CREATE INDEX idx_rm_health_timeline_asset ON rm_health_timeline(asset_id, assessed_at DESC);

-- =============================================================
-- READ MODEL: Failure Mode Analytics
-- Projected from: WorkOrderCompleted events with failure data
-- Enables ISO 14224 failure pattern analysis
-- =============================================================

CREATE TABLE rm_failure_analytics (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL,
    asset_id            UUID NOT NULL,
    equipment_class_code VARCHAR(50),
    failure_mode_code   VARCHAR(50),
    failure_cause       VARCHAR(100),
    repair_action       VARCHAR(100),
    detection_method    VARCHAR(100),
    downtime_hours      DECIMAL(8,2),
    occurred_at         TIMESTAMPTZ NOT NULL,
    work_order_id       UUID NOT NULL
);

CREATE INDEX idx_rm_failure_tenant ON rm_failure_analytics(tenant_id, equipment_class_code);
CREATE INDEX idx_rm_failure_mode ON rm_failure_analytics(failure_mode_code);

-- =============================================================
-- READ MODEL: ML Model Registry
-- Projected from: ModelTrained, ModelDeployed, ModelRetired
-- =============================================================

CREATE TABLE rm_ml_model (
    model_id            UUID PRIMARY KEY,
    tenant_id           UUID NOT NULL,
    name                VARCHAR(255),
    model_type          VARCHAR(50),
    algorithm           VARCHAR(100),
    version             VARCHAR(50),
    status              VARCHAR(30),
    metrics             JSONB,
    target_asset_ids    UUID[],
    trained_at          TIMESTAMPTZ,
    deployed_at         TIMESTAMPTZ,
    retired_at          TIMESTAMPTZ,
    projection_version  BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_rm_model_tenant ON rm_ml_model(tenant_id);
CREATE INDEX idx_rm_model_status ON rm_ml_model(status);

-- =============================================================
-- READ MODEL: Sensor Latest Value
-- Projected from: SensorReadingRecorded events
-- Stores only the most recent reading per sensor for dashboard display
-- =============================================================

CREATE TABLE rm_sensor_latest (
    sensor_id           UUID PRIMARY KEY,
    asset_id            UUID NOT NULL,
    tenant_id           UUID NOT NULL,
    sensor_tag          VARCHAR(100),
    sensor_type         VARCHAR(50),
    latest_value        DOUBLE PRECISION,
    latest_quality      SMALLINT,
    latest_reading_at   TIMESTAMPTZ,
    unit                VARCHAR(30),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_sensor_latest_asset ON rm_sensor_latest(asset_id);
```

---

## Projection Engine Infrastructure

```sql
-- =============================================================
-- PROJECTION CHECKPOINT
-- Tracks the last event processed by each projection
-- =============================================================

CREATE TABLE projection_checkpoint (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID,
    last_occurred_at TIMESTAMPTZ,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    event_count     BIGINT NOT NULL DEFAULT 0,
    status          VARCHAR(20) NOT NULL DEFAULT 'running',  -- 'running','paused','rebuilding','error'
    error_message   TEXT
);

-- =============================================================
-- SNAPSHOT STORE
-- Periodic snapshots to avoid replaying entire event streams
-- =============================================================

CREATE TABLE snapshot_store (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    snapshot_version BIGINT NOT NULL,
    state           JSONB NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);

CREATE INDEX idx_snapshot_stream ON snapshot_store(stream_id, snapshot_version DESC);
```

---

## Reference Data

```sql
-- =============================================================
-- REFERENCE DATA (not event-sourced; managed as configuration)
-- =============================================================

CREATE TABLE ref_equipment_class (
    code            VARCHAR(50) PRIMARY KEY,
    parent_code     VARCHAR(50) REFERENCES ref_equipment_class(code),
    taxonomy_level  SMALLINT NOT NULL,
    name            VARCHAR(255) NOT NULL,
    iso_14224_ref   VARCHAR(100)
);

CREATE TABLE ref_failure_mode (
    code            VARCHAR(50) PRIMARY KEY,
    equipment_class_code VARCHAR(50) NOT NULL REFERENCES ref_equipment_class(code),
    name            VARCHAR(255) NOT NULL,
    failure_mechanism VARCHAR(100),
    failure_cause   VARCHAR(100),
    recommended_action TEXT,
    iso_14224_ref   VARCHAR(100)
);

CREATE TABLE ref_sensor_type (
    code            VARCHAR(50) PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    measurement_type VARCHAR(50) NOT NULL,
    unit            VARCHAR(30) NOT NULL,
    iso_reference   VARCHAR(100)
);

CREATE TABLE ref_vibration_severity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipment_class_code VARCHAR(50) NOT NULL,
    zone            CHAR(1) NOT NULL,
    lower_bound     DECIMAL(10,4) NOT NULL,
    upper_bound     DECIMAL(10,4),
    unit            VARCHAR(20) NOT NULL,
    iso_reference   VARCHAR(50) DEFAULT 'ISO 20816-1'
);

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'technician',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    UNIQUE(tenant_id, email)
);
```

---

## Example: Event Replay for Temporal Query

```sql
-- Reconstruct the health score of asset X at a specific point in time
-- by finding the latest HealthAssessed event before that timestamp

SELECT
    e.stream_id AS asset_id,
    e.occurred_at,
    e.payload->>'overall_score' AS health_score,
    e.payload->>'status' AS health_status,
    e.payload->'contributing_factors' AS factors
FROM event_store e
WHERE e.stream_id = $1  -- asset UUID
  AND e.event_type = 'HealthAssessed'
  AND e.occurred_at <= $2  -- target timestamp
ORDER BY e.occurred_at DESC
LIMIT 1;

-- Replay all events for an asset to build a complete audit trail
SELECT
    e.occurred_at,
    e.event_type,
    e.actor_type,
    u.display_name AS actor_name,
    e.payload
FROM event_store e
LEFT JOIN app_user u ON e.actor_id = u.id
WHERE e.stream_id = $1
ORDER BY e.sequence_number ASC;

-- Find all assets that transitioned from 'healthy' to 'alert' in the past 7 days
-- Uses the HealthAssessed events to detect state transitions
WITH health_transitions AS (
    SELECT
        stream_id AS asset_id,
        occurred_at,
        payload->>'status' AS current_status,
        LAG(payload->>'status') OVER (
            PARTITION BY stream_id ORDER BY occurred_at
        ) AS previous_status
    FROM event_store
    WHERE event_type = 'HealthAssessed'
      AND tenant_id = $1
      AND occurred_at >= now() - INTERVAL '7 days'
)
SELECT asset_id, occurred_at, previous_status, current_status
FROM health_transitions
WHERE previous_status = 'healthy' AND current_status = 'alert';

-- ML model retraining: extract all sensor readings and operating context
-- for a specific asset and time window, joining events by time correlation
SELECT
    s.sensor_id,
    s.occurred_at,
    s.value,
    s.unit,
    s.operating_context
FROM sensor_event_store s
WHERE s.asset_id = $1
  AND s.occurred_at BETWEEN $2 AND $3
ORDER BY s.occurred_at ASC;
```

---

## Example: Projection Rebuild

```sql
-- Rebuild the rm_asset projection from scratch
-- 1. Clear the read model
TRUNCATE rm_asset;

-- 2. Project from AssetRegistered events
INSERT INTO rm_asset (asset_id, tenant_id, site_id, asset_tag, name, equipment_class_code,
                      manufacturer, serial_number, criticality, operating_status, projection_version)
SELECT
    e.stream_id,
    e.tenant_id,
    (e.payload->>'site_id')::UUID,
    e.payload->>'asset_tag',
    e.payload->>'name',
    e.payload->>'equipment_class_code',
    e.payload->>'manufacturer',
    e.payload->>'serial_number',
    COALESCE(e.payload->>'criticality', 'medium'),
    'in_service',
    e.sequence_number
FROM event_store e
WHERE e.event_type = 'AssetRegistered'
  AND e.sequence_number = (
      SELECT MIN(sequence_number) FROM event_store
      WHERE stream_id = e.stream_id AND event_type = 'AssetRegistered'
  );

-- 3. Apply latest health assessments
UPDATE rm_asset a SET
    current_health_score = (h.payload->>'overall_score')::DECIMAL,
    current_health_status = h.payload->>'status',
    last_health_assessed_at = h.occurred_at
FROM (
    SELECT DISTINCT ON (stream_id)
        stream_id, payload, occurred_at
    FROM event_store
    WHERE event_type = 'HealthAssessed'
    ORDER BY stream_id, occurred_at DESC
) h
WHERE a.asset_id = h.stream_id;

-- 4. Update projection checkpoint
INSERT INTO projection_checkpoint (projection_name, last_processed_at, status)
VALUES ('rm_asset', now(), 'running')
ON CONFLICT (projection_name) DO UPDATE SET last_processed_at = now(), status = 'running';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | Core event store (partitioned) + sensor event store (partitioned, high-volume) |
| Event Infrastructure | 3 | Event type registry, projection checkpoints, snapshot store |
| Read Model: Entities | 3 | rm_asset, rm_alert, rm_work_order (projected) |
| Read Model: Analytics | 3 | rm_health_timeline (partitioned), rm_failure_analytics, rm_sensor_latest |
| Read Model: ML | 1 | rm_ml_model (projected) |
| Reference Data | 4 | Equipment classes, failure modes, sensor types, vibration severity |
| Identity | 2 | Tenant, app_user |
| **Total** | **18** | Plus partitions; read models are disposable/rebuildable |

---

## Key Design Decisions

1. **Separate sensor event store** — High-frequency sensor readings (potentially millions per day) are isolated from the business event store. This prevents sensor volume from degrading query performance on asset lifecycle, alert, and work order events. The sensor event store can use a different retention policy (e.g., 90-day raw, then aggregated) while the business event store retains events indefinitely.

2. **Events are the source of truth, not the read models** — Every `rm_*` table can be dropped and rebuilt by replaying events from the event store. This means schema changes to read models are low-risk: add a new column, rebuild the projection, and the new column is populated from historical data.

3. **Per-stream sequence numbers with optimistic concurrency** — The `UNIQUE(stream_id, sequence_number)` constraint prevents concurrent writes to the same aggregate. This is essential for maintaining event ordering consistency without pessimistic locking.

4. **Event versioning for schema evolution** — The `event_version` field on each event enables upcasting: when the schema of an event type changes (e.g., `HealthAssessed` v2 adds a new field), the projection engine can transform v1 events to v2 format during replay.

5. **Snapshot store for long-lived aggregates** — Assets with years of event history would be slow to reconstruct from scratch. Periodic snapshots capture the full aggregate state at a point in time, and replay continues from the snapshot forward.

6. **Projection checkpoint for exactly-once processing** — Each projection tracks the last event it processed. On restart, it resumes from the checkpoint rather than replaying from the beginning (unless a full rebuild is requested).

7. **Temporal queries are first-class citizens** — The event store naturally supports "what was true at time T?" queries by scanning events up to the target timestamp. This is critical for regulatory audits where decisions must be traced to the exact data inputs that informed them.

8. **Read models are heavily denormalized** — The `rm_alert` table includes `asset_tag`, `asset_name`, and `site_name` directly, avoiding JOINs on the read path. This duplication is acceptable because read models are derived data — the event store prevents inconsistency.
