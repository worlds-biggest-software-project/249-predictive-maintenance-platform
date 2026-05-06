# Predictive Maintenance Platform — Feature & Functionality Survey

> Candidate #249 · Researched: 2026-05-03

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| IBM Maximo Predict (MAS) | Enterprise SaaS / on-prem | Commercial (custom enterprise) | https://www.ibm.com/products/maximo/predictive-maintenance |
| C3 AI Reliability | Enterprise SaaS | Commercial (custom enterprise) | https://c3.ai/products/c3-ai-reliability/ |
| Uptake Fleet | Commercial SaaS | Commercial (subscription) | https://uptake.com/fleet/ |
| SparkCognition SparkPredict | Commercial SaaS / on-prem | Commercial (custom mid-market) | https://marketplace.microsoft.com/en-us/product/saas/sparkcognition.sparkcognitionsparkpredict |
| GE Vernova APM | Enterprise SaaS / on-prem | Commercial (custom enterprise) | https://www.gevernova.com/software/products/asset-performance-management |
| Aspen Mtell | Enterprise SaaS / on-prem | Commercial (custom enterprise) | https://www.aspentech.com/en/products/apm/aspen-mtell |
| TRACTIAN | Commercial SaaS + hardware | Commercial (subscription + sensors) | https://tractian.com/en |
| Augury | Commercial SaaS + hardware | Commercial (custom) | https://www.augury.com/ |
| Factory AI (f7i) | Commercial SaaS | Commercial (mid-market) | https://www.f7i.ai/products/predict |
| Samsara | Commercial SaaS + hardware | Commercial (from ~$27/asset/month) | https://www.samsara.com/ |
| AVEVA Predictive Analytics | Enterprise SaaS / on-prem | Commercial (custom enterprise) | https://www.aveva.com/en/products/predictive-analytics/ |

---

## Feature Analysis by Solution

### IBM Maximo Predict (MAS)

**Core features**
- Out-of-the-box AI/ML model templates: failure probability, end-of-life curve, predicted failure date, and anomaly detection
- Asset health scoring: weighted composite of open work orders, remaining useful life, and meter readings
- Anomaly detection using threshold modelling on historical sensor data
- Integration of IoT sensor data via IBM Maximo Monitor alongside maintenance history, inspections, and usage patterns
- Visual dashboards with asset health trends and risk heatmaps
- Predicted failure date with confidence intervals surfaced to planners
- Integration with IBM Maximo Manage for automated work order creation

**Differentiating features**
- Tightest integration in the market with a full enterprise asset management (EAM) system (Maximo Manage)
- Maximo Condition Insight (launched December 2025): AI-powered pattern analysis generating plain-language condition narratives
- Multi-source data fusion combining IoT, inspection, meter, and work order history in a single health score

**UX patterns**
- Map and list views of assets ranked by health score for fleet-level triage
- Drill-down from portfolio → asset type → individual asset → failure probability timeline
- Configurable alert thresholds; auto-escalation to work order module
- Web-based interface with role-based views (planners, reliability engineers, executives)

**Integration points**
- IBM Watson IoT Platform for sensor ingestion
- IBM Maximo Manage (EAM) for work orders and asset master data
- SCADA, OSIsoft PI, and historians via connectors
- REST API (documented at ibm-maximo-dev.github.io) and Node.js SDK
- IBM API Hub catalogue for enterprise integration patterns

**Known gaps**
- Very high total cost of ownership; implementation frequently takes 12–24 months
- Limited out-of-the-box support for edge inference (most analytics run cloud-side)
- Heavy dependency on IBM ecosystem; difficult to integrate with non-IBM CMMS
- Model templates are predefined; custom model authoring requires data science expertise

**Licence / IP notes**
- Fully proprietary; IBM Maximo Application Suite licence required
- No open-source components exposed; REST API is available but requires a licenced instance

---

### C3 AI Reliability

