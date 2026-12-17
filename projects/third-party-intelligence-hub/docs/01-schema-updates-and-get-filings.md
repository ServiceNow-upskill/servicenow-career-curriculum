# Feature 2.1: Schema Updates (`Vendor`, `Retry Queue`, `Risk Signal`) & `Get Filings` Spoke Action

> **Project:** `Third-Party Intelligence Hub` (`x_2275649_third_0`)  
> **Phase:** `Phase 2 / 3 Foundation`  
> **Last Updated:** `2026-12-17`

---

## Part 1: Table & Column Updates Across All 4 Tables

Set your **Application Picker** to **`Third-Party Intelligence Hub`**.

### 1. Update `Vendor` (`x_2275649_third_0_vendor`) — Add 3 Columns
| Column Label | Column Name | Type | Max Length / Notes |
| --- | --- | --- | --- |
| `Officers Summary` | `officers_summary` | `String` | `1000` (populated by `Get Officers`) |
| `Filings Summary` | `filings_summary` | `String` | `1000` (populated by `Get Filings`) |
| `Declared Products` | `declared_products` | `String` | `500` (comma-separated, e.g. `nginx, openssl` for NIST NVD CVE scans) |

### 2. Update `Retry Queue` (`x_2275649_third_0_retry_queue`) — Add 1 Column
| Column Label | Column Name | Type | Choices / Default |
| --- | --- | --- | --- |
| `Job Type` | `job_type` | `Choice` | `companies_house` *(Default)*, `nvd_cve`, `on_prem_mock` |

*(Why: Allows one 5-minute Scheduled Job to route retries to the right client—Companies House vs. NIST NVD.)*

### 3. `Integration Log` (`x_2275649_third_0_integration_log`)
- **No changes needed** — already has `vendor`, `direction`, `endpoint`, `method`, `status_code`, `duration_ms`, `attempt`, `error`, `response`.

### 4. Create New Table: `Risk Signal` (`x_2275649_third_0_risk_signal`)
Navigate to **System Definition > Tables > New** (in **`Third-Party Intelligence Hub`** scope):
- **Label:** `Risk Signal` | **Name:** `x_2275649_third_0_risk_signal` | **Auto-number:** Optional (`RSK-00001`)

| Column Label | Column Name | Type | Details / Choices |
| --- | --- | --- | --- |
| `Vendor` | `vendor` | `Reference` | Reference to `x_2275649_third_0_vendor`, Mandatory = `true` |
| `Signal Type` | `signal_type` | `Choice` | `cve`, `ch_status`, `overdue_filing`, `on_prem_alert` |
| `CVE ID` | `cve_id` | `String` | Max `40` (e.g., `CVE-2024-1234` or `CH-STATUS` for deduplication) |
| `CVSS Score` | `cvss_score` | `Decimal` | e.g., `9.8` |
| `Severity` | `severity` | `Choice` | `low`, `medium`, `high`, `critical` |
| `Product Matched` | `product_matched` | `String` | Max `120` |
| `Summary` | `summary` | `String` | Max `1000` |
| `Source URL` | `source_url` | `URL` (or `String`) | Max `500` |
| `State` | `state` | `Choice` | `open` *(Default)*, `acknowledged`, `mitigated` |
| `Detected At` | `detected_at` | `Date/Time` | Timestamp of detection |

- **ACLs on `Risk Signal`:** Elevate `security_admin` and verify/add `Type: record` ACLs (`read`, `create`, `write`) on `x_2275649_third_0_risk_signal` (`-- None --`) for `x_2275649_third_0.api_user` (or your app user role).

---

## Part 2: Build the `Get Filings` Spoke Action
In **Workflow Studio / Flow Designer → New > Action** (Scope: **`Third-Party Intelligence Hub`**):
- **Action name:** `Get Filings`

1. **Inputs:**
   - `company_number` (`String`, Mandatory = `true`)
