# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Predictive Maintenance Platform · Created: 2026-05-22

## Philosophy

This model follows classical relational database design with full normalization (3NF) across all domain areas. Every concept — assets, sensors, readings, anomalies, failure modes, work orders, ML models — gets its own dedicated table with strict foreign key relationships and referential integrity enforced at the database level. The schema is directly aligned with the ISO 14224 equipment taxonomy (nine-level hierarchy from industry down to component) and the ISO 13374 functional blocks (data acquisition through advisory generation).

The normalized approach mirrors how enterprise EAM systems like IBM Maximo and SAP PM structure their data: separate master data tables for equipment, functional locations, and maintenance plans, linked to transactional tables for work orders, notifications, and measurement documents. This design prioritizes data integrity, auditability, and complex cross-entity queries over write throughput or schema flexibility.

This is the "traditional enterprise" approach — the kind of schema a reliability engineer or maintenance database administrator would recognize immediately. It is verbose (many tables, many joins) but maximally explicit: every relationship is a foreign key, every constraint is enforced, and every entity has a clear lifecycle.

**Best for:** Regulated industries (oil and gas, utilities, nuclear) where data integrity, audit compliance, and alignment with ISO 14224 / ISO 55000 are non-negotiable requirements.

**Trade-offs:**
- (+) Maximum data integrity with full referential constraints
- (+) Direct alignment with ISO 14224 equipment taxonomy and ISO 13374 functional blocks
- (+) Complex cross-entity queries (e.g., "all assets with failure mode X across sites Y and Z") are natural
- (+) Familiar to EAM/CMMS database administrators; easy to integrate with SAP PM / Maximo
- (-) High table count (~45-50 tables) increases schema complexity and migration burden
- (-) High-frequency sensor data writes may bottleneck on normalized foreign key lookups
- (-) Adding new sensor types or failure mode attributes requires DDL changes (ALTER TABLE)
- (-) Many JOINs required for common dashboard queries; read performance needs careful indexing

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 14224:2016 | Equipment taxonomy levels 1-9 modeled as `equipment_class` hierarchy; failure mode/cause/mechanism codes from Annex A used as reference data |
| ISO 13374 | Six functional blocks (DA, DM, SD, HA, PA, AG) map to table groups: sensor_reading (DA), processed_feature (DM), state_detection (SD), health_assessment (HA), prognostic (PA), advisory/alert (AG) |
| ISO 13381-1 | RUL estimates stored in `prognostic_assessment` with uncertainty bounds (P10/P50/P90) per the standard's methodology |
| ISO 55000/55001 | Asset lifecycle and criticality fields on `asset` table; maintenance strategy reference data |
| ISO 20816-1 | Vibration severity zones (A-D) stored as reference data in `vibration_severity_zone`; used as default alert thresholds |
| ISO 17359 | Monitoring parameter selection guidance encoded in `monitoring_parameter` reference table per equipment class |
| MIMOSA OSA-CBM | CRIS entity model informs the separation of asset register, failure data, and maintenance action tables |
| OPC UA (IEC 62541) | `data_source` table models OPC UA node IDs and namespace URIs for sensor-to-asset binding |
| IEC 62443 | Security zone and conduit modeling in `network_zone` table; access control aligned with zone-based security |

---

## Core Identity & Multi-Tenancy

```sql
-- =============================================================
-- TENANT & ORGANIZATION
-- =============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    subscription_tier VARCHAR(50) NOT NULL DEFAULT 'standard',  -- 'free','standard','enterprise'
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'technician',  -- 'admin','reliability_engineer','planner','technician','viewer'
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE INDEX idx_app_user_tenant ON app_user(tenant_id);
```

---

## Asset Registry (ISO 14224 Taxonomy)

