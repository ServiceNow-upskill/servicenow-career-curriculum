# Third-Party Intelligence Hub

> **Scope:** `x_2275649_third_0` | **Release:** `ServiceNow Brazil (2026)`  
> **Target Role Level:** `Mid-Level` / `Junior-Senior`  
> **Status:** `In Progress (Phase 4 — Risk Signal & Dashboard)`

---

## 1. Executive Summary
**Third-Party Intelligence Hub** is a scoped ServiceNow application that automates continuous supplier due diligence. Instead of risk teams manually checking government registries and vulnerability feeds, the platform:
1. Accepts supplier updates securely via an **OAuth 2.0, idempotent Scripted REST API** (`v1/vendors`).
2. Enriches vendors asynchronously via a **custom IntegrationHub Spoke** calling **UK Companies House** (`status`, `officers`, `filings`).
3. Scans declared vendor software/products against the **NIST NVD CVE 2.0 API** to create deduplicated **`Risk Signal`** records.
4. Enforces **resilience & observability** via a non-blocking **`Retry Queue`** (processed every 5 minutes), **`Integration Log`**, an operational **Success & Failure Dashboard**, and an optional **Docker MID Server** route to an on-prem mock.

---

## 2. System Architecture Diagram

```text
+----------------------------------+         OAuth 2.0 (Bearer)          +---------------------------------------------+
|  Mock Procurement System         | ----------------------------------> |  ServiceNow Scripted REST API (v1/vendors)  |
|  (Postman / Node + Express App)  |   GET / POST (200|201) / PATCH      |  GlideRecordSecure + Least-Privilege ACLs   |
+----------------------------------+                                     +----------------------+----------------------+
                                                                                                |
                                                                                                v
+----------------------------------+                                     +---------------------------------------------+
|  CSV Procurement Feed (500 rows) | --> Import Set + onBefore + Coalesce|  VENDOR TABLE (x_2275649_third_0_vendor)    |
+----------------------------------+                                     |  [Unique Key: vendor_id e.g. PROC-00042]   |
                                                                         +------+---------------+---------------+------+
                                                                                |               |               |
                     +----------------------------------------------------------+               |               +-------------------------+
                     | (Flow on Create/Update -> Async)                                         |                                         |
                     v                                                                          |                                         |
+---------------------------------------------+                                                 |                                         |
|  Custom IntegrationHub Spoke                |                                                 v                                         v
|  (Connection Alias + Retry Policy)          |                                  +-----------------------------+           +-----------------------------+
|   |-- Get Company   (CH /company/{num})     |                                  |  RISK SIGNAL TABLE          |           |  INTEGRATION LOG TABLE      |
|   |-- Get Officers  (CH /officers)          | ---> Writes Risk Signals ------> |  (CVE / Filing / Status)    |           |  (direction, endpoint,      |
|   |-- Get Filings   (CH /filing-history)    |                                  |  Unique: vendor + cve_id    |           |   status, duration, attempt)|
|   +-- Get NVD CVEs  (services.nvd.nist.gov) |                                  +-----------------------------+           +--------------+--------------+
+--------------------+------------------------+                                                                                           ^
                     | (On 429 / 5xx / Timeout -> Flow Error Handler)                                                                     |
                     v                                                                                                                    |
+---------------------------------------------+       5-Min Scheduled Job        +-----------------------------+                          |
|  RETRY QUEUE TABLE                          | -------------------------------> |  CompaniesHouseClient /     | -------------------------+
|  (attempt, next_retry_at, queued|done|failed|    Re-runs due items (1, 5, 15m) |  NvdCveClient (RESTMessage) |
+---------------------------------------------+                                  +--------------+--------------+
                                                                                                | (Optional: setMIDServer)
                                                                                                v
                                                                                 +-----------------------------+
                                                                                 |  Docker MID Server (Mac)    |
                                                                                 |  -> On-Prem Node/Express    |
                                                                                 +-----------------------------+
```

---

## 3. Data Model (4 Scoped Tables)

```text
[Vendor] (1) ────────< (N) [Risk Signal]
   |   \
   |    \────────────< (N) [Integration Log]
   |
   └─────────────────< (N) [Retry Queue]
```

| Table | Purpose | Key Columns |
| --- | --- | --- |
| **Vendor** (`x_2275649_third_0_vendor`) | Master supplier profile | `vendor_id` *(Unique + Indexed)*, `name`, `company_number`, `country`, `category`, `annual_spend_gbp`, `handles_personal_data`, `contact_email`, `tier`, `ch_status`, `officers_summary`, `filings_summary`, `declared_products`, `last_enriched` |
| **Risk Signal** (`x_2275649_third_0_risk_signal`) | Actionable risk alerts (CVEs, dissolved status, overdue filings) | `vendor` *(Ref → Vendor)*, `signal_type` *(cve / ch_status / overdue_filing)*, `cve_id`, `cvss_score`, `severity` *(low/medium/high/critical)*, `product_matched`, `summary`, `source_url`, `state` *(open/acknowledged/mitigated)*, `detected_at` |
| **Integration Log** (`x_2275649_third_0_integration_log`) | Full HTTP audit trail | `vendor` *(Ref → Vendor)*, `direction`, `endpoint`, `method`, `status_code`, `duration_ms`, `attempt`, `error`, `response` *(truncated)* |
| **Retry Queue** (`x_2275649_third_0_retry_queue`) | Non-blocking backoff queue | `vendor` *(Ref → Vendor)*, `job_type` *(companies_house / nvd_cve)*, `attempt`, `next_retry_at`, `state` *(queued/done/failed)* |

