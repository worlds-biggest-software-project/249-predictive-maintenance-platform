# Predictive Maintenance Platform — Phased Development Plan

> Project: 249-predictive-maintenance-platform · Created: 2026-05-29
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises the research, feature survey, standards alignment, and data-model proposals into an implementable, phased build. The canonical schema is derived from `data-model-suggestion-1.md` (entity-centric normalised relational, tightly aligned to ISO 13374 / ISO 14224 / ISO 13381-1), with the time-series tables upgraded to TimescaleDB hypertables per `data-model-suggestion-4.md`. Suggestions 2, 3, and 5 are noted as backlog options but are NOT part of the core plan.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language (backend & ML) | Python 3.12 | The predictive-maintenance domain is ML-heavy: isolation forests, autoencoders, LSTM, survival models, FFT spectral analysis, LLM narrative generation. The mature scientific Python stack (NumPy/SciPy/Pandas/scikit-learn/PyTorch/statsmodels/scikit-survival) makes Python the only credible choice. Same language for API, workers, ML training, and feature engineering keeps the codebase small. |
| API framework | FastAPI 0.115+ | Auto-generates OpenAPI 3.1 (a required deliverable per `standards.md`). Native Pydantic validation matches the structured payloads required for sensor data, alerts, and CMMS sync. ASGI gives non-blocking I/O for high-throughput webhook and ingest endpoints. |
| Frontend language | TypeScript 5.5 + React 18 | The UI surface (fleet health dashboard, asset timeline, alert queue, mobile technician PWA) is interactive and SPA-shaped. React has the strongest charting ecosystem (Recharts, ECharts, Plotly) needed for vibration trend plots, RUL bands, and severity heatmaps. |
| Frontend framework | Next.js 15 (App Router) | Server components reduce dashboard payload size, route-level code-splitting matters for the mobile technician PWA, and built-in PWA support covers the "mobile alert receipt and acknowledgement" MVP requirement. |
| Time-series + relational DB | PostgreSQL 16 + TimescaleDB 2.16 | One engine for both sensor hypertables and relational metadata, JOINable in one SQL query (suggestion 4 trade-off). Native compression (10–20x) is essential for multi-year sensor history; continuous aggregates pre-compute the hourly/daily rollups the dashboard needs. Avoids the operational complexity of running InfluxDB alongside PostgreSQL. |
| Object storage | MinIO (self-hosted) / S3-compatible | ML model artefacts, raw FFT spectra, attachments on work orders. S3-compatible API lets self-hosted users keep everything on-prem while SaaS deployments use AWS S3. |
| Message broker | Apache Kafka (Redpanda for dev) | `standards.md` calls out Kafka as the de-facto standard for high-throughput IIoT sensor streaming. The decoupled write path (ingestor → Kafka → feature workers + storage) absorbs back-pressure during burst conditions and enables horizontal scaling of consumers. Redpanda is Kafka-API-compatible and runs as a single binary for dev. |
| Task queue | Celery 5.4 + Redis | For non-streaming async work: model training jobs, CMMS sync polls, alert escalation timers, notification dispatch. Celery has the most mature Python ecosystem for retries, schedules, and chord/group patterns. |
| Cache + ephemeral state | Redis 7 | Celery broker, rate limiting, threshold lookup cache, websocket pub/sub for live dashboard updates. |
| OPC UA client | `asyncua` (FreeOpcUa) | The most actively maintained pure-Python async OPC UA client. Supports OPC UA over TCP and PubSub-over-MQTT (IEC 62541-14), which `standards.md` flags as the emerging standard. |
| MQTT client | `aiomqtt` | Async MQTT 5.0 client (OASIS standard per `standards.md`), TLS-capable, integrates cleanly with the FastAPI/asyncio event loop. |
| Modbus client | `pymodbus` | For PLC/VFD ingestion per the "Multi-Variant Analysis" v1.1 feature (operating-mode-aware thresholds). |
| ML / data science | scikit-learn 1.5, PyTorch 2.4, statsmodels, scikit-survival, scipy.signal | scikit-learn for isolation forest and classification; PyTorch for autoencoder and LSTM; scikit-survival for the Uptake-style component survival curves; scipy.signal for FFT / bearing defect frequency analysis. |
| LLM provider | LiteLLM proxy → pluggable (OpenAI, Anthropic, Ollama) | LiteLLM gives a single OpenAI-compatible interface so self-hosted users can plug in Ollama, while SaaS uses GPT-4o or Claude Sonnet for narrative generation. Avoids hard-coupling to one provider. |
| MCP server | `mcp` (Anthropic Python SDK) | `standards.md` identifies an MCP server as a key novel capability. Exposes `get_asset_health`, `list_active_alerts`, `get_remaining_useful_life`, `create_work_order` per the spec. |
| Auth (server) | Authlib + OAuth2/OIDC | Standard per `standards.md` (RFC 6749, OpenID Connect). Multi-tenant SaaS needs IdP federation; self-hosted defaults to local password + TOTP. |
| Schema migrations | Alembic | Standard with SQLAlchemy. TimescaleDB hypertable creation handled in custom Alembic operations. |
| ORM / data access | SQLAlchemy 2.0 (async) + Pydantic | Async SQLAlchemy matches FastAPI's event loop. Pydantic v2 schemas are reused for API request/response models, ORM-to-schema mapping, and OpenAPI generation. |
| Containerisation | Docker + Docker Compose (dev) + Helm (prod) | Self-hosted "single-VM" deployments use `docker-compose up`. Kubernetes/Helm chart published for multi-node SaaS. |
| Test framework | pytest 8 + pytest-asyncio + httpx | Standard for async Python; httpx ASGI transport tests FastAPI without binding a port. Frontend uses Vitest + React Testing Library + Playwright. |
| Code quality | ruff (lint + format), mypy --strict, pre-commit | ruff replaces black+isort+flake8; one tool, sub-second runs. mypy strict on the `src/` tree enforces the type discipline ML pipelines need to stay maintainable. |
| Package manager | uv | Fastest Python resolver; lockfile-first; replaces pip + pip-tools. Frontend uses pnpm. |
| Observability | OpenTelemetry → Prometheus + Grafana + Loki | Sensor ingest rate, model inference latency, alert dispatch time, CMMS sync lag all need monitoring. OpenTelemetry traces cross-service flows from MQTT ingest → Kafka → feature worker → ML inference → alert dispatch. |
| Secrets | HashiCorp Vault (prod) / `.env` (dev) | CMMS API tokens, LLM keys, and PLC credentials must not live in the DB (see `cmms_integration` schema note). |
| Mobile | PWA (Next.js, Workbox) | The MVP technician mobile requirement is "receive and acknowledge alerts" — a PWA with push notifications meets this without the cost of dual native apps. A React Native track can be added post-MVP. |

### Project Structure

```
predictive-maintenance-platform/
├── pyproject.toml
├── uv.lock
├── Dockerfile.api
├── Dockerfile.ingestor
├── Dockerfile.worker
├── docker-compose.yml                     # full local stack: pg+timescale, redis, redpanda, minio, api, ingestor, workers, web
├── docker-compose.dev.yml                 # overlay for live-reload
├── deploy/
│   ├── helm/
│   │   └── pdm-platform/                  # Helm chart
│   └── terraform/                         # optional cloud bootstrap (RDS, MSK, S3)
├── docs/
│   ├── architecture.md
│   ├── api/                               # auto-published OpenAPI HTML
│   ├── deployment.md
│   └── mcp.md
├── alembic/
│   ├── env.py
│   └── versions/
├── src/
│   └── pdm/
│       ├── __init__.py
│       ├── config.py                      # pydantic-settings, env-driven
│       ├── logging.py
│       ├── telemetry.py                   # OpenTelemetry setup
│       ├── db/
│       │   ├── base.py
│       │   ├── session.py                 # async engine + session factory
│       │   ├── models/                    # SQLAlchemy declarative models
│       │   │   ├── tenant.py
│       │   │   ├── asset.py
│       │   │   ├── sensor.py
│       │   │   ├── health.py
│       │   │   ├── prognostic.py
│       │   │   ├── alert.py
│       │   │   ├── work_order.py
│       │   │   ├── ml_model.py
│       │   │   └── integration.py
│       │   └── repositories/              # async data-access layer
│       ├── schemas/                       # Pydantic v2 models (request/response/domain)
│       │   ├── ingest.py
│       │   ├── asset.py
│       │   ├── alert.py
│       │   ├── prognostic.py
│       │   ├── work_order.py
│       │   └── pdm_event.py               # canonical PDM event schema (see Phase 1)
│       ├── api/
│       │   ├── deps.py                    # FastAPI dependencies (auth, tenant, db)
│       │   ├── errors.py                  # RFC 7807 problem-details
│       │   ├── pagination.py              # RFC 8288 Link headers
│       │   └── routes/
│       │       ├── assets.py
│       │       ├── sensors.py
│       │       ├── readings.py
│       │       ├── alerts.py
│       │       ├── prognostics.py
│       │       ├── work_orders.py
│       │       ├── integrations.py
│       │       ├── ml.py
│       │       └── webhooks.py
│       ├── ingest/
│       │   ├── opcua_client.py            # asyncua subscriber
│       │   ├── mqtt_client.py             # aiomqtt subscriber
│       │   ├── modbus_client.py
│       │   ├── csv_importer.py
│       │   ├── kafka_producer.py
│       │   └── service.py                 # the ingestor process entrypoint
│       ├── pipeline/
│       │   ├── kafka_consumer.py
│       │   ├── feature_extraction/
│       │   │   ├── statistical.py         # RMS, kurtosis, crest factor
│       │   │   ├── spectral.py            # FFT, bearing defect freqs
│       │   │   └── windowing.py
│       │   ├── state_detection.py         # ISO 20816 zone classification
│       │   ├── health_scoring.py
│       │   ├── anomaly_detection/
│       │   │   ├── isolation_forest.py
│       │   │   ├── autoencoder.py
│       │   │   └── runner.py
│       │   ├── prognostics/
│       │   │   ├── rul_estimator.py
│       │   │   ├── survival.py
│       │   │   └── failure_classifier.py
│       │   └── operating_mode.py          # dynamic-threshold modifier
│       ├── ai/
│       │   ├── llm_client.py              # LiteLLM-backed
│       │   ├── prompts.py                 # narrative/root-cause prompt templates
│       │   ├── narrative.py
│       │   └── transfer_learning.py
│       ├── alerting/
│       │   ├── rules.py                   # severity tiers, suppression
│       │   ├── dispatcher.py
│       │   ├── escalation.py
│       │   └── channels/
│       │       ├── email.py
│       │       ├── sms.py
│       │       ├── push.py
│       │       └── webhook.py
│       ├── integrations/
│       │   ├── cmms/
│       │   │   ├── base.py                # CMMSAdapter protocol
│       │   │   ├── sap_pm.py
│       │   │   ├── maximo.py
│       │   │   ├── maintainx.py
│       │   │   └── generic_rest.py
│       │   ├── historian/
│       │   │   ├── aveva_pi.py
│       │   │   └── osisoft.py
│       │   └── samsara.py
│       ├── workers/
│       │   ├── celery_app.py
│       │   ├── tasks/
│       │   │   ├── ingest_tasks.py
│       │   │   ├── ml_tasks.py
│       │   │   ├── alert_tasks.py
│       │   │   ├── cmms_sync.py
│       │   │   └── escalation.py
│       │   └── beat_schedule.py
│       ├── mcp/
│       │   ├── server.py                  # MCP server entrypoint
│       │   └── tools.py                   # get_asset_health, list_active_alerts, ...
│       ├── auth/
│       │   ├── oauth.py
│       │   ├── tokens.py
│       │   └── tenancy.py                 # RLS context helpers
│       └── cli/
│           ├── main.py                    # typer-based "pdm" CLI
│           ├── ingest.py
│           ├── train.py
│           └── seed.py
├── web/
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── next.config.mjs
│   ├── public/
│   │   └── manifest.webmanifest           # PWA manifest
│   ├── app/                               # Next.js App Router
│   │   ├── (auth)/login/page.tsx
│   │   ├── (app)/dashboard/page.tsx
│   │   ├── (app)/assets/[id]/page.tsx
│   │   ├── (app)/alerts/page.tsx
│   │   ├── (app)/work-orders/page.tsx
│   │   ├── (app)/admin/integrations/page.tsx
│   │   ├── (mobile)/technician/page.tsx   # mobile alert receipt
│   │   └── api/auth/[...nextauth]/route.ts
│   ├── components/
│   │   ├── charts/
│   │   ├── alerts/
│   │   ├── assets/
│   │   └── ui/                            # shadcn/ui primitives
│   ├── lib/
│   │   ├── api-client.ts                  # generated from OpenAPI
│   │   └── websocket.ts
│   └── service-worker.ts
├── sdk/
│   ├── python/                            # pdm-python (autogenerated + helpers)
│   └── javascript/                        # pdm-js
├── tests/
│   ├── conftest.py
│   ├── unit/
│   │   ├── pipeline/
│   │   ├── ai/
│   │   ├── alerting/
│   │   └── integrations/
│   ├── integration/                        # docker-compose-based
│   │   ├── ingest/
│   │   ├── api/
│   │   └── e2e/
│   └── fixtures/
│       ├── sensor_streams/                 # canned vibration/temp CSVs
│       ├── cmms_responses/
│       └── plant_layouts/
├── seeds/
│   ├── equipment_classes.yaml             # ISO 14224 taxonomy
│   ├── failure_modes.yaml                 # ISO 14224 Annex A
│   ├── vibration_zones.yaml               # ISO 20816-1
│   └── demo_plant.yaml
└── .github/workflows/
    ├── ci.yml
    ├── docker.yml
    └── release.yml
```

