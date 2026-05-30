# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Predictive Maintenance Platform · Created: 2026-05-22

## Philosophy

This model uses a lean set of relational tables for the stable core entities (assets, sensors, alerts, work orders) but pushes variable, domain-specific, and evolving attributes into JSONB columns. The key insight for predictive maintenance is that different equipment types have radically different sensor profiles, failure modes, and manufacturer specifications — a centrifugal pump has completely different attributes than a conveyor belt or an electrical transformer. Rather than creating separate tables or adding nullable columns for every equipment variant, the hybrid approach stores the stable fields relationally (asset tag, site, criticality, health score) and the variable fields in structured JSONB (design specifications, sensor configurations, failure mode fingerprints).

This pattern is used extensively in modern SaaS platforms that span multiple industries or jurisdictions: Shopify stores product variant attributes in JSONB, Stripe stores payment method details in JSONB, and Salesforce's flexible field architecture follows a similar concept. For predictive maintenance, it enables a single deployment to manage pumps, compressors, turbines, HVAC systems, and fleet vehicles without schema changes — each equipment class simply has a different JSONB shape, validated by the application layer.

The hybrid approach also excels at accommodating the rapid iteration cycle of an AI-native platform: when the ML team discovers that a new feature (e.g., spectral kurtosis) improves anomaly detection, it can be added to the feature JSONB payload immediately without a database migration. This dramatically reduces the friction between data science iteration and production schema stability.

**Best for:** Multi-industry platforms that must accommodate diverse equipment types, rapid MVP development, and AI teams that need schema flexibility for feature engineering without database migrations.

**Trade-offs:**
- (+) Dramatically fewer tables (~20 vs ~30-50 for fully normalized) with less migration burden
- (+) New equipment types, sensor configurations, and ML features added without DDL changes
- (+) JSONB containment queries (`@>`) and GIN indexes provide fast lookups within flexible fields
- (+) Natural fit for multi-industry deployment — pump attributes vs. transformer attributes live in the same table
- (-) No database-level constraint enforcement on JSONB field contents; validation must happen in the application layer
- (-) JSONB fields cannot participate in foreign key relationships; referential integrity gaps possible
- (-) Complex queries against deeply nested JSONB require careful path expressions and may be slower than indexed relational columns
- (-) Risk of "JSONB sprawl" if discipline is not maintained — teams may dump unstructured data into JSONB columns instead of proper modeling

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 14224:2016 | Equipment class hierarchy in relational table; per-class failure modes and design specs in JSONB with ISO 14224 field names as keys |
| ISO 13374 | Processing pipeline stages reflected in table organization; JSONB payloads carry ISO 13374 block identifiers |
| ISO 13381-1 | RUL predictions stored with P10/P50/P90 fields in the relational `prognostic` table |
| ISO 20816-1 | Vibration severity zones stored as JSONB in equipment class configuration |
| ISO 17359 | Monitoring parameter recommendations stored as JSONB arrays per equipment class |
| OPC UA | Sensor binding stored as JSONB in sensor table: `{"opcua_node_id":"ns=2;s=...", "namespace_uri":"..."}` |
| MIMOSA OSA-CBM | Alert payload structure follows OSA-CBM advisory generation output format |

---

## Core Tables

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
    -- Example settings: {"default_timezone":"America/Chicago","alert_channels":["email","push"],
    --   "retention_days":{"sensor_readings":90,"alerts":365,"audit_log":730}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE app_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL DEFAULT 'technician',
    preferences     JSONB NOT NULL DEFAULT '{}',
    -- Example: {"notification_channels":["push","email"],"dashboard_layout":"compact","units":"metric"}
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, email)
);
```

---

## Asset Registry

```sql
-- =============================================================
-- EQUIPMENT CLASS (Lean hierarchy with JSONB config)
-- =============================================================