```sql
-- =============================================================
-- EQUIPMENT CLASS HIERARCHY (ISO 14224 Levels 1-9)
-- =============================================================

CREATE TABLE equipment_class (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES equipment_class(id),
    taxonomy_level  SMALLINT NOT NULL CHECK (taxonomy_level BETWEEN 1 AND 9),
    -- Level 1: Industry, 2: Business category, 3: Installation,
    -- 4: Plant/Unit, 5: Section/System, 6: Equipment unit,
    -- 7: Subunit, 8: Component/Maintainable item, 9: Part
    code            VARCHAR(50) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    iso_14224_ref   VARCHAR(100),  -- Reference to ISO 14224 Annex A category
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_equipment_class_parent ON equipment_class(parent_id);
CREATE INDEX idx_equipment_class_level ON equipment_class(taxonomy_level);

-- =============================================================
-- SITE & FUNCTIONAL LOCATION
-- =============================================================

CREATE TABLE site (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50) NOT NULL,
    address         TEXT,
    latitude        DECIMAL(10, 7),
    longitude       DECIMAL(10, 7),
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    country_code    CHAR(2),       -- ISO 3166-1 alpha-2
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE TABLE functional_location (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    site_id         UUID NOT NULL REFERENCES site(id),
    parent_id       UUID REFERENCES functional_location(id),
    code            VARCHAR(100) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    hierarchy_path  TEXT NOT NULL,  -- Materialized path: 'SITE01/AREA-A/LINE-1/PUMP-STATION'
    level           SMALLINT NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

CREATE INDEX idx_func_loc_site ON functional_location(site_id);
CREATE INDEX idx_func_loc_parent ON functional_location(parent_id);
CREATE INDEX idx_func_loc_path ON functional_location(hierarchy_path text_pattern_ops);

-- =============================================================
-- ASSET (Equipment Unit — ISO 14224 Level 6)
-- =============================================================

CREATE TABLE asset (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenant(id),
    site_id             UUID NOT NULL REFERENCES site(id),
    functional_location_id UUID REFERENCES functional_location(id),
    equipment_class_id  UUID NOT NULL REFERENCES equipment_class(id),
    asset_tag           VARCHAR(100) NOT NULL,
    name                VARCHAR(255) NOT NULL,
    description         TEXT,
    manufacturer        VARCHAR(255),
    model_number        VARCHAR(255),
    serial_number       VARCHAR(255),
    install_date        DATE,
    commissioning_date  DATE,
    warranty_expiry     DATE,
    criticality         VARCHAR(20) NOT NULL DEFAULT 'medium',  -- 'critical','high','medium','low'
    operating_status    VARCHAR(30) NOT NULL DEFAULT 'in_service',  -- 'in_service','standby','decommissioned','under_maintenance'
    design_spec         JSONB DEFAULT '{}',  -- Manufacturer specs: rated RPM, rated power, etc.
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, asset_tag)
);

CREATE INDEX idx_asset_tenant_site ON asset(tenant_id, site_id);
CREATE INDEX idx_asset_equip_class ON asset(equipment_class_id);
CREATE INDEX idx_asset_func_loc ON asset(functional_location_id);
CREATE INDEX idx_asset_criticality ON asset(tenant_id, criticality);
CREATE INDEX idx_asset_status ON asset(operating_status);

-- =============================================================
-- ASSET COMPONENT (ISO 14224 Levels 7-9)
-- =============================================================

CREATE TABLE asset_component (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id            UUID NOT NULL REFERENCES asset(id),
    parent_component_id UUID REFERENCES asset_component(id),
    equipment_class_id  UUID NOT NULL REFERENCES equipment_class(id),
    name                VARCHAR(255) NOT NULL,
    component_type      VARCHAR(100) NOT NULL,  -- 'bearing','seal','impeller','motor','coupling'
    position            VARCHAR(100),           -- 'drive_end','non_drive_end','stage_1'
    manufacturer        VARCHAR(255),
    part_number         VARCHAR(255),
    install_date        DATE,
    expected_life_hours INTEGER,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_component_asset ON asset_component(asset_id);
```

---

## Sensor & Data Acquisition (ISO 13374 Block 1)

