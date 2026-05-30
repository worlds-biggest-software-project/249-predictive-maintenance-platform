# Data Model Suggestion 5: Graph-Relational

> Project: Predictive Maintenance Platform · Created: 2026-05-22

## Philosophy

This model uses a property graph layer to represent the rich, interconnected relationships between equipment, components, failure modes, sensors, and maintenance actions — while retaining relational tables for time-series sensor data, alerts, and work orders. The key insight is that predictive maintenance is fundamentally a relationship-heavy domain: an asset contains components, each component has sensors, sensors detect anomalies linked to failure modes, failure modes are associated with repair actions that require specific spare parts, and failures in one component can cascade to dependent components. These relationship chains are the core of root cause analysis, failure propagation modeling, and dependency-based maintenance scheduling — all of which are computationally expensive in a purely relational model but trivial in a graph.

Graph databases like Neo4j represent data as nodes (entities) and edges (relationships), where both can carry properties. Traversing a relationship is an O(1) pointer follow rather than a table scan or index lookup, making multi-hop queries ("find all components affected if this motor fails", "trace the dependency chain from this sensor anomaly to the root cause") orders of magnitude faster than equivalent SQL JOINs across five or six tables. The OPC UA information model itself is a graph (nodes connected by references in an address space), making a graph database a natural storage layer for OPC UA-sourced asset hierarchies.

This design uses a hybrid approach: a PostgreSQL database holds the time-series sensor data, alerts, and work orders (which are time-ordered and well-served by relational/time-series patterns), while `graph_node` and `graph_edge` tables in PostgreSQL model the asset relationship graph using the adjacency list pattern with JSONB properties. This avoids requiring a separate Neo4j instance while preserving the graph query capability via recursive CTEs and path expressions. For deployments that need high-performance graph traversal (e.g., digital twin navigation with thousands of nodes), a Neo4j sidecar can be added with bidirectional sync.

**Best for:** Complex industrial plants with deep equipment hierarchies, failure cascade analysis requirements, dependency-based maintenance scheduling, and digital twin navigation where understanding "what depends on what" is as important as "what is the current sensor reading."

**Trade-offs:**
- (+) Multi-hop relationship queries (root cause chains, failure cascades, dependency paths) are natural and fast
- (+) Asset hierarchy traversal of arbitrary depth without recursive CTE overhead
- (+) New relationship types added without schema changes — just a new edge type
- (+) Natural alignment with OPC UA information model (graph of nodes and references)
- (+) Enables failure propagation simulation: "if Pump-01 fails, what downstream systems are affected?"
- (-) Graph queries require different mental model and query patterns than standard SQL
- (-) No mature PostgreSQL-native graph query language (must use recursive CTEs or application code)
- (-) JSONB properties on nodes/edges lack relational constraints and type safety
- (-) Additional complexity for developers unfamiliar with graph modeling patterns
- (-) If using Neo4j sidecar, synchronization between PostgreSQL and Neo4j adds operational complexity

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 14224 | Equipment taxonomy hierarchy modeled as graph nodes with PARENT_OF edges; nine taxonomy levels are graph depth, not column values |
| ISO 13374 | Data flow between functional blocks modeled as FEEDS_INTO edges between processing nodes |
| ISO 55000/55001 | Asset criticality and dependency relationships support risk-based asset management decisions |
| OPC UA (IEC 62541) | OPC UA address space nodes map directly to graph nodes; OPC UA references map to graph edges |
| ISO 17359 | Monitoring parameter recommendations modeled as MONITORS edges between sensor nodes and component nodes |
| MIMOSA CCOM | Common Collaborative Object Model entities (assets, segments, agents) naturally map to graph nodes with typed relationships |
| ISO 15926 | Process plant equipment ontology structure maps to the graph taxonomy |
| IEC 62443 | Security zones and conduits modeled as graph regions with ZONE_BOUNDARY edges |

---

## Graph Layer (PostgreSQL Tables)

