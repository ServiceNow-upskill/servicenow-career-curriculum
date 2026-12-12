# Lab 04: Outbound REST to Companies House — Credentials, Timeouts, Non-Blocking Retry Queue & Integration Logging

> **Project:** `Third-Party Intelligence Hub` (Scoped App)  
> **Module:** `01 - Enterprise Integrations` (`1.3 Outbound REST`)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-12`

---

## Goal
Build a resilient outbound integration to the **UK Companies House REST API** (`CompaniesHouseClient`) that:
1. Keeps API keys **out of scripts** (using a Basic Auth profile or a private `password2` System Property).
2. Enforces `setHttpTimeout(10000)` so slow responses never hang worker threads.
3. Logs **every single call** (success or failure) to your **Integration Log** table.
4. Handles errors cleanly without `gs.sleep()` or `while` loops:
   - **`200`** → saves `ch_status` and `last_enriched` on the Vendor record.
   - **`404`** → sets `ch_status = "not found"` (permanent, no retry).
   - **`429` / `5xx` / timeout** → queues a **Retry Queue** record with **1, 5, 15 minute** backoff (giving up after **3 attempts**), honouring `Retry-After` if returned.
5. Processes due retries automatically via a **5-minute Scheduled Job**.

---

## Step 1: Verify Your Exact Scoped Table Names
Check **System Definition > Tables** (`sys_db_object.list`) filtered by **Application = `Third-Party Intelligence Hub`** and note your exact table names (for example, `x_2275649_third_0_vendor`, `x_2275649_third_0_integration_log`, `x_2275649_third_0_retry_queue`) and exact column names on each.

---

## Step 2: Create the Outbound REST Message & Credential
1. Navigate to **System Web Services > Outbound > REST Message > New** (in **`Third-Party Intelligence Hub`** scope):
   - **Name:** `Companies House API`
   - **Endpoint:** `https://api.company-information.service.gov.uk`
2. **Authentication (Zero Keys in Scripts):**
   - Under **Authentication type**, select **Basic**.
   - Click the magnifying glass on **Basic auth profile** → **New**:
     - **Name:** `Companies House API Key`
     - **Username:** `<your Companies House API key>`
     - **Password:** *(leave blank)*
   - **If ServiceNow refuses to save a Basic Auth profile with a blank password:**
     1. Set **Authentication type** on the REST Message to **No authentication**.
     2. Create a private System Property (`sys_properties.list` → **New**):
        - **Name:** `x_2275649_third_0.ch_api_key` *(match your app scope prefix)*
        - **Type:** `password2` *(encrypted via KMF!)*
        - **Is private:** `true` *(never exported in Update Sets)*
        - **Value:** `<your Companies House API key>`
     3. Our `CompaniesHouseClient` script below checks if that property is set and builds `'Basic ' + gs.base64Encode(key + ':')` automatically!
3. Save the REST Message, then under **HTTP Methods** click **New** (or edit the default `Default GET`):
   - **Name:** `Get Company`
   - **HTTP method:** `GET`
   - **Endpoint:** `https://api.company-information.service.gov.uk/company/${company_number}`
   - Under **HTTP Request > HTTP Headers**, add `Accept` = `application/json`.
   - Click **Update**.

---

## Step 3: Build `CompaniesHouseClient` Script Include
Navigate to **System Definition > Script Includes > New** (in **`Third-Party Intelligence Hub`** scope):
- **Name:** `CompaniesHouseClient`
- **Accessible from:** `This application scope only`
- **Script:**