---

## Phase 1: Foundation & Canonical Schemas

### Purpose
Stand up the repository skeleton, container stack, configuration, database with the ISO-aligned schema, and the canonical predictive-maintenance event schema that the rest of the system will produce and consume. After this phase, any developer can `docker-compose up` and have an empty but correctly-shaped system running with a stable migration baseline.

### Tasks

#### 1.1 — Repository, tooling, and container scaffold

**What**: Create the monorepo skeleton with `pyproject.toml` (uv), pre-commit, CI workflows, Dockerfiles, and `docker-compose.yml`.

**Design**:
- `pyproject.toml` declares dependency groups: `api`, `ingest`, `pipeline`, `ai`, `dev`, `test`.
- Base image: `python:3.12-slim`. Multi-stage build: builder installs `uv sync --frozen`, runtime copies `/opt/venv` and `src/`.
- `docker-compose.yml` services: `postgres` (image: `timescale/timescaledb:2.16.1-pg16`), `redis`, `redpanda`, `minio`, `api`, `ingestor`, `worker`, `beat`, `web`.
- Healthchecks on every container. Named volumes: `pgdata`, `miniodata`, `redpandadata`.
- Pre-commit hooks: ruff format, ruff lint, mypy on staged, prettier on `web/`.
- GitHub Actions: `ci.yml` runs `uv sync`, ruff, mypy, pytest, frontend lint+test on PR.

**Testing**:
- `Unit: src/pdm/__init__.py imports successfully under mypy --strict`
- `Integration: docker compose up -d → all healthchecks pass within 60s`
- `Integration: docker compose run api pytest tests/smoke/test_boot.py → exit 0`
- `CI: PR opens → ci.yml completes all jobs green`

#### 1.2 — Configuration and structured logging

**What**: A single `pdm.config.Settings` (pydantic-settings) that loads from env vars, `.env`, and Vault, plus structured JSON logging with correlation IDs.

**Design**:
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="PDM_", env_file=".env")
    environment: Literal["dev", "staging", "prod"] = "dev"
    database_url: PostgresDsn
    redis_url: RedisDsn
    kafka_brokers: str
    s3_endpoint: AnyHttpUrl
    s3_access_key: SecretStr
    s3_secret_key: SecretStr
    s3_bucket: str = "pdm-artifacts"
    llm_provider: Literal["openai", "anthropic", "ollama"] = "openai"
    llm_api_key: SecretStr | None = None
    llm_model: str = "gpt-4o-mini"
    jwt_secret: SecretStr
    default_tenant_slug: str = "default"
    sensor_ingest_qos: Literal[0, 1, 2] = 1
    otel_exporter_otlp_endpoint: AnyHttpUrl | None = None
```
Logging uses `structlog` configured to emit JSON in prod and pretty in dev. Every API request gets an `X-Request-ID` header (`uuid4` if not provided); the middleware binds it to the logger context.

**Testing**:
- `Unit: Settings with valid env → loads, secrets are SecretStr`
- `Unit: missing PDM_DATABASE_URL → ValidationError mentions field name`
- `Integration: API request with X-Request-ID → header echoed in response and present in log line JSON`

#### 1.3 — Canonical PDM event JSON Schema

**What**: Define and publish the canonical predictive-maintenance event schema (sensor reading, anomaly, RUL update, alert, work-order trigger) as JSON Schema + Pydantic models, addressing the standards gap called out in `standards.md`.

**Design**:
The repo publishes `schemas/pdm-event-v1.json` (JSON Schema 2020-12). Pydantic v2 models in `src/pdm/schemas/pdm_event.py` mirror it 1:1 and serve as the wire format on Kafka and on outbound webhooks.
```python
class PDMEventEnvelope(BaseModel):
    event_id: UUID
    event_type: Literal[
        "sensor.reading", "feature.computed", "anomaly.detected",
        "health.assessed", "prognostic.updated", "alert.raised",
        "alert.acknowledged", "alert.resolved",
        "work_order.created", "work_order.updated",
    ]
    schema_version: Literal["1.0"] = "1.0"
    tenant_id: UUID
    occurred_at: AwareDatetime
    asset_id: UUID | None = None
    sensor_id: UUID | None = None
    component_id: UUID | None = None
    payload: dict[str, Any]
    correlation_id: UUID | None = None
    source: str  # e.g., "ingestor.opcua", "pipeline.anomaly", "api"

class SensorReadingPayload(BaseModel):
    value: float
    unit: str
    quality: int = 192  # OPC UA quality code
    sampling_rate_hz: float | None = None

class AnomalyDetectedPayload(BaseModel):
    anomaly_type: Literal["threshold_breach", "statistical_outlier", "pattern_deviation", "trend_shift"]
    severity: Literal["info", "warning", "alarm", "critical"]
    confidence: float = Field(ge=0, le=1)
    detection_model: str
    model_version: str
    sensor_values: dict[str, float]
    description: str | None = None

class PrognosticPayload(BaseModel):
    failure_mode_code: str | None
    rul_hours_p10: float
    rul_hours_p50: float
    rul_hours_p90: float
    failure_probability_30d: float = Field(ge=0, le=1)
    failure_probability_90d: float = Field(ge=0, le=1)
    explanation: str | None = None
```
The JSON Schema is published at `/schemas/pdm-event-v1.json` (served by the API) and committed to the repo so external producers (custom ingestors, edge agents) can validate against it.

**Testing**:
- `Unit: valid SensorReadingPayload → roundtrip through .model_dump_json() preserves all fields`
- `Unit: AnomalyDetectedPayload with confidence=1.5 → ValidationError`
- `Unit: jsonschema.validate(pdm_event_dict, schema) for each event_type → passes`
- `Fixture-based: every JSON example file under tests/fixtures/pdm_events/ validates against the published schema`

#### 1.4 — Database schema and migrations

**What**: Implement the full ISO-aligned relational schema from `data-model-suggestion-1.md`, with TimescaleDB hypertables for the three time-series tables, as Alembic migrations and SQLAlchemy 2.0 async models.

**Design**:
- Migration `0001_initial.sql` creates: `tenant`, `app_user`, `equipment_class`, `site`, `functional_location`, `asset`, `asset_component`, `sensor_type`, `sensor`, `feature_definition`, `vibration_severity_zone`, `failure_mode`, `monitoring_parameter`, `data_source`, `cmms_integration`, `ml_model`, `ml_model_assignment`, `alert_threshold`, `escalation_rule`, `alert`, `alert_notification`, `work_order`, `wo_failure_record`, `prognostic_assessment`, `health_assessment`, `anomaly_event` — exactly as in `data-model-suggestion-1.md`.
- Migration `0002_hypertables.sql`: convert `sensor_reading`, `operating_context`, `processed_feature`, `audit_log` to TimescaleDB hypertables:
  ```sql
  SELECT create_hypertable('sensor_reading', 'reading_time', chunk_time_interval => INTERVAL '1 day');
  SELECT add_dimension('sensor_reading', 'sensor_id', number_partitions => 4);
  ALTER TABLE sensor_reading SET (timescaledb.compress, timescaledb.compress_segmentby = 'sensor_id');
  SELECT add_compression_policy('sensor_reading', INTERVAL '7 days');
  SELECT add_retention_policy('sensor_reading', INTERVAL '5 years');
  ```
- Migration `0003_continuous_aggregates.sql`: create `sensor_reading_1m`, `sensor_reading_1h`, `sensor_reading_1d` continuous aggregates with refresh policies.
- Migration `0004_rls.sql`: enable Row-Level Security on every tenant-scoped table; policy: `tenant_id = current_setting('pdm.tenant_id')::uuid`.
- SQLAlchemy models in `src/pdm/db/models/` mirror the schema, with `__table_args__` for partial indexes (`is_acknowledged = false`).

**Testing**:
- `Unit: alembic upgrade head on fresh database → exits 0, all expected tables exist via information_schema`
- `Unit: SELECT hypertable_name FROM timescaledb_information.hypertables → returns 4 expected hypertables`
- `Unit: insert anomaly_event without setting tenant context → permission denied (RLS active)`
- `Unit: insert anomaly_event with SET LOCAL pdm.tenant_id → succeeds`
- `Integration: round-trip every model through SQLAlchemy session → no mapper errors on relationships`

#### 1.5 — Reference data seeders

**What**: Idempotent seeders for ISO 14224 equipment taxonomy, ISO 14224 Annex A failure modes, ISO 20816-1 vibration severity zones, and ISO 17359 monitoring parameter mappings.

**Design**:
- YAML files under `seeds/`:
  ```yaml
  # equipment_classes.yaml
  - code: "OIL_GAS"
    level: 1
    name: "Petroleum, Petrochemical and Natural Gas Industries"
    iso_14224_ref: "Annex A.1"
    children:
      - code: "REFINERY"
        level: 3
        ...
  ```
- `pdm seed --reference` loads all reference YAMLs into the system tenant (`tenant.slug = 'system'`). Uses `INSERT ... ON CONFLICT (code) DO UPDATE` for idempotency.
- Vibration zones loaded from `vibration_zones.yaml` covering rotating machinery class IDs 1–4 from ISO 20816-1.

**Testing**:
- `Unit: load equipment_classes.yaml twice → row count unchanged after second load`
- `Unit: failure_mode rows where iso_14224_ref IS NOT NULL → >= 50 (Annex A coverage)`
- `Unit: every vibration_severity_zone row's (lower_bound, upper_bound) ranges are contiguous within (equipment_class_id, measurement_type)`

