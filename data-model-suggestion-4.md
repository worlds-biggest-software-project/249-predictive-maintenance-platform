# Data Model Suggestion 4: Time-Series / Analytics-First

> Project: Predictive Maintenance Platform · Created: 2026-05-22

## Philosophy

This model is designed around the dominant workload of a predictive maintenance platform: high-frequency sensor data ingestion, time-windowed feature extraction, and trend-based analytics. Rather than treating time-series data as a secondary concern bolted onto a relational schema, this architecture makes time-series storage the primary data tier and builds relational metadata around it. The schema uses TimescaleDB (a PostgreSQL extension) as the unified engine, combining hypertables for sensor data with standard relational tables for asset metadata, alerts, and work orders — all queryable with standard SQL and JOINable in a single query.

Industrial IoT facilities generate 1-10 TB of time-series data per day. In a traditional normalized relational model, this volume overwhelms standard B-tree indexes and forces premature partitioning complexity. TimescaleDB's hypertables automatically partition by time (and optionally by asset/sensor), provide native compression (10-20x for sensor data), continuous aggregates (pre-computed rollups), and retention policies — all managed declaratively rather than through manual partition maintenance. InfluxDB v3 offers similar capabilities with its FDAP stack (Flight/DataFusion/Arrow/Parquet) for even higher ingestion rates, but requires a separate database engine and loses the ability to JOIN sensor data with relational metadata in a single query.

The analytics-first philosophy means that every table is designed to answer time-range queries efficiently: "Show me the vibration trend for Pump-01 over the last 30 days", "What was the average health score across all critical assets last month?", "Compare the RUL trajectory of this bearing against the fleet baseline." Continuous aggregates pre-compute hourly, daily, and weekly rollups so dashboard queries hit pre-materialized data rather than scanning raw readings.

**Best for:** Deployments with high sensor density (hundreds of sensors per site, sampling at kHz rates), where analytics and trend visualization are the primary user interaction, and where storage efficiency and query performance on time-windowed data are the dominant technical requirements.

**Trade-offs:**
- (+) Purpose-built for the dominant workload: sensor ingestion at millions of rows/second with automatic partitioning
- (+) Native compression (10-20x) dramatically reduces storage costs for multi-year sensor history
- (+) Continuous aggregates provide instant dashboard queries on pre-computed rollups
- (+) Single PostgreSQL engine: time-series and relational data JOINable in one SQL query
- (+) Retention policies automate data lifecycle (raw → aggregated → archived)
- (-) TimescaleDB extension dependency — not available on all managed PostgreSQL providers
- (-) Hypertables have constraints: no foreign keys referencing them, no unique constraints across chunks
- (-) Schema is optimized for time-range queries; arbitrary ad-hoc queries on non-time dimensions may be slower
- (-) Continuous aggregates add storage overhead and must be refreshed (real-time aggregates mitigate this)
- (-) Less natural fit for non-temporal entities (user management, CMMS configuration)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 13374 | Functional blocks map to data tiers: raw readings (DA), computed features as continuous aggregates (DM), state detection in alert hypertable (SD), health scores as time-series (HA), RUL predictions as time-series (PA) |
| ISO 13381-1 | RUL predictions stored as time-series with P10/P50/P90 columns; temporal trajectory enables comparison of predicted vs actual degradation curves |
| ISO 14224 | Failure mode codes in work order tables; MTBF computed via time-series aggregation on failure event timestamps |
| ISO 20816-1 | Vibration severity zones stored as reference data; continuous aggregates compute zone distribution over time per asset |
| ISO 17359 | Monitoring parameter definitions linked to sensor hypertable columns |
| OPC UA (IEC 62541) | Sensor metadata includes OPC UA node bindings; data quality codes stored alongside readings |
| MQTT v5.0 | MQTT topic structure maps to hypertable dimensions (site/asset/sensor/measurement) |
| Apache Arrow/Parquet | TimescaleDB's columnar compression uses similar principles; data export to Parquet for ML training pipelines |

---

## Sensor Data Tier (TimescaleDB Hypertables)