---

## 4. Feature-by-Feature Implementation Roadmap

### Phase 1: Foundation & Inbound API *(Completed in Labs 01–03)*
- [x] **Vendor, Integration Log & Retry Queue** tables created in `Third-Party Intelligence Hub` (`x_2275649_third_0`).
- [x] **CSV Bulk Load (500 Vendors)** via Import Set, `onBefore` validation, indexed `vendor_id` Coalesce, and Scheduled Import ([Lab 01](../../hands-on-labs/third-party-intelligence-hub/01-csv-import-set-vendor-load.md)).
- [x] **Versioned Scripted REST API (`v1/vendors`)** (`GET /`, `GET /{id}`, idempotent `POST /`, allowlisted `PATCH /{id}`) ([Lab 02](../../hands-on-labs/third-party-intelligence-hub/02-scripted-rest-api-vendors.md)).
- [x] **Least-Privilege Security:** Non-human user (`svc_tpih_api`), `Web service access only = true`, scoped `api_user` role, `record` + `REST_Endpoint` ACLs, and **OAuth 2.0** Application Registry ([Lab 03](../../hands-on-labs/third-party-intelligence-hub/03-postman-basic-auth-and-oauth2.md)).

### Phase 2: Companies House Spoke & Async Flow *(Completed in Labs 04–07)*
- [x] **Custom IntegrationHub Spoke** with `Companies_House_API` Connection & Credential Alias and `Companies House Backoff` Retry Policy ([Lab 07](../../hands-on-labs/third-party-intelligence-hub/07-custom-integrationhub-spoke-and-flow.md)).
- [x] **`Get Company`** and **`Get Officers`** Actions + Flow (`TPIH Enrich Vendor via Spoke`) logging `endpoint`, `duration_ms`, `attempt`, and `vendor`.
- [ ] **Feature 2.1 — Add `Get Filings` Action & Schema Updates:** ([Implementation Guide](./docs/01-schema-updates-and-get-filings.md)) Query `/company/{company_number}/filing-history?items_per_page=5`, save `officers_summary` & `filings_summary` on Vendor, create the `Risk Signal` table, and auto-create a **`Risk Signal`** if `ch_status != 'active'`.

### Phase 3: Risk Signal Engine & NIST NVD CVE 2.0 *(Next Up!)*
- [ ] **Feature 3.1 — Create `Risk Signal` Table & Vendor `declared_products` field** (plus ACLs for `api_user` / risk analyst).
- [ ] **Feature 3.2 — `Get NVD CVEs` Spoke Action / Client:** Query `https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=<product>&resultsPerPage=10` (respecting NVD rate limits) and upsert `Risk Signal` records deduplicated by `vendor + cve_id`.
- [ ] **Feature 3.3 — Wire CVE Scan into Flow:** When a Vendor has `declared_products` (e.g., `nginx, openssl`), automatically create `Risk Signal` rows for `HIGH`/`CRITICAL` CVEs (`CVSS >= 7.0`).

### Phase 4: Resilience, Dashboard & Optional Docker On-Prem Mock
- [ ] **Feature 4.1 — Bridge Flow Error Handler → Retry Queue:** Ensure permanent Spoke failures drop into `Retry Queue` for the 5-minute Scheduled Job (`1 → 5 → 15m` backoff).
- [ ] **Feature 4.2 — Mock Procurement Node/Express App** *(optional folder `./mock-procurement-app/`)* calling `v1/vendors` via OAuth 2.0, plus an **on-prem mock container** called via Docker MID Server ([Lab 08](../../hands-on-labs/third-party-intelligence-hub/08-docker-mid-server-and-ecc-queue.md)).
- [ ] **Feature 4.3 — Success & Failure Dashboard:** Platform Analytics / Workspace Dashboard showing:
  1. Integration Success vs. Failure Rate (`200/404` vs `429/5xx/0`)
  2. Average API Latency (`duration_ms`) by Endpoint
  3. Active `Retry Queue` Backlog (`queued` / `failed`)
  4. Open `Risk Signals` by Severity (`critical` / `high` / `medium`)
- [ ] **Feature 4.4 — ATF Tests & GitHub Source Control Export:** Positive + negative (`403`) ATF checks and Scoped App linked/committed to `ServiceNow-upskill`.

---

## 5. Folder Structure (Growing Feature-by-Feature)
```text
projects/third-party-intelligence-hub/
├── README.md                    # Architecture, data model, and feature checklist
├── docs/                        # Feature specs & API contracts (added per feature)
├── scripts/                     # Reference Script Includes, Business Rules & ATF scripts
└── mock-procurement-app/        # Optional Node/Express OAuth client & on-prem Docker mock
```
