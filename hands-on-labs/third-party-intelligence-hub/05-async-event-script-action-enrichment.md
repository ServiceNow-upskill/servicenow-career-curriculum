# Lab 05: Moving Outbound Enrichment Off the User Transaction (Event + Script Action)

> **Project:** `Third-Party Intelligence Hub` (Scoped App)  
> **Module:** `01 - Enterprise Integrations` (`1.1 Integration Patterns` / Async Architecture)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-14`

---

## The Problem We Are Solving
If `CompaniesHouseClient().enrich()` runs synchronously inside a `Before` or `After` Business Rule on **Vendor**:
1. **Slow UI / API saves:** The user (or Postman `POST /v1/vendors` caller) is forced to wait up to `10,000 ms` while Companies House responds.
2. **Coupled failures:** If Companies House is down or throws an unhandled error, the Vendor save itself can fail or roll back.

**The Fix:** Decouple the outbound HTTP call from the user's save transaction using **Event Registry + `gs.eventQueue()` + Script Action**.

---

## Step 1: Register the Event in the Event Registry
Make sure your **Application Picker** is set to **`Third-Party Intelligence Hub`**.

1. Navigate to **System Policy > Events > Registry > New** (`sysevent_register`).
2. Fill in:
   - **Suffix:** `vendor.enrich` *(ServiceNow auto-prefixes your scope, so **Event name** becomes `x_2275649_third_0.vendor.enrich`)*
   - **Table:** `x_2275649_third_0_vendor` *(your Vendor table)*
   - **Fired by:** `After Insert/Company Number Change BR on Vendor`
   - **Description:** `Triggers asynchronous Companies House enrichment for a Vendor record.`
3. Click **Submit**.

---

## Step 2: Create the `After` Business Rule on Vendor
1. Navigate to **System Definition > Business Rules > New** (`sys_script`).
2. Configure:
   - **Name:** `TPIH Queue Vendor Enrichment`
   - **Table:** `x_2275649_third_0_vendor`
   - **Advanced:** `true`
   - **When:** `after`
   - **Insert:** `true` *(Optional: also check **Update** if you want re-enrichment when `company_number` changes)*
   - **Filter Conditions:** `Company Number` `is not empty`
     - *(If **Update** is also checked, use `Company Number is not empty` AND in script check `current.operation() === 'insert' || current.company_number.changes()`)*
3. Under the **Advanced** tab → **Script:**

```javascript
(function executeRule(current, previous /*null when async*/) {
  // Only fire on insert, or on update if company_number actually changed
  if (current.operation() === 'update' && !current.company_number.changes()) {
    return;
  }

  // Enqueue lightweight event (~1-2ms) and return control to user immediately
  gs.eventQueue(
    'x_2275649_third_0.vendor.enrich',
    current,
    current.getValue('company_number'),
    ''
  );
})(current, previous);
```
4. Click **Submit**.

---

## Step 3: Create the Script Action
1. Navigate to **System Policy > Events > Script Actions > New** (`sysevent_script_action`).
2. Configure:
   - **Name:** `TPIH Enrich Vendor on Event`
   - **Event name:** `x_2275649_third_0.vendor.enrich`
   - **Active:** `true`
   - **Script:**

```javascript
(function processEvent(current, event) {
  if (!current || !current.isValidRecord()) {
    return;
  }

  // Use getUniqueValue() rather than current.sys_id (GlideElement) in Scoped Apps
  new CompaniesHouseClient().enrich(current.getUniqueValue());
})(current, event);
```
3. Click **Submit**.

> **Scoped-App Gotcha (`current.getUniqueValue()` vs. `current.sys_id`):**  
> In ServiceNow, `current.sys_id` is a `GlideElement` object, not a plain string. Passing `current.getUniqueValue()` guarantees a clean 32-character string `sys_id` for `vendorGr.get(vendorSysId)` inside `CompaniesHouseClient`.

---

## Step 4: Test & Verify Asynchronous Execution
1. **Happy Path (UI or Postman `POST /v1/vendors`):**
   - Create a new Vendor (e.g., `PROC-00505`, `company_number = 09446231` for Monzo Bank).
   - Notice the form save / Postman `201 Created` returns **instantly** (no 10-second wait!).
   - Open **System Logs > Events** (`sysevent.list`), filter **`Name = x_2275649_third_0.vendor.enrich`**, and watch `State` transition from `ready` → `processed`.
   - Refresh `PROC-00505`: **`CH Status = active`**, **`Last Enriched`** is populated, and **Integration Log** has the `200` row.

2. **Failure-Isolation Proof (Companies House Down):**
   - Temporarily break the `Get Company` endpoint host in your REST Message (`https://invalid.host.test/company/${company_number}`).
   - Insert another Vendor (`PROC-00506`, `company_number = 00445790`).
   - **Result:** The Vendor record **still saves immediately** (zero user-facing error!), while the background Script Action logs the failure in **Integration Log** and queues a retry in **Retry Queue**.
   - Restore the real Companies House URL afterward.

