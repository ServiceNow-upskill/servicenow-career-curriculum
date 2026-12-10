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

## Step 1: Verify Your Scoped App & `vendor_id` Index
Before loading data, make sure your **Application Picker** in ServiceNow is set to **`Third-Party Intelligence Hub`** so every table, Data Source, Transform Map, and Scheduled Import is captured inside your scoped app.

1. Open your **Vendor** table definition (`sys_db_object`) in Studio or **System Definition > Tables**.
2. Open the **`vendor_id`** column (`sys_dictionary`):
   - Click **Advanced view** under **Related Links** (the `Unique` checkbox is hidden in the default Simple view!).
   - Check **Unique = `true`** and **Save** (this enforces uniqueness at the database level *and* creates a DB index so Coalesce stays fast).
3. Note the exact column names on your Vendor table (scoped custom fields usually have no `u_` prefix, e.g., `vendor_id`, `company_number`, `annual_spend_gbp`).

> **Auto-Number Prefix (`PROC-00042`) Note:**  
> - If `PROC-00042` comes **from the external procurement CSV**, keep `vendor_id` as a plain Unique String field (do *not* auto-number it, or ServiceNow will overwrite/ignore the external ID).  
> - If you want ServiceNow to **auto-generate** `PROC-00001`, `PROC-00042` on a `number` column when records are created manually: open your Vendor table (`sys_db_object`) → **Controls** tab → check **Auto-number** → set **Prefix = `PROC-`**, **Number = `1`**, **Number of digits = `5`**. (If you specifically want `vendor_id` auto-populated when blank, call `new global.NumberManager('<table_name>').getNextObjNumberPadded()` or `sn_pad`/table counter in a `Before Insert` Business Rule.)

---

## Step 2: Prepare Your 500-Row CSV (With Intentional Bad Rows)
Create a UTF-8 CSV with headers matching your Vendor fields:

```csv
vendor_id,name,company_number,country,category,annual_spend_gbp,handles_personal_data,contact_email,tier
VND-0001,Acme Cloud Ltd,09123456,UK,Cloud Hosting,125000,true,security@acmecloud.co.uk,Tier 1
VND-0002,Northwind Logistics,04551122,UK,Logistics,42000,false,ops@northwind.co.uk,Tier 2
,Missing ID Corp,00000001,UK,SaaS,10000,false,bad@missingid.com,Tier 3
VND-0004,Bad Email & Spend,,UK,SaaS,-500,yes,not-an-email,Tier 2
```
*(Keeping 2–3 broken rows lets you prove your `onBefore` validation actually works!)*

---

## Step 3: Load Data to Create the Staging Table & Data Source
1. Navigate to **System Import Sets > Load Data**.
2. Select **Create table**:
   - **Label:** `Imp TPIH Vendor` (auto-generates a scoped staging table like `x_<prefix>_imp_tpih_vendor` extending `sys_import_set_row`).
3. **Source of the import:** Choose **File** and upload your CSV.
4. Click **Submit**.
   - ServiceNow creates:
     - The **Staging Table** with `u_*` columns matching your CSV headers.
     - A **Data Source** (`sys_data_source`) holding the file configuration.
     - An **Import Set** (`sys_import_set`) containing the 500 staged rows.

---

## Step 4: Create the Transform Map & Configure Coalesce
1. On the Load Data completion screen, click **Create Transform Map** (or go to **System Import Sets > Administration > Transform Maps > New**).
2. Fill in:
   - **Name:** `TPIH Vendor CSV Load`
   - **Source table:** `Imp TPIH Vendor` (`x_<prefix>_imp_tpih_vendor`)
   - **Target table:** your Vendor table (`x_<prefix>_vendor`)
   - **Run business rules:**
     - Set **`false`** for an initial 500-row bulk seed if you do *not* want to fire 500 outbound enrichment API calls simultaneously.
     - Set **`true`** if you want downstream Vendor Business Rules / Flows to run on each row.
3. Click **Save**, then click **Auto Map Matching Fields** (or **Mapping Assist** to manually drag `u_vendor_id → vendor_id`, `u_name → name`, etc.).
4. **Set Coalesce on `vendor_id`:**
   - In the **Field Maps** related list, open **`u_vendor_id → vendor_id`**.
   - Set **Coalesce = `true`**.
   - Ensure **Coalesce empty fields = `false`** (prevents blank IDs from overwriting each other).
5. **Protect Choice Fields (`tier`, `country`, `category`):**
   - Open the **`tier`** Field Map and set **Choice action = `reject`** (or `ignore`) instead of `create` so typos in CSVs don't pollute your choice list.

---

## Step 5: Add the `onBefore` Validation Transform Script
On the Transform Map's **Transform Scripts** related list, click **New**:
- **When:** `onBefore`
- **Order:** `100`
- **Active:** `true`
- **Script:**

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

## Step 6: Test & Verify Idempotency (Coalesce Check)
1. Open your Transform Map and click **Transform** (Related Link) → select your Import Set → **Transform**.
2. Check **Transform History (`sys_import_set_run`)**:
   - Valid rows show **`Inserted`**.
   - Your broken test rows show **`Ignored`** with your exact log messages in **Import Log (`import_log`)**.
3. **Idempotency test:** Re-run the exact same CSV a second time. Every valid row should now show **`Updated`** (or **`Ignored`** if unchanged)—**0 duplicate vendors**!

---

## Step 7: Schedule the Import (`Scheduled Data Import`)
1. Navigate to **System Import Sets > Administration > Scheduled Imports** (`scheduled_import_set`) and click **New**.
2. Configure:
   - **Name:** `Nightly TPIH Vendor CSV Import`
   - **Data source:** Select the **Data Source** created in Step 3.
   - **Run:** `Daily` (or `Periodically` / `Weekly`), e.g., `02:00:00` UTC.
   - **Active:** `true`
3. Click **Submit** (you can click **Execute Now** to test the scheduled job immediately).

> **Important Production Note (Static Attachment vs. Live File):**  
> A `File` Data Source reads the *attached* CSV you uploaded once. For a true recurring nightly feed in production, change your **Data Source Type** from `File` (Attachment) to **`File` with Retrieval Method = `SFTP` / `FTPS` / `SCP` / `HTTPS`** (routing through a **MID Server** if the procurement server is internal), so every scheduled run pulls the latest CSV automatically.