### Definition of Done
All 1.x tasks satisfy the cross-cutting Definition of Done at the end of this document.

---

## Phase 2: Sensor Ingestion Pipeline

### Purpose
Stand up the streaming write path from real-world sensors (OPC UA, MQTT, CSV upload) into Kafka and from Kafka into the `sensor_reading` hypertable. After this phase the platform can durably accept and store multi-sensor data from any IIoT environment using only open standards — the foundation for everything else.

### Tasks

#### 2.1 — OPC UA subscriber

**What**: An async OPC UA client that subscribes to monitored items on configured servers and forwards each value-change notification as a Kafka `sensor.reading` event.

**Design**:
- `OPCUAIngestor(data_source: DataSource)` builds an `asyncua.Client` from `connection_config.endpoint_url`, with `SecurityPolicy` selected from `connection_config.security_mode` (`None`, `SignAndEncrypt`).
- On startup: discover all `sensor` rows with `opcua_node_id IS NOT NULL` whose `data_source_id` matches; create a `Subscription(period=1000ms)` and `MonitoredItem` for each.
- `datachange_notification(node, val, data)` callback maps the OPC UA `NodeId` → `sensor_id` via an in-memory dict, builds `PDMEventEnvelope(event_type="sensor.reading", payload=SensorReadingPayload(value=val, unit=..., quality=data.monitored_item.Value.StatusCode.value))`, and pushes onto the Kafka producer with key=`str(sensor_id)`.
- Connection drops trigger exponential backoff reconnect (1s → 60s, jitter ±20%). Subscription state is rebuilt on reconnect.
- The ingestor process is the entrypoint `pdm.ingest.service:run_opcua` shipped in `Dockerfile.ingestor`.

**Testing**:
- `Unit (mocked asyncua): datachange_notification fires → producer.send called with correctly-shaped envelope`
- `Unit: NodeId not in mapping → event dropped, WARN logged with node_id`
- `Integration (real asyncua server fixture): publish value on OPC UA test server → message appears on Kafka topic within 2s`
- `Integration: kill OPC UA server mid-run → ingestor logs reconnect attempts, resumes on restart, no crash`

#### 2.2 — MQTT subscriber (incl. OPC UA-over-MQTT topics)

**What**: An async MQTT 5.0 subscriber for raw sensor telemetry and OPC UA PubSub-formatted topics (IEC 62541-14).

**Design**:
- `MQTTIngestor(data_source)` opens an `aiomqtt.Client` to `connection_config.broker_url` with TLS, subscribes to `connection_config.topic_prefix + "/+/+/+"` at QoS from settings.
- Two payload modes (selected by `connection_config.payload_format`):
  1. `"json"` — payload is `{"value": ..., "ts": ..., "unit": ...}`; `sensor_id` resolved from `sensor.mqtt_topic` exact match.
  2. `"opcua_pubsub"` — payload is OPC UA NetworkMessage (binary or JSON); decoded via `asyncua.ua.NetworkMessage`, then per-DataSetMessage publish a `sensor.reading` event.
- Back-pressure: bounded `asyncio.Queue(maxsize=10_000)` between MQTT callback and Kafka producer. On overflow: drop oldest non-critical, increment `pdm_ingest_dropped_total` metric, log WARN once per minute.

**Testing**:
- `Unit: JSON payload published to subscribed topic → SensorReading event with correct value and topic→sensor_id mapping`
- `Unit: OPC UA PubSub binary payload (fixture) → DataSetMessage decoded → one event per DataSetField`
- `Unit: queue full → oldest dropped, counter incremented`
- `Integration: docker-compose Mosquitto fixture, publish 1000 messages → all 1000 land on Kafka in correct order per topic`

#### 2.3 — Modbus TCP poller (PLC / VFD operating context)

**What**: A scheduled poller that reads operating-mode registers (speed, load, ambient) from PLC/VFD devices via Modbus TCP and emits `operating_context` events.

**Design**:
- `ModbusPoller(data_source)` reads `connection_config.register_map` — a list of `{register: 40001, type: "uint16", scale: 0.1, target_field: "speed_rpm"}` mappings.
- Polls every 5s (configurable per data source). On each cycle builds one `OperatingContextSnapshot(asset_id, speed_rpm, load_percent, power_kw, ambient_temp_c, operating_mode)` and publishes a `feature.computed` event with the snapshot.
- Auto-derives `operating_mode` from speed and load using rules in `connection_config.mode_rules` (e.g., `"idle": {"speed_rpm_max": 10}`, `"full_load": {"load_percent_min": 90}`).

**Testing**:
- `Unit: pymodbus mock returns registers → snapshot has scaled values correct`
- `Unit: rule {"idle": {"speed_rpm_max": 10}} with speed=8 → operating_mode = "idle"`
- `Integration: connection refused → retry with backoff, eventual SUCCESS metric on reconnect, no event lost`

#### 2.4 — Kafka consumer → TimescaleDB writer

**What**: A high-throughput consumer that batches `sensor.reading` events from Kafka and writes them to `sensor_reading` hypertable using `COPY`.

**Design**:
- `SensorReadingWriter` reads from topic `pdm.sensor.reading` with consumer group `pdm-writer`. Batches up to 5000 events or 250ms, whichever first.
- Uses `asyncpg.copy_records_to_table('sensor_reading', records=[(reading_time, sensor_id, value, quality) for e in batch])` for ~10x throughput vs INSERT.
- After successful COPY, commits Kafka offsets. On COPY failure: retry once, then DLQ to `pdm.sensor.reading.dlq` with original headers preserved.
- Same pattern for `feature.computed` → `processed_feature` and `feature.computed` of type `operating_context` → `operating_context`.

**Testing**:
- `Unit: batch of 5000 envelopes → exactly 5000 rows in sensor_reading after writer.flush()`
- `Unit: simulate asyncpg error mid-batch → batch retried, then DLQ message with original event`
- `Integration: pump 1M synthetic events through full ingest→kafka→writer chain → all rows present, < 60s wallclock`
- `Performance test (marked): sustained 50k events/s for 5 minutes → consumer lag < 10s`

#### 2.5 — CSV bulk import endpoint

**What**: A REST endpoint and CLI command to bulk-import historical sensor data from CSV (one row per reading).

**Design**:
- `POST /v1/ingest/csv` accepts multipart upload `file`, query params `sensor_tag`, `tenant_slug`, `timestamp_format`.
- Validates header: must contain `timestamp,value` columns at minimum, optional `quality`.
- Streams CSV in chunks of 10k rows to the same Kafka topic as live ingest, marking events with `source="api.csv_import"` so downstream pipelines treat them identically.
- Returns `202 Accepted` with `{"job_id": ..., "row_count_estimate": ...}`. Progress queryable at `GET /v1/ingest/csv/{job_id}`.
- CLI: `pdm ingest csv path/to/file.csv --sensor pump01-vib-de`.

**Testing**:
- `Unit: valid 1000-row CSV → 1000 events on Kafka, job status "completed"`
- `Unit: malformed timestamp → response 400 with row number in error.detail`
- `Unit: unknown sensor_tag → 404, no events produced`
- `Integration: 100k-row CSV upload → completes < 30s, all rows readable from sensor_reading`

### Definition of Done
All 2.x tasks complete; the platform demonstrably accepts data from at least one OPC UA server, one MQTT broker, one Modbus PLC, and one CSV upload, with all four landing in the same `sensor_reading` hypertable.

---

## Phase 3: Feature Extraction, Anomaly Detection, and Health Scoring

### Purpose
Convert raw sensor streams into the analytical primitives the platform exists to deliver: statistical and spectral features, anomaly detections, and asset-level health scores. This phase delivers the "heart" of the product — by its end, the system is producing real predictive value from real data.

### Tasks

#### 3.1 — Windowed feature extraction worker

**What**: A streaming worker that consumes `sensor.reading` events, computes statistical and spectral features over rolling windows, and writes them to `processed_feature` while emitting `feature.computed` events.

**Design**:
- `FeatureExtractor` maintains a per-sensor circular buffer (`collections.deque(maxlen=N)`) sized from `sensor.sampling_rate_hz × window_seconds` (default 10s).
- Statistical features (vibration sensors): `rms_velocity`, `peak_velocity`, `crest_factor`, `kurtosis`, `skewness`, `std_dev`. Computed every window slide (5s default).
- Spectral features (only when `sensor.sampling_rate_hz ≥ 1000` and feature flag enabled): FFT via `scipy.signal.welch`, then extract `bearing_defect_frequency_BPFO`, `BPFI`, `BSF`, `FTF` using the bearing geometry stored in `asset_component.design_spec`.
- Each feature is written to `processed_feature` and emitted as a `feature.computed` event keyed by `sensor_id`.
- `FeatureDefinition` registry seeded with 12 default features (6 statistical, 6 spectral).

**Testing**:
- `Unit: pure sinusoid input at 100 Hz → RMS = expected within 1% tolerance`
- `Unit: gaussian noise + 200 Hz tone → FFT peak at 200 Hz ±2 Hz`
- `Unit: simulated bearing defect signature (BPFO at 87 Hz) → BPFO feature value > BSF feature value`
- `Unit: sensor with sampling_rate_hz=10 → spectral features SKIPPED, statistical features computed`
- `Integration: replay 1 hour of recorded vibration → exactly N feature rows per definition, computed_at timestamps monotonic`

#### 3.2 — ISO 20816 zone classifier (state detection)

**What**: A lightweight classifier that maps current vibration features to ISO 20816-1 severity zones (A/B/C/D) per equipment class.

**Design**:
- `ZoneClassifier.classify(sensor_id, value, measurement_type) → "A" | "B" | "C" | "D"` looks up `vibration_severity_zone` rows for the sensor's asset's equipment_class. Returns the zone whose `[lower_bound, upper_bound)` contains `value`.
- Cached per-class lookup table (`functools.lru_cache(maxsize=256)`).
- Output zone is attached as `payload.zone` on the `feature.computed` event for vibration measurements.

**Testing**:
- `Unit: pump (class A) RMS velocity 2.3 mm/s → zone "A"`
- `Unit: pump RMS 11.5 mm/s → zone "D"`
- `Unit: unknown equipment_class → fallback zone "B" + WARN log`
- `Unit: gap in zone definitions → ValueError raised at seeder time, not at runtime`

#### 3.3 — Unsupervised anomaly detection runner

