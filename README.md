# ServiceNow Mid-to-Senior Curriculum & Simplified Study Notes

A living ServiceNow engineering knowledge base, interactive accessible learning checklist, and portfolio notes repository focused on leveling up into **Mid-Level** and **Junior-Senior** ServiceNow Developer roles (targeting the **Brazil 2026** release).

## Interactive Checklist Web App

- **Local file:** Open [`index.html`](./index.html) in any browser (100% offline-capable, WCAG 2.2 AA/AAA accessible, Dark/Light/High-Contrast modes, `localStorage` persistence + JSON export/import).
- **GitHub Organization:** [github.com/ServiceNow-upskill](https://github.com/ServiceNow-upskill)
- **GitHub Pages (once enabled):** After pushing to `ServiceNow-upskill/servicenow-career-curriculum`, enable **Settings → Pages → Deploy from a branch (`main` / `/root`)**. Your interactive checklist will be live at `https://servicenow-upskill.github.io/servicenow-career-curriculum/` across your laptop and phone.

---

## Simplified Concept Notes Index

Every note follows [`notes/TEMPLATE.md`](./notes/TEMPLATE.md): plain-English explanation, real-world analogy, ServiceNow mechanics, Mermaid diagram, minimal code snippet, pitfalls, and a 30-second interview pitch.

### [01. Enterprise Integrations (REST, SOAP, MID Server & IRE)](./notes/01-integrations/README.md)
*Notes on `RESTMessageV2`, ECC Queue, Scripted REST APIs, `SOAPMessageV2`, Robust Import Set ETL, and `IdentificationEngine`.*
- [1.1 Integration Patterns](./notes/01-integrations/01-integration-patterns.md)
- [1.2 Inbound: Scripted REST APIs (+ Table API vs. Import Set API vs. SRA)](./notes/01-integrations/02-inbound-scripted-rest-apis.md)
- [1.3 Outbound REST and SOAP](./notes/01-integrations/03-outbound-rest-and-soap.md)
- [1.5 Import Sets and Transform Maps](./notes/01-integrations/04-import-sets-and-transform-maps.md)
- [1.6 MID Server](./notes/01-integrations/05-mid-server.md)
- [1.7 eBonding (Ticket-to-Ticket Sync)](./notes/01-integrations/06-ebonding.md)

### [02. IntegrationHub, Spokes & Event-Driven Automation](./notes/02-integrationhub/README.md)
*Notes on Connection & Credential Aliases (`sys_alias`), Action Designer, Retry Policies, Remote Tables, Workflow Data Fabric, and Spoke AI Agents.*
- [1.4 IntegrationHub and Workflow Data Fabric (Zero Copy)](./notes/02-integrationhub/01-integrationhub-and-workflow-data-fabric.md)
- [2.1 IntegrationHub: Overview, Key Features & Architecture](./notes/02-integrationhub/02-integrationhub-overview-and-key-features.md)

### [03. Agent Assist & Service Operations Workspace (SOW)](./notes/03-agent-assist-sow/README.md)
*Notes on `cxs_table_config`, Contextual Search, Dynamic Filters, Declarative Actions, and UI Builder.*
- *(Ready for notes)*

### [04. ServiceNow AI, Now Assist, Skill Kit & AI Agents](./notes/04-ai-and-agents/README.md)
*Notes on Predictive Intelligence, AI Search RAG, Now Assist Skill Kit (NASK), Brazil Unified AI Agent Studio, and Action Fabric.*
- *(Ready for notes)*

### [05. Platform Security, Vault & SecOps](./notes/05-security-and-secops/README.md)
*Notes on ACL evaluation order, Deny-Unless ACLs, `GlideRecordSecure`, OAuth 2.0/mTLS, Security Center, Column-Level Encryption (KMF/Vault), and SIR/VR.*
- *(Ready for notes)*

### [06. Senior Architecture, Performance, ATF & Fluent SDK](./notes/06-architecture-and-sdk/README.md)
*Notes on `GlideAggregate`, `GlideScriptedExtensionPoint`, CSDM, PAD Playbooks, ATF, Instance Scan, and `@servicenow/sdk` Fluent.*
- *(Ready for notes)*

---

## [ServiceNow Portfolio Projects](./projects/README.md)

Hands-on, CV-ready builds targeting **Mid-Level** and **Junior-Senior** ServiceNow roles:
- [Third-Party Intelligence Hub](./projects/third-party-intelligence-hub/README.md)

---

## [Hands-on Labs](./hands-on-labs/README.md)

Step-by-step PDI lab exercises and verification checklists:
- [Third-Party Intelligence Hub — Lab 01: Importing 500 Vendors via CSV Import Set, Coalesce, `onBefore` Validation & Scheduled Import](./hands-on-labs/third-party-intelligence-hub/01-csv-import-set-vendor-load.md)
- [Third-Party Intelligence Hub — Lab 02: Scripted REST API (`v1/vendors`) — `GET`, `POST`, `PATCH`, Pagination & Error Handling](./hands-on-labs/third-party-intelligence-hub/02-scripted-rest-api-vendors.md)
- [Third-Party Intelligence Hub — Lab 03: Securing & Testing `v1/vendors` in Postman (Non-Human User, Scoped Roles, Basic Auth & OAuth 2.0)](./hands-on-labs/third-party-intelligence-hub/03-postman-basic-auth-and-oauth2.md)
- [Third-Party Intelligence Hub — Lab 04: Outbound REST to Companies House — Credentials, Timeouts, Non-Blocking Retry Queue & Integration Logging](./hands-on-labs/third-party-intelligence-hub/04-outbound-rest-companies-house-retry-and-logging.md)
- [Third-Party Intelligence Hub — Lab 05: Moving Outbound Enrichment Off the User Transaction (Event + Script Action)](./hands-on-labs/third-party-intelligence-hub/05-async-event-script-action-enrichment.md)
- [Third-Party Intelligence Hub — Lab 06: Outbound SOAP to a Public Test WSDL (`SOAPMessageV2` + `XMLDocument2`)](./hands-on-labs/third-party-intelligence-hub/06-outbound-soap-wsdl-and-xmldocument2.md)
- [Third-Party Intelligence Hub — Lab 07: Custom IntegrationHub Spoke (`Get Company` & `Get Officers`), Connection Alias, Retry Policy & Flow](./hands-on-labs/third-party-intelligence-hub/07-custom-integrationhub-spoke-and-flow.md)
- [Third-Party Intelligence Hub — Lab 08: Running a Linux Docker MID Server, Validating It & Routing REST via ECC Queue](./hands-on-labs/third-party-intelligence-hub/08-docker-mid-server-and-ecc-queue.md)

---

## [Interview Questions](./interview-questions/README.md)

Simple, high-signal answers backed by your hands-on PDI labs:
- [01 — Integrations, Security & Architecture (8 Core Questions)](./interview-questions/01-integrations-and-architecture.md)

---

## How This Repository Grows (Agent Workflow)

Whenever you open this folder as your workspace and ask to clarify a ServiceNow concept or tool:
1. We break it down into a **simplified, jargon-free explanation** with analogies and real ServiceNow mechanics.
2. We save it as a clean Markdown file in the matching `notes/0X-.../` folder using [`notes/TEMPLATE.md`](./notes/TEMPLATE.md).
3. We update this `README.md` index and commit it so you can push straight to GitHub.