**Core features**
- Unified ingestion from sensors, asset templates, maintenance records, and operating manuals
- Advanced ML and generative AI to identify equipment risks and rank assets by failure probability
- Domain-specific algorithm library: anomaly detection, time-to-failure regression, survival analysis
- Automated feature engineering from raw sensor streams to model inputs
- RESTful API auto-generated for every C3 type; integrates into enterprise data platforms
- Every ML model exposed as a scored endpoint for real-time or batch prediction

**Differentiating features**
- C3 AI Reliability operates as one of 40+ pre-built enterprise AI applications on the same platform, enabling data sharing across use cases (e.g., supply chain, energy management)
- C3 Code (2026): agentic AI coding assistant that can extend and configure reliability models without a data science team
- Broadest enterprise integration reach: AWS, Azure, GCP, SAP, Salesforce, and major historians

**UX patterns**
- Application-level UI with asset risk dashboards and alert queues
- Configuration via no-code declarative type system; heavy data-engineering onboarding required
- Natural-language querying of asset data via integrated AI assistants

**Integration points**
- REST API (every type auto-exposed); Python, JavaScript, and Java SDK
- Native connectors: OSIsoft PI, SAP S/4HANA, Oracle, Salesforce, Snowflake
- Deployed on customer cloud (AWS, Azure, GCP) or C3-managed SaaS

**Known gaps**
- Extremely high entry cost; typically Fortune 500 deployments
- Requires significant data engineering and implementation partner engagement (typically 6–18 months)
- Less purpose-built for SMB or mid-market manufacturers
- UI is less polished than dedicated maintenance tools

**Licence / IP notes**
- Fully proprietary; enterprise licence required
- Developer portal (developer.c3.ai) available with API reference documentation

---

### Uptake Fleet

**Core features**
- Survival Analysis Model generating real-time per-vehicle risk scores
- Component-level survival curves derived from up to 10 years of historical work order data
- Configurable survival curve thresholds that trigger alerts and influence vehicle risk scores
- Work Order Analytics enabling component-level failure prediction beyond odometer and time-based schedules
- Aggregate and individual unit component analytics
- Sensor data integration for diagnostic code correlation

**Differentiating features**
- Survival curve visualisation per vehicle component at fleet scale — a uniquely detailed view of fleet lifecycle position
- Work order history (not just sensor data) as the primary ML training signal: accessible to operators without dense sensor infrastructure
- Federal sector offering; used in government fleet and defence applications

**UX patterns**
- Fleet-level dashboard with risk score rankings and alert queues
- Drill-down to per-vehicle component status and survival curve position
- Alert-to-work-order automation for high-risk events
- Mobile-accessible interface for field technicians

**Integration points**
- Telematics integrations (J1939/J1708 fault code ingestion)
- Fleet management system (FMS) APIs for work order data import
- REST API for custom integrations

**Known gaps**
- Primarily fleet / mobile equipment; limited applicability to fixed plant machinery
- Survival analysis depends on rich historical work order data; limited data degrades accuracy
- Less capable anomaly detection than vibration-sensor-native platforms

**Licence / IP notes**
- Fully proprietary; subscription pricing model

---

### SparkCognition SparkPredict

**Core features**
- Automated model building using supervised, unsupervised, and deep learning algorithms
- Normal behaviour modelling (indexed risk scoring) and clustering-based anomaly / event detection
- Real-time sensor stream monitoring for rotating machinery, heat exchangers, electrical systems, and HVAC
- Configurable anomaly detection thresholds and predictive maintenance schedules
- Cloud, on-premise, and hybrid deployment

**Differentiating features**
- Automated model building significantly reduces time-to-deployment for SMB/mid-market (months vs. years)
- Supports both supervised (failure-labelled) and unsupervised (normal-behaviour) modelling depending on data availability
- Available via Microsoft Azure Marketplace, reducing procurement friction for Azure customers

**UX patterns**
- Sensor-centric dashboard with per-asset anomaly scores and trend visualisation
- Alert management with severity classification and recommended actions
- No-code model configuration for common industrial asset types

**Integration points**
- REST API for alert and prediction export
- OSIsoft PI historian integration
- Microsoft Azure native deployment
- OPC-UA data ingestion support

