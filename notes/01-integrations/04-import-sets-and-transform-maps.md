# 1.5 Import Sets and Transform Maps

> **Module:** `01 - Enterprise Integrations`  
> **Target Level:** `Mid-Level` / `Junior-Senior`  
> **ServiceNow Release Context:** `Brazil (2026)`  
> **Last Updated:** `2026-11-30`

---

## 1. In One Plain Sentence
An **Import Set** is a safe "waiting room" (staging table) for incoming external data, and a **Transform Map** is the set of rules that cleans, matches, and moves that data into your real ServiceNow tables without creating duplicates or messy records.

## 2. Everyday Analogy
Think of a **supermarket loading dock**:
- You NEVER let delivery trucks drive straight down the grocery aisles dumping raw pallets onto the shelves.
- First, trucks unload boxes at the **Loading Dock** (**Import Set Staging Table**, extends `sys_import_set_row`).
- Next, warehouse workers follow a **Checklist** (**Transform Map**): inspect each box, rename supplier codes to store labels (**Field Maps**), check if the item is already on the shelf so you update it instead of stacking duplicates (**Coalesce**), and fix any broken labels (**Transform Scripts**).
- Finally, clean items go onto the **Store Shelves** (**Target Table** like `sys_user`, `alm_hardware`, or `cmdb_ci_server`).

### Real-World Use Cases
1. **Nightly Employee Sync (Workday → `sys_user`):** Every night, Workday sends 10,000 employee rows. They land in `u_imp_workday_users`. The Transform Map maps `emp_email` → `email` with **`Coalesce = true`** on `employee_number`: existing employees get updated (new manager/title), and brand-new hires get inserted—zero duplicates!
2. **Vendor Risk Spreadsheet Upload (TPRM):** A risk analyst uploads a CSV of 300 vendors. Instead of letting typos break production tables, the Import Set validates every row in `onBefore` scripts, skips rows missing a legal name (`ignore = true`), and logs an audit summary in `sys_import_set_run`.

## 3. How It Actually Works in ServiceNow
- **Key pieces:**
  1. **Data Source:** Where the data comes from (CSV/Excel file, REST Import Set API, JDBC SQL query, SFTP).
  2. **Staging Table (`sys_import_set_row`):** Temporary holding table (auto-cleaned after ~7 days by default).
  3. **Transform Map (`sys_transform_map`):** Connects Staging columns → Target columns.
  4. **Coalesce:** The matching key (like a SQL `UPSERT` / `MERGE` key!). If a target row matches the Coalesce field → **Update**. If no match → **Insert**.
  5. **Transform Script Order:** `onStart` → (for each row: `onBefore` → `onForeignInsert` / `onChoiceCreate` → insert/update → `onAfter`) → `onComplete`.
- **Senior Upgrade for CMDB & Multi-Table Loads:**
  - For **CMDB tables (`cmdb_ci_*`)**, do **NOT** rely on basic Transform Map Coalesce—use **Robust Import Set Transformers (IntegrationHub ETL)** feeding the **CMDB Identification and Reconciliation Engine (IRE)** so multi-source discovery rules prevent duplicate CIs!

## 4. Visual Mental Model
```mermaid
flowchart LR
  SRC["CSV / REST / JDBC / Workday"] --> STG["Import Set Staging Table (Raw Data)"]
  STG --> TM["Transform Map (Field Maps + onBefore Scripts)"]
  TM --> COAL{"Coalesce Match Found?"}
  COAL -->|"Yes"| UPD["UPDATE Existing Target Record"]
  COAL -->|"No"| INS["INSERT New Target Record"]
```

## 5. Minimal Example (`onBefore` Transform Script Guardrail)
```javascript
(function runTransformScript(source, map, log, target /*undefined onStart*/) {
  // Skip corrupt rows cleanly without crashing the whole batch
  if (gs.nil(source.u_employee_number)) {
    log.warn('Skipping row ' + source.sys_import_row + ': missing employee_number');
    ignore = true; // Tells ServiceNow to skip inserting/updating this row
    return;
  }

  // Normalize email to lowercase before storing
  target.email = String(source.u_email || '').trim().toLowerCase();
})(source, map, log, target);
```

## 6. Common Mistake vs. Senior Approach
| Common Mistake | Senior Approach |
| --- | --- |
| Setting `Coalesce = true` on a non-indexed column (e.g., `u_external_id`) on a 500,000-row table — turns every single imported row into a full database table scan! | **Always add a database index** on any target column used as a Coalesce key. |
| Loading server/CI data directly into `cmdb_ci_server` with a classic Transform Map Coalesce on `name`. | Use **IntegrationHub ETL (Robust Import Set Transformer)** + **CMDB IRE** so Identification Rules and Data Source Precedence protect CMDB integrity. |

## 7. 30-Second Interview Pitch
> *"Import Sets decouple raw external data from production tables by staging records first, giving us full audit logs, error isolation, and replayability. Transform Maps then handle field mapping, `onBefore` validation, and `UPSERT` deduplication via indexed Coalesce fields—and whenever we're ingesting into the CMDB or splitting payloads across multiple related tables, I upgrade to Robust Import Set Transformers (IntegrationHub ETL) backed by the CMDB IRE engine."*
