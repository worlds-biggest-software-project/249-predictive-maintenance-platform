# Standards & API Reference

> Project: Predictive Maintenance Platform · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO 13374 — Condition Monitoring and Diagnostics of Machines: Data Processing, Communication and Presentation**
- URL: https://vibromera.eu/glossary/iso-13374/
- Defines the six functional blocks of a condition monitoring system (data acquisition, data manipulation, state detection, health assessment, prognostic assessment, advisory generation) and the general inputs/outputs of each block. Provides the foundational architecture specification for any predictive maintenance data pipeline and is the basis for the MIMOSA OSA-CBM implementation standard.

**ISO 13381-1 — Condition Monitoring and Diagnostics of Machines: Prognostics — General Guidelines**
- URL: https://www.iso.org/standard/51436.html
- Defines methodology for prognostic assessments including remaining useful life (RUL) estimation. Provides the vocabulary and framework for expressing predicted time-to-failure with uncertainty, directly applicable to any platform component that outputs RUL estimates.

**ISO 17359 — Condition Monitoring and Diagnostics of Machines: General Guidelines**
- URL: https://www.iso.org/standard/70767.html
- Provides a structured approach to selecting monitoring parameters, monitoring methods, and data analysis techniques for rotating and reciprocating machinery. Used when designing which sensors to deploy on which equipment types.

**ISO 55000:2024 — Asset Management: Vocabulary, Overview and Principles**
- URL: https://www.iso.org/standard/83053.html
- The foundational international standard for asset management programmes. Predictive maintenance initiatives are positioned within an ISO 55000-conformant asset management framework. Updated in 2024 to align with ISO's high-level structure for management system standards.

**ISO 55001:2024 — Asset Management: Management Systems — Requirements**
- URL: https://www.iso.org/standard/83054.html
- Specifies requirements for an asset management system, including planning, support, operation, performance evaluation, and improvement. Predictive maintenance platforms are a key enabler of ISO 55001 compliance in asset-intensive industries.

**ISO 14224:2016 — Petroleum, Petrochemical and Natural Gas Industries: Collection and Exchange of Reliability and Maintenance Data for Equipment**
- URL: https://www.iso.org/standard/64076.html
- Defines a taxonomy for equipment failure data including equipment taxonomy and attributes, failure causes and consequences, and maintenance actions and downtime. Provides the failure code and failure mode vocabulary used as training labels for supervised ML models in process industries.

**ISO 10816 / ISO 20816 Series — Mechanical Vibration: Evaluation of Machine Vibration by Measurements on Non-Rotating Parts**
- URL: https://www.iso.org/standard/74877.html (ISO 20816-1)
- Defines severity zones (A–D) for vibration velocity and displacement measurements, providing standardised alert thresholds for rotating machinery monitoring. Used to calibrate default alert levels in vibration-based predictive maintenance systems.

---

### W3C & IETF Standards

**OPC UA (IEC 62541 / OPC Foundation)**
- URL: https://opcfoundation.org/about/opc-technologies/opc-ua/
- The dominant machine communication standard for collecting real-time sensor data from industrial equipment. OPC UA's information model enables semantic tagging of asset data (asset identity, measurement context, engineering units) alongside the raw time series. The OPC UA over MQTT transport profile is the emerging standard for cloud-bound industrial data.

**MQTT v5.0 (OASIS Standard)**
- URL: https://mqtt.org/mqtt-specification/
- Lightweight publish-subscribe protocol optimised for constrained IoT devices and unreliable networks. The standard transport layer for IoT sensor data from edge devices to cloud predictive maintenance platforms. Works in conjunction with OPC UA: OPC UA provides the semantic model; MQTT provides the transport.

**RFC 7231 — Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Underpins all REST API interfaces used for platform integration (CMMS work order creation, alert publication, sensor data query). Required reading for correct implementation of predictive maintenance REST APIs.

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines link relations used in REST API responses (pagination, related resources). Relevant for hypermedia-driven API design in predictive maintenance platforms.

