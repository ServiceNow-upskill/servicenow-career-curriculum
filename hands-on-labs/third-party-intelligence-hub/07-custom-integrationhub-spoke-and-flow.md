# Lab 07: Custom IntegrationHub Spoke (`Get Company` & `Get Officers`), Connection Alias, Retry Policy & Flow

> **Project:** `Third-Party Intelligence Hub` (Scoped App)  
> **Module:** `02 - IntegrationHub & Event-Driven Automation` (`2.1`–`2.3`)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-16`

---

## Goal
Upgrade your Companies House integration from raw `RESTMessageV2` scripts into a **reusable IntegrationHub Spoke** inside **`Third-Party Intelligence Hub`**:
1. Create a **Connection & Credential Alias (`sys_alias`)**, **Credential**, and **HTTP(s) Connection**.
2. Create a **Retry Policy** for `429` and `5xx` responses.
3. Build two Actions in **Workflow Studio / Flow Designer (Action Designer)**:
   - **`Get Company`** (`GET /company/{company_number}`)
   - **`Get Officers`** (`GET /company/{company_number}/officers`)
4. Call both Actions from a **Flow** triggered on Vendor creation (with **Error Handler** + **Integration Log**).

---

## Step 1: Create the Credential, Connection & Alias
Set your **Application Picker** to **`Third-Party Intelligence Hub`**.

1. **Create the Credential:**
   - Navigate to **Connections & Credentials > Credentials > New** (`discovery_credentials`).
   - Pick **Basic Auth Credentials** (`basic_auth_credentials`):
     - **Name:** `Companies House API Key`
     - **User name:** `<your Companies House API key>`
     - **Password:** *(leave blank)*
   - *(Fallback if the Basic Auth form refuses a blank password: create an **API Key Credentials** record instead, set **API Key** = `'Basic ' + <Base64 of "YOUR_API_KEY:">`, and bind it to the `Authorization` header in Step 3!)*
2. **Create the Connection & Credential Alias:**
   - Navigate to **Connections & Credentials > Connection & Credential Aliases > New** (`sys_alias`).
   - **Name:** `Companies_House_API` *(ServiceNow prefixes `x_2275649_third_0.Companies_House_API`)*
   - **Type:** `Connection and Credential`
   - **Connection type:** `HTTP`
   - Click **Submit**, then reopen it.
3. **Link an HTTP(s) Connection to the Alias:**
   - Under the **Connections** related list, click **New** (`http_connection`):
     - **Name:** `Companies House Prod`
     - **Credential:** `Companies House API Key` *(from Step 1)*
     - **Connection URL:** `https://api.company-information.service.gov.uk`
   - Click **Submit**.

---

## Step 2: Create a Retry Policy (`429` and `5xx`)
1. Navigate to **IntegrationHub > Retry Policies > New** (or **Flow Designer > Retry Policies**, table `sys_retry_policy`).
2. Configure:
   - **Name:** `Companies House Backoff`
   - **Connection type:** `HTTP`
   - **Retry condition:** Status codes **`429, 500, 502, 503, 504`** (and connection timeouts)
   - **Max retry:** `3`
   - **Retry interval:** Exponential / `60` seconds base (respects `Retry-After` when returned)
3. Click **Submit**.

---

## Step 3: Build Action 1 — `Get Company`
Open **Workflow Studio** (or **Process Automation > Flow Designer**) → **New > Action**:
- **Action name:** `Get Company` | **Application:** `Third-Party Intelligence Hub`

1. **Inputs:**
   - `company_number` (`String`, Mandatory = `true`)