```sql
-- =============================================================
-- SENSOR DEFINITION
-- =============================================================

CREATE TABLE sensor_type (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(50) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    measurement_type VARCHAR(50) NOT NULL,  -- 'vibration','temperature','pressure','current','acoustic','flow','speed'
    unit            VARCHAR(30) NOT NULL,   -- 'mm/s','°C','bar','A','dB','m³/h','RPM'
    min_range       DECIMAL(12,4),
    max_range       DECIMAL(12,4),
    iso_reference   VARCHAR(100)            -- e.g., 'ISO 20816-1 Zone A-D' for vibration
);

CREATE TABLE sensor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    component_id    UUID REFERENCES asset_component(id),
    sensor_type_id  UUID NOT NULL REFERENCES sensor_type(id),
    sensor_tag      VARCHAR(100) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    mounting_point  VARCHAR(100),           -- 'bearing_housing_de','motor_frame','discharge_pipe'
    orientation     VARCHAR(20),            -- 'axial','radial_h','radial_v'
    -- OPC UA binding
    opcua_node_id   VARCHAR(255),           -- 'ns=2;s=Pump01.Vibration.DE.Radial'
    opcua_namespace  VARCHAR(255),
    -- MQTT binding
    mqtt_topic      VARCHAR(255),           -- 'site01/area-a/pump-01/vibration/de'
    sampling_rate_hz DECIMAL(10,2),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    installed_date  DATE,
    calibration_due DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, sensor_tag)
);

CREATE INDEX idx_sensor_asset ON sensor(asset_id);
CREATE INDEX idx_sensor_component ON sensor(component_id);
CREATE INDEX idx_sensor_type ON sensor(sensor_type_id);
CREATE INDEX idx_sensor_opcua ON sensor(opcua_node_id);

-- =============================================================
-- SENSOR READING (Time-Series — High Volume)
-- Uses PostgreSQL native partitioning by time range
-- =============================================================

CREATE TABLE sensor_reading (
    id              BIGSERIAL,
    sensor_id       UUID NOT NULL REFERENCES sensor(id),
    reading_time    TIMESTAMPTZ NOT NULL,
    value           DOUBLE PRECISION NOT NULL,
    quality         SMALLINT NOT NULL DEFAULT 192,  -- OPC UA quality code (192 = Good)
    PRIMARY KEY (reading_time, id)
) PARTITION BY RANGE (reading_time);

-- Create monthly partitions (automated via pg_partman or application logic)
-- Example:
-- CREATE TABLE sensor_reading_2026_05 PARTITION OF sensor_reading
--     FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

CREATE INDEX idx_reading_sensor_time ON sensor_reading(sensor_id, reading_time DESC);

-- =============================================================
-- OPERATING CONTEXT (from PLC/VFD — speed, load, ambient)
-- =============================================================

CREATE TABLE operating_context (
    id              BIGSERIAL,
    asset_id        UUID NOT NULL REFERENCES asset(id),
    recorded_at     TIMESTAMPTZ NOT NULL,
    speed_rpm       DECIMAL(10,2),
    load_percent    DECIMAL(5,2),
    power_kw        DECIMAL(10,2),
    ambient_temp_c  DECIMAL(6,2),
    operating_mode  VARCHAR(50),  -- 'full_load','partial_load','idle','startup','shutdown'
    PRIMARY KEY (recorded_at, id)
) PARTITION BY RANGE (recorded_at);

CREATE INDEX idx_op_context_asset_time ON operating_context(asset_id, recorded_at DESC);
```

---

## Data Processing & Feature Engineering (ISO 13374 Block 2)

```sql
-- =============================================================
-- PROCESSED FEATURE (Extracted from raw readings)
-- =============================================================

CREATE TABLE feature_definition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    feature_type    VARCHAR(50) NOT NULL,  -- 'statistical','spectral','time_domain','frequency_domain'
    -- e.g., 'rms_velocity','peak_acceleration','bearing_defect_frequency','kurtosis','crest_factor'
    unit            VARCHAR(30),
    extraction_method TEXT                -- Description of how to compute this feature
);

CREATE TABLE processed_feature (
    id              BIGSERIAL,
    sensor_id       UUID NOT NULL REFERENCES sensor(id),
    feature_def_id  UUID NOT NULL REFERENCES feature_definition(id),
    computed_at     TIMESTAMPTZ NOT NULL,
    window_start    TIMESTAMPTZ NOT NULL,
    window_end      TIMESTAMPTZ NOT NULL,
    value           DOUBLE PRECISION NOT NULL,
    PRIMARY KEY (computed_at, id)
) PARTITION BY RANGE (computed_at);

CREATE INDEX idx_feature_sensor_def_time ON processed_feature(sensor_id, feature_def_id, computed_at DESC);
```