**JSON (RFC 8259)**
- URL: https://datatracker.ietf.org/doc/html/rfc8259
- The universal data exchange format for predictive maintenance API payloads: sensor readings, asset health scores, anomaly events, work order triggers.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1 (fka Swagger)**
- URL: https://spec.openapis.org/oas/v3.1.0
- The standard format for documenting REST APIs in predictive maintenance platforms. Samsara publishes a full OpenAPI 3.x spec; IBM Maximo Manage provides an API catalogue. An AI-native predictive maintenance platform should publish an OpenAPI 3.1 spec to enable ecosystem integrations.

**MIMOSA OSA-CBM (Open System Architecture for Condition-Based Maintenance)**
- URL: https://www.mimosa.org/mimosa-osa-cbm/
- An implementation of the ISO 13374 functional specification providing a data model and API interface description for interoperability between condition monitoring components and external systems. Specifies processing blocks for data acquisition through advisory generation with SOAP/REST API bindings and XML/JSON data models.

**CCOM (Common Collaborative Object Model) — MIMOSA**
- URL: https://www.mimosa.org/
- MIMOSA's enterprise information model for physical asset lifecycle management, used alongside OPC UA companion specifications. Relevant for platforms targeting multi-site enterprise deployments with shared asset master data.

**ISO 15926 — Integration of Life-Cycle Data for Process Plants Including Oil and Gas Production Facilities**
- URL: https://www.iso.org/standard/73830.html
- Reference data model used in oil and gas and process industries for equipment ontologies. Relevant when building failure mode libraries and asset type taxonomies for process industry predictive maintenance.

**Apache Kafka (CNCF Ecosystem)**
- URL: https://kafka.apache.org/documentation/
- De-facto standard message broker for high-throughput sensor data streaming in industrial IoT architectures. Used to buffer time series data between edge collection and cloud analytics. Kafka Streams or KSQL enables real-time windowed feature engineering on sensor data.

**Apache Arrow / Parquet**
- URL: https://arrow.apache.org/
- Columnar in-memory data format (Arrow) and file format (Parquet) used by modern time series databases (InfluxDB 3, DuckDB) and ML training pipelines. Relevant for efficient storage and retrieval of multi-sensor historical data for model training.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) and OpenID Connect 1.0**
- URL: https://oauth.net/2/ / https://openid.net/connect/
- Standard authentication and authorisation framework for API access. Required for multi-tenant predictive maintenance SaaS platforms enabling CMMS vendors and enterprise customers to securely connect their systems.

**IEC 62443 — Security for Industrial Automation and Control Systems (IACS)**
- URL: https://www.iec.ch/homepage (series)
- The international standard for industrial cybersecurity covering security management systems, security requirements for IACS components, and network segmentation. Predictive maintenance platforms that ingest data from OT networks must comply with IEC 62443 to be accepted in regulated industries; the standard is increasingly required in procurement specifications.

**IEC 61508 — Functional Safety of Electrical/Electronic/Programmable Electronic Safety-Related Systems**
- URL: https://www.iec.ch/functionalsafety/
- Defines Safety Integrity Levels (SIL 1–4) for safety-critical control systems. Predictive maintenance platforms used in safety-critical applications (oil and gas, nuclear, chemicals) must demonstrate compatibility with IEC 61508 safety lifecycles; cybersecurity requirements in the revised edition must align with IEC 62443.

**NIST Cybersecurity Framework (CSF) 2.0**
- URL: https://www.nist.gov/cyberframework
- Widely adopted framework for managing cybersecurity risk in industrial systems. OT/IIoT-connected predictive maintenance platforms are expected to map to NIST CSF functions (Identify, Protect, Detect, Respond, Recover) in enterprise procurement evaluations.

**NERC CIP (Critical Infrastructure Protection) Standards**
- URL: https://www.nerc.com/standards/reliability-standards/cip
- Mandatory cybersecurity standards for bulk electric system operators in North America. Predictive maintenance platforms deployed in utilities or power generation must handle data in compliance with NERC CIP requirements around critical cyber asset management and access control.