**What**: An online anomaly detector applying isolation-forest and autoencoder models to incoming feature vectors, emitting `anomaly.detected` events when scores cross thresholds.

**Design**:
- `AnomalyRunner` reads `feature.computed` events, groups by `asset_id`, and builds a feature vector (per-asset feature order frozen by `ml_model.training_config.feature_order`).
- Two model classes:
  ```python
  class IsolationForestModel:
      def __init__(self, artifact_path: Path): self.model = joblib.load(artifact_path)
      def score(self, x: np.ndarray) -> float: return float(-self.model.score_samples(x.reshape(1, -1))[0])
      threshold: float  # set during training as 99.5th percentile of training scores

  class AutoencoderModel:
      def score(self, x: np.ndarray) -> float: return float(np.mean((x - self.model(torch.tensor(x)).numpy()) ** 2))
  ```
- When `score > threshold`: emit `anomaly.detected` event with severity mapped from `score / threshold` ratio (`1.0–1.5 → warning`, `1.5–3.0 → alarm`, `>3.0 → critical`), and write an `anomaly_event` row.
- Model lookup: `ml_model_assignment` table; if no active model for an asset, runner skips it (no anomaly produced — better than false positives).

**Testing**:
- `Unit: isolation forest, score below threshold → no event produced`
- `Unit: isolation forest, score 2.1× threshold → anomaly.detected event with severity "alarm"`
- `Unit: no active model assignment for asset → runner returns None, no event, debug log`
- `Integration: train isolation forest on 7-day baseline, replay anomalous day → exactly the expected N anomalies detected within ±10%`

#### 3.4 — Operating-mode-aware dynamic thresholds