```sql
-- =============================================================
-- EXTENSION SETUP
-- =============================================================

CREATE EXTENSION IF NOT EXISTS timescaledb;

-- =============================================================
-- SENSOR READING — Primary time-series hypertable
-- This is the highest-volume table: millions of rows per day.
-- TimescaleDB auto-partitions by time with optional space partitioning by sensor_id.
-- =============================================================

CREATE TABLE sensor_reading (
    time            TIMESTAMPTZ NOT NULL,
    sensor_id       UUID NOT NULL,
    asset_id        UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    value           DOUBLE PRECISION NOT NULL,
    quality         SMALLINT NOT NULL DEFAULT 192,  -- OPC UA quality code
    PRIMARY KEY (time, sensor_id)
);

-- Convert to hypertable with 1-hour chunks (tuned for high-frequency data)
SELECT create_hypertable('sensor_reading', 'time',
    chunk_time_interval => INTERVAL '1 hour',
    create_default_indexes => false
);

-- Add space partitioning by sensor_id for parallel query execution
SELECT add_dimension('sensor_reading', 'sensor_id', number_partitions => 16);

-- Optimized indexes for common query patterns
CREATE INDEX idx_reading_sensor_time ON sensor_reading(sensor_id, time DESC);
CREATE INDEX idx_reading_asset_time ON sensor_reading(asset_id, time DESC);

-- Enable native compression after 7 days (10-20x compression ratio)
ALTER TABLE sensor_reading SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'sensor_id, asset_id',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('sensor_reading', INTERVAL '7 days');

-- Retention policy: drop raw data older than 2 years (aggregates retained longer)
SELECT add_retention_policy('sensor_reading', INTERVAL '2 years');

-- =============================================================
-- OPERATING CONTEXT — PLC/VFD operating parameters time-series
-- Lower frequency than sensor readings (typically 1-second intervals)
-- =============================================================

CREATE TABLE operating_context (
    time            TIMESTAMPTZ NOT NULL,
    asset_id        UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    speed_rpm       DECIMAL(10,2),
    load_percent    DECIMAL(5,2),
    power_kw        DECIMAL(10,2),
    ambient_temp_c  DECIMAL(6,2),
    operating_mode  VARCHAR(50),
    PRIMARY KEY (time, asset_id)
);

SELECT create_hypertable('operating_context', 'time',
    chunk_time_interval => INTERVAL '1 day'
);

CREATE INDEX idx_op_context_asset ON operating_context(asset_id, time DESC);

ALTER TABLE operating_context SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'asset_id',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('operating_context', INTERVAL '30 days');
```

---

## Continuous Aggregates (Pre-Computed Rollups)

```sql
-- =============================================================
-- HOURLY SENSOR STATISTICS
-- Pre-computes min/max/avg/stddev per sensor per hour.
-- Dashboard "last 24 hours" charts query this, not raw data.
-- =============================================================

CREATE MATERIALIZED VIEW sensor_stats_hourly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 hour', time) AS bucket,
    sensor_id,
    asset_id,
    tenant_id,
    AVG(value) AS avg_value,
    MIN(value) AS min_value,
    MAX(value) AS max_value,
    STDDEV(value) AS stddev_value,
    COUNT(*) AS sample_count,
    PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY value) AS p95_value,
    PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY value) AS p99_value
FROM sensor_reading
GROUP BY bucket, sensor_id, asset_id, tenant_id
WITH NO DATA;

-- Real-time aggregate: combines materialized data with recent unmaterialized data
SELECT add_continuous_aggregate_policy('sensor_stats_hourly',
    start_offset => INTERVAL '3 hours',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour'
);

-- =============================================================
-- DAILY SENSOR STATISTICS
-- For weekly/monthly trend charts and capacity planning.
-- =============================================================

CREATE MATERIALIZED VIEW sensor_stats_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', bucket) AS bucket,
    sensor_id,
    asset_id,
    tenant_id,
    AVG(avg_value) AS avg_value,
    MIN(min_value) AS min_value,
    MAX(max_value) AS max_value,
    AVG(stddev_value) AS avg_stddev,
    SUM(sample_count) AS total_samples
FROM sensor_stats_hourly
GROUP BY time_bucket('1 day', bucket), sensor_id, asset_id, tenant_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('sensor_stats_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day'
);

-- Enable compression on continuous aggregates
ALTER MATERIALIZED VIEW sensor_stats_hourly SET (
    timescaledb.compress = true
);
SELECT add_compression_policy('sensor_stats_hourly', INTERVAL '30 days');

ALTER MATERIALIZED VIEW sensor_stats_daily SET (
    timescaledb.compress = true
);
SELECT add_compression_policy('sensor_stats_daily', INTERVAL '180 days');
```

---

