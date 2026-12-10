# Third-Party Intelligence Hub

> **Target Role Level:** `Mid-Level` / `Junior-Senior`  
> **ServiceNow Release:** `Brazil (2026)`  
> **Status:** `Planning / Setup`

---

## Overview
**Third-Party Intelligence Hub** is a scoped ServiceNow application that enriches third-party vendor records with automated external threat intelligence, vulnerability/CVE signals, and risk-tier workflows—bridging Third-Party Risk Management (TPRM), IntegrationHub, Inbound/Outbound REST, and Least-Privilege Security.

## Core Capabilities (Planned)
- **Scoped Data Model:** Vendor Intelligence profiles, External Threat Signals, and Risk Assessments linked to CSDM/CMDB entities.
- **Outbound IntegrationHub Spoke:** `Connection & Credential Alias` (`sys_alias`), Payload Builder, Retry Policy, and Error Evaluation querying external threat/CVE APIs.
- **Inbound Scripted REST API:** Versioned webhook endpoint (`/v1`) with payload validation, idempotency checks, and asynchronous Import Set staging.
- **Security & Governance:** Scoped table isolation, `Deny-Unless` + role-based ACLs, `GlideRecordSecure`, and ATF regression tests.

## Folder Contents
- `README.md` — Project specification, architecture, and build checklist.
- *(Add architecture diagrams, Script Includes, Fluent `.now.ts` source, or Update Set exports here as you build.)*