**Known gaps**
- Less deep EAM / CMMS integration than IBM Maximo or SAP ecosystems
- Fewer pre-built failure mode libraries than TRACTIAN or Aspen Mtell
- Limited mobile technician tooling

**Licence / IP notes**
- Fully proprietary; available as SaaS or on-premise licence

---

### GE Vernova APM

**Core features**
- Modular suite: APM Health, APM Reliability, APM Strategy, Performance Intelligence, Integrity, and Autonomous Inspections
- IoT data ingestion from historians and control systems with digital twin analytics
- AI/ML-based asset health monitoring with predictive failure indicators
- Risk-based inspection planning and integrity management
- Integration with EAM/CMMS and SCADA systems
- SaaS and on-premise deployment options

**Differentiating features**
- Deep heritage in power generation, utilities, and heavy industry; purpose-built failure modes for turbines, generators, and rotating machinery
- Risk-Based Inspection (RBI) module for pressure vessels and piping — absent from most competitors
- Integrity management for process safety and regulatory compliance in regulated industries (oil and gas, chemicals, nuclear)

**UX patterns**
- Asset hierarchy navigation from site → system → equipment
- Risk matrix visualisation for RBI planning
- Maintenance strategy recommendation engine surfacing action priorities

**Integration points**
- OSIsoft PI System (now AVEVA PI) for historian data
- SAP PM and IBM Maximo via standard connectors
- SCADA and DCS integration via OPC-UA
- REST API for data export; partner ecosystem for custom integrations

**Known gaps**
- GE Vernova's market focus is narrowing toward energy / utilities; weaker for general manufacturing
- Implementation is complex and expensive; limited SMB applicability
- User reviews highlight steep learning curve and UI age
- Weaker on AI-native roadmap compared to newer entrants

**Licence / IP notes**
- Fully proprietary enterprise licence
- GE Vernova APM available on G2 and Gartner Peer Insights for third-party review

---

### Aspen Mtell

**Core features**
- Autonomous AI agents that run 24/7 per equipment item, each trained on that specific asset's history
- Agent-based failure pattern recognition: trained on known failure modes, agents learn the specific sensor fingerprint of each failure
- Early warning detection up to 90 days before failure in process industries
- Root cause identification and prescriptive corrective action recommendations
- Aspen Maestro: automated data selection, data cleaning, and domain expertise incorporation for agent development
- Pre-populated asset templates for common process industry equipment to accelerate deployment

**Differentiating features**
- The agent metaphor: each asset gets its own dedicated ML agent rather than a shared model — enables extremely asset-specific pattern detection
- Prescriptive maintenance (not just predictive): agents specify the failure mode and corrective action, not just an alert
- Best-in-class for continuous process industries (refining, petrochemical, paper/pulp, mining)

**UX patterns**
- Agent management console showing agent status, training progress, and active alerts
- Alert queue with root cause and recommended action pre-populated for each event
- Asset health timeline showing agent alert history alongside actual maintenance events

**Integration points**
- OSIsoft PI and other process historians via native connectors
- SAP PM and IBM Maximo for work order creation
- AWS-native deployment option (Aspen Mtell AWS Solution)
- REST API for integration with third-party CMMS

**Known gaps**
- Steep and slow agent training cycle; poorly suited for assets with sparse failure history
- Complex to configure and scale; requires reliability engineering expertise
- Less applicable to discrete manufacturing or fleet use cases
- High licensing cost; primarily for large process plants

**Licence / IP notes**
- Fully proprietary; AspenTech licence required

---

### TRACTIAN

**Core features**
- Proprietary Smart Trac wireless vibration and temperature sensors with 3–5 year battery life
- Plug-and-play sensor installation (online within hours)
- Auto Diagnosis algorithms trained on 3.5 billion+ data samples across hundreds of thousands of global assets
- Automatic failure mode detection with severity rating, root cause classification, and repair prescription for each alert
- CMMS/EAM (TracOS) integrated with condition monitoring data
- Mobile app (iOS and Android) delivering real-time insights and prescriptive alerts to technicians