---

## State Detection & Health Assessment (ISO 13374 Blocks 3-4)

```sql
-- =============================================================
-- VIBRATION SEVERITY ZONE (ISO 20816-1 Reference Data)
-- =============================================================

CREATE TABLE vibration_severity_zone (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipment_class_id UUID NOT NULL REFERENCES equipment_class(id),
    measurement_type VARCHAR(50) NOT NULL,  -- 'velocity_rms','displacement_peak'
    zone            CHAR(1) NOT NULL CHECK (zone IN ('A','B','C','D')),
    lower_bound     DECIMAL(10,4) NOT NULL,
    upper_bound     DECIMAL(10,4),
    unit            VARCHAR(20) NOT NULL,
    iso_reference   VARCHAR(50) NOT NULL DEFAULT 'ISO 20816-1'
);

-- =============================================================
-- HEALTH ASSESSMENT (Per-asset health score over time)
-- =============================================================

CREATE TABLE health_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    assessed_at     TIMESTAMPTZ NOT NULL,
    overall_score   DECIMAL(5,2) NOT NULL CHECK (overall_score BETWEEN 0 AND 100),
    -- 100 = healthy, 0 = failed
    status          VARCHAR(20) NOT NULL,  -- 'healthy','watch','alert','critical','failed'
    contributing_factors JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"sensor_id":"...","feature":"rms_velocity","value":4.2,"weight":0.35,"zone":"C"}]
    model_version   VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_health_asset_time ON health_assessment(asset_id, assessed_at DESC);
CREATE INDEX idx_health_status ON health_assessment(status);

-- =============================================================
-- ANOMALY DETECTION EVENT
-- =============================================================

CREATE TABLE anomaly_event (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    sensor_id       UUID REFERENCES sensor(id),
    component_id    UUID REFERENCES asset_component(id),
    detected_at     TIMESTAMPTZ NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,  -- 'threshold_breach','statistical_outlier','pattern_deviation','trend_shift'
    severity        VARCHAR(20) NOT NULL,  -- 'info','warning','alarm','critical'
    confidence      DECIMAL(5,4) NOT NULL CHECK (confidence BETWEEN 0 AND 1),
    description     TEXT,
    sensor_values   JSONB NOT NULL DEFAULT '{}',
    -- Example: {"rms_velocity": 7.8, "peak_acceleration": 12.3, "temperature": 85.2}
    detection_model VARCHAR(100),
    model_version   VARCHAR(50),
    is_acknowledged BOOLEAN NOT NULL DEFAULT false,
    acknowledged_by UUID REFERENCES app_user(id),
    acknowledged_at TIMESTAMPTZ,
    is_false_positive BOOLEAN,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomaly_tenant_asset ON anomaly_event(tenant_id, asset_id);
CREATE INDEX idx_anomaly_detected ON anomaly_event(detected_at DESC);
CREATE INDEX idx_anomaly_severity ON anomaly_event(severity);
CREATE INDEX idx_anomaly_unack ON anomaly_event(is_acknowledged) WHERE is_acknowledged = false;
```

---

## Prognostic Assessment (ISO 13374 Block 5 / ISO 13381-1)

