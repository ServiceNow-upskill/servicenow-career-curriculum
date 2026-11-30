# 1.2 Inbound: Scripted REST APIs (and Table API vs. Import Set API vs. SRA)

> **Module:** `01 - Enterprise Integrations`  
> **Target Level:** `Mid-Level` / `Junior-Senior`  
> **ServiceNow Release Context:** `Brazil (2026)`  
> **Last Updated:** `2026-11-30`

---

## 1. In One Plain Sentence
A **Scripted REST API (SRA)** lets you build your own custom, locked-down HTTP endpoint inside ServiceNow—just like writing a custom `app.post('/api/v1/...')` route in Node.js/Express—so external apps follow *your* contract instead of poking directly into your database tables.

## 2. Everyday Analogy
Imagine a restaurant:
- **Table API** is letting customers walk straight into the kitchen and grab ingredients from any shelf. Fast, but dangerous if they touch the wrong thing!
- **Import Set API** is a delivery dock where suppliers drop raw crates so kitchen staff can inspect and unpack them safely later.
- **Scripted REST API** is a **trained front-desk receptionist with a custom menu**: you hand them a specific order form, they check your ID, verify the request makes sense, trigger multiple back-office steps cleanly, and hand you back a neat receipt (`202 Accepted` or `400 Bad Request`).

### Real-World Use Cases
1. **GitHub / Jira Webhook Receiver:** GitHub sends a nested JSON webhook whenever a Pull Request merges. You can't map that messy nested payload straight to a table column—an SRA verifies the `X-Hub-Signature-256` HMAC security header, extracts the ticket number, checks for duplicates (idempotency), and drops a clean row into a staging table.
2. **Third-Party Risk (TPRM) Portal Intake:** An external vendor security scanner sends a risk report containing 1 vendor + 12 security findings in one JSON payload. One SRA endpoint validates the payload and creates/updates all related records cleanly in one call.

## 3. How It Actually Works in ServiceNow
- **Navigation:** `System Web Services > Scripted Web Services > Scripted REST APIs`
- **Key objects:**
  - `request`: Read headers (`request.getHeader(...)`), path params (`request.pathParams`), query params (`request.queryParams`), and parsed JSON (`request.body.data`) or raw text (`request.body.dataString`).
  - `response`: Set HTTP status (`response.setStatus(201)`), headers, and JSON body (`response.setBody({...})`).
- **Best-practice features:** Built-in API versioning (`/api/x_scope/v1/vendor-risk`), dedicated scoped ACL roles (never `admin`), Inbound Rate Limits (`sys_ws_rate_limit`), and `GlideRecordSecure` if returning data.

## 4. Visual Mental Model
```mermaid
flowchart LR
  EXT["External App (GitHub / Jira / Scanner)"] -->|"POST /api/x_acme/v1/webhook + OAuth"| SRA["Scripted REST Resource"]
  SRA --> VAL{"1. Validate Header & JSON Schema"}
  VAL -->|"Invalid"| ERR["Return 400 Bad Request JSON"]
  VAL -->|"Valid"| STG["2. Insert into Import Set Staging Table"]
  STG --> OK["3. Return 202 Accepted + Tracking ID"]
```

## 5. Minimal Example (Only What Matters)
```javascript
(function process(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {
  var body = request.body.data;

  // 1. Validate required fields before touching any table
  if (!body || !body.external_id || !body.summary) {
    response.setStatus(400);
    response.setBody({ error: 'external_id and summary are required' });
    return;
  }

  // 2. Stage safely into an Import Set table (decoupled & upgrade-safe)
  var stageGr = new GlideRecord('x_acme_imp_devops_event');
  stageGr.initialize();
  stageGr.setValue('u_external_id', body.external_id);
  stageGr.setValue('u_summary', body.summary);
  stageGr.setValue('u_payload', request.body.dataString);
  var stagingId = stageGr.insert();

  // 3. Return clean domain response
  response.setStatus(202);
  response.setBody({ status: 'accepted', staging_sys_id: stagingId });
})(request, response);
```

## 6. Common Mistake vs. Senior Approach
| Common Mistake | Senior Approach |
| --- | --- |
| Giving an external app `itil` or `admin` and letting it hit `/api/now/table/incident` directly. | Build a versioned **Scripted REST API** with a least-privilege custom scoped role, OAuth 2.0, and Rate Limiting. |
| Doing heavy multi-table database updates synchronously inside the SRA while the caller waits. | Validate quickly in the SRA, insert into an **Import Set Staging Table**, and return `202 Accepted` immediately. |

---

## One-Paragraph Summary: Table API vs. Import Set API vs. Scripted REST API
Think of ServiceNow's three inbound REST options as three levels of control over who enters your house: the **Table API** (`/api/now/table/{table}`) gives external systems direct CRUD access to a live production table—making it quick for simple, trusted prototypes or read lookups, but risky for complex integrations because it tightly couples external apps to internal ServiceNow column names and skips data cleansing; the **Import Set API** (`/api/now/import/{staging_table}`) drops incoming records safely into a staging table where a Transform Map or IntegrationHub ETL cleans, validates, deduplicates (coalesce/IRE), and routes the data to target tables, making it the standard choice for structured bulk/record ingestion; and a **Scripted REST API** (`/api/x_scope/v1/...`) lets you write custom server-side endpoint logic (just like an Express.js route) with versioned URLs, custom JSON schemas, HMAC webhook signature checks, multi-table orchestration, and clean HTTP error responses—making it the go-to senior choice for external webhooks, third-party SaaS contracts, and tightly governed APIs (often writing straight into an Import Set staging table under the hood!).

## 7. 30-Second Interview Pitch
> *"I avoid exposing the OOTB Table API to external partners because it couples them to internal schema names and broad table roles. Instead, I build versioned Scripted REST APIs protected by OAuth 2.0, custom scoped roles, and rate limits—validating payloads and HMAC webhook headers up front, staging the payload into an Import Set table for async transformation, and returning clean `202 Accepted` or `400` responses."*