2. **Step 1 — Script Step (`Start Timer`):**
   - Output Variable: `start_ms` (`String`)
   ```javascript
   (function execute(inputs, outputs) {
     outputs.start_ms = String(new Date().getTime());
   })(inputs, outputs);
   ```
3. **Step 2 — REST Step:**
   - **Connection Alias:** `Companies_House_API`
   - **Resource Path:** `/company/[company_number]/filing-history?items_per_page=5`
   - **HTTP Method:** `GET` | **Header:** `Accept = application/json`
   - **Timeout:** `10000` ms | **Retry Policy:** `Companies House Backoff`
4. **Step 3 — Script Step (`Parse Filings`):**
   - **Input Variables:**
     - `start_ms` (`String`) ← `1 - Start Timer → start_ms`
     - `company_number` (`String`) ← `Inputs → company_number`
     - `status_code` (`Integer`) ← `2 - REST Step → Status Code`
     - `response_body` (`String`) ← `2 - REST Step → Response Body`
   - **Output Variables:** `filings_summary` (`String`), `latest_filing_date` (`String`), `duration_ms` (`Integer`), `endpoint` (`String`)
   - **Script:**
     ```javascript
     (function execute(inputs, outputs) {
       outputs.filings_summary = '';
       outputs.latest_filing_date = '';
       outputs.duration_ms = new Date().getTime() - Number(inputs.start_ms || 0);
       outputs.endpoint = 'https://api.company-information.service.gov.uk/company/' +
         (inputs.company_number || '').trim() + '/filing-history?items_per_page=5';

       if (parseInt(inputs.status_code, 10) !== 200 || !inputs.response_body) {
         return;
       }

       try {
         var data = JSON.parse(inputs.response_body);
         var items = data.items || [];
         if (items.length > 0 && items[0].date) {
           outputs.latest_filing_date = items[0].date;
         }
         var lines = [];
         for (var i = 0; i < Math.min(items.length, 5); i++) {
           var it = items[i];
           lines.push((it.date || '?') + ' [' + (it.category || 'filing') + ']: ' + (it.description || ''));
         }
         outputs.filings_summary = lines.join(' | ').substring(0, 1000);
       } catch (ex) {
         outputs.filings_summary = 'parse_error';
       }
     })(inputs, outputs);
     ```
5. **Action Outputs:** `status_code` (`Integer`), `filings_summary` (`String`), `latest_filing_date` (`String`), `duration_ms` (`Integer`), `endpoint` (`String`), `raw_response` (`String`).
6. **Test** with `00445790` (Tesco) and **Publish**.

---

## Part 3: Wire `Get Filings` + `Risk Signal` Into Your Flow
Open **`TPIH Enrich Vendor via Spoke`** and update the **`If status_code == 200`** branch:

1. Add **`Get Filings`** (`company_number = Trigger → Vendor Record → Company Number`).
2. Add **`Create Record`** in `Integration Log` for `Get Filings` (`vendor = Trigger → Vendor Record`, `endpoint`, `duration_ms`, `status_code`, `method = GET`, `direction = outbound`).
3. Update **`Update Record` (`Trigger → Vendor Record`)** to also set:
   - `officers_summary` ← `Get Officers → active_directors`
   - `filings_summary` ← `Get Filings → filings_summary`
4. **Create `Risk Signal` if Company Status is Non-Active:**
   - Add **`If`** `Get Company → company_status` **is not** `active`:
     - **`Create Record`** in `x_2275649_third_0_risk_signal`:
       - `vendor` = `Trigger → Vendor Record`
       - `signal_type` = `ch_status`
       - `cve_id` = `CH-STATUS`
       - `severity` = `critical`
       - `state` = `open`
       - `detected_at` = `Now`
       - `summary` = `Companies House status is [Get Company → company_status]`
5. **Save & Activate**, then test with `00445790` (Tesco = `active`, `officers_summary` + `filings_summary` populated) and a dissolved company (e.g., search `q=Carillion` in Postman → creates a `critical` `Risk Signal`!).
