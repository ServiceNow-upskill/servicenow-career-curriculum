# Lab 02: Scripted REST API (`v1/vendors`) — `GET`, `POST`, `PATCH`, Pagination & Error Handling

> **Project:** `Third-Party Intelligence Hub` (Scoped App)  
> **Module:** `01 - Enterprise Integrations` (`1.2 Inbound: Scripted REST APIs`)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-10`

---

## Goal
Build a versioned, scoped **Scripted REST API** (`v1/vendors`) with 4 resources (`GET /`, `GET /{id}`, `POST /`, `PATCH /{id}`) that:
- Uses **`vendor_id`** (e.g., `PROC-00042`) instead of internal `sys_id`s.
- Returns **small shaped objects** (`{ vendor_id, name, tier, ch_status }`) instead of raw database records.
- Implements **idempotent `POST`** (`200` if `vendor_id` already exists, `201` + `Location` header if newly created).
- Enforces **strict field allowlisting** on `PATCH` and proper **`400` / `404`** errors via `sn_ws_err`.

---

## Step 1: Create a Shared Helper Script Include (`VendorApiHelper`)
Instead of repeating lookup and response-shaping code in all 4 REST resources, put shared logic in one **Script Include** inside your **`Third-Party Intelligence Hub`** scope.

1. In **Studio** (or **System Definition > Script Includes > New**):
   - **Name:** `VendorApiHelper`
   - **Accessible from:** `This application scope only`
   - **Script:**

```javascript
var VendorApiHelper = Class.create();
VendorApiHelper.prototype = {
  initialize: function() {
    // Replace with your exact scoped Vendor table name if different
    this.VENDOR_TABLE = 'x_tpih_vendor';
  },

  /**
   * ServiceNow request.queryParams values are arrays (e.g. ['10']).
   * Safely extract a single string value.
   */
  getQueryParam: function(request, name) {
    var val = request.queryParams[name];
    if (Array.isArray(val)) return val.length ? String(val[0]).trim() : '';
    return val ? String(val).trim() : '';
  },

  /**
   * Shape a Vendor GlideRecord into a minimal public DTO.
   */
  shapeVendor: function(gr) {
    return {
      vendor_id: gr.getValue('vendor_id') || '',
      name: gr.getValue('name') || '',
      tier: gr.getValue('tier') || '',
      ch_status: gr.getValue('ch_status') || ''
    };
  },

  /**
   * Look up a single Vendor by business key vendor_id (case-insensitive normalized).
   * Uses GlideRecordSecure so table/field ACLs are respected.
   */
  findByVendorId: function(vendorId) {
    var normalized = (vendorId || '').trim().toUpperCase();
    if (!normalized) return null;

    var gr = new GlideRecordSecure(this.VENDOR_TABLE);
    gr.addQuery('vendor_id', normalized);
    gr.setLimit(1);
    gr.query();
    return gr.next() ? gr : null;
  },

  /**
   * Validate UK Companies House number (8 digits, or 2 letters + 6 digits e.g. SC123456).
   */
  isValidCompanyNumber: function(num) {
    return /^([0-9]{8}|[A-Za-z]{2}[0-9]{6})$/.test((num || '').trim());
  },

  type: 'VendorApiHelper'
};
```
*(Important: Update `this.VENDOR_TABLE` to match your actual Vendor table name! On a PDI, ServiceNow auto-adds your instance's vendor prefix, e.g. `x_123456_tpih_vendor`. Find it under **System Definition > Tables** → filter by **Application = Third-Party Intelligence Hub** → copy the **Name** column. If `VENDOR_TABLE` is wrong, `chooseWindow()` throws `Cannot invoke "Query.setWindow(int, int)" because "this.fQuery" is null`.)*

---

## Step 2: Create the Scripted REST API & Enable Versioning (`v1`)
1. Go to **System Web Services > Scripted Web Services > Scripted REST APIs > New**.
2. Configure:
   - **Name:** `Third-Party Intelligence Vendors API`
   - **API ID:** `vendors`
   - *(Note: **API Namespace** automatically defaults to your Scoped App namespace, e.g., `x_tpih` or `x_12345_tpih`.)*
3. Click **Submit**, then reopen the record:
   - Check **Enable Versioning** (or **Versions** related list → **New** → **Version ID:** `v1`, **Is Default:** `true`).
   - Your **Base API path** is now `/api/<your_namespace>/v1/vendors`.
4. Under **Security** tab:
   - **Requires authentication:** `true`
   - **Requires ACL authorization:** `true` (assign a scoped integration/API role rather than `admin`).

---

## Step 3: Create the 4 Resources
On the **Resources** related list of your Scripted REST API, click **New** for each of the following 4 resources (set **Version** = `v1` on each):

### Resource 1: `GET /` — List Vendors (`limit`, `offset`, optional `tier`)
- **Name:** `List Vendors`
- **HTTP method:** `GET`
- **Relative path:** `/`
- **Script:**

```javascript
(function process(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {
  var helper = new VendorApiHelper();

  var rawLimit = helper.getQueryParam(request, 'limit');
  var rawOffset = helper.getQueryParam(request, 'offset');
  var tier = helper.getQueryParam(request, 'tier');

  var limit = rawLimit ? parseInt(rawLimit, 10) : 20;
  var offset = rawOffset ? parseInt(rawOffset, 10) : 0;

  if (isNaN(limit) || limit < 1 || limit > 100) {
    response.setError(new sn_ws_err.BadRequestError('limit must be an integer between 1 and 100'));
    return;
  }
  if (isNaN(offset) || offset < 0) {
    response.setError(new sn_ws_err.BadRequestError('offset must be a non-negative integer'));
    return;
  }

  var gr = new GlideRecordSecure(helper.VENDOR_TABLE);
  if (!gr.isValid()) {
    response.setError(new sn_ws_err.ServiceError(500, 'Invalid table name configured in VendorApiHelper: ' + helper.VENDOR_TABLE));
    return;
  }
  if (tier) {
    gr.addQuery('tier', tier);
  }
  gr.orderBy('vendor_id');
  gr.chooseWindow(offset, offset + limit);
  gr.query();

  var results = [];
  while (gr.next()) {
    results.push(helper.shapeVendor(gr));
  }

  response.setStatus(200);
  response.setBody(results);
})(request, response);
```
- **Why `chooseWindow(offset, offset + limit)` + max `100`?** Prevents callers from requesting 50,000 rows at once and exhausting node memory, and `orderBy('vendor_id')` keeps pagination deterministic.

---

### Resource 2: `GET /{id}` — Get Single Vendor by `vendor_id`
- **Name:** `Get Vendor by ID`
- **HTTP method:** `GET`
- **Relative path:** `/{id}`
- **Script:**

```javascript
(function process(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {
  var helper = new VendorApiHelper();
  var vendorId = request.pathParams.id;

  var gr = helper.findByVendorId(vendorId);
  if (!gr) {
    response.setError(new sn_ws_err.NotFoundError('Vendor not found: ' + vendorId));
    return;
  }

  response.setStatus(200);
  response.setBody(helper.shapeVendor(gr));
})(request, response);
```

---

### Resource 3: `POST /` — Idempotent Create (`200` if exists, `201` + `Location` if created)
- **Name:** `Create Vendor`
- **HTTP method:** `POST`
- **Relative path:** `/`
- **Script:**

```javascript
(function process(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {
  var helper = new VendorApiHelper();
  var body = request.body && request.body.data ? request.body.data : null;

  if (!body) {
    response.setError(new sn_ws_err.BadRequestError('JSON request body is required'));
    return;
  }

  var vendorId = (body.vendor_id || '').trim().toUpperCase();
  var name = (body.name || '').trim();

  if (!vendorId) {
    response.setError(new sn_ws_err.BadRequestError('vendor_id is required'));
    return;
  }
  if (!name) {
    response.setError(new sn_ws_err.BadRequestError('name is required'));
    return;
  }
  if (body.company_number && !helper.isValidCompanyNumber(body.company_number)) {
    response.setError(new sn_ws_err.BadRequestError('company_number must be 8 digits or 2 letters + 6 digits (e.g. 09123456 or SC123456)'));
    return;
  }

  // Idempotency check: if vendor_id already exists, return 200 instead of duplicating
  var existing = helper.findByVendorId(vendorId);
  if (existing) {
    response.setStatus(200);
    response.setBody(helper.shapeVendor(existing));
    return;
  }

  var gr = new GlideRecordSecure(helper.VENDOR_TABLE);
  gr.initialize();
  gr.setValue('vendor_id', vendorId);
  gr.setValue('name', name);
  if (body.company_number) gr.setValue('company_number', body.company_number.trim().toUpperCase());
  if (body.country) gr.setValue('country', body.country.trim());
  if (body.category) gr.setValue('category', body.category.trim());
  if (body.annual_spend_gbp !== undefined) gr.setValue('annual_spend_gbp', Number(body.annual_spend_gbp));
  if (body.handles_personal_data !== undefined) gr.setValue('handles_personal_data', Boolean(body.handles_personal_data));
  if (body.contact_email) gr.setValue('contact_email', body.contact_email.trim().toLowerCase());
  if (body.tier) gr.setValue('tier', body.tier.trim());

  var sysId = gr.insert();
  if (!sysId) {
    response.setError(new sn_ws_err.BadRequestError('Failed to create vendor record'));
    return;
  }

  // Re-fetch or read values and return 201 + Location header pointing to GET /{id}
  response.setStatus(201);
  response.setHeader('Location', request.uri + '/' + encodeURIComponent(vendorId));
  response.setBody(helper.shapeVendor(gr));
})(request, response);
```

---

### Resource 4: `PATCH /{id}` — Allowlisted Partial Update (`404` / `400`)
- **Name:** `Update Vendor`
- **HTTP method:** `PATCH`
- **Relative path:** `/{id}`
- **Script:**

```javascript
(function process(/*RESTAPIRequest*/ request, /*RESTAPIResponse*/ response) {
  var helper = new VendorApiHelper();
  var vendorId = request.pathParams.id;

  var gr = helper.findByVendorId(vendorId);
  if (!gr) {
    response.setError(new sn_ws_err.NotFoundError('Vendor not found: ' + vendorId));
    return;
  }

  var body = request.body && request.body.data ? request.body.data : null;
  if (!body || typeof body !== 'object') {
    response.setError(new sn_ws_err.BadRequestError('JSON request body is required'));
    return;
  }

  var ALLOWED_FIELDS = {
    contact_email: true,
    category: true,
    annual_spend_gbp: true,
    handles_personal_data: true,
    tier: true
  };

  var keys = Object.keys(body);
  if (keys.length === 0) {
    response.setError(new sn_ws_err.BadRequestError('At least one updatable field is required'));
    return;
  }

  // 1. Validate EVERY key before mutating anything (fail fast with 400)
  for (var i = 0; i < keys.length; i++) {
    if (!ALLOWED_FIELDS[keys[i]]) {
      response.setError(new sn_ws_err.BadRequestError('Unknown or non-updatable field: ' + keys[i]));
      return;
    }
  }

  // 2. Apply validated fields
  for (var j = 0; j < keys.length; j++) {
    var field = keys[j];
    gr.setValue(field, body[field]);
  }
  gr.update();

  response.setStatus(200);
  response.setBody(helper.shapeVendor(gr));
})(request, response);
```
- **Why validate all keys in a loop first?** If a caller sends `{ "category": "SaaS", "secret_admin_flag": "x" }`, rejecting *before* `setValue()`/`update()` guarantees atomic validation—no partial dirty writes!

---

## Step 4: Test Every Endpoint & Edge Case
Open **System Web Services > REST API Explorer** (select your API + `v1`) or run `curl`:

1. **`GET /?limit=5&offset=0&tier=Tier%201`** → Expect `200` + JSON array of `{ vendor_id, name, tier, ch_status }`.
2. **`GET /PROC-00042`** → Expect `200` + shaped object; **`GET /PROC-99999`** → Expect `404 Not Found`.
3. **`POST /`** with missing `name` or invalid `company_number: "123"` → Expect `400 Bad Request`.
4. **`POST /`** with new `vendor_id: "PROC-00501"` → Expect `201 Created` + `Location` header.
5. **`POST /`** with the **exact same** `vendor_id: "PROC-00501"` again → Expect `200 OK` (no duplicate!).
6. **`PATCH /PROC-00501`** with `{ "unknown_field": "abc" }` → Expect `400 Bad Request`.
7. **`PATCH /PROC-00501`** with `{ "category": "Cloud Security" }` → Expect `200 OK` + updated shaped object.

---

## Deep Dive: Script Explanations & Architectural Choices

### 1. Why Use a Script Include (`VendorApiHelper`)?
In ServiceNow, a **Script Include** is a reusable server-side JavaScript class/library—exact equivalent of a shared helper module (`services/vendorHelper.js`) in Node.js/Express.

- **Single Source of Truth (DRY):** All 4 REST resources need to look up a vendor by `vendor_id` and shape the `{ vendor_id, name, tier, ch_status }` response. Putting that in `VendorApiHelper` means if you later add `country` to the API response, you edit **1 place** instead of 4 separate REST resources.
- **Easier Testing (ATF):** You can test `VendorApiHelper` methods directly in Automated Test Framework (ATF) server scripts without simulating HTTP requests.
- **Scope Encapsulation (`This application scope only`):** Keeps internal DB helpers private to `Third-Party Intelligence Hub` so unrelated apps cannot call them directly.

---

### 2. Inside `VendorApiHelper`: What Each Method Does & Why

| Method | What It Does | Why It Was Written This Way |
| --- | --- | --- |
| `initialize()` | Stores `this.VENDOR_TABLE = 'x_tpih_vendor'`. | Avoids hardcoding the table name across 5 scripts. |
| `getQueryParam(request, name)` | Extracts a single trimmed string from `request.queryParams[name]`. | **ServiceNow Gotcha:** `request.queryParams` values are **arrays of strings** (e.g., `?limit=10` gives `['10']`). Checking `Array.isArray(val)` prevents `NaN` or type bugs. |
| `shapeVendor(gr)` | Returns `{ vendor_id, name, tier, ch_status }`. | **DTO (Data Transfer Object) Pattern:** Never dump a whole `GlideRecord` (`sys_id`, `sys_created_by`, `annual_spend_gbp`). Hides internal columns and prevents accidental data leaks. |
| `findByVendorId(vendorId)` | Trims/uppercases `vendorId`, queries with `GlideRecordSecure` + `setLimit(1)`. | **`GlideRecordSecure`** enforces the API caller's table/field ACLs (plain `GlideRecord` bypasses ACLs!). `setLimit(1)` stops the query as soon as the unique record is found. |
| `isValidCompanyNumber(num)` | Regex check for `8` digits or `2 letters + 6 digits`. | Matches official UK Companies House format (`09123456`, `SC123456`) before saving or calling external APIs. |

---

### 3. Architectural Choices Across the 4 REST Resources

1. **Standard Error Objects (`sn_ws_err.BadRequestError` & `NotFoundError`):**
   - Instead of manually building `{ error: ... }` JSON with `setStatus(400)`, `response.setError(new sn_ws_err.*)` produces ServiceNow's consistent enterprise error envelope (`{ error: { message, detail }, status: "failure" }`) and sets the HTTP status automatically.
2. **Bounded, Deterministic Pagination (`GET /`):**
   - `gr.orderBy('vendor_id')` guarantees pages don't shuffle between requests; `gr.chooseWindow(offset, offset + limit)` fetches only the requested slice; and clamping `limit` (`1..100`) prevents a caller from passing `?limit=999999` and crashing node memory.
3. **Business Key Routing (`GET /{id}` & `PATCH /{id}`):**
   - Routing by `vendor_id` (`PROC-00042`) instead of `sys_id` makes the API human-readable and portable across Dev, Test, and Prod (where `sys_id`s can differ).
4. **Idempotent `POST /` (`200` vs `201` + `Location`):**
   - If a client's network drops right after `POST /` succeeds and the client retries the exact same request, returning `200` with the existing record prevents duplicate vendors while keeping retries safe. New creations return `201 Created` plus a REST-standard `Location` header pointing to `GET /{id}`.
5. **Allowlisted Two-Pass `PATCH /{id}`:**
   - **Mass-Assignment Protection:** Only fields explicitly listed in `ALLOWED_FIELDS` can be updated (blocking attempts to mutate `vendor_id` or unknown fields).
   - **Atomic Validation:** Checking *every* key in `Object.keys(body)` *before* calling `gr.setValue()` / `gr.update()` ensures an invalid field rejects the whole request cleanly with `400` instead of saving half the payload.
