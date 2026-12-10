# Lab 01: Importing 500 Vendors via CSV Import Set, Coalesce, `onBefore` Validation & Scheduled Import

> **Project:** `Third-Party Intelligence Hub` (Scoped App)  
> **Module:** `01 - Enterprise Integrations` (`1.5 Import Sets and Transform Maps`)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-10`

---

## Goal
Load 500 vendor records from a CSV file into your scoped **Vendor** table inside **Third-Party Intelligence Hub** with:
1. **Unique + indexed `vendor_id` Coalesce** (upsert without duplicates).
2. **`onBefore` Transform Script** validation (rejecting malformed rows cleanly).
3. **Scheduled Data Import** (`scheduled_import_set`) for recurring automated runs.

---

## Step-by-Step Process (And *Why* Each Step Matters)

### Step 1: Set Scope & Configure `vendor_id` (`Unique = true`)
1. Set your **Application Picker** to **`Third-Party Intelligence Hub`**.
   - **Why:** Ensures every artifact you create (staging table, Data Source, Transform Map, Transform Script, Scheduled Import) is captured inside your Scoped App so it can be deployed cleanly via Git / App Repo / Update Sets without leaking into `global`.
2. Open your **Vendor** table (`sys_db_object`) → open the **`vendor_id`** column (`sys_dictionary`).
3. Click **Advanced view** under **Related Links** (the `Unique` checkbox is hidden in the default Simple view).
4. Check **Unique = `true`** and **Save**.
   - **Why:** Enforces uniqueness at the database layer *and* automatically creates a **database index** on `vendor_id`. Without an index, Coalesce lookups across 500+ (or 50,000+) rows degrade into full table scans.

> **Auto-Number Prefix (`PROC-00042`) Note:**  
> - If `PROC-00042` comes **from the external procurement CSV**, keep `vendor_id` as a plain Unique String field (do *not* auto-number it, or ServiceNow will overwrite/ignore the external ID).  
> - If you want ServiceNow to **auto-generate** `PROC-00001`, `PROC-00042` on a `number` column when records are created manually: open your Vendor table (`sys_db_object`) → **Controls** tab → check **Auto-number** → set **Prefix = `PROC-`**, **Number = `1`**, **Number of digits = `5`**.

---

### Step 2: Prepare Your CSV (With Intentional Bad Rows)
Create a UTF-8 CSV with headers matching your Vendor fields, including 2–3 deliberately broken rows:

```csv
vendor_id,name,company_number,country,category,annual_spend_gbp,handles_personal_data,contact_email,tier
PROC-00001,Acme Cloud Ltd,09123456,UK,Cloud Hosting,125000,true,security@acmecloud.co.uk,Tier 1
PROC-00002,Northwind Logistics,04551122,UK,Logistics,42000,false,ops@northwind.co.uk,Tier 2
,Missing ID Corp,00000001,UK,SaaS,10000,false,bad@missingid.com,Tier 3
PROC-00004,Bad Email & Spend,,UK,SaaS,-500,yes,not-an-email,Tier 2
```
- **Why include bad rows?** In production, external procurement exports *will* contain missing IDs, negative numbers, or malformed emails. Testing with intentional bad rows proves your `onBefore` script rejects them safely without crashing the rest of the 500-row batch.

---

### Step 3: Load Data (Staging Table + Data Source + Import Set)
1. Navigate to **System Import Sets > Load Data**.
2. Select **Create table** → Label: `Imp TPIH Vendor` (auto-creates a scoped staging table like `x_<prefix>_imp_tpih_vendor` extending `sys_import_set_row`).
3. **Source of the import:** Choose **File**, upload your CSV, and click **Submit**.
   - **Why use a Staging Table instead of writing directly to Vendor?**
     - Gives you a "loading dock" (`sys_import_set_row`) so raw CSV mistakes never corrupt production tables.
     - Automatically records an audit trail (`sys_import_set_run` & `import_log`) showing exact Inserted / Updated / Ignored / Error counts, and lets you replay transforms if needed.

---

### Step 4: Create the Transform Map & Configure Coalesce
1. Click **Create Transform Map** (or **System Import Sets > Administration > Transform Maps > New**):
   - **Name:** `TPIH Vendor CSV Load`
   - **Source table:** `Imp TPIH Vendor`
   - **Target table:** your scoped **Vendor** table
   - **Run business rules:**
     - **`false`** for an initial 500-row bulk seed if you do *not* want 500 outbound enrichment API calls firing simultaneously.
     - **`true`** if you want downstream Vendor Business Rules / Flows to run on each row.
2. Click **Save**, then click **Auto Map Matching Fields** (or **Mapping Assist**) to map `u_vendor_id → vendor_id`, `u_name → name`, etc.
3. Open the **`u_vendor_id → vendor_id`** Field Map:
   - Set **Coalesce = `true`** and **Coalesce empty fields = `false`**.
   - **Why:** `Coalesce = true` turns the import into an `UPSERT` (Update if `vendor_id` exists, Insert if new) so re-running the CSV never creates duplicate vendors. Setting `Coalesce empty fields = false` ensures two rows with blank `vendor_id` never accidentally match and overwrite each other.
4. On Choice fields (like `tier`), set **Choice action = `reject`** (or `ignore`) instead of `create`.
   - **Why:** Prevents CSV typos (e.g., `"Tier One"` instead of `"Tier 1"`) from silently polluting your Choice List (`sys_choice`).

---

### Step 5: Add the `onBefore` Validation Transform Script
On the Transform Map's **Transform Scripts** related list, click **New** (`When = onBefore`, `Order = 100`, `Active = true`):

```javascript
(function runTransformScript(source, map, log, target /*undefined onStart*/) {
  // 1. Validate required unique key and name
  var vendorId = (source.getValue('u_vendor_id') || '').trim().toUpperCase();
  var name = (source.getValue('u_name') || '').trim();

  if (!vendorId || !name) {
    log.warn('[TPIH Import] Skipping row ' + source.getValue('sys_import_row') + ': missing vendor_id or name.');
    ignore = true;
    return;
  }

  // 2. Validate contact_email format (if provided)
  var email = (source.getValue('u_contact_email') || '').trim().toLowerCase();
  var emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (email && !emailRegex.test(email)) {
    log.error('[TPIH Import] Rejecting vendor ' + vendorId + ': invalid contact_email (' + email + ').');
    ignore = true;
    return;
  }

  // 3. Validate annual_spend_gbp is a non-negative number
  var rawSpend = source.getValue('u_annual_spend_gbp');
  var spend = rawSpend ? Number(rawSpend) : 0;
  if (isNaN(spend) || spend < 0) {
    log.error('[TPIH Import] Rejecting vendor ' + vendorId + ': invalid annual_spend_gbp (' + rawSpend + ').');
    ignore = true;
    return;
  }

  // 4. Normalize values onto target record
  target.setValue('vendor_id', vendorId);
  target.setValue('name', name);
  if (email) target.setValue('contact_email', email);
  target.setValue('annual_spend_gbp', spend);

  // Normalize boolean strings (true/yes/1)
  var piiRaw = (source.getValue('u_handles_personal_data') || '').trim().toLowerCase();
  target.setValue('handles_personal_data', (piiRaw === 'true' || piiRaw === 'yes' || piiRaw === '1'));

})(source, map, log, target);
```

---

## Deep Dive: Understanding the `onBefore` Validation Transform Script

### 1. Purpose of `onBefore`
`onBefore` runs **once per staged row**, immediately *after* ServiceNow maps the fields in memory and looks up any Coalesce match, and **right before** ServiceNow commits the `insert()` or `update()` to the target table.
- That makes it the exact right checkpoint to **validate, clean/normalize, or block (`ignore = true`)** a bad row *before* it touches the database!

### 2. Why `onBefore` Was Selected — And What the Other `When` Options Do
When creating a Transform Script, ServiceNow gives you 7 `When` timing options. Here is what each one does and why we did **not** pick the others for row validation:

| `When` Option | When It Runs | Why It Was (or Wasn't) Selected Here |
| --- | --- | --- |
| **`onBefore`** *(Selected)* | Before **each row** is inserted/updated into `target`. | **Ideal for row validation & normalization.** Setting `ignore = true` aborts that single bad row cleanly before any DB write. |
| `onStart` | **Once** at the very beginning of the transform batch (before any row is read). `source` and `target` are `undefined`. | Not selected because you cannot inspect individual CSV rows (`source`) or skip one bad row here. Used for initializing counters or caching lookup maps. |
| `onAfter` | After **each row** has already been inserted/updated in `target`. | Too late for validation—bad data is already saved in the database! Used for post-save actions like creating child records or triggering events using `target.sys_id`. |
| `onComplete` | **Once** after all rows finish transforming. | Runs too late to block bad rows. Used for sending summary emails or triggering a downstream batch job. |
| `onForeignInsert` | When a Reference field value doesn't exist in the referenced table and `Choice action = create` tries to create it. | Only fires for missing reference lookups, not general row validation. |
| `onChoiceCreate` | When a Choice field value doesn't exist and `Choice action = create` is about to add a new choice. | Only fires when auto-creating Choice List entries (we set `reject`/`ignore` instead). |
| `onReject` | When a row is rejected by a Choice/Reference `reject` rule. | Runs *only* after a rejection already happened (useful for custom error logging, not primary validation). |

### 3. Line-by-Line Breakdown of What the Script Does
1. **Available Parameters (`source, map, log, target`):**
   - `source`: Current row in the **Import Set Staging Table** (`u_*` fields).
   - `target`: The **Vendor** `GlideRecord` about to be inserted/updated.
   - `log`: Writes directly to **Import Log (`import_log`)** so admins see clear warnings/errors per run.
2. **Block 1 — Required Key & Name Check:**
   - Reads `u_vendor_id` and `u_name`, trims whitespace, and uppercases `vendor_id` (`" proc-00001 "` → `"PROC-00001"`).
   - If either is empty, logs a warning with the CSV row number (`sys_import_row`), sets **`ignore = true`** (tells the Transform Engine to skip *only this row* without failing the other 499 rows), and `return`s early.
3. **Block 2 — Email Regex Validation:**
   - Trims and lowercases `u_contact_email`. If non-empty and it fails the regex check (`name@domain.tld`), logs an error, sets `ignore = true`, and skips the row.
4. **Block 3 — Numeric Spend Guardrail:**
   - Converts `u_annual_spend_gbp` to a JavaScript `Number` (defaulting blank to `0`). If `isNaN(spend)` or `spend < 0`, logs an error and skips the row (`ignore = true`).
5. **Block 4 — Data Normalization (`target.setValue(...)`):**
   - Writes cleaned/standardized values (`PROC-00001`, trimmed name, lowercase email, numeric spend) onto `target`.
   - Converts human-friendly boolean strings (`"yes"`, `"1"`, `"true"`) into a strict ServiceNow `true`/`false` boolean for `handles_personal_data`.

---

## Step 6: Test & Verify Idempotency (Coalesce Check)
1. Click **Transform** on the Transform Map and inspect **Transform History (`sys_import_set_run`)** + **Import Log (`import_log`)**.
2. Valid rows show **`Inserted`**; intentional bad rows show **`Ignored`** with your custom log messages.
3. **Idempotency test:** Re-run the exact same CSV a second time. Valid rows now show **`Updated`** (or `Ignored` if unchanged)—**0 duplicate vendors**!

---

## Step 7: Schedule the Import (`Scheduled Data Import`)
1. Go to **System Import Sets > Administration > Scheduled Imports** (`scheduled_import_set`) → **New**.
2. Configure:
   - **Name:** `Nightly TPIH Vendor CSV Import`
   - **Data source:** Select the **Data Source** created in Step 3.
   - **Run:** `Daily` (e.g., `02:00:00` UTC).
   - **Active:** `true`
3. Click **Submit** (use **Execute Now** to test immediately).

> **Production Tip (Static Attachment vs. Live Feed):**  
> A `File` attachment Data Source only re-reads the static CSV you uploaded once. In production, change the Data Source's retrieval method to **`SFTP` / `FTPS` / `HTTPS`** (routing through a **MID Server** if the procurement server is internal) so every scheduled run pulls the latest file automatically.