---

## Quick Comparison: Event + Script Action vs. Async Business Rule vs. Flow Designer
| Approach | Best When... | Trade-Off |
| --- | --- | --- |
| **Event + Script Action** *(This Lab)* | Multiple listeners might react to the same event, or you want to re-trigger from REST/UI Actions/Scripts via `gs.eventQueue()`. | Requires 3 metadata records (Registry + BR + Script Action). |
| **Async Business Rule (`When = async`)** | Simple 1-to-1 background task triggered strictly on a table insert/update. | Runs on `sys_trigger`; harder for other apps/APIs to re-trigger cleanly without duplicating logic. |
| **Flow Designer (`Run in Background`)** | You want low-code visibility, approvals, or IntegrationHub Spokes (`Lab 06`!). | Slightly heavier runtime per execution than a raw Script Action, but much easier for teams to monitor visually. |

---

## Simple Explanation: What Was Done, Why & Technical Decisions

### 1. Everyday Analogy (Why We Moved It Off the Save Transaction)
Imagine ordering a custom suit at a shop:
- **Synchronous (Before/After BR):** The cashier **locks the register and makes everyone behind you wait 10 minutes** while the tailor sews it. If the tailor is out sick (Companies House is down), you aren't even allowed to place your order!
- **Asynchronous Event + Script Action (What We Built):** The cashier takes your order in **1 millisecond**, drops a sticky note in the kitchen's **Event Queue (`sysevent`)**, and hands you a receipt immediately (`201 Created` / form saved). A background worker (**Script Action**) picks up the sticky note seconds later and calls Companies House quietly behind the scenes.

### 2. What Each Piece Does
1. **Event Registry (`x_2275649_third_0.vendor.enrich`):** Registers the official "sticky note name" so ServiceNow knows this event exists and lets you audit it in `sysevent.list`.
2. **After Business Rule (`gs.eventQueue(...)`):** Watches the Vendor table. The instant a Vendor is saved *with* a `company_number`, it drops the sticky note in ~1–2 ms and finishes.
3. **Script Action (`TPIH Enrich Vendor on Event`):** Listens for that sticky note in the background and calls `new CompaniesHouseClient().enrich(current.getUniqueValue())`.

### 3. Key Technical Decisions & Why
- **Why `When = after` (not `before`) on the Business Rule?**  
  In a `before` Business Rule, the new Vendor doesn't even have a committed database record yet—if the background Event Processor runs immediately, `vendorGr.get(vendorSysId)` could fail to find the row! `after` guarantees the Vendor row is safely committed first.
- **Why `Condition: Company Number is not empty` + `company_number.changes()` guard?**  
  Prevents wasting event queue slots and API calls when someone creates a Vendor without a company number, or updates an unrelated field like `contact_email` or `tier`.
- **Why `current.getUniqueValue()` instead of `current.sys_id`?**  
  In Scoped Apps, `current.sys_id` is a `GlideElement` wrapper object rather than a pure string; `getUniqueValue()` always returns a clean 32-char string `sys_id`.
- **Why Event + Script Action instead of an Async Business Rule?**  
  Both run asynchronously, **but** an Event (`gs.eventQueue`) is reusable from anywhere (e.g., a "Re-Enrich Vendor" UI Action button or a Scheduled Job) and lets multiple independent listeners (like Notifications + Enrichment) subscribe to the same event without modifying the Business Rule.