## Computed Features Time-Series (ISO 13374 Block 2: DM)

```sql
-- =============================================================
-- PROCESSED FEATURE — Extracted ML features as time-series
-- RMS velocity, peak acceleration, kurtosis, crest factor, etc.
-- =============================================================

CREATE TABLE processed_feature (
    time            TIMESTAMPTZ NOT NULL,
    sensor_id       UUID NOT NULL,
    asset_id        UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    feature_code    VARCHAR(100) NOT NULL,
    -- e.g., 'rms_velocity','peak_acceleration','kurtosis','crest_factor',
    --       'bpfo_amplitude','bpfi_amplitude','spectral_kurtosis'
    value           DOUBLE PRECISION NOT NULL,
    window_seconds  INTEGER NOT NULL DEFAULT 600,  -- Feature extraction window length
    model_version   VARCHAR(50),
    PRIMARY KEY (time, sensor_id, feature_code)
);

SELECT create_hypertable('processed_feature', 'time',
    chunk_time_interval => INTERVAL '1 day'
);

CREATE INDEX idx_feature_sensor ON processed_feature(sensor_id, feature_code, time DESC);
CREATE INDEX idx_feature_asset ON processed_feature(asset_id, feature_code, time DESC);

ALTER TABLE processed_feature SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'sensor_id, feature_code',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('processed_feature', INTERVAL '30 days');

-- =============================================================
-- FEATURE BASELINE — Rolling baseline statistics per sensor/feature
-- Used for dynamic threshold calculation and anomaly detection
-- =============================================================

CREATE MATERIALIZED VIEW feature_baseline_weekly
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 week', time) AS bucket,
    sensor_id,
    asset_id,
    feature_code,
    AVG(value) AS baseline_mean,
    STDDEV(value) AS baseline_stddev,
    MIN(value) AS baseline_min,
    MAX(value) AS baseline_max,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY value) AS baseline_median,
    COUNT(*) AS sample_count
FROM processed_feature
GROUP BY bucket, sensor_id, asset_id, feature_code
WITH NO DATA;

SELECT add_continuous_aggregate_policy('feature_baseline_weekly',
    start_offset => INTERVAL '2 weeks',
    end_offset => INTERVAL '1 week',
    schedule_interval => INTERVAL '1 week'
);
```

---

## Health Score & Prognostic Time-Series (ISO 13374 Blocks 4-5)

```sql
-- =============================================================
-- HEALTH ASSESSMENT — Asset health scores as time-series
-- One row per assessment period (typically every 10-60 minutes)
-- =============================================================

CREATE TABLE health_assessment (
    time            TIMESTAMPTZ NOT NULL,
    asset_id        UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    overall_score   DECIMAL(5,2) NOT NULL CHECK (overall_score BETWEEN 0 AND 100),
    status          VARCHAR(20) NOT NULL,
    -- 'healthy' (80-100), 'watch' (60-79), 'alert' (40-59), 'critical' (20-39), 'failed' (0-19)
    contributing_factors JSONB NOT NULL DEFAULT '[]',
    model_version   VARCHAR(50),
    PRIMARY KEY (time, asset_id)
);

SELECT create_hypertable('health_assessment', 'time',
    chunk_time_interval => INTERVAL '1 day'
);

CREATE INDEX idx_health_asset ON health_assessment(asset_id, time DESC);
CREATE INDEX idx_health_status ON health_assessment(tenant_id, status, time DESC);

ALTER TABLE health_assessment SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'asset_id',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('health_assessment', INTERVAL '90 days');

-- Daily health summary for fleet-level trending
CREATE MATERIALIZED VIEW health_summary_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    asset_id,
    tenant_id,
    AVG(overall_score) AS avg_score,
    MIN(overall_score) AS min_score,
    MAX(overall_score) AS max_score,
    -- Count time spent in each status
    COUNT(*) FILTER (WHERE status = 'healthy') AS healthy_count,
    COUNT(*) FILTER (WHERE status = 'watch') AS watch_count,
    COUNT(*) FILTER (WHERE status = 'alert') AS alert_count,
    COUNT(*) FILTER (WHERE status = 'critical') AS critical_count,
    COUNT(*) AS total_assessments
FROM health_assessment
GROUP BY bucket, asset_id, tenant_id
WITH NO DATA;

SELECT add_continuous_aggregate_policy('health_summary_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day'
);

-- =============================================================
-- PROGNOSTIC ASSESSMENT — RUL predictions as time-series
-- Tracks how RUL estimates evolve over time per component
-- =============================================================

CREATE TABLE prognostic_assessment (
    time            TIMESTAMPTZ NOT NULL,
    asset_id        UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    component_id    UUID,
    failure_mode_code VARCHAR(100),
    rul_hours_p10   DECIMAL(10,1),
    rul_hours_p50   DECIMAL(10,1),
    rul_hours_p90   DECIMAL(10,1),
    rul_confidence  DECIMAL(5,4),
    failure_probability_30d DECIMAL(5,4),
    failure_probability_90d DECIMAL(5,4),
    model_version   VARCHAR(50),
    explanation     TEXT,
    PRIMARY KEY (time, asset_id, COALESCE(component_id, '00000000-0000-0000-0000-000000000000'::UUID))
);

SELECT create_hypertable('prognostic_assessment', 'time',
    chunk_time_interval => INTERVAL '7 days'
);

CREATE INDEX idx_prognostic_asset ON prognostic_assessment(asset_id, time DESC);
CREATE INDEX idx_prognostic_component ON prognostic_assessment(component_id, time DESC);
```