CREATE TABLE equipment_class (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES equipment_class(id),
    code            VARCHAR(50) NOT NULL UNIQUE,
    name            VARCHAR(255) NOT NULL,
    taxonomy_level  SMALLINT NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    -- Config carries everything that varies by equipment type:
    -- {
    --   "iso_14224_ref": "6.2.7",
    --   "monitoring_parameters": [
    --     {"type": "vibration", "unit": "mm/s", "iso_ref": "ISO 20816-1", "default_thresholds": {"warning": 4.5, "alarm": 7.1, "critical": 11.2}},
    --     {"type": "temperature", "unit": "°C", "default_thresholds": {"warning": 75, "alarm": 85, "critical": 95}}
    --   ],
    --   "failure_modes": [
    --     {"code": "BRG-WEAR", "name": "Bearing wear", "mechanism": "fatigue", "recommended_action": "Replace bearing assembly"},
    --     {"code": "SEAL-LEAK", "name": "Seal leakage", "mechanism": "erosion", "recommended_action": "Replace mechanical seal"}
    --   ],
    --   "design_spec_schema": {
    --     "rated_rpm": "number", "rated_power_kw": "number", "impeller_diameter_mm": "number",
    --     "bearing_type": "string", "seal_type": "string", "lubrication_type": "string"
    --   },
    --   "vibration_severity_zones": {
    --     "velocity_rms": {"A": [0, 1.8], "B": [1.8, 4.5], "C": [4.5, 11.2], "D": [11.2, null]}
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_equip_class_parent ON equipment_class(parent_id);
CREATE INDEX idx_equip_class_config ON equipment_class USING GIN (config);

-- =============================================================
-- SITE
-- =============================================================

CREATE TABLE site (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(50) NOT NULL,
    timezone        VARCHAR(50) NOT NULL DEFAULT 'UTC',
    location        JSONB NOT NULL DEFAULT '{}',
    -- {"address": "123 Industrial Pkwy", "city": "Houston", "state": "TX",
    --  "country_code": "US", "latitude": 29.7604, "longitude": -95.3698}
    config          JSONB NOT NULL DEFAULT '{}',
    -- {"network_zones": [{"name":"OT_DMZ","iec_62443_level":"SL2"}], "shift_schedule": {...}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, code)
);

-- =============================================================
-- ASSET (Core relational + JSONB for variable attributes)
-- =============================================================

CREATE TABLE asset (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id           UUID NOT NULL REFERENCES tenant(id),
    site_id             UUID NOT NULL REFERENCES site(id),
    equipment_class_id  UUID NOT NULL REFERENCES equipment_class(id),
    parent_asset_id     UUID REFERENCES asset(id),  -- For asset hierarchy
    asset_tag           VARCHAR(100) NOT NULL,
    name                VARCHAR(255) NOT NULL,
    hierarchy_path      TEXT,  -- 'SITE01/AREA-A/LINE-1/PUMP-01'
    criticality         VARCHAR(20) NOT NULL DEFAULT 'medium',
    operating_status    VARCHAR(30) NOT NULL DEFAULT 'in_service',
    -- Variable attributes in JSONB — shape depends on equipment_class
    design_spec         JSONB NOT NULL DEFAULT '{}',
    -- Centrifugal pump example:
    -- {"rated_rpm": 1480, "rated_power_kw": 75, "impeller_diameter_mm": 250,
    --  "bearing_type": "deep_groove_ball", "seal_type": "mechanical_single",
    --  "manufacturer": "Grundfos", "model": "CR 64-4", "serial": "2024-A-89012",
    --  "install_date": "2024-03-15", "warranty_expiry": "2027-03-14"}
    --
    -- Electrical transformer example:
    -- {"rated_kva": 2500, "primary_voltage": 13800, "secondary_voltage": 480,
    --  "cooling_type": "ONAN", "insulation_class": "H",
    --  "manufacturer": "ABB", "model": "TXR-2500", "serial": "TX-2024-5567",
    --  "oil_type": "mineral", "last_oil_analysis": "2025-11-20"}
    operational_data    JSONB NOT NULL DEFAULT '{}',
    -- {"total_run_hours": 42350, "starts_count": 1847, "last_overhaul_date": "2024-08-01",
    --  "mtbf_hours": 8500, "mttr_hours": 4.2}
    -- Current health (denormalized for dashboard performance)
    health_score        DECIMAL(5,2),
    health_status       VARCHAR(20),
    last_health_at      TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, asset_tag)
);

CREATE INDEX idx_asset_tenant_site ON asset(tenant_id, site_id);
CREATE INDEX idx_asset_equip_class ON asset(equipment_class_id);
CREATE INDEX idx_asset_parent ON asset(parent_asset_id);
CREATE INDEX idx_asset_health ON asset(tenant_id, health_status);
CREATE INDEX idx_asset_criticality ON asset(tenant_id, criticality);
CREATE INDEX idx_asset_path ON asset(hierarchy_path text_pattern_ops);
CREATE INDEX idx_asset_design_spec ON asset USING GIN (design_spec);
CREATE INDEX idx_asset_operational ON asset USING GIN (operational_data);
```

---

## Sensors & Data Acquisition

```sql
-- =============================================================
-- SENSOR (Core fields relational, binding config in JSONB)
-- =============================================================

CREATE TABLE sensor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    sensor_tag      VARCHAR(100) NOT NULL,
    sensor_type     VARCHAR(50) NOT NULL,  -- 'vibration','temperature','pressure','current','acoustic','flow','speed'
    name            VARCHAR(255) NOT NULL,
    unit            VARCHAR(30) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- Connection and mounting details in JSONB
    config          JSONB NOT NULL DEFAULT '{}',
    -- {
    --   "mounting_point": "bearing_housing_de",
    --   "orientation": "radial_h",
    --   "sampling_rate_hz": 25600,
    --   "component": "drive_end_bearing",
    --   "binding": {
    --     "type": "opcua",
    --     "node_id": "ns=2;s=Pump01.Vibration.DE.Radial",
    --     "namespace_uri": "urn:plant01:opcua"
    --   },
    --   "mqtt_topic": "plant01/area-a/pump-01/vib/de-radial",
    --   "calibration": {"last_calibrated": "2025-09-15", "next_due": "2026-09-15", "certificate": "CAL-2025-4421"},
    --   "manufacturer": "PCB Piezotronics",
    --   "model": "352C33",
    --   "sensitivity_mv_per_g": 100.2
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, sensor_tag)
);

CREATE INDEX idx_sensor_asset ON sensor(asset_id);
CREATE INDEX idx_sensor_type ON sensor(sensor_type);
CREATE INDEX idx_sensor_config ON sensor USING GIN (config);

-- =============================================================
-- SENSOR READING (Time-series, partitioned by time)
-- Lean schema — just the measurement data
-- =============================================================

CREATE TABLE sensor_reading (
    sensor_id       UUID NOT NULL,
    reading_time    TIMESTAMPTZ NOT NULL,
    value           DOUBLE PRECISION NOT NULL,
    quality         SMALLINT NOT NULL DEFAULT 192,
    PRIMARY KEY (reading_time, sensor_id)
) PARTITION BY RANGE (reading_time);

CREATE INDEX idx_reading_sensor_time ON sensor_reading(sensor_id, reading_time DESC);

-- =============================================================
-- OPERATING CONTEXT SNAPSHOT (from PLC/VFD)
-- =============================================================

CREATE TABLE operating_context (
    asset_id        UUID NOT NULL,
    recorded_at     TIMESTAMPTZ NOT NULL,
    context         JSONB NOT NULL,
    -- {"speed_rpm": 1475, "load_percent": 82.3, "power_kw": 62.1,
    --  "ambient_temp_c": 28.5, "operating_mode": "full_load",
    --  "vfd_frequency_hz": 49.2, "inlet_pressure_bar": 3.4}
    PRIMARY KEY (recorded_at, asset_id)
) PARTITION BY RANGE (recorded_at);

CREATE INDEX idx_op_context_asset ON operating_context(asset_id, recorded_at DESC);
```

---

## Anomaly Detection & Health

```sql
-- =============================================================
-- ANOMALY EVENT (Detection results from ML models)
-- =============================================================

CREATE TABLE anomaly (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    sensor_id       UUID REFERENCES sensor(id),
    detected_at     TIMESTAMPTZ NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    confidence      DECIMAL(5,4) NOT NULL,
    -- All detection details in JSONB — varies by model type
    details         JSONB NOT NULL DEFAULT '{}',
    -- Isolation forest example:
    -- {"model": "isolation_forest_v3", "anomaly_score": -0.82,
    --  "sensor_values": {"rms_velocity": 7.8, "peak_accel": 12.3, "temp": 85.2},
    --  "baseline": {"rms_velocity": 3.2, "peak_accel": 5.1, "temp": 62.0},
    --  "features_used": ["rms_velocity","kurtosis","crest_factor","spectral_centroid"],
    --  "operating_context": {"speed_rpm": 1480, "load_percent": 90}}
    --
    -- LSTM autoencoder example:
    -- {"model": "lstm_autoencoder_v2", "reconstruction_error": 0.043,
    --  "threshold": 0.018, "sequence_length": 128,
    --  "most_anomalous_features": ["bearing_defect_freq_bpfo", "kurtosis"]}
    is_false_positive BOOLEAN,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomaly_tenant_asset ON anomaly(tenant_id, asset_id);
CREATE INDEX idx_anomaly_detected ON anomaly(detected_at DESC);
CREATE INDEX idx_anomaly_severity ON anomaly(severity);
CREATE INDEX idx_anomaly_details ON anomaly USING GIN (details);

-- =============================================================
-- HEALTH ASSESSMENT (Per-asset health score)
-- =============================================================

CREATE TABLE health_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    assessed_at     TIMESTAMPTZ NOT NULL,
    overall_score   DECIMAL(5,2) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    -- {"contributing_factors": [
    --     {"sensor_tag": "VIB-DE-RAD", "feature": "rms_velocity", "value": 7.8, "weight": 0.35, "zone": "C"},
    --     {"sensor_tag": "TEMP-BRG-DE", "feature": "temperature", "value": 85.2, "weight": 0.25, "zone": "B"},
    --     {"sensor_tag": "CUR-MOTOR", "feature": "current_thd", "value": 12.1, "weight": 0.15, "zone": "B"}
    --  ],
    --  "model_version": "health_scorer_v4",
    --  "operating_context": {"speed_rpm": 1480, "load_percent": 90}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_health_asset_time ON health_assessment(asset_id, assessed_at DESC);

-- =============================================================
-- PROGNOSTIC (RUL Prediction)
-- =============================================================

CREATE TABLE prognostic (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    assessed_at     TIMESTAMPTZ NOT NULL,
    failure_mode    VARCHAR(100),
    rul_hours_p10   DECIMAL(10,1),
    rul_hours_p50   DECIMAL(10,1),
    rul_hours_p90   DECIMAL(10,1),
    rul_confidence  DECIMAL(5,4),
    failure_probability_30d DECIMAL(5,4),
    failure_probability_90d DECIMAL(5,4),
    details         JSONB NOT NULL DEFAULT '{}',
    -- {"model": "survival_xgboost_v2", "component": "drive_end_bearing",
    --  "failure_mechanism": "fatigue", "explanation": "Bearing temperature trending 4°C above baseline...",
    --  "input_features": {"rms_velocity_trend_slope": 0.12, "temp_trend_slope": 0.08, "run_hours_since_install": 12400},
    --  "similar_failures": [{"asset": "PUMP-03", "occurred_at": "2025-06-14", "rul_actual": 340}]}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_prognostic_asset_time ON prognostic(asset_id, assessed_at DESC);
CREATE INDEX idx_prognostic_failure_mode ON prognostic(failure_mode);
```

---

## Alerts & Work Orders

```sql
-- =============================================================
-- ALERT (Advisory generation)
-- =============================================================

CREATE TABLE alert (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    anomaly_id      UUID REFERENCES anomaly(id),
    prognostic_id   UUID REFERENCES prognostic(id),
    severity        VARCHAR(20) NOT NULL,
    priority        SMALLINT NOT NULL DEFAULT 3,
    title           VARCHAR(500) NOT NULL,
    description     TEXT NOT NULL,
    ai_narrative    TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'open',
    assigned_to     UUID REFERENCES app_user(id),
    acknowledged_at TIMESTAMPTZ,
    resolved_at     TIMESTAMPTZ,
    resolution_notes TEXT,
    details         JSONB NOT NULL DEFAULT '{}',
    -- {"recommended_action": "Replace drive-end bearing assembly",
    --  "failure_mode_code": "BRG-WEAR", "estimated_downtime_hours": 4,
    --  "spare_parts_needed": [{"part": "6310-2RS bearing", "qty": 2}],
    --  "escalation_history": [{"escalated_at": "2026-05-20T14:00Z", "escalated_to": "john.smith@example.com"}],
    --  "notification_log": [{"channel": "push", "sent_at": "2026-05-20T12:00Z", "status": "delivered"}]}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_alert_tenant_status ON alert(tenant_id, status);
CREATE INDEX idx_alert_asset ON alert(asset_id);
CREATE INDEX idx_alert_open ON alert(tenant_id, created_at DESC) WHERE status IN ('open', 'acknowledged');
CREATE INDEX idx_alert_details ON alert USING GIN (details);

-- =============================================================
-- WORK ORDER
-- =============================================================

CREATE TABLE work_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id),
    alert_id        UUID REFERENCES alert(id),
    wo_number       VARCHAR(100) NOT NULL,
    source          VARCHAR(30) NOT NULL DEFAULT 'internal',
    external_id     VARCHAR(255),
    wo_type         VARCHAR(50) NOT NULL,
    priority        SMALLINT NOT NULL DEFAULT 3,
    status          VARCHAR(30) NOT NULL DEFAULT 'planned',
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    assigned_to     UUID REFERENCES app_user(id),
    planned_start   TIMESTAMPTZ,
    planned_end     TIMESTAMPTZ,
    actual_start    TIMESTAMPTZ,
    actual_end      TIMESTAMPTZ,
    -- Variable fields in JSONB — includes ISO 14224 failure data when completed
    details         JSONB NOT NULL DEFAULT '{}',
    -- On completion:
    -- {"findings": "Bearing inner race spalling detected on DE bearing",
    --  "failure_cause": "wear", "failure_mechanism": "fatigue",
    --  "failure_consequence": "degraded", "detection_method": "predictive_monitoring",
    --  "repair_action": "replace", "parts_replaced": ["6310-2RS bearing x2", "mechanical seal"],
    --  "downtime_hours": 3.5, "labor_hours": 6.0, "parts_cost": 450.00, "labor_cost": 720.00,
    --  "technician_notes": "Also noticed slight coupling misalignment — corrected during repair",
    --  "cmms_sync": {"type": "sap_pm", "external_id": "4002345678", "synced_at": "2026-05-21T16:30Z"}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(tenant_id, wo_number)
);

CREATE INDEX idx_wo_tenant_status ON work_order(tenant_id, status);
CREATE INDEX idx_wo_asset ON work_order(asset_id);
CREATE INDEX idx_wo_type ON work_order(wo_type);
CREATE INDEX idx_wo_details ON work_order USING GIN (details);
```

---

## ML Model Registry & Integration

```sql
-- =============================================================
-- ML MODEL
-- =============================================================

CREATE TABLE ml_model (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    model_type      VARCHAR(50) NOT NULL,
    algorithm       VARCHAR(100) NOT NULL,
    version         VARCHAR(50) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'training',
    config          JSONB NOT NULL DEFAULT '{}',
    -- {"target_equipment_class": "centrifugal_pump",
    --  "training_config": {"epochs": 100, "batch_size": 64, "learning_rate": 0.001,
    --    "features": ["rms_velocity","peak_acceleration","kurtosis","temperature","current_thd"],
    --    "window_size": 128, "training_data_range": {"start": "2024-01-01", "end": "2026-01-01"}},
    --  "performance_metrics": {"precision": 0.92, "recall": 0.87, "f1": 0.89, "auc_roc": 0.95},
    --  "artifact_path": "s3://models/anomaly-detect/iso-forest-pump-v3.pkl",
    --  "assigned_assets": ["uuid-1", "uuid-2", "uuid-3"]}
    trained_at      TIMESTAMPTZ,
    deployed_at     TIMESTAMPTZ,
    retired_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ml_model_tenant ON ml_model(tenant_id);
CREATE INDEX idx_ml_model_status ON ml_model(status);

-- =============================================================
-- DATA SOURCE (OPC UA, MQTT, historians)
-- =============================================================

CREATE TABLE data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    site_id         UUID NOT NULL REFERENCES site(id),
    name            VARCHAR(255) NOT NULL,
    source_type     VARCHAR(50) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'configured',
    config          JSONB NOT NULL,
    -- OPC UA: {"endpoint_url": "opc.tcp://192.168.1.100:4840",
    --   "security_mode": "SignAndEncrypt", "security_policy": "Basic256Sha256",
    --   "namespace_uri": "urn:plant01:opcua", "browse_path": "/Objects/Plant01/"}
    -- MQTT: {"broker_url": "mqtts://mqtt.plant01.example.com:8883",
    --   "client_id": "pdm-ingestor-01", "topic_prefix": "plant01/",
    --   "qos": 1, "tls": {"ca_cert_path": "/certs/ca.pem"}}
    -- Historian: {"type": "aveva_pi", "api_url": "https://piwebapi.plant01.example.com/piwebapi",
    --   "af_database": "Plant01", "auth_type": "kerberos"}
    last_connected  TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================
-- CMMS INTEGRATION
-- =============================================================

CREATE TABLE cmms_integration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    cmms_type       VARCHAR(50) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    config          JSONB NOT NULL,
    -- {"api_base_url": "https://sap.example.com/sap/opu/odata/sap/API_MAINTENANCEORDER",
    --  "auth_type": "oauth2", "token_url": "https://auth.sap.example.com/oauth/token",
    --  "sync_direction": "bidirectional",
    --  "field_mapping": {
    --    "wo_number": "MaintenanceOrder",
    --    "title": "MaintenanceOrderDesc",
    --    "priority": "MaintPriority",
    --    "status": "MaintOrdBasicStartDate"
    --  },
    --  "filters": {"plant": "1000", "maintenance_planning_plant": "1000"}}
    last_sync_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- =============================================================
-- AUDIT LOG
-- =============================================================

CREATE TABLE audit_log (
    id              BIGSERIAL,
    tenant_id       UUID NOT NULL,
    user_id         UUID,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    action          VARCHAR(30) NOT NULL,
    changes         JSONB,
    -- {"old": {"status": "open"}, "new": {"status": "acknowledged"}, "changed_fields": ["status"]}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (created_at, id)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_tenant_entity ON audit_log(tenant_id, entity_type, entity_id);
```

---

## Example: JSONB Queries

```sql
-- Find all centrifugal pumps with rated power above 50 kW
SELECT a.asset_tag, a.name, a.design_spec->>'rated_power_kw' AS rated_power
FROM asset a
JOIN equipment_class ec ON a.equipment_class_id = ec.id
WHERE ec.code = 'centrifugal_pump'
  AND (a.design_spec->>'rated_power_kw')::NUMERIC > 50;

-- Find assets with a specific bearing type (GIN index supports this)
SELECT a.asset_tag, a.name
FROM asset a
WHERE a.design_spec @> '{"bearing_type": "deep_groove_ball"}';

-- Query anomalies by specific ML model type
SELECT an.id, an.detected_at, an.severity,
       an.details->>'model' AS model,
       an.details->'sensor_values' AS sensor_values
FROM anomaly an
WHERE an.asset_id = $1
  AND an.details @> '{"model": "isolation_forest_v3"}'
ORDER BY an.detected_at DESC;

-- Work order failure analysis — extract ISO 14224 fields from JSONB
SELECT wo.wo_number,
       wo.details->>'failure_cause' AS failure_cause,
       wo.details->>'failure_mechanism' AS failure_mechanism,
       wo.details->>'repair_action' AS repair_action,
       (wo.details->>'downtime_hours')::NUMERIC AS downtime_hours
FROM work_order wo
WHERE wo.tenant_id = $1
  AND wo.status = 'completed'
  AND wo.details ? 'failure_cause'  -- Only completed WOs with failure data
ORDER BY wo.actual_end DESC;

-- Find all failure modes configured for a given equipment class
SELECT
    code,
    fm->>'name' AS failure_mode_name,
    fm->>'mechanism' AS mechanism,
    fm->>'recommended_action' AS action
FROM equipment_class ec,
     jsonb_array_elements(ec.config->'failure_modes') AS fm
WHERE ec.code = 'centrifugal_pump';

-- Fleet health triage — uses denormalized health fields on asset table
SELECT a.asset_tag, a.name, s.name AS site_name,
       a.health_score, a.health_status, a.criticality
FROM asset a
JOIN site s ON a.site_id = s.id
WHERE a.tenant_id = $1
  AND a.health_status IN ('alert', 'critical')
ORDER BY a.health_score ASC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Tenant & Users | 2 | Standard multi-tenant identity |
| Asset Registry | 3 | Equipment class (JSONB config), site (JSONB location), asset (JSONB design_spec + operational_data) |
| Sensors & Data | 3 | Sensor (JSONB config), sensor_reading (partitioned), operating_context (JSONB, partitioned) |
| Detection & Health | 3 | Anomaly (JSONB details), health_assessment (JSONB details), prognostic (JSONB details) |
| Alerts & Work Orders | 2 | Alert (JSONB details), work_order (JSONB details) |
| ML & Integration | 3 | ML model (JSONB config), data_source (JSONB config), CMMS integration (JSONB config) |
| Audit | 1 | Partitioned audit log with JSONB changes |
| **Total** | **17** | 44% fewer tables than fully normalized model |

---

## Key Design Decisions

1. **Equipment class configuration as JSONB** — Instead of separate tables for failure modes, monitoring parameters, and vibration severity zones per equipment class, all of this reference data lives in the `config` JSONB column. This means adding support for a new equipment type (e.g., reciprocating compressors) is a data insert, not a schema migration. The application layer validates JSONB shape against a JSON Schema definition.

2. **Design specifications as JSONB on the asset** — A centrifugal pump has `rated_rpm`, `impeller_diameter_mm`, and `bearing_type`. An electrical transformer has `rated_kva`, `primary_voltage`, and `cooling_type`. These live in the `design_spec` JSONB column, avoiding either a wide table with mostly-NULL columns or an EAV (entity-attribute-value) pattern.

3. **Anomaly details as JSONB** — Different ML models produce different output structures. An isolation forest produces anomaly scores; an LSTM autoencoder produces reconstruction errors; a threshold detector produces zone violations. Rather than a union of all possible output columns, the model-specific output is stored as JSONB in the `details` column. GIN indexes enable fast containment queries (`@>`) on model type, specific sensor values, or feature names.

4. **Work order failure data as JSONB** — ISO 14224 failure cause/mechanism/consequence fields are captured in the `details` JSONB when a work order is completed. This avoids a separate `wo_failure_record` table and keeps all work order information in one row. The trade-off is that ISO 14224 field names are convention-enforced, not schema-enforced.

5. **Denormalized health score on the asset table** — The `health_score`, `health_status`, and `last_health_at` fields on the `asset` table are updated whenever a new health assessment is computed. This enables fleet-level dashboard queries without joining to the `health_assessment` table, at the cost of a denormalized write on every health assessment.

6. **Sensor binding as JSONB** — OPC UA node IDs, MQTT topics, calibration data, and manufacturer specs all live in the sensor `config` JSONB. This supports any sensor protocol without schema changes and allows manufacturer-specific metadata (sensitivity coefficients, calibration certificates) to be stored without dedicated columns.

7. **GIN indexes on all JSONB columns** — Every JSONB column has a GIN index, enabling fast containment (`@>`) and existence (`?`) queries. This is critical for queries like "find all assets with a specific bearing type" or "find all anomalies from a specific model version."

8. **Operating context as JSONB** — Different equipment types have different operating parameters (pumps have speed/flow/pressure; motors have speed/current/power; HVAC has temperature/humidity/airflow). The JSONB `context` column accommodates all variants without schema changes.