```sql
-- =============================================================
-- GRAPH NODE — Every entity in the asset domain is a node
-- =============================================================

CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    node_type       VARCHAR(50) NOT NULL,
    -- Node types:
    --   'site', 'area', 'line', 'station',           -- Functional location hierarchy
    --   'asset', 'component', 'part',                  -- Equipment hierarchy (ISO 14224)
    --   'sensor', 'data_source',                       -- Data acquisition
    --   'failure_mode', 'failure_mechanism',            -- Failure taxonomy
    --   'spare_part', 'supplier',                       -- Parts & supply chain
    --   'ml_model', 'feature',                          -- ML pipeline
    --   'maintenance_strategy', 'inspection_plan'       -- Maintenance planning
    label           VARCHAR(255) NOT NULL,     -- Human-readable name
    code            VARCHAR(100),              -- Unique code within tenant (asset_tag, sensor_tag, etc.)
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Properties vary by node_type. Examples:
    --
    -- Asset node:
    -- {"manufacturer":"Sulzer","model_number":"MSD-50","serial_number":"SN-2024-08871",
    --  "criticality":"critical","operating_status":"in_service","install_date":"2020-03-15",
    --  "design_spec":{"rated_rpm":2980,"rated_power_kw":55,"rated_flow_m3h":120}}
    --
    -- Sensor node:
    -- {"measurement_type":"vibration","unit":"mm/s","mounting_point":"bearing_housing_de",
    --  "orientation":"radial_h","sampling_rate_hz":25600,
    --  "opcua_node_id":"ns=2;s=P101.Vib.DE.RadH","mqtt_topic":"site01/pump01/vib/de"}
    --
    -- Failure mode node:
    -- {"failure_mechanism":"fatigue","failure_cause":"wear",
    --  "iso_14224_ref":"Table B.6","recommended_action":"Replace bearing",
    --  "typical_signature":{"rms_velocity_threshold":7.1,"frequency_pattern":"BPFO"}}
    --
    -- Spare part node:
    -- {"part_number":"SKF 6310-2RS","manufacturer":"SKF","unit_cost":85.00,
    --  "lead_time_days":3,"min_stock":2,"current_stock":5}
    status          VARCHAR(30) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_node_tenant_type ON graph_node(tenant_id, node_type);
CREATE INDEX idx_node_code ON graph_node(tenant_id, code) WHERE code IS NOT NULL;
CREATE INDEX idx_node_status ON graph_node(status);
CREATE INDEX idx_node_properties ON graph_node USING GIN (properties);

-- =============================================================
-- GRAPH EDGE — Typed, directed relationships between nodes
-- =============================================================

CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    source_id       UUID NOT NULL REFERENCES graph_node(id),
    target_id       UUID NOT NULL REFERENCES graph_node(id),
    edge_type       VARCHAR(50) NOT NULL,
    -- Edge types:
    --   'CONTAINS'              — site → area → line → station → asset → component → part
    --   'LOCATED_AT'            — asset → functional location
    --   'MONITORS'              — sensor → component (what does this sensor watch?)
    --   'ATTACHED_TO'           — sensor → asset
    --   'DEPENDS_ON'            — asset → asset (if A fails, B cannot operate)
    --   'FEEDS'                 — asset → asset (output of A is input of B)
    --   'CAN_CAUSE'             — failure_mode → failure_mode (cascade relationship)
    --   'INDICATES'             — sensor anomaly pattern → failure_mode
    --   'REPAIRED_BY'           — failure_mode → maintenance_strategy
    --   'REQUIRES_PART'         — failure_mode → spare_part
    --   'SUPPLIED_BY'           — spare_part → supplier
    --   'TRAINED_ON'            — ml_model → asset (training data source)
    --   'DEPLOYED_TO'           — ml_model → asset (inference target)
    --   'EXTRACTS'              — ml_model → feature
    --   'SIMILAR_TO'            — asset → asset (transfer learning candidates)
    --   'REPLACED_BY'           — component → component (maintenance history)
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Edge properties vary by type. Examples:
    --
    -- DEPENDS_ON:
    -- {"dependency_type":"power_supply","criticality":"hard",
    --  "description":"Motor provides drive power to pump impeller"}
    --
    -- INDICATES:
    -- {"confidence":0.87,"typical_lead_time_hours":168,
    --  "signature":{"feature":"bpfo_amplitude","threshold":0.5}}
    --
    -- REQUIRES_PART:
    -- {"quantity":1,"is_critical":true}
    --
    -- SIMILAR_TO:
    -- {"similarity_score":0.92,"basis":"same_model_same_application",
    --  "transfer_learning_eligible":true}
    weight          DECIMAL(5,4),              -- Optional edge weight for graph algorithms
    valid_from      TIMESTAMPTZ NOT NULL DEFAULT now(),
    valid_to        TIMESTAMPTZ,               -- NULL = currently valid
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_edge_source ON graph_edge(source_id, edge_type);
CREATE INDEX idx_edge_target ON graph_edge(target_id, edge_type);
CREATE INDEX idx_edge_type ON graph_edge(tenant_id, edge_type);
CREATE INDEX idx_edge_tenant ON graph_edge(tenant_id);
CREATE INDEX idx_edge_valid ON graph_edge(valid_from, valid_to);
CREATE INDEX idx_edge_properties ON graph_edge USING GIN (properties);

-- Prevent duplicate active edges of the same type between the same nodes
CREATE UNIQUE INDEX idx_edge_unique_active
    ON graph_edge(source_id, target_id, edge_type)
    WHERE valid_to IS NULL;
```

---

## Graph Query Patterns (Recursive CTEs)