```javascript
var CompaniesHouseClient = Class.create();
CompaniesHouseClient.prototype = {
  initialize: function() {
    // Update these 3 constants to match your exact PDI table names
    this.VENDOR_TABLE = 'x_2275649_third_0_vendor';
    this.LOG_TABLE = 'x_2275649_third_0_integration_log';
    this.RETRY_TABLE = 'x_2275649_third_0_retry_queue';

    this.REST_MSG_NAME = 'x_2275649_third_0.Companies House API';
    this.HTTP_METHOD_NAME = 'Get Company';
    this.API_KEY_PROP = 'x_2275649_third_0.ch_api_key';

    this.BACKOFF_MINUTES = [1, 5, 15]; // Attempt 1->1m, 2->5m, 3->15m
    this.MAX_ATTEMPTS = 3;
  },

  /**
   * Enrich a single Vendor record by sys_id.
   * @param {string} vendorSysId
   * @param {number} [attempt=1] - Current attempt number (1-based)
   * @param {string} [retryQueueSysId] - Optional Retry Queue sys_id when called by Scheduled Job
   * @returns {object} { outcome: 'enriched'|'not_found'|'queued_retry'|'failed'|'skipped', statusCode: number }
   */
  enrich: function(vendorSysId, attempt, retryQueueSysId) {
    attempt = attempt || 1;

    var vendorGr = new GlideRecord(this.VENDOR_TABLE);
    if (!vendorGr.get(vendorSysId)) {
      return { outcome: 'skipped', statusCode: 0 };
    }

    var companyNumber = (vendorGr.getValue('company_number') || '').trim().toUpperCase();
    if (!companyNumber) {
      return { outcome: 'skipped', statusCode: 0 };
    }

    var endpointUrl = 'https://api.company-information.service.gov.uk/company/' + companyNumber;
    var startMs = new Date().getTime();
    var statusCode = 0;
    var rawBody = '';
    var errorMsg = '';
    var retryAfterHeader = '';

    try {
      var req = new sn_ws.RESTMessageV2(this.REST_MSG_NAME, this.HTTP_METHOD_NAME);
      req.setHttpTimeout(10000);
      req.setStringParameterNoEscape('company_number', companyNumber);

      // Fallback if Basic Auth Profile could not be saved with a blank password
      var apiKey = gs.getProperty(this.API_KEY_PROP, '');
      if (apiKey) {
        req.setRequestHeader('Authorization', 'Basic ' + gs.base64Encode(apiKey + ':'));
      }

      var res = req.execute();
      statusCode = res.getStatusCode();
      rawBody = res.getBody() || '';
      retryAfterHeader = res.getHeader('Retry-After') || '';
      if (statusCode >= 400) {
        errorMsg = res.getErrorMessage() || ('HTTP ' + statusCode);
      }
    } catch (ex) {
      statusCode = 0;
      errorMsg = ex.message || 'Outbound REST execution exception';
    }

    var durationMs = new Date().getTime() - startMs;

    // Always write 1 Integration Log row per call, whatever the outcome
    this._writeLog(vendorSysId, endpointUrl, 'GET', statusCode, durationMs, attempt, errorMsg, rawBody);

    // 1. Success (200)
    if (statusCode === 200) {
      var parsed = {};
      try {
        parsed = JSON.parse(rawBody);
      } catch (parseEx) {
        parsed = {};
      }
      vendorGr.setValue('ch_status', parsed.company_status || 'unknown');
      vendorGr.setValue('last_enriched', new GlideDateTime().getValue());
      vendorGr.update();
      this._markRetryDone(retryQueueSysId);
      return { outcome: 'enriched', statusCode: 200 };
    }

    // 2. Permanent Not Found (404) - do NOT retry
    if (statusCode === 404) {
      vendorGr.setValue('ch_status', 'not found');
      vendorGr.setValue('last_enriched', new GlideDateTime().getValue());
      vendorGr.update();
      this._markRetryDone(retryQueueSysId);
      return { outcome: 'not_found', statusCode: 404 };
    }

    // 3. Transient failure (429, 5xx, or network/timeout statusCode === 0)
    if (statusCode === 429 || statusCode >= 500 || statusCode === 0) {
      return this._scheduleOrFailRetry(vendorSysId, attempt, retryAfterHeader, retryQueueSysId, statusCode);
    }

    // 4. Other non-retryable 4xx (e.g. 400/401/403)
    this._markRetryFailed(retryQueueSysId, attempt);
    return { outcome: 'failed', statusCode: statusCode };
  },

  _scheduleOrFailRetry: function(vendorSysId, attempt, retryAfterHeader, retryQueueSysId, statusCode) {
    if (attempt >= this.MAX_ATTEMPTS) {
      this._markRetryFailed(retryQueueSysId, attempt);
      if (!retryQueueSysId) {
        this._upsertRetryRow(vendorSysId, attempt, 'failed', null);
      }
      return { outcome: 'failed', statusCode: statusCode };
    }

    var nextRetryGdt = this._computeNextRetryTime(attempt, retryAfterHeader);
    if (retryQueueSysId) {
      var rq = new GlideRecord(this.RETRY_TABLE);
      if (rq.get(retryQueueSysId)) {
        rq.setValue('attempt', attempt);
        rq.setValue('next_retry_at', nextRetryGdt.getValue());
        rq.setValue('state', 'queued');
        rq.update();
      }
    } else {
      this._upsertRetryRow(vendorSysId, attempt, 'queued', nextRetryGdt);
    }
    return { outcome: 'queued_retry', statusCode: statusCode };
  },

  _computeNextRetryTime: function(attempt, retryAfterHeader) {
    var gdt = new GlideDateTime();
    var delaySeconds = 0;

    // Honour Retry-After header (numeric seconds) if returned
    var parsedRetryAfter = parseInt((retryAfterHeader || '').trim(), 10);
    if (!isNaN(parsedRetryAfter) && parsedRetryAfter > 0) {
      delaySeconds = parsedRetryAfter;
    } else {
      var idx = Math.min(attempt - 1, this.BACKOFF_MINUTES.length - 1);
      delaySeconds = this.BACKOFF_MINUTES[idx] * 60;
    }

    gdt.addSeconds(delaySeconds);
    return gdt;
  },

  _upsertRetryRow: function(vendorSysId, attempt, state, nextRetryGdt) {
    var rq = new GlideRecord(this.RETRY_TABLE);
    rq.initialize();
    rq.setValue('vendor', vendorSysId);
    rq.setValue('attempt', attempt);
    rq.setValue('state', state);
    if (nextRetryGdt) {
      rq.setValue('next_retry_at', nextRetryGdt.getValue());
    }
    rq.insert();
  },

  _markRetryDone: function(retryQueueSysId) {
    if (!retryQueueSysId) return;
    var rq = new GlideRecord(this.RETRY_TABLE);
    if (rq.get(retryQueueSysId)) {
      rq.setValue('state', 'done');
      rq.update();
    }
  },

  _markRetryFailed: function(retryQueueSysId, attempt) {
    if (!retryQueueSysId) return;
    var rq = new GlideRecord(this.RETRY_TABLE);
    if (rq.get(retryQueueSysId)) {
      rq.setValue('attempt', attempt);
      rq.setValue('state', 'failed');
      rq.update();
    }
  },

  _writeLog: function(vendorSysId, endpoint, method, statusCode, durationMs, attempt, errorMsg, rawBody) {
    var logGr = new GlideRecord(this.LOG_TABLE);
    logGr.initialize();
    logGr.setValue('direction', 'outbound');
    logGr.setValue('endpoint', endpoint);
    logGr.setValue('method', method);
    logGr.setValue('status_code', statusCode);
    logGr.setValue('duration_ms', durationMs);
    logGr.setValue('attempt', attempt);
    logGr.setValue('error', (errorMsg || '').substring(0, 500));
    logGr.setValue('vendor', vendorSysId);
    logGr.setValue('response', (rawBody || '').substring(0, 1000));
    logGr.insert();
  },

  type: 'CompaniesHouseClient'
};
```
*(Verify the truncated response column name on your Integration Log table—replace `'response'` in `_writeLog` if you named it `truncated_response` or `response_body`, and update `this.REST_MSG_NAME` to match your exact scope prefix.)*