---

## Anomaly & Alert Time-Series (ISO 13374 Blocks 3 & 6)

```sql
-- =============================================================
-- ANOMALY EVENT — Detected anomalies as time-series events
-- =============================================================

CREATE TABLE anomaly_event (
    time            TIMESTAMPTZ NOT NULL,
    anomaly_id      UUID NOT NULL DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL,
    sensor_id       UUID,
    component_id    UUID,
    tenant_id       UUID NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    confidence      DECIMAL(5,4) NOT NULL,
    sensor_values   JSONB NOT NULL DEFAULT '{}',
    description     TEXT,
    detection_model VARCHAR(100),
    model_version   VARCHAR(50),
    PRIMARY KEY (time, anomaly_id)
);

SELECT create_hypertable('anomaly_event', 'time',
    chunk_time_interval => INTERVAL '7 days'
);

CREATE INDEX idx_anomaly_asset ON anomaly_event(asset_id, time DESC);
CREATE INDEX idx_anomaly_severity ON anomaly_event(tenant_id, severity, time DESC);

-- Daily anomaly counts for trend analysis
CREATE MATERIALIZED VIEW anomaly_count_daily
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    asset_id,
    tenant_id,
    severity,
    anomaly_type,
    COUNT(*) AS anomaly_count
FROM anomaly_event
GROUP BY bucket, asset_id, tenant_id, severity, anomaly_type
WITH NO DATA;

SELECT add_continuous_aggregate_policy('anomaly_count_daily',
    start_offset => INTERVAL '3 days',
    end_offset => INTERVAL '1 day',
    schedule_interval => INTERVAL '1 day'
);
```

---

## Relational Metadata (Standard PostgreSQL Tables)