```sql
-- =============================================================
-- QUERY: Full equipment hierarchy (ISO 14224 tree traversal)
-- "Show me everything inside Site REFINERY-01 down to the part level"
-- =============================================================

WITH RECURSIVE equipment_tree AS (
    -- Root: the site node
    SELECT
        n.id,
        n.node_type,
        n.label,
        n.code,
        n.properties,
        0 AS depth,
        ARRAY[n.id] AS path,
        n.label::TEXT AS path_labels
    FROM graph_node n
    WHERE n.tenant_id = $1
      AND n.node_type = 'site'
      AND n.code = 'REFINERY-01'

    UNION ALL

    -- Recurse via CONTAINS edges
    SELECT
        child.id,
        child.node_type,
        child.label,
        child.code,
        child.properties,
        et.depth + 1,
        et.path || child.id,
        et.path_labels || ' > ' || child.label
    FROM equipment_tree et
    JOIN graph_edge e ON e.source_id = et.id
        AND e.edge_type = 'CONTAINS'
        AND e.valid_to IS NULL
    JOIN graph_node child ON child.id = e.target_id
)
SELECT depth, node_type, label, code,
       properties->>'criticality' AS criticality,
       path_labels
FROM equipment_tree
ORDER BY path;

-- =============================================================
-- QUERY: Failure cascade analysis
-- "If Pump P-101 fails, what downstream equipment is affected?"
-- =============================================================

WITH RECURSIVE cascade AS (
    -- Start from the failing asset
    SELECT
        n.id,
        n.label,
        n.code,
        0 AS cascade_depth,
        ARRAY[n.id] AS visited,
        e_init.properties->>'dependency_type' AS dependency_type,
        e_init.properties->>'criticality' AS dependency_criticality
    FROM graph_node n
    LEFT JOIN graph_edge e_init ON false  -- dummy for UNION type compatibility
    WHERE n.tenant_id = $1
      AND n.code = 'P-101'
      AND n.node_type = 'asset'

    UNION ALL

    -- Follow DEPENDS_ON and FEEDS edges
    SELECT
        dependent.id,
        dependent.label,
        dependent.code,
        c.cascade_depth + 1,
        c.visited || dependent.id,
        e.properties->>'dependency_type',
        e.properties->>'criticality'
    FROM cascade c
    JOIN graph_edge e ON e.target_id = c.id  -- dependent DEPENDS_ON the failed asset
        AND e.edge_type IN ('DEPENDS_ON', 'FEEDS')
        AND e.valid_to IS NULL
    JOIN graph_node dependent ON dependent.id = e.source_id
    WHERE NOT dependent.id = ANY(c.visited)  -- Prevent cycles
      AND c.cascade_depth < 10               -- Safety limit
)
SELECT cascade_depth, label, code, dependency_type, dependency_criticality
FROM cascade
WHERE cascade_depth > 0
ORDER BY cascade_depth, label;

-- =============================================================
-- QUERY: Root cause tracing
-- "What failure modes could explain the anomaly pattern on Sensor VIB-P101-DE-R?"
-- =============================================================

SELECT
    fm.label AS failure_mode,
    fm.properties->>'failure_mechanism' AS mechanism,
    fm.properties->>'failure_cause' AS cause,
    fm.properties->>'recommended_action' AS recommended_action,
    e.properties->>'confidence' AS indication_confidence,
    e.properties->>'typical_lead_time_hours' AS lead_time_hours
FROM graph_node sensor
JOIN graph_edge e ON e.source_id = sensor.id
    AND e.edge_type = 'INDICATES'
    AND e.valid_to IS NULL
JOIN graph_node fm ON fm.id = e.target_id
    AND fm.node_type = 'failure_mode'
WHERE sensor.tenant_id = $1
  AND sensor.code = 'VIB-P101-DE-R'
ORDER BY (e.properties->>'confidence')::DECIMAL DESC;

-- =============================================================
-- QUERY: Spare parts impact analysis
-- "If part SKF-6310-2RS goes out of stock, which assets are at risk?"
-- =============================================================

SELECT
    a.label AS asset_name,
    a.code AS asset_tag,
    a.properties->>'criticality' AS criticality,
    fm.label AS failure_mode,
    fm.properties->>'failure_mechanism' AS mechanism
FROM graph_node part
JOIN graph_edge e_req ON e_req.target_id = part.id
    AND e_req.edge_type = 'REQUIRES_PART'
    AND e_req.valid_to IS NULL
JOIN graph_node fm ON fm.id = e_req.source_id
    AND fm.node_type = 'failure_mode'
-- Find assets that have components susceptible to this failure mode
JOIN graph_edge e_contains ON e_contains.edge_type = 'CONTAINS'
    AND e_contains.valid_to IS NULL
JOIN graph_node comp ON comp.id = e_contains.target_id
    AND comp.node_type = 'component'
JOIN graph_edge e_asset ON e_asset.target_id = comp.id
    AND e_asset.edge_type = 'CONTAINS'
    AND e_asset.valid_to IS NULL
JOIN graph_node a ON a.id = e_asset.source_id
    AND a.node_type = 'asset'
WHERE part.tenant_id = $1
  AND part.code = 'SKF-6310-2RS'
ORDER BY a.properties->>'criticality', a.label;

-- =============================================================
-- QUERY: Transfer learning candidates
-- "Find assets similar to Pump P-101 for model bootstrapping"
-- =============================================================

SELECT
    similar.label AS similar_asset,
    similar.code AS asset_tag,
    similar.properties->>'manufacturer' AS manufacturer,
    similar.properties->>'model_number' AS model_number,
    e.properties->>'similarity_score' AS similarity,
    e.properties->>'basis' AS similarity_basis,
    (e.properties->>'transfer_learning_eligible')::BOOLEAN AS transfer_eligible
FROM graph_node source
JOIN graph_edge e ON e.source_id = source.id
    AND e.edge_type = 'SIMILAR_TO'
    AND e.valid_to IS NULL
JOIN graph_node similar ON similar.id = e.target_id
WHERE source.tenant_id = $1
  AND source.code = 'P-101'
ORDER BY (e.properties->>'similarity_score')::DECIMAL DESC;
```