**Differentiating features**
- Vertically integrated hardware + software + AI: the only platform where sensor, analytics, and CMMS are from the same vendor
- Patented Auto Diagnosis algorithms pre-trained on massive cross-fleet datasets; requires no model training by the customer
- Prescriptive alerts include specific repair instructions rather than just anomaly scores

**UX patterns**
- Mobile-first design with chart-based vibration signature views accessible to technicians without data science background
- Intuitive dashboard displaying machine health with drill-down to specific failure mode
- Sensor install wizard for rapid onboarding

**Integration points**
- Native SQL integration for direct database synchronisation with enterprise systems
- REST API for third-party CMMS/ERP integration
- Makini integration layer for connecting to IBM Maximo and other EAM systems
- Samsara fleet data integration for combined fleet + fixed asset management

**Known gaps**
- Proprietary hardware creates vendor lock-in; cannot use third-party sensors
- Limited to vibration and temperature monitoring (no pressure, current, or acoustic data fusion in base offering)
- TracOS CMMS is less mature than dedicated CMMS platforms for complex maintenance workflows
- Less applicable to process industries with complex multi-parameter failure modes

**Licence / IP notes**
- Hardware and software proprietary; Auto Diagnosis algorithms patented
- REST API available; full developer documentation requires vendor engagement

---

### Augury

**Core features**
- Industrial IoT vibration and ultrasonic sensors for continuous machine health monitoring
- AI machine diagnostics: prescriptive alerts published to historian and SCADA layers via REST API
- Interoperability as a Service: API-based CMMS integration triggering automatic work order creation
- Machine Health and Process Health modules (joint offering with Baker Hughes Bently Nevada)
- Integration ecosystem: SAP PM, IBM Maximo, Infor EAM, MaintainX, and custom connectors via public API

**Differentiating features**
- "Interoperability as a Service" positioning: Augury treats integration as a core product feature, not an afterthought
- Partnership with Baker Hughes / Bently Nevada for deep rotating machinery expertise
- Process Health module linking machine vibration health to production yield and throughput metrics

**UX patterns**
- Alert-centric interface with severity-tiered machine health notifications
- CMMS-embedded experience: alerts surface inside SAP or Maximo rather than requiring context switches
- Mobile access for shop-floor technicians

**Integration points**
- Public REST API for custom CMMS/ERP integration
- Native connectors: SAP PM, IBM Maximo, Infor EAM, MaintainX
- SCADA and historian publishing via REST and industry-standard protocols

**Known gaps**
- Hardware sensor dependency (like TRACTIAN); sensor installation required before any insights
- Primarily focused on rotating machinery; limited for electrical, thermal, or non-vibration failure modes
- Developer API documentation is not fully public; requires vendor engagement for advanced integration

**Licence / IP notes**
- Hardware and software proprietary; commercial licence required

---

### Factory AI (f7i)

**Core features**
- Sensor-agnostic architecture: works with any IIoT sensor brand, preserving existing customer investments
- Multi-Variant Analysis: automatically ingests RPM from VFD/PLC and adjusts vibration thresholds in real time to prevent false positives during speed changes
- AI Copilot: provides root cause analysis narratives (e.g., "15% increase in vibration at 2x frequency over 48 hours, suggesting coupling misalignment")
- 14-day deployment timeline; no-code configuration interface
- Integrated CMMS with AI-generated work orders triggered by anomaly detection
- Target market: manufacturers with 50–500 employees

**Differentiating features**
- Multi-Variant Analysis with PLC/VFD integration is a unique technical differentiator reducing false positives in variable-speed environments
- Combines sensor-agnostic IIoT data with CMMS work order logic in a single unified platform
- Plain-language AI root cause summaries surfaced at the point of the alert — no data scientist required

**UX patterns**
- No-code onboarding designed for maintenance managers, not data scientists
- Dashboard showing asset health with AI Copilot summaries inline
- Alert → root cause → work order flow in a single interface

