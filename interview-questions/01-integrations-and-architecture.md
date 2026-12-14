# Interview Questions: Integrations, Security & Architecture (Simplified Answers)

> **Target Level:** `Mid-Level` / `Junior-Senior`  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-14`

---

### 1. A partner pushes 50,000 assets nightly. Table API, Import Set API or Scripted REST, and why?
**Short Answer:** **Import Set API** (often paired with **IntegrationHub ETL / CMDB IRE** if those assets are CMDB CIs).

- **Why not Table API?** Writing 50,000 rows straight into `alm_asset` or `cmdb_ci` skips data cleansing, couples the partner to internal ServiceNow column names, and risks creating thousands of duplicate assets.
- **Why not Scripted REST API alone?** Scripted REST is great for custom real-time webhooks, but writing custom loops to parse and upsert 50,000 rows nightly is reinventing what Import Sets already do natively.
- **Why Import Set API?** It drops the 50,000 rows safely into a **staging table** first (`sys_import_set_row`), gives you automatic audit/error logs, lets **Transform Maps / Robust Import Set ETL** clean bad rows (`onBefore`), deduplicate via an **indexed Coalesce** (or **IRE** for CMDB), and process in controlled batches.
- **Your Lab Proof:** *"In my Third-Party Intelligence Hub project, I used an Import Set + `onBefore` validation + indexed `vendor_id` Coalesce so bulk loads stay idempotent and reject bad rows before touching production."*

---

### 2. How does a MID Server talk to the instance, and why does it need no inbound firewall rules?
**Short Answer:** The MID Server sits *inside* your private network and **initiates all communication outbound over HTTPS (port 443)** to ServiceNow's **ECC Queue** (`ecc_queue`).

- **How it works:**
  1. ServiceNow needs something inside your network (e.g., an internal SQL query or AD reset) and writes an **`output`** record to `ecc_queue`.
  2. The MID Server keeps a persistent outbound connection via **AMB** (Asynchronous Message Bus) / HTTPS 443 polling, grabs the job, runs it locally inside your LAN, and posts the result back to `ecc_queue` as an **`input`** record.
- **Why no inbound firewall rules?** Because firewalls block strangers trying to dial *in* from the internet, but allow internal servers to make normal outbound HTTPS (`443`) calls—just like a browser opening a secure website.

---

### 3. How do you stop an eBonding integration from looping updates?
**Short Answer:** Use a **dedicated integration service account** and check **`sys_updated_by != integration_account`** before sending any outbound update.

- **How it works:**
  1. When Vendor B updates your Incident via your Inbound Scripted REST API, they authenticate as `svc_ebond_vendor`.
  2. Your Outbound Business Rule / Flow checks: *"Was this update made by `svc_ebond_vendor`?"* If **yes**, stop immediately—do not echo it back!
- **Extra Senior Guardrails:** Also compare payload/field values (only send if a synced field actually changed) and store a `correlation_id` so both sides stay cleanly linked.

---

### 4. What is wrong with a synchronous outbound call in a `before-update` Business Rule? Redesign it.
**Short Answer:** It **freezes the user's screen**, risks **semaphore (thread) exhaustion**, and **breaks the user's save** if the external API is slow or down.

- **What's wrong:**
  1. **UI Latency:** If the external API takes 10 seconds (or 30s timeout), the user stares at a spinning browser on every save.
  2. **Coupled Failure:** If the external API throws an unhandled exception, the database update can fail or roll back.
  3. **No Committed Record Yet:** In a `before` rule, the update isn't even committed to the DB yet!
- **The Redesign (what you built in Lab 05!):**
  1. **Register an Event** (e.g., `x_2275649_third_0.vendor.enrich`).
  2. **`After` Business Rule** (takes ~1–2 ms) checks if the relevant field changed and calls `gs.eventQueue(...)`.
  3. **Script Action** (or **Background Flow / Async BR**) picks up the event asynchronously, calls the external API with `setHttpTimeout(10000)`, logs to **Integration Log**, and queues transient `429`/`5xx` failures into a **Retry Queue** (`1 → 5 → 15 min` backoff).

---

### 5. What problem do Connection and Credential Aliases solve?
**Short Answer:** They **separate your code/flows from environment-specific URLs and passwords** so you never edit a Flow in Production.

- **The Problem:** Without an Alias, if you hardcode `https://sandbox.jira.com` and a Dev API token in a Flow, promoting that Flow to Test or Prod either hits the wrong system or forces an admin to manually unlock and edit Production Flows (creating skipped-upgrade debt and security risk).
- **The Solution:** Your Flow/Spoke points to a single **Alias (`sys_alias`)** that travels in Update Sets/Git, while **Dev, Test, and Prod each have their own local Connection URL and Credential/OAuth record** plugged into that Alias.