```sql
-- =============================================================
-- FAILURE MODE LIBRARY (ISO 14224 Annex A aligned)
-- =============================================================

CREATE TABLE failure_mode (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipment_class_id UUID NOT NULL REFERENCES equipment_class(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    failure_mechanism VARCHAR(100),  -- 'fatigue','corrosion','erosion','overheating','misalignment','imbalance'
    failure_cause   VARCHAR(100),    -- 'wear','contamination','overload','design_deficiency','manufacturing_defect'
    iso_14224_ref   VARCHAR(100),
    recommended_action TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(equipment_class_id, code)
);

CREATE INDEX idx_failure_mode_class ON failure_mode(equipment_class_id);

-- =============================================================
-- PROGNOSTIC ASSESSMENT (RUL Prediction — ISO 13381-1)
-- =============================================================

CREATE TABLE prognostic_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    component_id    UUID REFERENCES asset_component(id),
    failure_mode_id UUID REFERENCES failure_mode(id),
    assessed_at     TIMESTAMPTZ NOT NULL,
    -- Remaining Useful Life (ISO 13381-1 methodology)
    rul_hours_p10   DECIMAL(10,1),  -- 10th percentile (pessimistic)
    rul_hours_p50   DECIMAL(10,1),  -- 50th percentile (median estimate)
    rul_hours_p90   DECIMAL(10,1),  -- 90th percentile (optimistic)
    rul_confidence  DECIMAL(5,4) CHECK (rul_confidence BETWEEN 0 AND 1),
    failure_probability_30d DECIMAL(5,4),  -- Probability of failure in next 30 days
    failure_probability_90d DECIMAL(5,4),
    model_id        UUID,          -- FK to ml_model if tracking model provenance
    model_version   VARCHAR(50),
    explanation     TEXT,           -- LLM-generated plain-language summary
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_prognostic_asset_time ON prognostic_assessment(asset_id, assessed_at DESC);
CREATE INDEX idx_prognostic_component ON prognostic_assessment(component_id);
CREATE INDEX idx_prognostic_failure_mode ON prognostic_assessment(failure_mode_id);
```

---

## Advisory Generation & Alerts (ISO 13374 Block 6)

```sql
-- =============================================================
-- ALERT
-- =============================================================

CREATE TABLE alert (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    anomaly_event_id UUID REFERENCES anomaly_event(id),
    prognostic_id   UUID REFERENCES prognostic_assessment(id),
    alert_type      VARCHAR(50) NOT NULL,  -- 'anomaly','rul_threshold','health_degradation','threshold_breach'
    severity        VARCHAR(20) NOT NULL,  -- 'info','warning','alarm','critical'
    priority        SMALLINT NOT NULL DEFAULT 3 CHECK (priority BETWEEN 1 AND 5),
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    recommended_action TEXT,
    -- LLM-generated narrative
    ai_narrative    TEXT,
    -- e.g., "Bearing temperature trending 4°C above baseline over 72 hours,
    --         consistent with early-stage lubrication starvation."
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    -- 'open','acknowledged','in_progress','resolved','closed','false_positive'
    assigned_to     UUID REFERENCES app_user(id),
    acknowledged_at TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    resolution_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alert_tenant_status ON alert(tenant_id, status);
CREATE INDEX idx_alert_asset ON alert(asset_id);
CREATE INDEX idx_alert_severity ON alert(severity);
CREATE INDEX idx_alert_open ON alert(tenant_id, created_at DESC) WHERE status IN ('open','acknowledged');
CREATE INDEX idx_alert_assigned ON alert(assigned_to) WHERE assigned_to IS NOT NULL;

-- =============================================================
-- ALERT NOTIFICATION (delivery tracking)
-- =============================================================

CREATE TABLE alert_notification (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    alert_id        UUID NOT NULL REFERENCES alert(id),
    user_id         UUID NOT NULL REFERENCES app_user(id),
    channel         VARCHAR(20) NOT NULL,  -- 'email','sms','push','in_app'
    sent_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    delivered_at    TIMESTAMPTZ,
    read_at         TIMESTAMPTZ,
    status          VARCHAR(20) NOT NULL DEFAULT 'sent'  -- 'sent','delivered','read','failed'
);

CREATE INDEX idx_notification_alert ON alert_notification(alert_id);
CREATE INDEX idx_notification_user ON alert_notification(user_id);

-- =============================================================
-- ESCALATION RULE
-- =============================================================

CREATE TABLE escalation_rule (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    severity_trigger VARCHAR(20) NOT NULL,
    escalate_after_minutes INTEGER NOT NULL DEFAULT 60,
    escalate_to_user_id UUID REFERENCES app_user(id),
    escalate_to_role VARCHAR(50),
    notification_channels VARCHAR(100) NOT NULL DEFAULT 'email',  -- comma-separated
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## CMMS Integration & Work Orders

```sql
-- =============================================================
-- WORK ORDER (internal or synced from external CMMS)
-- =============================================================