**GDPR (General Data Protection Regulation) — EU 2016/679**
- URL: https://gdpr-info.eu/
- Applicable when predictive maintenance platforms process personal data (e.g., technician work records, operator identity). Relevant for multi-tenant SaaS platforms with European deployments. Data residency controls and right-to-erasure compliance are required.

---

### MCP Server Specifications

**Model Context Protocol (MCP) — Anthropic**
- URL: https://modelcontextprotocol.io/
- Open standard for AI agent tool use. Relevant for a predictive maintenance platform exposing asset health data, alert queues, and maintenance history to AI agents (e.g., a maintenance planning copilot that queries live asset health and drafts work orders using an LLM). An MCP server could expose: `get_asset_health(asset_id)`, `list_active_alerts()`, `get_remaining_useful_life(asset_id)`, `create_work_order(asset_id, failure_mode, urgency)`.

---

## Similar Products — Developer Documentation & APIs

### IBM Maximo Manage REST API

- **Description:** Enterprise EAM REST API for creating, reading, updating, and deleting work orders, assets, locations, and maintenance records. Auto-exposes all Maximo business objects as JSON REST endpoints.
- **API Documentation:** https://ibm-maximo-dev.github.io/maximo-restapi-documentation/
- **SDKs/Libraries:** Node.js SDK — https://github.com/ibm-maximo-dev/maximo-nodejs-rest-client
- **Developer Guide:** https://medium.com/@IBMDeveloper/get-started-developing-apps-with-maximo-rest-apis-and-the-maximo-node-js-sdk-10d5cea6e2a5
- **API Catalogue:** https://developer.ibm.com/apis/catalog/maximo--maximo-manage-rest-api/
- **Standards:** REST/JSON; OpenAPI partially documented
- **Authentication:** API key / OAuth 2.0

---

### Samsara Fleet REST API

- **Description:** Comprehensive fleet telematics REST API covering vehicle locations, engine diagnostics, fault codes, driver hours, sensor readings, and maintenance data. Full OpenAPI 3.x specification publicly published.
- **API Documentation:** https://developers.samsara.com/reference/overview
- **OpenAPI Spec:** https://developers.samsara.com/docs/openapi-spec (swagger.json)
- **SDKs/Libraries:** Python — https://github.com/samsarahq/samsara-python; JavaScript SDK available
- **Developer Guide:** https://developers.samsara.com/docs/getting-started
- **Standards:** REST/JSON, OpenAPI 3.x
- **Authentication:** Bearer Token (API key)

---

### C3 AI Developer Portal

- **Description:** Enterprise AI platform where every C3 type (data model, ML model, application) is auto-exposed as a REST API endpoint. Supports building custom predictive reliability applications on top of the C3 Agentic AI Platform.
- **API Documentation:** https://docs.c3.ai/
- **Developer Portal:** https://developer.c3.ai/ (legacy; redirects to docs.c3.ai as of January 2026)
- **SDKs/Libraries:** JavaScript, Python, Java (documented within docs.c3.ai)
- **Standards:** REST/JSON; GraphQL-style type system
- **Authentication:** OAuth 2.0 / API token

---

### SAP Asset Performance Management API

- **Description:** SAP APM REST APIs for maintenance plans, maintenance orders, equipment master data, and notification creation. Integrates with SAP Joule (generative AI copilot) for AI-driven maintenance recommendations within S/4HANA.
- **API Documentation:** https://api.sap.com/api/API_MAINTENANCEORDER/overview
- **Maintenance Plan API:** https://api.sap.com/api/OP_API_MAINTENANCEPLAN_0001/resource
- **SAP Business Accelerator Hub:** https://api.sap.com/
- **Developer Guide:** https://community.sap.com/t5/technology-q-a/ai-powered-predictive-maintenance-with-sap/qaq-p/14010593
- **Standards:** REST/JSON, OData v4, OpenAPI 3.0
- **Authentication:** OAuth 2.0 (SAP BTP Identity Authentication)