**What**: Adjust anomaly thresholds and ISO zone boundaries in real time based on current operating context (Multi-Variant Analysis equivalent to Factory AI's differentiator).

**Design**:
- `DynamicThresholdAdjuster.adjust(base_threshold, operating_context) → adjusted_threshold` applies multiplicative factors stored in `equipment_class.dynamic_threshold_rules` JSON:
  ```yaml
  - mode: "startup"
    factor: 2.5       # tolerate higher vibration during startup
    duration_minutes: 5
  - mode: "idle"
    factor: 0.6       # tighter threshold when idle
  - speed_band: [0, 100]
    factor: 1.0
  - speed_band: [101, 1500]
    factor: 1.3
  ```
- Joined to the `AnomalyRunner` and `ZoneClassifier`: every feature evaluation reads the latest `operating_context` (cached for 30s) for the asset and applies the multiplier.

**Testing**:
- `Unit: feature value during "startup" mode → effective threshold = base × 2.5`
- `Unit: operating context > 30s old → cache invalidated, fresh read`
- `Unit: speed_band fall-through → uses 1.0 default and logs at DEBUG`
- `Integration: synthetic VFD startup event causes vibration spike → no anomaly raised under dynamic threshold, anomaly raised under static threshold (regression guard)`

#### 3.5 — Health assessment service

**What**: Aggregate per-sensor features, anomaly scores, and ISO zones into a single 0–100 asset health score, written to `health_assessment` and emitted as `health.assessed`.

**Design**:
- `HealthScorer.assess(asset_id) → HealthAssessment` runs every 1 minute per asset on a Celery beat.
- Weighted blend:
  - Base score = 100
  - Subtract `30 × max_anomaly_severity_weight` over last 1h (info=0, warning=1, alarm=2, critical=3, normalised to 0..1)
  - Subtract `20 × zone_penalty` (A=0, B=0.25, C=0.6, D=1.0) per active vibration sensor (averaged)
  - Subtract `10 × rul_penalty` if a current `prognostic_assessment` exists with `rul_hours_p50 < 720` (30 days)
  - Floor at 0
- Status mapping: `>= 80 → healthy`, `60–79 → watch`, `40–59 → alert`, `20–39 → critical`, `< 20 → failed`.
- `contributing_factors` JSON captures every penalty applied for UI explainability.

**Testing**:
- `Unit: asset with no anomalies, all zone A, no prognostic → score = 100, status = "healthy"`
- `Unit: one critical anomaly, no other inputs → score = 70 (100 − 30), status = "watch"`
- `Unit: critical anomaly + zone D + RUL=200h → score floors at 40, status = "alert"`
- `Integration: replay full day of feature events → health_assessment row count matches expected minute cadence, status transitions are monotonic during sustained degradation`

### Definition of Done
A demo plant (seeded via Phase 1.5) can be loaded with 24 hours of fixture sensor data; running the pipeline produces a populated `health_assessment` time series, at least one `anomaly_event` matching a known synthetic fault, and zone classifications that line up with ISO 20816 thresholds.

---

## Phase 4: Prognostics, Failure Classification, and LLM Narratives

### Purpose
Move from "something is wrong" to "this is what's wrong, here's how long you have, here's what to do." This phase delivers the AI-native differentiators called out in the README: multi-sensor RUL with confidence intervals, failure mode classification against the ISO 14224 library, and plain-language narratives technicians can act on without data-science help.

### Tasks

#### 4.1 — RUL estimator (ISO 13381-1)

**What**: Per-component remaining-useful-life estimator producing P10/P50/P90 estimates and 30/90-day failure probabilities.

**Design**:
- `RULEstimator` supports two backends, selected per `ml_model.algorithm`:
  1. **Survival regression** (`scikit-survival.RandomSurvivalForest`) — trained on `wo_failure_record` history; inputs are current health features and time-in-service.
  2. **LSTM regression** (PyTorch) — trained on sequences of feature vectors leading up to historical failures, output head emits parameters of a log-normal RUL distribution.
- Both backends produce `(p10, p50, p90, prob_30d, prob_90d, confidence)` and write a `prognostic_assessment` row + emit `prognostic.updated` event.
- Schedule: every 15 minutes per asset with active model.
- Confidence: width of the P10–P90 interval relative to P50 (narrow = high confidence).

**Testing**:
- `Unit: RandomSurvivalForest mocked → estimator returns 3 monotonic percentiles (p10 < p50 < p90)`
- `Unit: LSTM with insufficient history (< sequence_length) → estimator returns None, logs SKIP`
- `Integration: train on synthetic dataset with known failure at 1000h → P50 estimate within ±100h at t=900h`
- `Integration: prognostic_assessment row written, prognostic.updated event emitted, both contain same payload`

#### 4.2 — Failure mode classifier

**What**: Multi-class classifier mapping current anomaly signatures to entries in the ISO 14224 failure mode library.

**Design**:
- `FailureModeClassifier` (`xgboost.XGBClassifier`) trained per `equipment_class_id`; classes are the `failure_mode.id`s associated with that class.
- Inputs: current feature vector + recent feature trends (last 24h slopes) + operating mode.
- On `anomaly.detected`: classifier produces top-3 failure modes with probabilities. The top match attaches to the `anomaly_event.failure_mode_id` (after a confidence floor of 0.4; below floor leaves it NULL).
- Cold-start: if `ml_model_assignment` has no failure-mode model for an asset's class, classifier returns None.

**Testing**:
- `Unit: known BPFO signature → top match = "bearing_outer_race_defect" with probability > 0.6`
- `Unit: confidence < 0.4 → failure_mode_id remains NULL on anomaly_event`
- `Unit: equipment_class with no model → classifier returns None`
- `Integration: replay 30-day fixture with 5 labelled failure events → top-1 accuracy ≥ 70%`

#### 4.3 — LLM narrative generator

**What**: An LLM-backed narrative generator that turns anomalies and prognostics into plain-language explanations and recommended actions.

**Design**:
- `NarrativeGenerator.generate(anomaly_event, prognostic, asset, recent_features) → str` builds a prompt and calls LiteLLM.
- System prompt template (committed to `src/pdm/ai/prompts.py`):
  ```
  You are a maintenance reliability advisor. Given sensor readings, anomalies, and prognostic
  estimates, produce a concise 2–3 sentence narrative for a maintenance technician. Use plain
  English, reference specific sensor values and trends, and end with a single recommended action.
  Do not invent values not present in the input. Do not hedge with disclaimers.
  ```
- User prompt is a structured JSON block containing asset name, equipment class, top failure_mode (if any), top 3 features with current values and 24h slopes, anomaly severity, and RUL P50.
- Response cached by `(anomaly_event.id)` for 24h to avoid re-billing.
- Profanity / hallucination guardrail: regex-strip any sentence containing a value not present in the input JSON.
- Fallback: if LLM call fails twice, emit a templated narrative built from rule-based slot filling so alerts are never blocked on LLM availability.

**Testing**:
- `Unit (mocked LiteLLM): given fixture anomaly → narrative contains the failure mode name and the recommended action verb`
- `Unit: LLM raises → fallback narrative returned, contains "recommended action:" prefix`
- `Unit: LLM returns hallucinated value not in input → guardrail strips that sentence`
- `Integration (live, marked optional): real LLM call → response < 4s, narrative ≤ 400 chars`

#### 4.4 — Transfer learning bootstrap

**What**: A workflow that takes a model trained at one site and adapts it for a new site/asset of the same equipment class with minimal local data.

**Design**:
- `TransferLearner.bootstrap(source_model_id, target_asset_id, target_feature_window_days=7)`:
  1. Loads source model artefact from S3.
  2. For autoencoder backbones: freezes encoder, retrains decoder head on 7 days of target asset features.
  3. For isolation forest: re-fits with combined source background + target features (weighted 0.7 / 0.3).
  4. Validates on a held-out day of target data: bootstrap accepted only if false-positive rate < 5%.
  5. Registers new `ml_model` row with `training_config.bootstrapped_from = source_model_id` and creates an active `ml_model_assignment`.

**Testing**:
- `Unit: autoencoder bootstrap → only decoder weights changed (encoder weight tensors byte-identical)`
- `Unit: validation FPR > 5% → bootstrap rejected, no assignment created, returns rejection reason`
- `Integration: bootstrap from site A pump to site B pump, replay site B test day → FPR < 5%`

#### 4.5 — Model training CLI and orchestration

**What**: A CLI (`pdm train`) and Celery task for training the four model classes (anomaly, RUL, failure classifier, health-weights tuner) reproducibly.

**Design**:
- `pdm train anomaly --asset-id ... --algorithm isolation_forest --window 30d --output-tag baseline-2026Q2`
- Training task: pulls features from `processed_feature` for the window, splits 80/20, fits, evaluates, uploads artefact to S3, inserts `ml_model` row (`status="validating"`), runs evaluation suite, on pass promotes to `status="active"` and creates assignment(s).
- All runs logged to MLflow-compatible tracking (or simple JSON log if MLflow disabled), with hyperparameters and metrics.
- Reproducibility: `random_state` always set; `training_config` JSON pinned per run.

**Testing**:
- `Unit: train invocation with deterministic seed → identical model artefact bytes on rerun`
- `Unit: evaluation FPR > 5% → model status stays "validating", not promoted`
- `Integration: `pdm train anomaly` against fixture data → artefact in S3, ml_model row exists, assignments created, OpenAPI `/v1/ml/models` lists the new model`

### Definition of Done
Given a 30-day fixture sensor history with a labelled fault event, the platform produces a `prognostic_assessment` with P50 RUL within ±10% of true time-to-failure at t = 90% of failure time; the anomaly is classified into the correct ISO 14224 failure mode with ≥ 0.4 probability; an LLM-generated narrative is attached and references the actual sensor values; and the model artefact and assignment are visible in the model registry.

---

## Phase 5: Alerts, Notifications, and Workflow

### Purpose
Turn detections and prognostics into actionable, routed, escalation-aware notifications that reach humans through multiple channels with delivery tracking. After this phase the platform functions as a complete loop from sensor to technician acknowledgement.

### Tasks

#### 5.1 — Alert engine

**What**: A service that turns `anomaly.detected`, `prognostic.updated`, and `health.assessed` events into `alert` rows with severity, suppression, and routing rules.

**Design**:
- `AlertEngine.handle(event)` applies a rule chain:
  1. **Deduplication** — if an open alert exists for `(asset_id, anomaly_type or rul_threshold, last 1h)`, append to existing rather than creating new.
  2. **Suppression** — if asset has an open work_order with `status IN ('in_progress','scheduled')` AND alert is below `critical` → suppress.
  3. **Maintenance window** — if current time is inside a configured `maintenance_window` for the asset → suppress.
  4. **Severity floor** — only `warning` and above become alerts (configurable).
  5. **Compose** — title from template (`"{severity}: {failure_mode_name} on {asset_name}"`), description from anomaly, narrative from Phase 4.3, recommended_action from `failure_mode.recommended_action` or LLM output.
- Writes `alert` row, emits `alert.raised` event.

**Testing**:
- `Unit: same anomaly type within 1h → second event does NOT create new alert`
- `Unit: open work_order present + warning severity → alert suppressed`
- `Unit: open work_order present + critical severity → alert raised (suppression bypassed)`
- `Unit: maintenance window active → alert suppressed regardless of severity`
- `Integration: anomaly.detected event → exactly one alert row with correctly populated narrative within 2s`

#### 5.2 — Notification dispatcher and channels

**What**: A dispatcher that routes alerts to email, SMS, web push, and webhook channels with per-tenant routing rules and delivery tracking.

**Design**:
- `Dispatcher` subscribes to `alert.raised`; for each alert it consults `notification_routing_rule` (tenant config) to determine recipients (specific user_ids or role-based "all reliability_engineer").
- Each delivery attempt creates an `alert_notification` row (`status="sent"` initially).
- Channels (`pdm.alerting.channels.*`):
  ```python
  class Channel(Protocol):
      async def send(self, alert: Alert, user: AppUser) -> ChannelResult: ...
  ```
  - **EmailChannel** — SMTP, HTML template, includes asset health link.
  - **SMSChannel** — Twilio adapter (configurable provider).
  - **PushChannel** — Web Push (VAPID); subscriptions stored in `user_push_subscription`.
  - **WebhookChannel** — POST to tenant-configured URL, HMAC-SHA256 signed with `X-PDM-Signature`.
- Delivery confirmation: email open pixel, SMS provider callback, push delivery receipt, webhook 2xx response → updates `alert_notification.delivered_at`.

**Testing**:
- `Unit: email channel render → HTML contains alert.title and a link to /assets/{id}`
- `Unit: webhook channel → POST body is valid PDMEventEnvelope, signature header verifies`
- `Unit: failed send → retry 3 times with exponential backoff, then status="failed"`
- `Integration (mocked SMTP, webhook target): alert raised → all configured channels invoked exactly once`

#### 5.3 — Escalation runner

**What**: A scheduled task that escalates unacknowledged alerts up the responsibility chain per `escalation_rule` rows.

**Design**:
- Celery beat task `escalate_unacknowledged` runs every 60s.
- For each open, unacknowledged `alert` whose `created_at + rule.escalate_after_minutes < now()`:
  - Re-dispatch via the configured channels to `rule.escalate_to_user_id` or anyone with `rule.escalate_to_role`.
  - Increment `alert.escalation_count` (added in 5.x migration).
  - If `escalation_count == 3`, switch status to `"escalated_critical"` and notify on-call (PagerDuty webhook channel).

**Testing**:
- `Unit: alert open 65 minutes, rule 60 minutes → escalation triggers once`
- `Unit: alert acknowledged 30 minutes in → no escalation`
- `Unit: 3rd escalation → status changes to "escalated_critical"`
- `Integration: time-warped to t+1h → escalation_count incremented, dispatcher called`

#### 5.4 — Alert acknowledgement and resolution API + WebSocket fan-out

**What**: REST endpoints for acknowledge/resolve, plus a WebSocket channel pushing alert lifecycle events to subscribed dashboards.

**Design**:
- `POST /v1/alerts/{id}/acknowledge` body `{notes?: str}` → sets `acknowledged_at`, `assigned_to=current_user.id`, status=`acknowledged`, emits `alert.acknowledged`.
- `POST /v1/alerts/{id}/resolve` body `{resolution_notes, is_false_positive?: bool}` → status=`resolved` or `false_positive`, emits `alert.resolved`.
- WebSocket `/ws/v1/alerts?tenant_id=...` (auth via JWT in subprotocol header). Server subscribes to Redis pub/sub channel `pdm:alerts:{tenant_id}`; alert engine publishes envelopes; the WS pushes them as JSON frames.
- Backwards-compatible REST polling `GET /v1/alerts?status=open&since=...` for clients that can't WebSocket.

**Testing**:
- `Unit: acknowledge endpoint → status updated, audit_log row written, alert.acknowledged event emitted`
- `Unit: WebSocket subscribed → receives published alert within 100ms`
- `Unit: WS without valid JWT → 1008 close code`
- `Integration: open dashboard WS, raise an anomaly → alert frame received < 2s end-to-end`

### Definition of Done
A synthetic anomaly triggers an alert that is dispatched via email and webhook, appears live on a connected dashboard WS within 2 seconds, escalates if not acknowledged in the configured window, and is resolvable via REST with status correctly reflected in subsequent `GET /v1/alerts` calls.

---

## Phase 6: REST API, OpenAPI, MCP Server, and SDKs

### Purpose
Codify and publish the platform's developer surface. After this phase, third parties can integrate against a documented OpenAPI 3.1 spec, AI agents can query the platform via MCP, and SDK users get typed clients in Python and JavaScript.

### Tasks

#### 6.1 — Read APIs (assets, sensors, readings, alerts, prognostics)

**What**: The query side of the REST API with consistent pagination, filtering, and tenant isolation.

**Design**:
- All endpoints under `/v1/`; tenant inferred from JWT `tenant_id` claim and bound via SQLAlchemy session `SET LOCAL pdm.tenant_id`.
- Pagination: cursor-based, RFC 8288 `Link` header (`rel="next"`, `rel="prev"`).
- Endpoints (subset):
  ```
  GET /v1/assets?site_id=&criticality=&status=&page_size=
  GET /v1/assets/{id}
  GET /v1/assets/{id}/health?from=&to=&granularity=raw|1m|1h|1d
  GET /v1/assets/{id}/sensors
  GET /v1/sensors/{id}/readings?from=&to=&granularity=
  GET /v1/alerts?status=&severity=&asset_id=&from=&to=
  GET /v1/alerts/{id}
  GET /v1/prognostics?asset_id=&active=true
  GET /v1/work-orders?status=&asset_id=
  ```
- `granularity=` reads from the appropriate continuous aggregate (`sensor_reading_1m`, `_1h`, `_1d`) — order of magnitude faster than scanning raw.
- All responses are Pydantic-typed → reused for OpenAPI generation.

**Testing**:
- `Unit: GET /v1/assets pagination → 2 pages of 50, Link header next/prev correct`
- `Unit: GET /v1/sensors/{id}/readings?granularity=1h → query hits sensor_reading_1h continuous aggregate (EXPLAIN check)`
- `Unit: cross-tenant access (token tenant A, asset id of tenant B) → 404 (not 403, to avoid existence leakage)`
- `Integration: full GET tour against seeded demo plant → every endpoint returns a 2xx with non-empty body`

#### 6.2 — Write APIs (alerts state, work orders, model assignments, configuration)

**What**: The mutation side of the API: acknowledging alerts, creating/updating work orders, assigning models, and managing data sources / CMMS integrations.

**Design**:
- All mutations are idempotent where possible: `POST /v1/work-orders` accepts an optional `Idempotency-Key` header (RFC draft); a key seen within 24h returns the original response.
- RFC 7807 problem-details for errors:
  ```json
  {"type": "https://pdm.example.com/errors/asset-not-found", "title": "Asset not found",
   "status": 404, "detail": "No asset with id X in tenant Y", "asset_id": "X"}
  ```
- Endpoints (subset):
  ```
  POST /v1/work-orders
  PATCH /v1/work-orders/{id}
  POST /v1/alerts/{id}/acknowledge
  POST /v1/alerts/{id}/resolve
  POST /v1/assets/{id}/model-assignments
  POST /v1/integrations/data-sources
  POST /v1/integrations/cmms
  ```

**Testing**:
- `Unit: POST /v1/work-orders → 201, returned body matches subsequent GET`
- `Unit: same Idempotency-Key replayed → 200 with original response, no new row`
- `Unit: PATCH with invalid status transition (resolved → in_progress) → 409, problem-details body`
- `Integration: write an alert resolution → audit_log row recorded with old/new values`

#### 6.3 — OpenAPI 3.1 specification publication

**What**: Publish a valid, navigable OpenAPI 3.1 specification at `/openapi.json` and an interactive Swagger UI / Redoc.

**Design**:
- FastAPI's built-in `openapi.json` augmented with: server URLs, security schemes (OAuth2, Bearer), tags grouping (Assets, Sensors, Alerts, Prognostics, WorkOrders, Integrations, ML, MCP).
- `docs/api/` published via Redoc static build in CI on every release tag.
- Spec validated in CI with `openapi-spec-validator` and `spectral lint`.
- Schemas re-export `PDMEventEnvelope` and the canonical JSON Schema from Phase 1.3 as OpenAPI components.

**Testing**:
- `Unit: openapi-spec-validator on generated openapi.json → no errors`
- `Unit: spectral with rules openapi-rules.yaml → 0 errors, ≤ 5 warnings`
- `Unit: every documented response example validates against its response schema`
- `Integration: openapi-generator-cli generate -i openapi.json -g python → SDK builds, no warnings about missing types`

#### 6.4 — Python and JavaScript SDKs

**What**: Auto-generated typed SDKs in Python and TypeScript with hand-written ergonomic helpers on top.

**Design**:
- Generation: `openapi-python-client` for Python, `openapi-typescript-codegen` for TS, run in CI on tag.
- Hand-written `pdm_client.helpers`:
  ```python
  class PDMClient:
      async def stream_alerts(self, **filters) -> AsyncIterator[Alert]: ...
      async def upload_csv(self, sensor_tag: str, file: Path) -> JobStatus: ...
      async def wait_for_alert_resolution(self, alert_id: UUID, timeout=300) -> Alert: ...
  ```
- Both SDKs published to PyPI / npm under MIT licence on each tagged release.

**Testing**:
- `Unit: Python SDK against responses VCR cassettes → all helper methods return correct types`
- `Unit: JS SDK Jest tests against MSW mocks → CRUD lifecycle test passes`
- `Integration (smoke): pip install pdm-client + python -m pdm_client.examples.list_alerts → exits 0 against running stack`

#### 6.5 — MCP server

**What**: A Model Context Protocol server exposing predictive-maintenance tools to AI agents — the differentiator called out in `standards.md`.

**Design**:
- `pdm.mcp.server` boots an MCP server (stdio + SSE transports) using the `mcp` Python SDK.
- Tools exposed:
  ```python
  @server.tool()
  async def get_asset_health(asset_id: str) -> AssetHealthResponse: ...

  @server.tool()
  async def list_active_alerts(severity: str | None = None, limit: int = 50) -> list[AlertSummary]: ...

  @server.tool()
  async def get_remaining_useful_life(asset_id: str) -> RULResponse: ...

  @server.tool()
  async def create_work_order(asset_id: str, failure_mode_code: str, urgency: str, summary: str) -> WorkOrderResponse: ...

  @server.tool()
  async def search_failure_modes(equipment_class_code: str, query: str | None = None) -> list[FailureMode]: ...
  ```
- Auth: MCP client passes a service-account JWT in the connection params; same RLS tenant binding as REST.
- Distributed as `pdm-mcp` console script in the Python SDK package.

**Testing**:
- `Unit: each tool invoked via MCP test client → returns expected Pydantic-typed result`
- `Unit: tool call with missing/invalid JWT → connection rejected`
- `Integration: register MCP server with a Claude Desktop config and ask "what's the health of pump-01?" → tool called, response narrated`

### Definition of Done
The `/openapi.json` validates, both SDKs are pip/npm-installable from a clean machine and pass smoke tests, the MCP server connects from a reference MCP client and successfully invokes all five tools, and the documented OpenAPI tags cover 100% of routes.

---

## Phase 7: CMMS/EAM and Historian Integrations

### Purpose
Connect the platform's outputs to the systems where maintenance work actually happens (SAP PM, IBM Maximo, MaintainX, Limble) and to the historian systems where additional data lives (AVEVA PI). After this phase the platform is operationally useful in real maintenance organisations, not just a dashboard.

### Tasks

#### 7.1 — CMMS adapter protocol and base infrastructure

**What**: Define a uniform `CMMSAdapter` protocol so different CMMS systems can be added without touching the core platform.

**Design**:
```python
class CMMSAdapter(Protocol):
    cmms_type: ClassVar[str]
    async def create_work_order(self, wo: WorkOrderCreate, integration: CMMSIntegration) -> str: ...
    async def update_work_order(self, external_id: str, patch: WorkOrderPatch, integration: CMMSIntegration) -> None: ...
    async def get_work_order(self, external_id: str, integration: CMMSIntegration) -> WorkOrderView: ...
    async def list_assets(self, integration: CMMSIntegration, since: datetime | None = None) -> AsyncIterator[ExternalAsset]: ...
    async def list_failure_codes(self, integration: CMMSIntegration) -> list[ExternalFailureCode]: ...
```
Registered via entry-points so third parties can ship adapters as separate packages.
Field mapping per `cmms_integration.field_mapping` JSON allows site-specific renaming.

**Testing**:
- `Unit: adapter registry lookup by cmms_type → correct class returned`
- `Unit: missing required field after mapping → MappingError with field path`

#### 7.2 — SAP PM adapter

**What**: Adapter for SAP S/4HANA Asset Performance Management REST APIs.

**Design**:
- Uses SAP BTP OAuth 2.0 client credentials flow (Authlib).
- Mappings (PDM → SAP):
  - `WorkOrder.title` → `MaintOrderTextShort`
  - `WorkOrder.wo_type` → `MaintActivityType` (configurable)
  - `failure_mode.iso_14224_ref` → `Coding` / `CodeGroup`
- Endpoints (from `standards.md`):
  - `POST https://{host}/sap/opu/odata/sap/API_MAINTENANCEORDER/MaintenanceOrder` for create
  - `GET .../MaintenanceOrder('{id}')` for read
- Bidirectional sync: outbound on `work_order.created`/`updated`; inbound via 5-minute poll for status changes.

**Testing**:
- `Unit (mocked SAP responses): create_work_order → external_id captured, work_order.source="sap_pm"`
- `Unit: SAP returns 429 → retry with `Retry-After` header respected`
- `Integration (real SAP sandbox, marked optional): full create→update→close roundtrip succeeds`

#### 7.3 — IBM Maximo adapter

**What**: Adapter for IBM Maximo Manage REST API.

**Design**:
- Auth: API key in `apikey` header or OAuth 2.0.
- Maximo uses MBO (Maximo Business Object) names: `WORKORDER`, `ASSET`, `LOCATIONS`.
- Endpoints: `POST /maxrest/rest/mbo/workorder` for create.
- Special: Maximo's optimistic locking via `_rowstamp`; adapter caches and includes on PATCH.

**Testing**:
- `Unit (mocked): create work order → MBO payload contains required attributes (SITEID, ORGID, WONUM)`
- `Unit: _rowstamp mismatch on update → ConflictError raised, surfaced as 409 in API`

#### 7.4 — MaintainX, Limble, and Generic REST adapter

**What**: Three additional CMMS adapters covering the SMB market (Limble, MaintainX) and a generic REST adapter for everything else.

**Design**:
- `MaintainXAdapter` uses MaintainX REST v1 (`api.getmaintainx.com/v1/workorders`).
- `LimbleAdapter` uses Limble REST v2 (`api.limblecmms.com/v2/`).
- `GenericRESTAdapter` is fully configurable from `cmms_integration.field_mapping` + endpoint templates:
  ```yaml
  endpoints:
    create_wo:
      method: POST
      url_template: "{base_url}/work-orders"
      payload_template:
        title: "{{ wo.title }}"
        asset_external_id: "{{ wo.asset.external_id }}"
        priority: "{{ wo.priority }}"
      response_id_path: "$.data.id"
  ```
  Templates rendered with Jinja2; JSONPath extraction for response IDs.

**Testing**:
- `Unit: MaintainX adapter → correct API path and headers, response parsed`
- `Unit: GenericREST adapter with template fixtures → request body matches recorded fixture`
- `Integration: round-trip against `httpretty`-mocked endpoints → end-to-end success for each adapter`

#### 7.5 — AVEVA PI / OSIsoft historian connector

**What**: Read-side connector for AVEVA PI Web API to import historical PI Point data and to subscribe to live PI Point updates.

**Design**:
- `AVEVAPIConnector` authenticates with Kerberos (on-prem) or OAuth 2.0 (AVEVA Data Hub).
- Bulk historical: `GET /piwebapi/streamsets/{webId}/value` for snapshot, `recorded` for window queries.
- Live: PI Web API does not expose websockets; connector long-polls `/streamsets/{webId}/updates` with continuation tokens.
- Mapping: each PI Point maps to a `sensor` row (created on first sync if absent); values flow through the same Kafka topics as live ingest so downstream pipelines are unaware of the source.

**Testing**:
- `Unit: PI Web API mock returns historic batch → 1000 sensor_reading rows inserted in order`
- `Unit: 401 from PI server → connector logs auth-failure, raises ConfigurationError`
- `Integration (mocked): full plant-walk import → asset hierarchy created from PI AF, sensors mapped, recent values landed`

### Definition of Done
At least one CMMS adapter (MaintainX or Generic REST) can be exercised end-to-end against a live sandbox, creating a work order from an alert and reflecting status changes back. The SAP and Maximo adapters pass their unit/mocked-integration suites. The AVEVA PI connector can import a fixture-sized history and produce identical analytics output to a native MQTT import.

---

## Phase 8: Web UI — Dashboards, Asset Pages, Alerts, Mobile PWA

### Purpose
Deliver the UI surface that the personas in the README (plant maintenance managers, reliability engineers, planners, technicians) actually use day-to-day. After this phase the platform is operable end-to-end by a non-engineer.

### Tasks

#### 8.1 — App shell, auth, and tenant context

**What**: Next.js 15 App Router shell with authentication, role-based navigation, and tenant context.

**Design**:
- NextAuth.js v5 with OIDC provider (configurable IdP) + credentials fallback.
- Server actions resolve current tenant + role; layout reads from session.
- Layout: left nav (Dashboard, Assets, Alerts, Work Orders, Models, Integrations, Admin), top bar (tenant switcher, user menu), main content area.
- shadcn/ui primitives for consistency.

**Testing**:
- `Unit: rendering `<TenantSwitcher>` with two tenants → both appear, selection updates session`
- `Playwright e2e: login → land on /dashboard, nav items visible per role`
- `Playwright e2e: technician role → no /admin link`

#### 8.2 — Fleet health triage dashboard

**What**: A site-level dashboard ranking assets by health score with map and list views (matching IBM Maximo's UX pattern but better).

**Design**:
- Top widgets: open alerts by severity (bar), assets by status (donut), MTBF trend (line).
- Map view: asset markers coloured by status; uses `react-leaflet`.
- List view: table of assets sorted by health score asc, columns: tag, name, site, health, status, RUL (P50), last alert. Virtualised (`@tanstack/react-virtual`) for large fleets.
- Drill-down: click asset → `/assets/{id}`.
- Data via `/v1/assets?site_id=&granularity=current` (uses latest `health_assessment` row).

**Testing**:
- `Unit: dashboard with 0 assets → empty state, "No assets yet, configure a data source" CTA`
- `Unit: 5000-asset list → no jank, virtualised rows`
- `Playwright e2e: filter by site dropdown → query string updates, list filtered, browser back restores`

#### 8.3 — Asset detail page (health timeline, sensors, alerts, work orders)

**What**: Per-asset page with sensor charts, health score timeline, active alerts, prognostics, and work order history.

**Design**:
- Tabs: Overview, Sensors, Health, Alerts, Prognostics, Work Orders.
- Overview: identification card, current health score gauge, RUL P10/P50/P90 fan chart, recent alerts list (top 5).
- Sensors: select sensor → time range picker (1h/24h/7d/30d/custom) → line chart from `/v1/sensors/{id}/readings?granularity=`. Overlay anomaly markers and maintenance events.
- Health: health-over-time chart with status bands shaded.
- Prognostics: RUL fan chart over time; current top failure modes with confidence bars.
- Work orders: table with status filters; "Create WO" button drops a pre-filled form from current top failure mode.

**Testing**:
- `Unit: sensor chart with anomaly overlay → marker positions match anomaly_event.detected_at`
- `Unit: RUL fan chart → P10/P50/P90 bands correctly stacked`
- `Playwright e2e: load asset page, switch tabs, change time range → no errors, expected XHRs fired`

#### 8.4 — Alert queue and resolution flow

**What**: A real-time alert queue with severity tiers, assignment, acknowledgement, and resolution flows.

**Design**:
- WS subscription from Phase 5.4 keeps the queue live.
- Filters: severity, status, assigned-to-me, site, asset class.
- Row actions: acknowledge (claims), resolve (modal with notes and is_false_positive checkbox), assign-to.
- Detail drawer: full anomaly context, narrative, top failure mode, recommended action, sensor mini-chart for the last hour.

**Testing**:
- `Unit: alert row acknowledge button → optimistic UI update, API call, success toast`
- `Unit: WS reconnect after network drop → backlog of missed events fetched via REST since last-seen cursor`
- `Playwright e2e: trigger anomaly via test endpoint → row appears live within 3s`

#### 8.5 — Technician mobile PWA

**What**: Installable PWA targeting mobile devices with push-notification alert receipt and quick acknowledge/resolve.

**Design**:
- `manifest.webmanifest` + service worker (Workbox) for offline shell and push.
- Routes (under `/technician`): `Alerts`, `Asset Lookup`, `My WOs`.
- Web Push: VAPID key from server; subscription saved to `user_push_subscription`; channel from 5.2 delivers.
- Acknowledge flow: tap notification → opens deep link to alert detail → one-tap acknowledge.
- Asset lookup: scan QR code with `getUserMedia` + `@zxing/library` → asset_tag → asset page.

**Testing**:
- `Unit: service worker registration → success in jsdom test`
- `Unit: push event handler → notification displayed with alert title`
- `Playwright e2e (mobile viewport): install prompt visible, alert push received and acknowledged in 3 taps`

#### 8.6 — Integrations admin (data sources, CMMS, models)

**What**: Admin pages for adding data sources, CMMS integrations, and viewing/managing model assignments.

**Design**:
- `/admin/data-sources`: table + "Add" wizard with per-type forms (OPC UA, MQTT, Modbus, AVEVA PI). Test-connection button calls `POST /v1/integrations/data-sources/{id}/test`.
- `/admin/cmms`: similar wizard per cmms_type from Phase 7. Field-mapping editor with live preview against sample work-order JSON.
- `/admin/models`: list of `ml_model` rows with metrics; "Assign" button maps a model to an asset/equipment class.

**Testing**:
- `Unit: OPC UA wizard form → required-field validation, valid endpoint URL`
- `Unit: CMMS test-connection failure → error displayed inline with adapter's error.detail`
- `Playwright e2e: add MaintainX integration → form submit → integration appears in list with status "connected"`

### Definition of Done
A new user can log in, see a populated dashboard, drill into an asset, observe alerts arriving live, acknowledge one from desktop, install the PWA on a phone, receive a push notification for the next alert, and acknowledge it from the lock screen.

---

## Phase 9: Scheduling Optimisation, Spare Parts, and Acoustic Analysis

### Purpose
Deliver the differentiating "underserved" features identified in `features.md`: dynamic maintenance scheduling, spare-parts-aware planning, and FFT-based bearing acoustic/ultrasonic analysis. These are the features that move the platform from "anomaly detector" to "operations decision system."

### Tasks

#### 9.1 — Maintenance scheduling optimiser

**What**: A scheduling engine that proposes maintenance windows balancing predicted failure risk, production plan, technician capacity, and parts availability.

**Design**:
- Modelled as a mixed-integer programme (`pyomo` + CBC solver, open-source) over a 14-day horizon:
  - Decision vars: `x[wo, hour] ∈ {0,1}` — whether WO starts in that hour.
  - Objective: minimise (expected_failure_cost − scheduled_cost). Failure cost from `failure_mode.failure_consequence` × `prognostic.failure_probability_in_window`.
  - Constraints: each WO scheduled exactly once; technician capacity per shift; production blackout windows; required spare parts must be available by start time.
- Re-runs nightly on Celery beat; produces a `proposed_schedule` row per tenant; planners can accept/edit in UI.

**Testing**:
- `Unit: trivial problem (2 WOs, 1 technician) → solver returns feasible schedule, both scheduled, no overlap`
- `Unit: infeasible (3 WOs, all need same hour, 1 tech) → solver returns best-effort with deferred WOs flagged`
- `Integration: 50-WO synthetic problem → completes < 30s, no constraint violations`

#### 9.2 — Spare parts integration

**What**: A spare-parts module tracking parts inventory, lead times, and required-by dates derived from RUL estimates.

**Design**:
- New tables: `part` (catalog), `inventory_balance` (per site), `failure_mode_part` (M:N — which parts a repair needs).
- `PartsAvailabilityChecker.check(work_order) → AvailabilityResult` looks up required parts from `failure_mode_part`, checks `inventory_balance`, and computes earliest available date considering lead time.
- Result fed to 9.1 optimiser as constraint.
- Optional connector: import inventory from ERP via configurable REST/CSV (similar pattern to CMMS adapter).

**Testing**:
- `Unit: WO with all parts in stock → available_date = today, all_in_stock = true`
- `Unit: missing part, lead time 7 days → available_date = today + 7d, on_order = false`
- `Unit: scheduler with parts constraint → no WO scheduled before parts available_date`

#### 9.3 — Acoustic / ultrasonic FFT analysis

**What**: Extended feature extraction for acoustic and ultrasonic sensors (≥ 20kHz sample rates) including bearing defect frequency identification.

**Design**:
- `AcousticFeatureExtractor` adds: spectral envelope, demodulated envelope spectrum (Hilbert), and matched-filter scores against the bearing geometry defect frequencies (BPFO, BPFI, BSF, FTF, given bearing inner/outer diameter, ball count, contact angle from `asset_component.design_spec`).
- New `FeatureDefinition` rows: `envelope_bpfo_amplitude`, `envelope_bpfi_amplitude`, etc.
- Sample rate detection from `sensor.sampling_rate_hz`; falls back to statistical features if below 5kHz.

**Testing**:
- `Unit: synthetic signal with BPFO impulse train → envelope BPFO amplitude > 5× baseline`
- `Unit: missing bearing geometry → feature returns None, WARN logged with sensor_id`
- `Integration: replay 1 hour of recorded bearing failure (open-access dataset) → envelope features detect the defect at correct frequency`

### Definition of Done
The scheduler produces a feasible proposed schedule for the demo plant balancing real RUL estimates and a synthetic parts inventory; the parts checker correctly blocks at-risk WOs; the acoustic analyser detects a known bearing defect in a public benchmark dataset.

---

## Phase 10: Security, Audit, Hardening, and Compliance

### Purpose
Bring the platform up to the security and compliance posture that asset-intensive industries (oil and gas, utilities, nuclear) require for procurement — IEC 62443 alignment, NIST CSF mapping, NERC CIP-friendly auditability, and GDPR data-subject controls.

### Tasks

#### 10.1 — Authentication, authorisation, and RBAC hardening

**What**: Production-grade auth: OIDC federation, fine-grained RBAC, MFA, service accounts with scoped tokens.

**Design**:
- OIDC providers configurable per tenant (Azure AD, Okta, Keycloak); JWT verified via JWKS.
- RBAC matrix expanded:
  - `admin` — all actions in tenant
  - `reliability_engineer` — assets, sensors, models, alerts read/write
  - `planner` — work orders read/write, alerts read
  - `technician` — alerts read/ack/resolve, work orders read/update (assigned only)
  - `viewer` — read-only
- Per-resource policy checks via `pdm.auth.policies.can(user, action, resource)`.
- MFA: TOTP enrolment in user settings; enforced for `admin` and `reliability_engineer` roles.
- Service accounts: long-lived JWTs with explicit scopes (e.g., `scope="alerts:read alerts:ack"`).

**Testing**:
- `Unit: planner tries to delete an asset → forbidden, audit_log entry with denied action`
- `Unit: JWT with expired exp → 401`
- `Unit: MFA-required role without TOTP enrolled → login flow forces enrolment`
- `Integration: OIDC login against Keycloak fixture → user provisioned with correct role from claim`

#### 10.2 — Full audit trail and tamper-evident log

**What**: Every state mutation produces an `audit_log` row; the audit log is tamper-evident via per-tenant Merkle chain.

**Design**:
- SQLAlchemy event listener on `before_flush` captures the diff of every tracked entity and inserts `audit_log(entity_type, entity_id, action, old_values, new_values, ip_address, user_id)`.
- Each audit row also stores `prev_hash` and `row_hash = sha256(prev_hash || canonicalise(row))`. Periodic Celery task verifies the chain and emits an anomaly alert if broken.
- Audit export: `GET /v1/audit?entity_type=&from=&to=` (admin-only, paginated, exports CSV/JSONL).

**Testing**:
- `Unit: update an alert → audit_log row written with changed_fields containing only modified columns`
- `Unit: tampered audit row → chain verifier detects mismatch, alert raised`
- `Integration: complete lifecycle (create asset → update → delete) → 3 audit rows with consistent chain`

#### 10.3 — Secrets management, network hardening, IEC 62443 alignment

**What**: Vault-backed secret storage for CMMS/PLC/LLM credentials, TLS everywhere, IEC 62443 security-zone modelling.

**Design**:
- HashiCorp Vault integration: `cmms_integration` and `data_source` rows store a `vault_path` instead of inline credentials; `pdm.secrets.get(path)` cached for 5min with hot rotation.
- Mutual TLS: API ↔ ingestor uses mTLS by default in `docker-compose.prod.yml`.
- `network_zone` table per `data-model-suggestion-1.md` Standards Alignment row for IEC 62443; `data_source.network_zone_id` declares which zone a source lives in; alerts crossing untrusted-zone boundaries flagged.
- TLS 1.2+ enforced on all listening ports; HSTS header on web; `tls.min_version="1.2"` in OPC UA/MQTT clients.

**Testing**:
- `Unit: Vault unavailable → graceful fallback to env vars in dev, hard fail in prod`
- `Unit: credential rotation → next get() returns new value within 5min`
- `Unit: HTTP request to api → 301 to HTTPS, HSTS header present on HTTPS response`

#### 10.4 — GDPR controls and tenant data export/erasure

**What**: Data-subject rights (right to erasure, right to portability) implemented for any personal data: technician work records, user identities.

**Design**:
- `POST /v1/admin/users/{id}/erase` pseudonymises the user (`email := f"erased-{uuid}@invalid"`, `display_name := "[erased]"`) but preserves work-history references for engineering integrity (rationale documented in user-facing privacy notice).
- `POST /v1/admin/tenants/{slug}/export` produces a JSONL bundle of all tenant data, uploaded to a signed S3 URL, valid 72h.
- Per-tenant data-residency labels (`tenant.data_region`) gate which storage buckets and LLM regions may be used (e.g., EU-only).

**Testing**:
- `Unit: erase user → email/display_name pseudonymised, work_order.assigned_to FK still valid`
- `Unit: tenant export → bundle contains all FK-reachable rows for that tenant, no cross-tenant leakage`
- `Unit: tenant data_region=EU → LLM client routes to EU LiteLLM endpoint`

#### 10.5 — Rate limiting, abuse protection, and Vercel-grade firewalling for ingest

**What**: Rate limits on public surfaces, anti-replay on signed webhooks, and back-pressure controls on ingest endpoints.

**Design**:
- `slowapi` + Redis: per-token rate limits (e.g., 60/min default, 600/min for ingest tokens).
- Webhook signing: HMAC-SHA256 with replay protection via `X-PDM-Timestamp` (must be within 5 minutes).
- Ingest endpoints (`/v1/ingest/*`) apply Kafka-producer-level back-pressure: 503 with `Retry-After` when topic lag exceeds threshold.

**Testing**:
- `Unit: 61st request in a minute → 429, Retry-After header set`
- `Unit: replayed webhook with stale timestamp → 401, no event produced`
- `Unit: Kafka lag > threshold → ingest endpoint returns 503`

### Definition of Done
A penetration test checklist (subset of OWASP ASVS Level 2) passes; audit-chain verification confirms no tampering across 24h of synthetic activity; a tenant erase-and-export cycle is demonstrably complete and isolated.

---

## Phase 11: Observability, Operations, and Edge Inference

### Purpose
Make the platform operable and deployable in the field — including edge deployments for latency-sensitive sites called out in the README.

### Tasks

#### 11.1 — End-to-end OpenTelemetry instrumentation

**What**: Traces, metrics, and logs flowing through OTel across api, ingestor, workers, and pipelines, exported to Grafana stack.

**Design**:
- Auto-instrumentation: `opentelemetry-instrumentation-fastapi`, `-sqlalchemy`, `-celery`, `-aiokafka`.
- Custom spans for pipeline stages: `feature_extraction.compute`, `anomaly.detect`, `rul.predict`, `alert.dispatch`. Each tagged with `asset_id`, `model_version`, `tenant_id`.
- Metrics: `pdm_sensor_readings_total{sensor_id}`, `pdm_anomaly_events_total{severity}`, `pdm_alert_dispatch_seconds_bucket`, `pdm_kafka_consumer_lag{group}`, `pdm_ml_inference_seconds`.
- Logs: structured JSON via structlog, OTel log handler attaches trace_id.

**Testing**:
- `Unit: pipeline run → spans produced with correct attributes (Jaeger snapshot test)`
- `Integration: produce 100 sensor readings → metrics counters increment by 100, Prometheus scrape returns expected values`

#### 11.2 — Health endpoints, readiness checks, and operational runbooks

**What**: Liveness/readiness endpoints, health summary for every dependency, and Markdown runbooks for common incidents.

**Design**:
- `GET /healthz` (liveness) — always 200 if process alive.
- `GET /readyz` (readiness) — checks DB connectivity, Kafka broker connectivity, Redis ping, returns per-dependency status with 503 if any required dep is down.
- `GET /v1/admin/system/health` — admin-only deep status: ingest lag, worker queue depth, oldest unprocessed event, last successful CMMS sync per integration.
- Runbooks in `docs/runbooks/`: `kafka-consumer-lag.md`, `cmms-sync-failure.md`, `model-inference-degraded.md`.

**Testing**:
- `Unit: DB down → /readyz returns 503 with `{"database": "unreachable"}` in body`
- `Unit: all green → /readyz returns 200`
- `Unit: every runbook MD file → contains "Symptoms", "Diagnosis", "Resolution" sections (lint)`

#### 11.3 — Edge inference agent

**What**: A lightweight agent that runs the anomaly model locally at the plant edge, with cloud sync of detections.

**Design**:
- `pdm-edge` Docker image (~150 MB): includes only ingest + feature extraction + anomaly detection (no DB, no UI).
- Models pulled from the cloud platform on startup; checkpointed locally.
- Detected anomalies pushed back to cloud via the same `/v1/ingest/events` endpoint (write-only API token).
- Sync mode: when cloud is unreachable, events buffered to local SQLite WAL up to 7 days; flushed on reconnect.

**Testing**:
- `Unit: edge agent boots with empty model cache → pulls model, persists, ready`
- `Unit: cloud unreachable for 1 hour → events buffered, none dropped, all flushed on reconnect`
- `Integration: produce edge anomalies → corresponding alert appears in cloud platform within 30s of reconnect`

#### 11.4 — Backup, restore, and disaster recovery

**What**: Automated backup of PostgreSQL (including TimescaleDB chunks) and MinIO, with documented restore procedures.

**Design**:
- Cron task: `pg_dump --format=custom` daily; TimescaleDB native `pg_dump` handles hypertables. MinIO bucket replicated to cold S3 storage daily.
- Backup retention: 7 daily, 4 weekly, 12 monthly.
- Restore CLI: `pdm restore --from s3://backups/2026-05-28.dump --target staging` recreates a full environment.

**Testing**:
- `Integration: backup → drop database → restore → all tables and hypertable chunks present, row counts match pre-drop`
- `Integration: timed restore drill → recovery completes within RTO of 30 minutes for a 100GB dataset`

### Definition of Done
A Grafana dashboard shows all four key SRE signals (latency, traffic, errors, saturation) for every service; an intentional service kill triggers expected alerts and the runbook recovers it; an edge agent runs offline for 1 hour and reconciles cleanly.

---

## Phase 12: Documentation, Release Engineering, and Distribution

### Purpose
Make the platform installable and adoptable by external operators without hand-holding — a precondition for the "SMB-accessible open-source" positioning in the README.

### Tasks

#### 12.1 — Documentation site

**What**: A Docusaurus-based documentation site covering quickstart, deployment, API reference, integrations, model training, and operations.

**Design**:
- `docs/` folder served by Docusaurus, deployed via GitHub Pages on each tag.
- Sections: Quickstart, Concepts (ISO 13374 walkthrough, OPC UA explained), How-to (add OPC UA source, train anomaly model, integrate Maximo), Reference (OpenAPI, MCP, CLI), Operations (deploy, backup, scale), Contributing.
- Quickstart promises: `docker compose up` → seeded demo plant → first anomaly within 10 minutes.

**Testing**:
- `Unit: every internal link in docs resolves (linkchecker in CI)`
- `Integration: quickstart followed by a fresh dev → demo plant loaded, anomaly visible within 10 min wallclock`

#### 12.2 — Helm chart and Terraform modules

**What**: Production deployment artefacts for Kubernetes (Helm chart) and AWS bootstrap (Terraform module).

**Design**:
- Helm chart `deploy/helm/pdm-platform/` with sub-charts/values for: API replicas, ingestor replicas, workers, Postgres (or external connection string), Redis, Kafka, MinIO, ingress.
- Terraform module bootstraps RDS Postgres (with TimescaleDB extension via `pg_extension`), MSK, S3, IAM roles, and outputs `kubeconfig` + Helm values file.
- Both pinned versions tested in CI against `kind` (Kubernetes) and `localstack` (AWS).

**Testing**:
- `Unit: helm template → all manifests valid against kubeconform`
- `Integration (kind cluster): helm install → all pods Running within 5min, API reachable`
- `Integration (localstack): terraform apply → RDS endpoint created, helm values generated`

#### 12.3 — Release pipeline and versioning

**What**: Semantic-versioned releases with signed Docker images, SBOMs, GitHub releases, PyPI/npm SDK publication, and Helm chart releases.

**Design**:
- Conventional commits drive `release-please` automation.
- On tag: build multi-arch Docker images (`linux/amd64`, `linux/arm64`), sign with cosign, generate SBOM with syft, publish to GHCR, publish SDKs to PyPI/npm, publish Helm chart to GitHub Pages.
- Release notes auto-generated from commit history; include "breaking changes" and "data-model migrations" sections.

**Testing**:
- `Unit: release-please dry-run on commit history → correct semver bump`
- `Integration: full release pipeline against a test tag → all artefacts published, signatures verify`

#### 12.4 — Reference demo plant and benchmark dataset

**What**: A canonical demo plant configuration plus a public benchmark dataset for evaluating model performance.

**Design**:
- `seeds/demo_plant.yaml` describes a 25-asset refinery slice with hierarchies, sensors, baseline thresholds.
- Benchmark dataset: published `bench/refinery-2026.parquet` with 30 days of synthetic sensor data, labelled failure events, and an evaluation harness (`pdm bench evaluate --dataset ...`).
- Evaluation harness reports: precision/recall/F1 per failure mode, average lead time before failure, false-positive rate per asset-day. Comparable across releases.

**Testing**:
- `Unit: bench harness on shipped baseline model → reproduces published metrics within ±2%`
- `Integration: load demo_plant.yaml into fresh stack → 25 assets registered, sensors active, dashboard non-empty`

### Definition of Done
A new operator can follow the quickstart and reach a working installation in under 30 minutes; the Helm chart deploys to a fresh `kind` cluster in CI; a tagged release publishes Docker images, SDKs, and Helm chart automatically; the benchmark suite runs and reports comparable numbers across releases.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Canonical Schemas              [required by all]
   │
Phase 2: Sensor Ingestion Pipeline                   [requires 1]
   │
Phase 3: Feature Extraction, Anomaly, Health         [requires 2]
   │
Phase 4: Prognostics, Failure Classification, LLM    [requires 3]
   │
   ├── Phase 5: Alerts, Notifications, Workflow      [requires 4]
   │     │
   │     └── Phase 7: CMMS/EAM and Historian Integrations  [requires 5; can start CMMS adapters in parallel after 5.1]
   │
   ├── Phase 6: REST API, OpenAPI, MCP, SDKs         [requires 4; can parallel with 5]
   │
   └── Phase 8: Web UI                                [requires 5, 6; UI shell + dashboards can start once 6.1 is stable]

Phase 9: Scheduling, Spare Parts, Acoustic           [requires 4 (RUL), 5 (alerts); parts can start after 7]

Phase 10: Security, Audit, Hardening                 [requires 6 (API surface), runs alongside 8/9]

Phase 11: Observability, Edge, DR                    [requires 2 (ingest), 6 (API); edge agent needs 3]

Phase 12: Documentation, Release, Distribution       [continuous; required to ship; finalised after 11]
```

**Parallelism opportunities:**
- After Phase 4 completes, Phases 5 and 6 can be developed concurrently by separate streams.
- Phase 7 CMMS adapters (7.2, 7.3, 7.4) can be developed in parallel once 7.1 protocol is set.
- Phase 8 UI work can begin as soon as Phase 6.1 (read APIs) is stable, even before 6.5 (MCP).
- Phase 10 security hardening can run alongside Phases 8/9 since most additions are crosscutting.
- Phase 11 observability can begin instrumenting earlier phases as those services come online.
- Phase 12 documentation should be written incrementally as each phase lands.

---

## Definition of Done (per phase)

Every phase is considered complete only when **all** of the following are true:

1. All tasks under the phase are implemented and merged.
2. All unit tests for the phase pass under `pytest -q` and `pnpm test`.
3. All mocked-integration tests pass.
4. Real-dependency integration tests marked optional pass when run manually against a configured environment.
5. `ruff check` and `ruff format --check` produce zero issues.
6. `mypy --strict src/pdm/` produces zero errors.
7. `pnpm typecheck` (frontend) produces zero errors.
8. `docker compose build` succeeds for every Dockerfile; `docker compose up -d` followed by healthcheck wait passes.
9. The feature works end-to-end through the UI (or CLI/API for non-UI phases) against the seeded demo plant.
10. Any new configuration options are documented in `docs/configuration.md` with default values.
11. Any new public API endpoints appear in `/openapi.json` with non-empty `summary`, `description`, and at least one response example.
12. Any new database changes have a corresponding reversible Alembic migration (`alembic downgrade -1` succeeds after `upgrade head`).
13. Any new ML model artefact format is versioned and includes an explicit schema in `training_config`.
14. Any new published event type is added to `schemas/pdm-event-v1.json` and validated against its Pydantic model in tests.
15. Observability is in place: new code paths emit structured logs, traces, and at least one metric where appropriate.
16. The phase's "Definition of Done" prose statement at the end of its section is verified by a documented manual test or scripted demo.