---

### 6. How do you secure a Scripted REST API?
**Short Answer:** Layer **Identity, Least-Privilege Roles, ACLs, Input Validation, and Rate Limits** (defense in depth).

1. **Authentication:** Require **OAuth 2.0** (Client Credentials or JWT Bearer—never Basic Auth in prod) using a dedicated **non-human user** (`Web service access only = true`, `Password needs reset = false`).
2. **Authorization (Two Locks):** Require **both** a `REST_Endpoint` `execute` ACL (the API front door) **and** table/field `record` ACLs enforced via **`GlideRecordSecure`** (not plain `GlideRecord`, which bypasses ACLs!).
3. **Least-Privilege Scoped Role:** Give the integration user a custom scoped role (`api_user`)—never `admin` or `itil`.
4. **Payload & Abuse Protection:** Validate required fields/regex, allowlist `PATCH` fields, return small DTOs (never full `GlideRecord` dumps), verify webhook HMAC headers, and enable **REST Rate Limiting** (`sys_ws_rate_limit`).

---

### 7. Spoke vs. `RESTMessageV2`: trade-offs, including licensing and transactions
**Short Answer:** **Spokes** are faster to reuse and monitor visually, while **`RESTMessageV2`** gives full pro-code control and avoids IntegrationHub transaction licensing when you need custom logic.

| Factor | IntegrationHub Spoke | Scripted `RESTMessageV2` |
| --- | --- | --- |
| **Licensing & Transactions** | Consumes **IntegrationHub transactions** (metered per Action execution by tier: Starter / Standard / Pro / Enterprise). | Uses core platform scripting—does **not** consume IntegrationHub transaction quotas (though it runs in normal worker threads). |
| **Maintenance & Reusability** | Drag-and-drop in Flow Designer; non-coders can reuse Actions; built-in **Retry Policies**, **Payload Builder**, and **Alias** support. | Requires JS developers to maintain Script Includes, manual retry queues, and JSON parsing. |
| **Observability** | Rich step-by-step **Flow Execution Details** out of the box. | Requires custom logging (like your **Integration Log** table in Lab 04). |
| **When to pick which** | Standard SaaS connectors (Jira, Slack, Entra ID) or reusable enterprise actions when licensed. | Ultra-custom retry/backoff rules, custom HMAC/crypto, high-frequency loops where IH transaction quotas matter, or strict pro-code pipelines. |

---

### 8. How would you handle an API that rate-limits at 100 requests a minute?
**Short Answer:** **Never burst 500 calls at once, never `gs.sleep()`, and use a paced Queue + `Retry-After` backoff.**

1. **Throttle / Pace Outbound Batches:** Don't fire 500 calls in a tight loop. Queue records (like your **Retry Queue** or a Scheduled Job) and process **bounded batches** (e.g., `setLimit(50)` or `80` every minute—staying safely under 100/min).
2. **Honour `429` + `Retry-After`:** When the API returns `HTTP 429 Too Many Requests`, read the `Retry-After` response header (as you did in Lab 04!), pause *that* record by setting `next_retry_at = now + Retry-After`, and free the worker thread immediately (never `gs.sleep()`!).
3. **Cache & Deduplicate:** Cache read-heavy lookups (e.g., don't re-enrich a Vendor if `last_enriched` is within the last 24 hours) and use **idempotency** so retries don't waste quota.
4. **If Using IntegrationHub:** Attach a **Retry Policy** that explicitly retries on `429` with exponential backoff + jitter.