```sql
-- =============================================================
-- TENANT & USERS
-- =============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'technician',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

-- =============================================================
-- SITE & ASSET REGISTRY
-- =============================================================

CREATE TABLE site (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50) NOT NULL,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    country_code    CHAR(2),
    latitude        DECIMAL(10,7),
    longitude       DECIMAL(10,7),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE equipment_class (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES equipment_class(id),
    code            VARCHAR(50) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    taxonomy_level  SMALLINT NOT NULL,
    iso_14224_ref   VARCHAR(100)
);

CREATE TABLE asset (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    site_id         UUID NOT NULL REFERENCES site(id),
    equipment_class_id UUID NOT NULL REFERENCES equipment_class(id),
    asset_tag       VARCHAR(100) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    manufacturer    VARCHAR(255),
    model_number    VARCHAR(255),
    serial_number   VARCHAR(255),
    criticality     VARCHAR(20) NOT NULL DEFAULT 'medium',
    operating_status VARCHAR(30) NOT NULL DEFAULT 'in_service',
    install_date    DATE,
    design_spec     JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, asset_tag)
);

CREATE INDEX idx_asset_tenant_site ON asset(tenant_id, site_id);
CREATE INDEX idx_asset_class ON asset(equipment_class_id);

CREATE TABLE asset_component (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    equipment_class_id UUID NOT NULL REFERENCES equipment_class(id),
    name            VARCHAR(255) NOT NULL,
    component_type  VARCHAR(100) NOT NULL,
    position        VARCHAR(100),
    manufacturer    VARCHAR(255),
    part_number     VARCHAR(255),
    install_date    DATE,
    expected_life_hours INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_component_asset ON asset_component(asset_id);

-- =============================================================
-- SENSOR DEFINITION (metadata — readings go to hypertable)
-- =============================================================

CREATE TABLE sensor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    component_id    UUID REFERENCES asset_component(id),
    sensor_tag      VARCHAR(100) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    measurement_type VARCHAR(50) NOT NULL,
    unit            VARCHAR(30) NOT NULL,
    mounting_point  VARCHAR(100),
    orientation     VARCHAR(20),
    opcua_node_id   VARCHAR(255),
    mqtt_topic      VARCHAR(255),
    sampling_rate_hz DECIMAL(10,2),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, sensor_tag)
);

CREATE INDEX idx_sensor_asset ON sensor(asset_id);

-- =============================================================
-- ALERT (Stateful — not a hypertable because alerts have lifecycle)
-- =============================================================

CREATE TABLE alert (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    alert_type      VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    priority        SMALLINT NOT NULL DEFAULT 3,
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    recommended_action TEXT,
    ai_narrative    TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    assigned_to     UUID REFERENCES app_user(id),
    acknowledged_at TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    resolution_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alert_tenant_status ON alert(tenant_id, status);
CREATE INDEX idx_alert_asset ON alert(asset_id);
CREATE INDEX idx_alert_open ON alert(tenant_id, created_at DESC) WHERE status IN ('open', 'acknowledged');

-- =============================================================
-- WORK ORDER
-- =============================================================

CREATE TABLE work_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    alert_id        UUID REFERENCES alert(id),
    wo_number       VARCHAR(100) NOT NULL,
    wo_type         VARCHAR(50) NOT NULL,
    priority        SMALLINT NOT NULL DEFAULT 3,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    failure_mode_code VARCHAR(100),
    assigned_to     UUID REFERENCES app_user(id),
    planned_start   TIMESTAMPTZ,
    planned_end     TIMESTAMPTZ,
    actual_start    TIMESTAMPTZ,
    actual_end      TIMESTAMPTZ,
    downtime_hours  DECIMAL(8,2),
    labor_hours     DECIMAL(8,2),
    parts_cost      DECIMAL(12,2),
    labor_cost      DECIMAL(12,2),
    findings        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, wo_number)
);

CREATE INDEX idx_wo_tenant_status ON work_order(tenant_id, status);
CREATE INDEX idx_wo_asset ON work_order(asset_id);

-- =============================================================
-- FAILURE MODE LIBRARY (ISO 14224 reference data)
-- =============================================================

CREATE TABLE failure_mode (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipment_class_id UUID NOT NULL REFERENCES equipment_class(id),
    code            VARCHAR(100) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    failure_mechanism VARCHAR(100),
    failure_cause   VARCHAR(100),
    recommended_action TEXT,
    iso_14224_ref   VARCHAR(100),
    UNIQUE(equipment_class_id, code)
);

-- =============================================================
-- ML MODEL REGISTRY
-- =============================================================

CREATE TABLE ml_model (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    model_type      VARCHAR(50) NOT NULL,
    algorithm       VARCHAR(100) NOT NULL,
    version         VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'training',
    target_equipment_class_id UUID REFERENCES equipment_class(id),
    performance_metrics JSONB NOT NULL DEFAULT '{}',
    artifact_path   VARCHAR(500),
    trained_at      TIMESTAMPTZ,
    deployed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================
-- DATA SOURCE CONFIGURATION
-- =============================================================

CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    site_id         UUID NOT NULL REFERENCES site(id),
    name            VARCHAR(255) NOT NULL,
    source_type     VARCHAR(50) NOT NULL,
    connection_config JSONB NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'configured',
    last_connected  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================
-- AUDIT LOG (as hypertable for efficient time-range queries)
-- =============================================================

CREATE TABLE audit_log (
    time            TIMESTAMPTZ NOT NULL DEFAULT now(),
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(30) NOT NULL,
    changed_fields  JSONB,
    old_values      JSONB,
    new_values      JSONB
);

SELECT create_hypertable('audit_log', 'time',
    chunk_time_interval => INTERVAL '7 days'
);

CREATE INDEX idx_audit_entity ON audit_log(tenant_id, entity_type, entity_id, time DESC);

ALTER TABLE audit_log SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'tenant_id, entity_type',
    timescaledb.compress_orderby = 'time DESC'
);

SELECT add_compression_policy('audit_log', INTERVAL '90 days');
```