---

## Time-Series & Operational Tables (Relational)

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
-- SENSOR READING (Time-Series — partitioned by time)
-- Graph tells us WHAT is connected; this table stores MEASUREMENTS.
-- =============================================================

CREATE TABLE sensor_reading (
    id              BIGSERIAL,
    sensor_node_id  UUID NOT NULL,  -- References graph_node where node_type='sensor'
    asset_node_id   UUID NOT NULL,  -- Denormalized for query efficiency
    reading_time    TIMESTAMPTZ NOT NULL,
    value           DOUBLE PRECISION NOT NULL,
    quality         SMALLINT NOT NULL DEFAULT 192,
    PRIMARY KEY (reading_time, id)
) PARTITION BY RANGE (reading_time);

CREATE INDEX idx_reading_sensor_time ON sensor_reading(sensor_node_id, reading_time DESC);
CREATE INDEX idx_reading_asset_time ON sensor_reading(asset_node_id, reading_time DESC);

-- =============================================================
-- OPERATING CONTEXT
-- =============================================================

CREATE TABLE operating_context (
    id              BIGSERIAL,
    asset_node_id   UUID NOT NULL,
    recorded_at     TIMESTAMPTZ NOT NULL,
    speed_rpm       DECIMAL(10,2),
    load_percent    DECIMAL(5,2),
    power_kw        DECIMAL(10,2),
    ambient_temp_c  DECIMAL(6,2),
    operating_mode  VARCHAR(50),
    PRIMARY KEY (recorded_at, id)
) PARTITION BY RANGE (recorded_at);

CREATE INDEX idx_op_context_asset ON operating_context(asset_node_id, recorded_at DESC);

-- =============================================================
-- PROCESSED FEATURE
-- =============================================================

CREATE TABLE processed_feature (
    id              BIGSERIAL,
    sensor_node_id  UUID NOT NULL,
    feature_code    VARCHAR(100) NOT NULL,
    computed_at     TIMESTAMPTZ NOT NULL,
    window_start    TIMESTAMPTZ NOT NULL,
    window_end      TIMESTAMPTZ NOT NULL,
    value           DOUBLE PRECISION NOT NULL,
    PRIMARY KEY (computed_at, id)
) PARTITION BY RANGE (computed_at);

CREATE INDEX idx_feature_sensor ON processed_feature(sensor_node_id, feature_code, computed_at DESC);

-- =============================================================
-- HEALTH ASSESSMENT
-- =============================================================

CREATE TABLE health_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_node_id   UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    assessed_at     TIMESTAMPTZ NOT NULL,
    overall_score   DECIMAL(5,2) NOT NULL CHECK (overall_score BETWEEN 0 AND 100),
    status          VARCHAR(20) NOT NULL,
    contributing_factors JSONB NOT NULL DEFAULT '[]',
    model_version   VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_health_asset_time ON health_assessment(asset_node_id, assessed_at DESC);
CREATE INDEX idx_health_status ON health_assessment(tenant_id, status);

-- =============================================================
-- PROGNOSTIC ASSESSMENT (ISO 13381-1)
-- =============================================================

CREATE TABLE prognostic_assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_node_id   UUID NOT NULL,
    component_node_id UUID,               -- References graph_node where node_type='component'
    failure_mode_node_id UUID,            -- References graph_node where node_type='failure_mode'
    tenant_id       UUID NOT NULL,
    assessed_at     TIMESTAMPTZ NOT NULL,
    rul_hours_p10   DECIMAL(10,1),
    rul_hours_p50   DECIMAL(10,1),
    rul_hours_p90   DECIMAL(10,1),
    rul_confidence  DECIMAL(5,4),
    failure_probability_30d DECIMAL(5,4),
    model_version   VARCHAR(50),
    explanation     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_prognostic_asset ON prognostic_assessment(asset_node_id, assessed_at DESC);