**Integration points**
- Any IIoT sensor via open API data ingestion
- PLC and VFD data via Modbus TCP and OPC-UA
- CMMS integration layer for ERP/work order export

**Known gaps**
- Newer entrant with a smaller pre-trained failure mode library than TRACTIAN or Aspen Mtell
- CMMS capabilities are less mature than dedicated platforms (Limble, UpKeep, etc.)
- Limited support for process industries; primarily discrete manufacturing

**Licence / IP notes**
- Fully proprietary commercial SaaS; no open-source components

---

### Samsara

**Core features**
- GPS telematics with engine diagnostic (J1939/J1708/OBD-II) data collection
- Fault code translation from cryptic engine codes to plain-English descriptions with severity levels and recommended actions
- Predictive maintenance alerts based on engine diagnostics and usage patterns (mileage + engine hours)
- Environmental and cargo sensors (temperature, humidity, door status)
- Dash cameras with AI safety event detection
- OpenAPI specification with full REST API and Python/JavaScript SDKs

**Differentiating features**
- Only platform in this survey with a published OpenAPI specification (swagger.json) for all fleet APIs
- Strongest fleet management breadth in the market: telematics, safety, compliance (ELD/HOS), and maintenance in one platform
- Samsara + Limble CMMS native integration (announced 2026) for fleet predictive maintenance automation

**UX patterns**
- Vehicle-centric dashboard with real-time GPS position and engine health indicators
- Alert management with mobile notifications for drivers and maintenance managers
- Maintenance due reminders integrated with driver workflow

**Integration points**
- REST API with OpenAPI spec (developers.samsara.com); API token / Bearer auth
- Python SDK (samsara-python on GitHub) and JavaScript SDK
- Native CMMS integrations: Limble, TRACTIAN, Fleetio
- Webhooks for real-time event streaming

**Known gaps**
- Designed exclusively for fleet / mobile assets; not applicable to fixed plant equipment
- Predictive analytics are less sophisticated than plant-focused platforms (no vibration analysis, no survival models)
- AI anomaly detection depth is shallow compared to industrial sensor platforms

**Licence / IP notes**
- Proprietary commercial SaaS; OpenAPI spec publicly published (github.com/samsarahq/api-docs)
- Python and JavaScript SDKs open source (MIT licence on the SDK wrappers)

---

### AVEVA Predictive Analytics

**Core features**
- No-code AI model building environment with built-in model templates, data cleansing, alerting, and forecasting
- Time-to-failure forecasting with prescriptive remedial actions
- Anomaly detection weeks or months in advance
- Python extensibility for custom algorithm integration
- RESTful API for result publishing and integration with other business systems
- Native integration with AVEVA PI System (OSIsoft PI)

**Differentiating features**
- Deep integration with AVEVA PI System (the dominant process historian in oil/gas and utilities)
- No-code model building environment lowers barrier for reliability engineers without data science skills
- Fault diagnosis and prescriptive actions built into the model output (not just anomaly scores)

**UX patterns**
- Single application monitoring all analytics with alert management
- Model lifecycle management: build, validate, deploy, retrain
- Integration with AVEVA Insight for cloud-based monitoring dashboards

**Integration points**
- AVEVA PI System (native, primary integration)
- RESTful API for enterprise system integration
- Python scripting for custom model logic
- SAP PM and other CMMS via REST

**Known gaps**
- Heavily dependent on AVEVA PI System; organisations without PI face higher integration costs
- Less competitive outside oil/gas and utilities verticals
- API documentation is not as openly published as Samsara or IBM Maximo

**Licence / IP notes**
- Fully proprietary; AVEVA / AVEVA Select partner licence required

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Real-time sensor data ingestion and storage (vibration, temperature, pressure, current)
- Anomaly detection with configurable alert thresholds
- Asset health score or risk score visible at fleet/plant level
- CMMS/EAM integration for automated or recommended work order creation
- Mobile access for technicians to receive and action alerts
- Role-based dashboards (reliability engineer, planner, plant manager, technician)
- Historical trend visualisation per asset
- Alert management with severity tiering and escalation rules