---

## Example Queries

```sql
-- Fleet health triage: current health for all critical assets at a site
-- JOINs relational asset metadata with latest time-series health score
SELECT
    a.asset_tag,
    a.name,
    a.criticality,
    h.overall_score,
    h.status AS health_status,
    h.time AS assessed_at
FROM asset a
CROSS JOIN LATERAL (
    SELECT overall_score, status, time
    FROM health_assessment
    WHERE asset_id = a.id
    ORDER BY time DESC
    LIMIT 1
) h
WHERE a.tenant_id = $1 AND a.site_id = $2
  AND a.criticality IN ('critical', 'high')
ORDER BY h.overall_score ASC;

-- Vibration trend with operating context overlay (last 7 days)
-- Demonstrates joining time-series hypertables
SELECT
    time_bucket('10 minutes', sr.time) AS bucket,
    AVG(sr.value) AS avg_vibration,
    MAX(sr.value) AS peak_vibration,
    AVG(oc.speed_rpm) AS avg_speed,
    AVG(oc.load_percent) AS avg_load
FROM sensor_reading sr
LEFT JOIN LATERAL (
    SELECT speed_rpm, load_percent
    FROM operating_context
    WHERE asset_id = sr.asset_id
      AND time <= sr.time
    ORDER BY time DESC
    LIMIT 1
) oc ON true
WHERE sr.sensor_id = $1
  AND sr.time >= now() - INTERVAL '7 days'
GROUP BY bucket
ORDER BY bucket ASC;

-- RUL trajectory: how has the remaining useful life prediction
-- evolved for a specific component over the past 30 days?
SELECT
    time,
    rul_hours_p10,
    rul_hours_p50,
    rul_hours_p90,
    failure_probability_30d,
    model_version
FROM prognostic_assessment
WHERE asset_id = $1
  AND component_id = $2
  AND time >= now() - INTERVAL '30 days'
ORDER BY time ASC;

-- Anomaly frequency analysis: are anomalies increasing over time?
-- Uses continuous aggregate for instant response
SELECT
    bucket AS date,
    severity,
    SUM(anomaly_count) AS total_anomalies
FROM anomaly_count_daily
WHERE asset_id = $1
  AND bucket >= now() - INTERVAL '90 days'
GROUP BY bucket, severity
ORDER BY bucket ASC, severity;

-- Cross-fleet comparison: average health score by equipment class
-- over the last 30 days, using daily continuous aggregate
SELECT
    ec.name AS equipment_class,
    AVG(hsd.avg_score) AS fleet_avg_score,
    MIN(hsd.min_score) AS fleet_worst_score,
    COUNT(DISTINCT hsd.asset_id) AS asset_count
FROM health_summary_daily hsd
JOIN asset a ON hsd.asset_id = a.id
JOIN equipment_class ec ON a.equipment_class_id = ec.id
WHERE hsd.tenant_id = $1
  AND hsd.bucket >= now() - INTERVAL '30 days'
GROUP BY ec.name
ORDER BY fleet_avg_score ASC;

-- Data export for ML training: all features and operating context
-- for a specific asset over a training window, using Parquet-friendly format
SELECT
    pf.time,
    pf.sensor_id,
    pf.feature_code,
    pf.value AS feature_value,
    oc.speed_rpm,
    oc.load_percent,
    oc.power_kw,
    oc.operating_mode
FROM processed_feature pf
LEFT JOIN LATERAL (
    SELECT speed_rpm, load_percent, power_kw, operating_mode
    FROM operating_context
    WHERE asset_id = pf.asset_id
      AND time <= pf.time
    ORDER BY time DESC
    LIMIT 1
) oc ON true
WHERE pf.asset_id = $1
  AND pf.time BETWEEN $2 AND $3
ORDER BY pf.time ASC, pf.sensor_id, pf.feature_code;
```

---

## Data Lifecycle Management