---

## Step 4: Create the 5-Minute Retry Queue Scheduled Job
1. Navigate to **System Definition > Scheduled Jobs > New** → **Automatically run a script of your choosing** (`sysauto_script`).
2. Configure:
   - **Name:** `TPIH Process Retry Queue`
   - **Run:** `Periodically`
   - **Repeat interval:** `00:05:00` (every 5 minutes)
   - **Active:** `true`
   - **Run this script:**

```javascript
(function processDueRetries() {
  var client = new CompaniesHouseClient();
  var now = new GlideDateTime();

  var rq = new GlideRecord(client.RETRY_TABLE);
  rq.addQuery('state', 'queued');
  rq.addQuery('next_retry_at', '<=', now.getValue());
  rq.orderBy('next_retry_at');
  rq.setLimit(50); // Process in bounded batches per run
  rq.query();

  while (rq.next()) {
    var nextAttempt = parseInt(rq.getValue('attempt'), 10) + 1;
    client.enrich(rq.getValue('vendor'), nextAttempt, rq.getUniqueValue());
  }
})();
```

---

## Step 5: Test All 3 Outcomes (Acceptance Criteria)
Run this in **System Definition > Scripts - Background** (Scope: **`Third-Party Intelligence Hub`**):

1. **Real Company Number (e.g. `00445790` — Tesco PLC):**
   ```javascript
   var v = new GlideRecord('x_2275649_third_0_vendor');
   v.get('vendor_id', 'PROC-00001'); // Ensure company_number = '00445790'
   gs.info(JSON.stringify(new CompaniesHouseClient().enrich(v.getUniqueValue())));
   ```
   - Expect: `outcome: "enriched"`, `ch_status = "active"`, `last_enriched` populated, and 1 `Integration Log` row (`200`).

2. **Fake Company Number (e.g. `99999999`):**
   - Expect: `outcome: "not_found"`, `ch_status = "not found"`, 1 `Integration Log` row (`404`), and **0** `Retry Queue` rows.