CREATE INDEX idx_prognostic_component ON prognostic_assessment(component_node_id, assessed_at DESC);

-- =============================================================
-- ANOMALY EVENT
-- =============================================================

CREATE TABLE anomaly_event (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    asset_node_id   UUID NOT NULL,
    sensor_node_id  UUID,
    component_node_id UUID,
    detected_at     TIMESTAMPTZ NOT NULL,
    anomaly_type    VARCHAR(50) NOT NULL,
    severity        VARCHAR(20) NOT NULL,
    confidence      DECIMAL(5,4) NOT NULL,
    description     TEXT,
    sensor_values   JSONB NOT NULL DEFAULT '{}',
    detection_model VARCHAR(100),
    model_version   VARCHAR(50),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_anomaly_asset ON anomaly_event(asset_node_id, detected_at DESC);
CREATE INDEX idx_anomaly_severity ON anomaly_event(tenant_id, severity);

-- =============================================================
-- ALERT
-- =============================================================

CREATE TABLE alert (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_node_id   UUID NOT NULL,
    anomaly_event_id UUID REFERENCES anomaly_event(id),
    prognostic_id   UUID REFERENCES prognostic_assessment(id),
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
CREATE INDEX idx_alert_asset ON alert(asset_node_id);
CREATE INDEX idx_alert_open ON alert(tenant_id, created_at DESC) WHERE status IN ('open', 'acknowledged');

-- =============================================================
-- WORK ORDER
-- =============================================================

CREATE TABLE work_order (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_node_id   UUID NOT NULL,
    alert_id        UUID REFERENCES alert(id),
    failure_mode_node_id UUID,            -- References graph_node where node_type='failure_mode'
    wo_number       VARCHAR(100) NOT NULL,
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
CREATE INDEX idx_wo_asset ON work_order(asset_node_id);

-- =============================================================
-- WORK ORDER FAILURE RECORD (ISO 14224)
-- Links back to graph nodes for failure mode and component
-- =============================================================

CREATE TABLE wo_failure_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    work_order_id   UUID NOT NULL REFERENCES work_order(id),
    component_node_id UUID,
    failure_mode_node_id UUID,
    failure_cause   VARCHAR(100),
    failure_mechanism VARCHAR(100),
    failure_consequence VARCHAR(100),
    detection_method VARCHAR(100),
    repair_action   VARCHAR(100),
    parts_replaced  TEXT,
    technician_notes TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_failure_record_wo ON wo_failure_record(work_order_id);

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
    changed_fields  JSONB,
    old_values      JSONB,
    new_values      JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (created_at, id)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_entity ON audit_log(tenant_id, entity_type, entity_id);
```

---

## Graph Analytics Functions

```sql
-- =============================================================
-- FUNCTION: Find shortest dependency path between two assets
-- =============================================================

CREATE OR REPLACE FUNCTION find_dependency_path(
    p_tenant_id UUID,
    p_source_code VARCHAR,
    p_target_code VARCHAR
)
RETURNS TABLE (
    step INTEGER,
    node_id UUID,
    node_type VARCHAR,
    node_label VARCHAR,
    node_code VARCHAR,
    edge_type VARCHAR
) AS $$
WITH RECURSIVE path_search AS (
    SELECT
        n.id,
        n.node_type,
        n.label,
        n.code,
        NULL::VARCHAR(50) AS edge_type,
        0 AS depth,
        ARRAY[n.id] AS visited
    FROM graph_node n
    WHERE n.tenant_id = p_tenant_id
      AND n.code = p_source_code

    UNION ALL

    SELECT
        next_node.id,
        next_node.node_type,
        next_node.label,
        next_node.code,
        e.edge_type,
        ps.depth + 1,
        ps.visited || next_node.id
    FROM path_search ps
    JOIN graph_edge e ON (e.source_id = ps.id OR e.target_id = ps.id)
        AND e.edge_type IN ('DEPENDS_ON', 'FEEDS', 'CONTAINS')
        AND e.valid_to IS NULL
    JOIN graph_node next_node ON next_node.id = CASE
        WHEN e.source_id = ps.id THEN e.target_id
        ELSE e.source_id
    END
    WHERE NOT next_node.id = ANY(ps.visited)
      AND ps.depth < 15
)
SELECT depth, id, node_type, label, code, edge_type
FROM path_search
WHERE code = p_target_code OR depth = 0
ORDER BY depth;
$$ LANGUAGE SQL;

-- =============================================================
-- FUNCTION: Calculate asset criticality based on dependents
-- "How many other assets depend on this asset (directly or transitively)?"
-- =============================================================

CREATE OR REPLACE FUNCTION calculate_dependency_impact(
    p_tenant_id UUID,
    p_asset_code VARCHAR
)
RETURNS TABLE (
    total_dependents INTEGER,
    critical_dependents INTEGER,
    max_cascade_depth INTEGER,
    affected_assets JSONB
) AS $$
WITH RECURSIVE dependents AS (
    SELECT
        n.id,
        n.label,
        n.code,
        n.properties->>'criticality' AS criticality,
        1 AS depth
    FROM graph_node root
    JOIN graph_edge e ON e.target_id = root.id
        AND e.edge_type IN ('DEPENDS_ON', 'FEEDS')
        AND e.valid_to IS NULL
    JOIN graph_node n ON n.id = e.source_id
    WHERE root.tenant_id = p_tenant_id
      AND root.code = p_asset_code

    UNION ALL

    SELECT
        n.id,
        n.label,
        n.code,
        n.properties->>'criticality',
        d.depth + 1
    FROM dependents d
    JOIN graph_edge e ON e.target_id = d.id
        AND e.edge_type IN ('DEPENDS_ON', 'FEEDS')
        AND e.valid_to IS NULL
    JOIN graph_node n ON n.id = e.source_id
    WHERE d.depth < 10
)
SELECT
    COUNT(DISTINCT id)::INTEGER AS total_dependents,
    COUNT(DISTINCT id) FILTER (WHERE criticality = 'critical')::INTEGER AS critical_dependents,
    MAX(depth)::INTEGER AS max_cascade_depth,
    jsonb_agg(DISTINCT jsonb_build_object('code', code, 'label', label, 'criticality', criticality, 'depth', depth))
FROM dependents;
$$ LANGUAGE SQL;

-- =============================================================
-- FUNCTION: Get all sensors monitoring a specific component
-- with their failure mode indications
-- =============================================================

CREATE OR REPLACE FUNCTION get_component_monitoring_map(
    p_tenant_id UUID,
    p_asset_code VARCHAR
)
RETURNS TABLE (
    component_label VARCHAR,
    component_type TEXT,
    sensor_label VARCHAR,
    sensor_code VARCHAR,
    measurement_type TEXT,
    indicated_failure_modes JSONB
) AS $$
SELECT
    comp.label AS component_label,
    comp.properties->>'component_type' AS component_type,
    sensor.label AS sensor_label,
    sensor.code AS sensor_code,
    sensor.properties->>'measurement_type' AS measurement_type,
    COALESCE(
        (SELECT jsonb_agg(jsonb_build_object(
            'failure_mode', fm.label,
            'mechanism', fm.properties->>'failure_mechanism',
            'confidence', ind.properties->>'confidence'
        ))
        FROM graph_edge ind
        JOIN graph_node fm ON fm.id = ind.target_id AND fm.node_type = 'failure_mode'
        WHERE ind.source_id = sensor.id
          AND ind.edge_type = 'INDICATES'
          AND ind.valid_to IS NULL),
        '[]'::JSONB
    ) AS indicated_failure_modes
FROM graph_node asset
JOIN graph_edge e_comp ON e_comp.source_id = asset.id
    AND e_comp.edge_type = 'CONTAINS'
    AND e_comp.valid_to IS NULL
JOIN graph_node comp ON comp.id = e_comp.target_id
    AND comp.node_type = 'component'
JOIN graph_edge e_mon ON e_mon.target_id = comp.id
    AND e_mon.edge_type = 'MONITORS'
    AND e_mon.valid_to IS NULL
JOIN graph_node sensor ON sensor.id = e_mon.source_id
    AND sensor.node_type = 'sensor'
WHERE asset.tenant_id = p_tenant_id
  AND asset.code = p_asset_code
ORDER BY comp.label, sensor.label;
$$ LANGUAGE SQL;
```

---

## Example: Populating the Graph

```sql
-- =============================================================
-- EXAMPLE: Creating a pump asset with its component and sensor graph
-- =============================================================

-- Site
INSERT INTO graph_node (id, tenant_id, node_type, label, code, properties) VALUES
    ('a0000001-0000-0000-0000-000000000001', $1, 'site', 'Refinery Complex Alpha', 'REFINERY-01',
     '{"country_code":"US","timezone":"America/Chicago","latitude":29.7604,"longitude":-95.3698}');

-- Area within site
INSERT INTO graph_node (id, tenant_id, node_type, label, code, properties) VALUES
    ('a0000001-0000-0000-0000-000000000002', $1, 'area', 'Crude Distillation Unit', 'CDU-AREA',
     '{"area_type":"process","safety_zone":"Zone 1"}');

-- Asset: Centrifugal Pump
INSERT INTO graph_node (id, tenant_id, node_type, label, code, properties) VALUES
    ('a0000001-0000-0000-0000-000000000010', $1, 'asset', 'Feed Pump 01', 'P-101',
     '{"manufacturer":"Sulzer","model_number":"MSD-50","serial_number":"SN-2024-08871",
       "criticality":"critical","operating_status":"in_service","install_date":"2020-03-15",
       "equipment_class":"PUMP-CENTRIFUGAL",
       "design_spec":{"rated_rpm":2980,"rated_power_kw":55,"rated_flow_m3h":120}}');

-- Components
INSERT INTO graph_node (id, tenant_id, node_type, label, code, properties) VALUES
    ('a0000001-0000-0000-0000-000000000011', $1, 'component', 'Drive End Bearing', 'P-101-BRG-DE',
     '{"component_type":"bearing","position":"drive_end","manufacturer":"SKF",
       "part_number":"6310-2RS","expected_life_hours":40000,"install_date":"2024-01-15"}'),
    ('a0000001-0000-0000-0000-000000000012', $1, 'component', 'Non-Drive End Bearing', 'P-101-BRG-NDE',
     '{"component_type":"bearing","position":"non_drive_end","manufacturer":"SKF",
       "part_number":"6308-2RS","expected_life_hours":45000,"install_date":"2024-01-15"}'),
    ('a0000001-0000-0000-0000-000000000013', $1, 'component', 'Mechanical Seal', 'P-101-SEAL',
     '{"component_type":"seal","position":"shaft","manufacturer":"John Crane",
       "part_number":"Type 2100","expected_life_hours":25000}');

-- Sensors
INSERT INTO graph_node (id, tenant_id, node_type, label, code, properties) VALUES
    ('a0000001-0000-0000-0000-000000000020', $1, 'sensor', 'DE Bearing Vibration (Radial)', 'VIB-P101-DE-R',
     '{"measurement_type":"vibration","unit":"mm/s","mounting_point":"bearing_housing_de",
       "orientation":"radial_h","sampling_rate_hz":25600,
       "opcua_node_id":"ns=2;s=P101.Vib.DE.RadH"}'),
    ('a0000001-0000-0000-0000-000000000021', $1, 'sensor', 'DE Bearing Temperature', 'TEMP-P101-DE',
     '{"measurement_type":"temperature","unit":"°C","mounting_point":"bearing_housing_de",
       "sampling_rate_hz":1}');

-- Failure modes
INSERT INTO graph_node (id, tenant_id, node_type, label, code, properties) VALUES
    ('a0000001-0000-0000-0000-000000000030', $1, 'failure_mode', 'Bearing Fatigue (Spalling)', 'FM-BRG-FATIGUE',
     '{"failure_mechanism":"fatigue","failure_cause":"wear","iso_14224_ref":"Table B.6",
       "recommended_action":"Replace bearing","typical_lead_time_days":14,
       "typical_signature":{"rms_velocity_threshold":7.1,"frequency_pattern":"BPFO"}}'),
    ('a0000001-0000-0000-0000-000000000031', $1, 'failure_mode', 'Lubrication Starvation', 'FM-BRG-LUBE',
     '{"failure_mechanism":"overheating","failure_cause":"contamination",
       "recommended_action":"Relubricate and inspect grease condition"}');

-- Spare parts
INSERT INTO graph_node (id, tenant_id, node_type, label, code, properties) VALUES
    ('a0000001-0000-0000-0000-000000000040', $1, 'spare_part', 'SKF 6310-2RS Deep Groove Ball Bearing', 'SKF-6310-2RS',
     '{"manufacturer":"SKF","unit_cost":85.00,"lead_time_days":3,"min_stock":2,"current_stock":5}');

-- =============================================================
-- EDGES: Connect the graph
-- =============================================================

INSERT INTO graph_edge (tenant_id, source_id, target_id, edge_type, properties) VALUES
    -- Containment hierarchy
    ($1, 'a0000001-0000-0000-0000-000000000001', 'a0000001-0000-0000-0000-000000000002', 'CONTAINS', '{}'),
    ($1, 'a0000001-0000-0000-0000-000000000002', 'a0000001-0000-0000-0000-000000000010', 'CONTAINS', '{}'),
    ($1, 'a0000001-0000-0000-0000-000000000010', 'a0000001-0000-0000-0000-000000000011', 'CONTAINS', '{}'),
    ($1, 'a0000001-0000-0000-0000-000000000010', 'a0000001-0000-0000-0000-000000000012', 'CONTAINS', '{}'),
    ($1, 'a0000001-0000-0000-0000-000000000010', 'a0000001-0000-0000-0000-000000000013', 'CONTAINS', '{}'),

    -- Sensor monitoring relationships
    ($1, 'a0000001-0000-0000-0000-000000000020', 'a0000001-0000-0000-0000-000000000011', 'MONITORS',
     '{"primary":true}'),
    ($1, 'a0000001-0000-0000-0000-000000000021', 'a0000001-0000-0000-0000-000000000011', 'MONITORS',
     '{"primary":false}'),
    ($1, 'a0000001-0000-0000-0000-000000000020', 'a0000001-0000-0000-0000-000000000010', 'ATTACHED_TO', '{}'),
    ($1, 'a0000001-0000-0000-0000-000000000021', 'a0000001-0000-0000-0000-000000000010', 'ATTACHED_TO', '{}'),

    -- Failure mode indications (sensor pattern → failure mode)
    ($1, 'a0000001-0000-0000-0000-000000000020', 'a0000001-0000-0000-0000-000000000030', 'INDICATES',
     '{"confidence":0.87,"typical_lead_time_hours":336,"signature":{"feature":"bpfo_amplitude","threshold":0.5}}'),
    ($1, 'a0000001-0000-0000-0000-000000000021', 'a0000001-0000-0000-0000-000000000031', 'INDICATES',
     '{"confidence":0.78,"typical_lead_time_hours":168,"signature":{"feature":"temperature_trend","threshold":4.0}}'),

    -- Failure cascade (lubrication starvation can cause bearing fatigue)
    ($1, 'a0000001-0000-0000-0000-000000000031', 'a0000001-0000-0000-0000-000000000030', 'CAN_CAUSE',
     '{"probability":0.65,"typical_delay_hours":720}'),

    -- Spare parts requirements
    ($1, 'a0000001-0000-0000-0000-000000000030', 'a0000001-0000-0000-0000-000000000040', 'REQUIRES_PART',
     '{"quantity":1,"is_critical":true}');
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Core | 2 | graph_node, graph_edge — the relationship backbone |
| Time-Series (Partitioned) | 3 | sensor_reading, operating_context, processed_feature |
| Health & Prognostics | 2 | health_assessment, prognostic_assessment |
| Anomalies & Alerts | 2 | anomaly_event, alert |
| Work Orders | 2 | work_order, wo_failure_record |
| Identity | 2 | tenant, app_user |
| Audit | 1 | audit_log (partitioned) |
| Graph Functions | 3 | find_dependency_path, calculate_dependency_impact, get_component_monitoring_map |
| **Total** | **14 tables + 3 functions** | Graph replaces 5-8 relational tables with 2 generic tables |

---

## Key Design Decisions

1. **Generic graph_node/graph_edge tables instead of per-entity tables** — Rather than separate tables for sites, assets, components, sensors, failure modes, and spare parts, all entities live in `graph_node` with `node_type` discrimination and JSONB `properties`. This dramatically reduces table count (2 tables vs. 8+) and allows new entity types (e.g., `inspection_plan`, `safety_zone`) to be added without DDL changes. The trade-off is losing relational type safety — enforced in the application layer instead.

2. **Temporal edges with valid_from/valid_to** — Equipment is reassigned, components are replaced, sensors are moved between assets. The `valid_from`/`valid_to` fields on edges enable historical relationship queries ("what sensors were monitoring this component in January?") without deleting historical edges. The unique partial index `WHERE valid_to IS NULL` prevents duplicate active edges.

3. **INDICATES edges model the sensor-to-failure-mode mapping** — This is the heart of the predictive maintenance graph. Each INDICATES edge carries a confidence score and a signature description, encoding the domain knowledge that "when sensor X shows pattern Y, it indicates failure mode Z with confidence C." This replaces a complex multi-table join in a relational model with a single edge traversal.

4. **CAN_CAUSE edges model failure cascades** — Failure modes can cause other failure modes (lubrication starvation → bearing fatigue → shaft misalignment → seal failure). Modeling these as directed edges enables cascade simulation: "if failure mode X occurs, what other failure modes become more likely, and which assets are affected?" This is the graph model's unique analytical capability.

5. **DEPENDS_ON and FEEDS edges for dependency analysis** — These edges model the physical and logical dependencies between assets. When a pump fails, the downstream heat exchanger it feeds loses flow. This enables impact analysis queries that are impractical in a relational model (requiring recursive self-joins across junction tables).

6. **SIMILAR_TO edges for transfer learning** — Assets of the same type, manufacturer, and application are connected with SIMILAR_TO edges carrying a similarity score. This enables the ML pipeline to find transfer learning candidates: "which other pumps could donate training data for a newly installed pump that has no failure history?"

7. **Time-series data stays relational/partitioned** — Sensor readings, operating context, and processed features are high-volume, append-only, time-ordered data that is best served by partitioned relational tables (or TimescaleDB hypertables). The graph does not store sensor readings — it stores the *structure* (which sensor monitors which component); the *measurements* go into the time-series tables.

8. **GIN indexes on JSONB properties for flexible querying** — Both `graph_node.properties` and `graph_edge.properties` have GIN indexes, enabling queries like `WHERE properties @> '{"criticality":"critical"}'` without predefined columns. This supports ad-hoc queries during root cause investigation without schema changes.