```sql
-- =============================================================
-- RETENTION AND TIERING SUMMARY
-- =============================================================

-- Raw sensor readings:    2 years retained, compressed after 7 days
-- Operating context:      Unlimited, compressed after 30 days
-- Processed features:     Unlimited, compressed after 30 days
-- Health assessments:     Unlimited, compressed after 90 days
-- Prognostic assessments: Unlimited, not compressed (low volume)
-- Anomaly events:         Unlimited, not compressed (low volume)
-- Hourly sensor stats:    Unlimited, compressed after 30 days
-- Daily sensor stats:     Unlimited, compressed after 180 days
-- Audit log:              Unlimited, compressed after 90 days

-- View compression and retention status
SELECT
    hypertable_name,
    compressed_total_bytes / (1024*1024) AS compressed_mb,
    uncompressed_total_bytes / (1024*1024) AS uncompressed_mb,
    ROUND(100.0 * (1 - compressed_total_bytes::numeric / NULLIF(uncompressed_total_bytes, 0)), 1) AS compression_ratio_pct
FROM timescaledb_information.hypertable_compression_stats;

-- View chunk distribution
SELECT
    hypertable_name,
    chunk_name,
    range_start,
    range_end,
    is_compressed
FROM timescaledb_information.chunks
ORDER BY hypertable_name, range_start DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Sensor Data (Hypertables) | 2 | sensor_reading, operating_context — auto-partitioned, compressed |
| Computed Features (Hypertable) | 1 | processed_feature — extracted ML features |
| Health & Prognostics (Hypertables) | 3 | health_assessment, prognostic_assessment, anomaly_event |
| Continuous Aggregates | 5 | sensor_stats_hourly, sensor_stats_daily, feature_baseline_weekly, health_summary_daily, anomaly_count_daily |
| Asset Registry (Relational) | 4 | site, equipment_class, asset, asset_component |
| Sensor Metadata (Relational) | 1 | sensor — definition only; readings in hypertable |
| Alerts & Work Orders (Relational) | 2 | alert, work_order |
| Reference Data (Relational) | 2 | failure_mode, ml_model |
| Infrastructure (Relational) | 3 | tenant, app_user, data_source |
| Audit (Hypertable) | 1 | audit_log — compressed time-series |
| **Total** | **24** | 6 hypertables + 5 continuous aggregates + 13 relational |

---

## Key Design Decisions

1. **TimescaleDB hypertables for all time-series data** — Sensor readings, operating context, processed features, health assessments, prognostic assessments, and anomaly events are all hypertables. This gives automatic time-based partitioning, native compression, and continuous aggregate support without manual partition management. The single PostgreSQL engine means all data is JOINable in standard SQL.

2. **Continuous aggregates replace batch ETL** — Instead of running nightly batch jobs to compute hourly/daily statistics, continuous aggregates maintain pre-computed rollups incrementally. Dashboard queries for "last 30 days" hit the daily aggregate (a few hundred rows per asset) rather than scanning millions of raw readings. Real-time aggregate policies ensure the latest data is included.

3. **Compression with segment-by optimization** — Sensor readings are compressed with `compress_segmentby = 'sensor_id, asset_id'`, meaning queries filtering by sensor or asset can skip entire compressed segments. This achieves 10-20x compression while preserving query performance on the most common access patterns.

4. **Relational tables for stateful entities** — Alerts, work orders, assets, and users are standard PostgreSQL tables because they have mutable lifecycle state (an alert transitions from open → acknowledged → resolved) and require foreign key integrity. Hypertables cannot be referenced by foreign keys, so the line is drawn at "append-only time-series" vs. "stateful entity."

5. **Separate processed_feature hypertable rather than raw-only storage** — While raw sensor readings could be reprocessed to extract features on-the-fly, pre-computing and storing features as a separate time-series enables instant feature retrieval for ML training data export and avoids recomputing expensive FFT/statistical operations during model training.

6. **Retention policy on raw data, not aggregates** — Raw sensor readings are retained for 2 years (configurable); after that, the hourly and daily continuous aggregates preserve trend data indefinitely. This balances storage cost against analytical capability: most dashboard and reporting queries use aggregates, while raw data is primarily needed for recent anomaly investigation and ML retraining.

7. **Audit log as a hypertable** — Rather than a separate audit database or a relational table with manual partitioning, the audit log uses the same TimescaleDB infrastructure as sensor data. This provides automatic compression and retention management while keeping audit queries fast for compliance reporting.

8. **LATERAL JOINs for time-correlated data** — Operating context (speed, load, temperature) is recorded at different frequencies than sensor readings. LATERAL JOINs with `ORDER BY time DESC LIMIT 1` efficiently correlate the nearest operating context to each sensor reading or feature extraction window, enabling multi-variate analysis without complex time-alignment preprocessing.