2. **Step 1 — Script Step (`Start Timer`):**
   - Click **`+`** → **Utilities > Script** to capture `start_ms` before the HTTP call (Flow Designer REST Steps don't output `duration_ms` as a pill).
   - **Output Variable:** `start_ms` (`String`)
   - **Script:**
     ```javascript
     (function execute(inputs, outputs) {
       outputs.start_ms = String(new Date().getTime());
     })(inputs, outputs);
     ```
3. **Step 2 — REST Step:**
   - **Connection:** `Use Connection Alias` → select **`Companies_House_API`**
   - **Build Request:** `Manually`
   - **Resource Path:** Type `/company/` then drag the **`Inputs → company_number`** pill directly after the slash (no `+` sign): `/company/[company_number]`
   - **HTTP Method:** `GET`
   - **Headers:** `Accept` = `application/json` *(plus `Authorization` = Credential Value if using the API Key fallback)*
   - **Timeout:** `10000` ms
   - **Retry Policy:** Select **`Companies House Backoff`**
   - **Error Handling (Important!):** Under **Error Evaluation**, check **"Don't treat as error"** for `404` (or evaluate `status_code` cleanly) so a `404` company number doesn't crash the Flow before we set `ch_status = "not found"`.
4. **Step 3 — Script Step** *(Use a Script Step instead of a JSON Parser Step)*:
   - *Why Script Step instead of JSON Parser?* A JSON Parser Step expects a fixed `200` JSON schema and will fail if `404` returns a different payload without `company_status`. A Script Step handles `200`, `404`, and empty/malformed responses cleanly while computing `duration_ms` and `endpoint`.
   - Click **`+`** below the REST Step → **Utilities > Script**.
   - **Input Variables** (top of Script Step):
     - `start_ms` (`String`) ← pill `1 - Start Timer → start_ms`
     - `company_number` (`String`) ← pill `Inputs → company_number`
     - `status_code` (`Integer`) ← pill `2 - REST Step → Status Code`
     - `response_body` (`String`) ← pill `2 - REST Step → Response Body`
   - **Script:**
     ```javascript
     (function execute(inputs, outputs) {
       outputs.company_status = '';
       outputs.company_name = '';
       outputs.duration_ms = new Date().getTime() - Number(inputs.start_ms || 0);
       outputs.endpoint = 'https://api.company-information.service.gov.uk/company/' + (inputs.company_number || '').trim();

       var code = parseInt(inputs.status_code, 10);
       if (code === 404) {
         outputs.company_status = 'not found';
         return;
       }

       if (code !== 200 || !inputs.response_body) {
         return;
       }

       try {
         var parsed = JSON.parse(inputs.response_body);
         outputs.company_status = parsed.company_status || 'unknown';
         outputs.company_name = parsed.company_name || '';
       } catch (ex) {
         outputs.company_status = 'parse_error';
       }
     })(inputs, outputs);
     ```
   - **Output Variables** (bottom of Script Step):
     - `company_status` (`String`)
     - `company_name` (`String`)
     - `duration_ms` (`Integer`)
     - `endpoint` (`String`)
5. **Action Outputs** (left sidebar → **Outputs**):
   - `status_code` (`Integer`) ← `2 - REST Step → Status Code`
   - `company_status` (`String`) ← `3 - Script Step → company_status`
   - `company_name` (`String`) ← `3 - Script Step → company_name`
   - `duration_ms` (`Integer`) ← `3 - Script Step → duration_ms`
   - `endpoint` (`String`) ← `3 - Script Step → endpoint`
   - `raw_response` (`String`) ← `2 - REST Step → Response Body`
6. Click **Test** with `00445790` (Tesco) and `99999999` (fake), then **Publish**.

---

## Step 4: Build Action 2 — `Get Officers`
Create a second **New > Action** in **`Third-Party Intelligence Hub`**:
- **Action name:** `Get Officers`

1. **Inputs:**
   - `company_number` (`String`, Mandatory = `true`)
2. **Step 1 — REST Step:**
   - **Connection Alias:** `Companies_House_API`
   - **Resource Path:** Type `/company/`, insert **`Inputs → company_number`** pill, then type `/officers`: `/company/[company_number]/officers`
   - **HTTP Method:** `GET` | **Header:** `Accept = application/json` | **Retry Policy:** `Companies House Backoff`
3. **Step 2 — Script Step** *(extract active directors cleanly)*:
   - Input variable `response_body` ← `Step 1 → Response Body`, `status_code` ← `Step 1 → Status Code`
   - Output variables: `officer_count` (`Integer`), `active_directors` (`String`)
   ```javascript
   (function execute(inputs, outputs) {
     outputs.officer_count = 0;
     outputs.active_directors = '';
     if (parseInt(inputs.status_code, 10) !== 200 || !inputs.response_body) {
       return;
     }
     var data = JSON.parse(inputs.response_body);
     var items = data.items || [];
     var active = [];
     for (var i = 0; i < items.length; i++) {
       if (!items[i].resigned_on && items[i].name) {
         active.push(items[i].name + ' (' + (items[i].officer_role || 'officer') + ')');
       }
     }
     outputs.officer_count = active.length;
     outputs.active_directors = active.slice(0, 10).join('; ');
   })(inputs, outputs);
   ```
4. **Outputs:** `status_code`, `officer_count`, `active_directors`, `raw_response`.
5. **Test** with `00445790`, then **Publish**.

---

## Step 5: Call Both Actions from a Flow (`TPIH Enrich Vendor via Spoke`)
> **Before activating this Flow:** Temporarily set Lab 05's Business Rule (`TPIH Queue Vendor Enrichment`) to **Active = `false`** so both mechanisms don't enrich the same Vendor twice!

1. In **Workflow Studio / Flow Designer**, click **New > Flow**:
   - **Flow name:** `TPIH Enrich Vendor via Spoke`
   - **Application:** `Third-Party Intelligence Hub`
   - **Run as:** `System User`
2. **Trigger:**
   - **Record:** `Created` (or `Created or Updated`)
   - **Table:** `x_2275649_third_0_vendor`
   - **Condition:** `Company Number` `is not empty`
3. **Actions:**
   1. **`Get Company`** (`company_number` = `Trigger → Vendor Record → Company Number`).
   2. **`Create Record`** in `x_2275649_third_0_integration_log` (log the `Get Company` call: `direction = outbound`, `method = GET`, `endpoint = Get Company → endpoint`, `duration_ms = Get Company → duration_ms`, `attempt = 1`, `status_code`, **`vendor = Trigger → Vendor Record`** *(Reference field requires a `sys_id`/Record pill—do NOT map `company_name` string or it stays blank!)*, truncated `response`).
   3. **`If`** `Get Company → status_code` **is** `200`:
      - Call **`Get Officers`** (`company_number` = `Trigger → Vendor Record → Company Number`).
      - **`Create Record`** in `x_2275649_third_0_integration_log` for `Get Officers` (including `endpoint`, `duration_ms`, and `attempt = 1`).
      - **`Update Record`** (`Trigger → Vendor Record`): set `ch_status = Get Company → company_status` and `last_enriched = Now`.
   4. **`Else If`** `Get Company → status_code` **is** `404`:
      - **`Update Record`** (`Trigger → Vendor Record`): set `ch_status = not found` and `last_enriched = Now`.
4. **Enable Flow Error Handler** (bottom-left toggle in Flow Designer):
   - Add a **Create Record** step in `Integration Log` capturing `Flow Error Status → Message` (and optionally queueing a `Retry Queue` row for long-term replay) so unexpected failures are always audited.
5. **Save & Activate**, then insert a new Vendor (e.g., `PROC-00520`, `company_number = 00445790`) and inspect **Executions** in Flow Designer!

---

## Simple Explanation: Why Move From Lab 04/05's Script to This Spoke (And Trade-Offs)?
- **Does this Flow replace Lab 05's deactivated Business Rule?** **Yes.** Both asynchronously enrich new Vendors on save; leaving both active would double-call Companies House. *(Set the Flow trigger to **Created or Updated** with `Company Number is not empty` + `Company Number changes` for full parity with Lab 05.)*
- **Reusability:** Now *any* Flow, Subflow, or Brazil **AI Agent** can drag-and-drop `Get Company` and `Get Officers` without copying `RESTMessageV2` boilerplate.
- **Zero-Edit Environment Promotion:** Because both Actions reference `Companies_House_API` (`sys_alias`), Dev uses Sandbox credentials and Prod uses Live credentials without touching the Flow.
- **Declarative Resilience & Observability:** Flow Designer **Executions** visually show every step's inputs, outputs, HTTP status, and Retry Policy attempts in one place.
- **Trade-Offs to Know for Interviews:** Spoke REST Steps consume **IntegrationHub transactions** (so for 500k nightly bulk calls, Lab 04/05's `RESTMessageV2` + `Event` avoids IH quota burn), and custom **`Retry Queue`** tables are still useful when an API outage lasts hours beyond short Retry Policy windows.