### Differentiating Features
- Prescriptive actions (not just anomaly alerts): specific root cause and repair recommendation per alert
- Multi-sensor fusion combining vibration, temperature, pressure, current, and acoustic data into a single health score
- Survival analysis models using work order history (not just sensors) for component-level failure prediction
- Per-asset AI agents trained on individual asset history (Aspen Mtell model)
- Sensor-agnostic architecture allowing use of any existing IoT hardware
- Multi-Variant Analysis adjusting thresholds dynamically with operating condition changes (speed, load)
- Natural language alert summaries readable by technicians without data science expertise
- OpenAPI-documented REST API enabling integration by third-party developers

### Underserved Areas / Opportunities
- Cross-fleet transfer learning: training a model on one plant's data and bootstrapping it at a new site with minimal retraining — no platform does this well
- Remaining Useful Life (RUL) estimates with uncertainty bounds that non-experts can interpret and act on
- Spare parts inventory integration: linking predicted failure windows to parts availability and procurement lead times
- Dynamic maintenance window scheduling that jointly optimises predicted failure risk, production schedule, technician capacity, and parts availability
- SMB-accessible open-source or low-cost entry tier; the market is almost entirely custom-priced enterprise SaaS
- Acoustic / ultrasound data fusion in AI models — most platforms focus on vibration and temperature
- Explainable AI output that a field technician can understand without a data science background

### AI-Augmentation Candidates
- Automated failure mode classification: replacing rule-based threshold alarms with ML models that recognise multi-dimensional failure fingerprints
- Root cause narrative generation: LLM-generated plain-language explanation of sensor patterns and likely cause, tailored to the asset type
- Transfer learning across similar asset classes: reducing cold-start problem for new assets or new sites
- Dynamic threshold adjustment based on operating mode (speed, load, ambient temperature) — currently manual in most platforms
- Predictive spare parts ordering: ML model output feeding ERP procurement module automatically
- Automated model retraining on new maintenance event data without data science intervention

---

## Legal & IP Summary

All major platforms surveyed are fully proprietary commercial software with custom enterprise licensing. TRACTIAN holds patents on its Auto Diagnosis algorithms. Samsara's SDK wrappers (Python, JavaScript) are open source under MIT licence but the platform itself is proprietary. No open-source predictive maintenance platforms with AI-native capabilities were identified in the commercial-grade segment; open-source adjacent tools (Odoo, CalemEAM, Atlas CMMS) provide CMMS functionality without AI predictive capabilities. No patent or copyright concerns arise from building a new open-source platform in this space, as the surveyed patents cover specific algorithm implementations rather than the general problem domain.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Multi-sensor data ingestion via OPC-UA and MQTT (vibration, temperature, current, pressure)
- Anomaly detection using unsupervised ML (isolation forest, autoencoder, or LSTM-based normal behaviour model)
- Asset health score dashboard with fleet-level triage view
- Alert management with severity tiers and notification routing (email, SMS, mobile push)
- CMMS work order integration via REST API (SAP PM, IBM Maximo, and at least one SMB CMMS)
- Mobile interface for technician alert receipt and acknowledgement

**Should-have (v1.1)**
- Remaining Useful Life estimation with confidence intervals
- Root cause classification with LLM-generated plain-language explanation per alert
- Multi-sensor fusion model combining two or more sensor types into a single asset health score
- Historical trend visualisation with overlay of maintenance events
- Dynamic threshold adjustment based on operating mode (speed/load) pulled from PLC/VFD via OPC-UA

**Nice-to-have (backlog)**
- Transfer learning framework for bootstrapping models at new sites from cross-fleet data
- Spare parts integration: predicted failure window linked to inventory and procurement lead time
- Dynamic maintenance scheduling optimiser balancing failure risk, production plan, and technician capacity
- Acoustic / ultrasound sensor support with FFT-based bearing defect frequency analysis
- OpenAPI-documented developer API and public SDK (Python, JavaScript) for ecosystem integration