CREATE TABLE work_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    alert_id        UUID REFERENCES alert(id),
    failure_mode_id UUID REFERENCES failure_mode(id),
    wo_number       VARCHAR(100) NOT NULL,
    source          VARCHAR(30) NOT NULL DEFAULT 'internal',  -- 'internal','sap_pm','maximo','external_api'
    external_id     VARCHAR(255),      -- ID in the external CMMS system
    wo_type         VARCHAR(50) NOT NULL,  -- 'predictive','preventive','corrective','emergency'
    priority        SMALLINT NOT NULL DEFAULT 3,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    -- 'planned','scheduled','in_progress','completed','cancelled'
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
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

CREATE INDEX idx_wo_tenant_asset ON work_order(tenant_id, asset_id);
CREATE INDEX idx_wo_status ON work_order(status);
CREATE INDEX idx_wo_type ON work_order(wo_type);
CREATE INDEX idx_wo_alert ON work_order(alert_id);
CREATE INDEX idx_wo_external ON work_order(source, external_id) WHERE external_id IS NOT NULL;

-- =============================================================
-- WORK ORDER FAILURE RECORD (ISO 14224 failure data collection)
-- =============================================================

CREATE TABLE wo_failure_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id   UUID NOT NULL REFERENCES work_order(id),
    component_id    UUID REFERENCES asset_component(id),
    failure_mode_id UUID REFERENCES failure_mode(id),
    failure_cause   VARCHAR(100),
    failure_mechanism VARCHAR(100),
    failure_consequence VARCHAR(100),  -- 'critical','degraded','incipient','unknown'
    detection_method VARCHAR(100),     -- 'predictive_monitoring','periodic_inspection','operator_observation','functional_test'
    repair_action   VARCHAR(100),      -- 'replace','repair','adjust','lubricate','clean'
    parts_replaced  TEXT,
    technician_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_failure_record_wo ON wo_failure_record(work_order_id);
CREATE INDEX idx_failure_record_component ON wo_failure_record(component_id);
CREATE INDEX idx_failure_record_mode ON wo_failure_record(failure_mode_id);
```

---

## ML Model Registry

```sql
-- =============================================================
-- ML MODEL (Trained model registry)
-- =============================================================