---

### Augury Machine Health API

- **Description:** REST API for publishing AI machine diagnostics to enterprise CMMS platforms. Augury exposes asset health alerts and machine diagnostics for integration with SAP PM, IBM Maximo, Infor EAM, and custom systems. Supports automated work order creation triggers.
- **API Documentation:** https://www.augury.com/solutions/interoperability-as-a-service/
- **Integration Ecosystem:** https://www.augury.com/partners/
- **Standards:** REST/JSON; industry-standard protocols for historian publishing
- **Authentication:** API key / OAuth 2.0 (vendor engagement required for developer access)

---

### TRACTIAN REST API

- **Description:** REST API for condition monitoring data export, asset management, alert integration, and work order automation. Supports native SQL integration for direct database-level synchronisation with enterprise ERP and CMMS systems.
- **API Documentation:** https://tractian.com/en/solutions/integrations (integration overview; full API docs via vendor engagement)
- **Developer Integration:** https://www.makini.io/integrations/tractian (third-party integration layer)
- **Standards:** REST/JSON; native SQL for database sync
- **Authentication:** API token (bearer); vendor-managed credential provisioning

---

### AVEVA PI System REST API (AVEVA Data Hub / OSIsoft PI Web API)

- **Description:** REST API for the AVEVA PI System process historian, enabling time series data read/write for sensor streams from industrial equipment. The PI Web API exposes PI Points and AF (Asset Framework) attributes as REST resources. Used as the primary data ingestion layer by AVEVA Predictive Analytics, GE Vernova APM, and Aspen Mtell.
- **API Documentation:** https://docs.aveva.com/bundle/pi-web-api/page/pi-web-api.html
- **Developer Guide:** https://pisquare.osisoft.com/s/
- **Standards:** REST/JSON; AVEVA Data Hub supports SDS (Sequential Data Store) API
- **Authentication:** Kerberos (on-prem), OAuth 2.0 (AVEVA Data Hub / cloud)

---

### InfluxDB v3 REST API

- **Description:** Open-source and cloud time series database with REST API for high-throughput sensor data ingestion, query (SQL and InfluxQL), and management. InfluxDB v3 uses the FDAP stack (Flight/DataFusion/Arrow/Parquet) for millions of data points per second ingestion. Widely used as the time series storage layer in custom predictive maintenance architectures.
- **API Documentation:** https://docs.influxdata.com/influxdb/cloud-serverless/reference/api/
- **SDKs/Libraries:** Python, JavaScript, Go, Java, Rust (all open source on GitHub)
- **Developer Guide:** https://docs.influxdata.com/influxdb/v3/get-started/
- **Standards:** REST/JSON; Apache Arrow Flight for high-throughput ingest; InfluxQL and SQL query interfaces
- **Authentication:** API token (bearer)

---

## Notes

**Emerging Standards:**
OPC UA over MQTT is rapidly becoming the dominant transport architecture for industrial IoT, combining OPC UA's rich semantic information model with MQTT's efficient pub-sub cloud delivery. The OPC Foundation's OPC UA Part 14 (PubSub) specification formalises this pattern and should be the primary connectivity standard for any new predictive maintenance platform.

**Gaps:**
No widely adopted standard exists for the predictive maintenance alert data model itself (i.e., a standard JSON schema for expressing anomaly events, failure mode classifications, RUL estimates, and prescriptive actions). The OSA-CBM/MIMOSA standards define the concept but do not prescribe modern REST/JSON representations. This is an opportunity for an open-source platform to define and publish a canonical predictive maintenance event schema, potentially as a JSON Schema or OpenAPI component.

**AI/LLM Integration:**
Model Context Protocol (MCP) tooling for predictive maintenance platforms is an emerging but undefined space. No incumbent platform currently exposes an MCP server. An open-source platform that publishes an MCP server enabling AI agents to query asset health data and draft maintenance actions would be novel and create strong developer ecosystem leverage.