3. **Forced Transient Error (Bad Host or Mock `500`/`429`):**
   - Temporarily change the `Get Company` HTTP Method endpoint to `https://invalid.host.test/company/${company_number}` (or a `https://httpstat.us/500` mock), run `enrich()`, then restore the real URL.
   - Expect: `outcome: "queued_retry"`, 1 `Integration Log` row (`0` or `500`), and 1 `Retry Queue` row with `state = queued`, `attempt = 1`, `next_retry_at = +1 minute`.
   - Wait 5 minutes (or click **Execute Now** on the Scheduled Job once `next_retry_at` passes) to watch `attempt` increment (`2` → `+5 min`, `3` → `failed`)!

---

## Deep Dive: Why Each Technical Decision Was Taken (& Alternatives)

### 1. Zero Hardcoded Secrets (Basic Auth Profile / Private `password2` Property)
- **Why:** Hardcoding API keys in a Script Include—or even a plain `string` System Property—exposes them in Git commits, Update Sets, and `sys_properties.list`. Using a **Basic Auth Profile** or a **private `password2` System Property** encrypts the secret at rest (via Key Management Framework) and keeps it out of Update Sets (`Is private = true`).
- **Alternatives:**
  - **IntegrationHub Connection & Credential Alias (`sys_alias`)** *(best for Spokes—replaces `RESTMessageV2` credentials cleanly across Dev/Test/Prod)*.
  - **OAuth 2.0 Client Credentials / JWT** *(preferred when the external API supports OAuth instead of static API keys)*.

### 2. `req.setHttpTimeout(10000)` + `try / catch` Around `req.execute()`
- **Why:** Without an explicit timeout, a hung remote server can tie up a ServiceNow worker thread (semaphore) for 30+ seconds. Wrapping `execute()` in `try/catch` ensures DNS failures or socket timeouts never throw an unhandled crash—they get caught, logged (`status_code = 0`), and queued for retry.
- **Alternatives:**
  - **`req.executeAsync()`:** Dispatches via the ECC Queue (and optionally a MID Server) so the script doesn't wait at all—great for fire-and-forget calls or on-prem MID calls, though it requires an extra Sensor/wait step if you need to inspect the HTTP status code.
  - **IntegrationHub REST Step:** Provides built-in timeout and retry settings declaratively.

### 3. Retry Queue Table + Scheduled Job Instead of `gs.sleep()` or `while` Loops
- **Why:** Calling `gs.sleep(60000)` or looping inside a script **locks an entire Java worker thread** doing nothing for minutes. If 20 vendors fail simultaneously, you exhaust the instance's semaphore pool and freeze ServiceNow for everyone! Writing a lightweight **Retry Queue** row (`next_retry_at`) frees the thread in milliseconds and survives instance restarts.
- **Alternatives:**
  - **IntegrationHub Retry Policies:** Built-in exponential backoff inside Flow Designer Actions (less custom code, ideal once you wrap this in a Spoke).
  - **`gs.eventQueueScheduled()`:** Schedules a Script Action to fire at an exact future `GlideDateTime` without polling every 5 minutes—great when you don't need a visible Retry Queue table for ops teams to inspect/re-run.

### 4. Exponential Backoff (`1 → 5 → 15` Mins) + `MAX_ATTEMPTS = 3` + Honouring `Retry-After`
- **Why:** Immediately retrying a `429` (Rate Limited) or `503` (Overloaded) API creates a "thundering herd" that keeps the partner down. Increasing delays (`1`, `5`, `15` mins) gives the API time to recover, capping at `3` prevents infinite zombie retries, and honouring the server's `Retry-After` header respects its exact cooldown window.

### 5. Treating `404` as Permanent (`"not found"`) vs. `429` / `5xx` / `0` as Transient
- **Why:** A `404` from Companies House means that company number does not exist—retrying it 3 times wastes API quota and clogs your Retry Queue. Saving `"not found"` + `last_enriched` records that the check ran and stops pointless retries.

### 6. Custom `Integration Log` (Truncated to 1,000 Chars) + Bounded Batch (`setLimit(50)`)
- **Why:** Logging *every* call (`200` and errors) with `duration_ms`, `status_code`, and `attempt` gives instant auditability per Vendor without digging through node logs. Truncating `rawBody` (`substring(0, 1000)`) prevents giant payloads from bloating your DB, and `setLimit(50)` on the Scheduled Job ensures a large outage backlog won't hog one 5-minute job window.
- **Alternatives:** ServiceNow's built-in **Outbound HTTP Requests (`sys_outbound_http_log`)** captures raw HTTP traffic for short-term debugging, but it isn't linked to your `Vendor` record, `attempt` counter, or custom business dashboards.