CREATE TABLE ml_model (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    model_type      VARCHAR(50) NOT NULL,
    -- 'anomaly_detection','rul_prediction','failure_classification','health_scoring'
    algorithm       VARCHAR(100) NOT NULL,
    -- 'isolation_forest','autoencoder','lstm','random_forest','xgboost','survival_analysis'
    version         VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'training',
    -- 'training','validating','active','retired','failed'
    target_equipment_class_id UUID REFERENCES equipment_class(id),
    training_config JSONB NOT NULL DEFAULT '{}',
    performance_metrics JSONB NOT NULL DEFAULT '{}',
    -- Example: {"precision": 0.92, "recall": 0.87, "f1": 0.89, "auc": 0.95}
    artifact_path   VARCHAR(500),      -- Path to serialized model file
    trained_at      TIMESTAMPTZ,
    deployed_at     TIMESTAMPTZ,
    retired_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ml_model_tenant ON ml_model(tenant_id);
CREATE INDEX idx_ml_model_status ON ml_model(status);
CREATE INDEX idx_ml_model_type ON ml_model(model_type);

-- =============================================================
-- ML MODEL ASSIGNMENT (Which model runs on which asset)
-- =============================================================

CREATE TABLE ml_model_assignment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    model_id        UUID NOT NULL REFERENCES ml_model(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(model_id, asset_id)
);

CREATE INDEX idx_model_assign_asset ON ml_model_assignment(asset_id);
```

---

## Monitoring Parameters & Thresholds

```sql
-- =============================================================
-- MONITORING PARAMETER (ISO 17359 aligned)
-- =============================================================

CREATE TABLE monitoring_parameter (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    equipment_class_id UUID NOT NULL REFERENCES equipment_class(id),
    sensor_type_id  UUID NOT NULL REFERENCES sensor_type(id),
    parameter_name  VARCHAR(255) NOT NULL,
    iso_17359_ref   VARCHAR(100),
    is_mandatory    BOOLEAN NOT NULL DEFAULT false,
    notes           TEXT
);

-- =============================================================
-- ALERT THRESHOLD (Static or dynamic baselines per sensor)
-- =============================================================

CREATE TABLE alert_threshold (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sensor_id       UUID NOT NULL REFERENCES sensor(id),
    threshold_type  VARCHAR(30) NOT NULL,  -- 'static','dynamic_baseline','iso_zone'
    warning_value   DOUBLE PRECISION,
    alarm_value     DOUBLE PRECISION,
    critical_value  DOUBLE PRECISION,
    baseline_mean   DOUBLE PRECISION,
    baseline_stddev DOUBLE PRECISION,
    effective_from  TIMESTAMPTZ NOT NULL DEFAULT now(),
    effective_to    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_threshold_sensor ON alert_threshold(sensor_id);
```

---

## Data Source & Integration

```sql
-- =============================================================
-- DATA SOURCE (OPC UA servers, MQTT brokers, historians)
-- =============================================================

CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    site_id         UUID NOT NULL REFERENCES site(id),
    name            VARCHAR(255) NOT NULL,
    source_type     VARCHAR(50) NOT NULL,  -- 'opcua_server','mqtt_broker','historian','rest_api','csv_import'
    connection_config JSONB NOT NULL,
    -- OPC UA example: {"endpoint_url":"opc.tcp://192.168.1.100:4840","security_mode":"SignAndEncrypt","namespace_uri":"urn:plant01:opcua"}
    -- MQTT example: {"broker_url":"mqtts://mqtt.plant01.example.com:8883","client_id":"pdm-ingestor-01","topic_prefix":"plant01/"}
    status          VARCHAR(20) NOT NULL DEFAULT 'configured',  -- 'configured','connected','disconnected','error'
    last_connected  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_data_source_tenant ON data_source(tenant_id);

-- =============================================================
-- CMMS INTEGRATION CONFIG
-- =============================================================

CREATE TABLE cmms_integration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    cmms_type       VARCHAR(50) NOT NULL,  -- 'sap_pm','maximo','maintainx','limble','custom_rest'
    api_base_url    VARCHAR(500) NOT NULL,
    auth_type       VARCHAR(30) NOT NULL,  -- 'oauth2','api_key','basic'
    -- auth credentials stored in vault, not in DB
    sync_direction  VARCHAR(20) NOT NULL DEFAULT 'bidirectional',  -- 'push','pull','bidirectional'
    field_mapping   JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cmms_tenant ON cmms_integration(tenant_id);
```

---

## Audit Trail

```sql
-- =============================================================
-- AUDIT LOG
-- =============================================================

CREATE TABLE audit_log (
    id              BIGSERIAL,
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(100) NOT NULL,  -- 'asset','alert','work_order','ml_model', etc.
    entity_id       UUID NOT NULL,
    action          VARCHAR(30) NOT NULL,   -- 'create','update','delete','acknowledge','resolve'
    changed_fields  JSONB,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (created_at, id)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_tenant_entity ON audit_log(tenant_id, entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_log(user_id);
```

---

## Example Queries

```sql
-- Fleet-level health triage: all critical/alert assets at a site
SELECT a.asset_tag, a.name, ha.overall_score, ha.status, ha.assessed_at
FROM asset a
JOIN LATERAL (
    SELECT overall_score, status, assessed_at
    FROM health_assessment
    WHERE asset_id = a.id
    ORDER BY assessed_at DESC LIMIT 1
) ha ON true
WHERE a.tenant_id = $1 AND a.site_id = $2
  AND ha.status IN ('alert', 'critical')
ORDER BY ha.overall_score ASC;

-- Asset hierarchy traversal via materialized path
SELECT fl.code, fl.name, fl.hierarchy_path
FROM functional_location fl
WHERE fl.hierarchy_path LIKE 'SITE01/AREA-A/%'
ORDER BY fl.hierarchy_path;

-- ISO 14224 failure pattern analysis: top failure modes by equipment class
SELECT fm.name AS failure_mode, fm.failure_mechanism,
       COUNT(*) AS occurrences,
       AVG(wo.downtime_hours) AS avg_downtime
FROM wo_failure_record wfr
JOIN failure_mode fm ON wfr.failure_mode_id = fm.id
JOIN work_order wo ON wfr.work_order_id = wo.id
JOIN asset a ON wo.asset_id = a.id
WHERE a.equipment_class_id = $1
  AND wo.actual_end >= now() - INTERVAL '12 months'
GROUP BY fm.id, fm.name, fm.failure_mechanism
ORDER BY occurrences DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Users | 2 | Multi-tenant isolation via tenant_id FK |
| Asset Registry | 5 | ISO 14224 taxonomy, sites, functional locations, assets, components |
| Sensors & Data Acquisition | 4 | Sensor definitions, readings (partitioned), operating context, data sources |
| Feature Engineering | 2 | Feature definitions and computed features (partitioned) |
| State Detection & Health | 3 | Vibration severity zones, health assessments, anomaly events |
| Prognostics | 2 | Failure mode library, RUL predictions |
| Alerts & Notifications | 3 | Alerts, notification delivery, escalation rules |
| Work Orders & CMMS | 4 | Work orders, failure records, CMMS integration config |
| ML Model Registry | 2 | Model definitions, model-to-asset assignments |
| Monitoring Config | 2 | Monitoring parameters, alert thresholds |
| Audit | 1 | Partitioned audit log |
| **Total** | **30** | |

---

## Key Design Decisions

1. **ISO 14224 equipment taxonomy as a recursive hierarchy** — The `equipment_class` table models all nine taxonomy levels in a single self-referencing table. This allows the same structure to represent "Petroleum Industry > Refinery > Distillation Unit > Pump > Centrifugal > Bearing" without hard-coding any specific industry's hierarchy.

2. **PostgreSQL native partitioning for time-series tables** — `sensor_reading`, `processed_feature`, `operating_context`, and `audit_log` are all partitioned by time range. This avoids the need for a separate time-series database in small-to-medium deployments while keeping the option to migrate high-volume installations to TimescaleDB (which uses the same partitioning model under the hood).

3. **Materialized path for functional location hierarchy** — The `hierarchy_path` column (`'SITE01/AREA-A/LINE-1/PUMP-STATION'`) enables fast subtree queries via `LIKE 'SITE01/AREA-A/%'` without recursive CTEs, while the `parent_id` FK preserves referential integrity for tree mutations.

4. **Separate anomaly_event and alert tables** — An anomaly is a detection from the ML model; an alert is a notification sent to humans. Not every anomaly becomes an alert (some may be below severity thresholds or suppressed during maintenance windows). This separation prevents conflating detection logic with notification workflow.

5. **ISO 13381-1 compliant RUL storage** — The `prognostic_assessment` table stores P10/P50/P90 percentile estimates rather than a single point estimate, allowing the UI to display uncertainty ranges and enabling planners to make risk-calibrated decisions.

6. **Work order failure records aligned with ISO 14224** — The `wo_failure_record` table captures failure cause, mechanism, consequence, detection method, and repair action using ISO 14224 vocabularies, enabling supervised ML training on historically labeled failure data.

7. **OPC UA and MQTT binding on the sensor entity** — Each sensor carries both an `opcua_node_id` and an `mqtt_topic`, supporting the OPC UA over MQTT pattern where OPC UA provides semantics and MQTT provides transport.

8. **Multi-tenant via tenant_id foreign key** — Row-level security enforced via `tenant_id` on every tenant-scoped table, compatible with PostgreSQL's built-in Row Level Security policies. This is simpler than schema-per-tenant and sufficient for most SaaS deployments.
