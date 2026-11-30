# 1.7 eBonding (Ticket-to-Ticket Sync)

> **Module:** `01 - Enterprise Integrations`  
> **Target Level:** `Mid-Level` / `Junior-Senior`  
> **ServiceNow Release Context:** `Brazil (2026)`  
> **Last Updated:** `2026-11-30`

---

## 1. In One Plain Sentence
**eBonding** (*electronic bonding*) is a **composite (use-case) integration pattern** that creates a **two-way live bridge between two different companies' (or teams') ticketing systems**—like your ServiceNow and a vendor's ServiceNow or Jira—so updates, comments, status changes, and attachments stay automatically in sync on both sides without anyone emailing or copy-pasting.

> **Is eBonding an integration pattern?** **Yes!** While Sync/Async and Push/Pull are *foundational* technical patterns (the ingredients), **eBonding** is a *composite business integration pattern* (the finished dish) that combines **Bi-directional (Inbound + Outbound) + Asynchronous + Event/Webhook Push + Correlation ID + Loop Prevention + State Mapping**.

## 2. Everyday Analogy
Think of **a shared WhatsApp group translated in real time**:
- Your company speaks "ServiceNow Incident" (`INC0012345`, Priority 1, State = In Progress).
- Your managed network vendor (e.g., BT, Cisco, Infosys, or an engineering team on Jira) speaks "Vendor Case" (`CASE-9981`, Severity Critical, Status = Investigating).
- Without eBonding, your agent has to open the vendor's web portal, copy-paste updates back and forth, and chase emails for 3 hours.
- **With eBonding**, both systems hold hands: when you assign `INC0012345` to `"External Network Vendor"`, ServiceNow automatically creates `CASE-9981` in the vendor's system and stores `CASE-9981` in a **`correlation_id`** field. From that second on, every comment, screenshot, or resolution posted on *either* side mirrors instantly to the other side!

### Real-World Use Cases
1. **ServiceNow ↔ ServiceNow (Enterprise + Managed Service Provider / MSP):** A bank uses ServiceNow internally, and its outsourced cloud/network vendor *also* runs ServiceNow. Assigning an Incident to the MSP group automatically creates a linked ticket in the MSP's instance and syncs work notes, attachments, and resolution codes both ways.
2. **ServiceNow ↔ Jira (IT Support + Software Engineering):** Tier-1 Support logs an app bug as a ServiceNow Incident and assigns it to the Engineering group. eBonding opens a Jira Bug, syncs developer comments back to Support, and auto-resolves (or updates) the ServiceNow Incident when Engineering ships the fix.
3. **TPRM / Vendor Security Escalation:** A high-risk vendor finding in ServiceNow automatically opens a remediation ticket in the vendor's portal and tracks SLA status bi-directionally.

## 3. How It Actually Works in ServiceNow
- **Tools used in ServiceNow:**
  - **ServiceNow Remote Process Sync** (formerly **Service Bridge** / IntegrationHub **eBonding Spoke**) for ServiceNow-to-ServiceNow eBonding out of the box.
  - **Custom IntegrationHub Spoke + Inbound Scripted REST API** (for ServiceNow ↔ Jira, BMC Remedy, Zendesk, Salesforce, or custom vendor APIs).
- **The 5 Essential Building Blocks of Every eBonding Design:**
  1. **Correlation ID (`correlation_id` & `correlation_display`):** Every OOTB `task` table already has these fields! You store the partner's ticket ID there so both sides know which ticket maps to which.
  2. **Infinite Loop Prevention (THE #1 Senior Interview Question!):** If Side A updates Side B, and Side B's update triggers a Business Rule/Flow that sends the update *right back* to Side A, you cause an infinite ping-pong storm! Prevent it by checking **`sys_updated_by != integration_service_account`** (and/or passing an origin header / payload hash check).
  3. **Field & State Mapping Table:** Side A's `State = 2 (In Progress)` might be Side B's `"Assigned"`. Store mappings in a **Decision Table** or lookup table—never giant hardcoded `if/else` chains!
  4. **Queueing & Retry (Resiliency):** What if the vendor's system is down for maintenance? Use **IntegrationHub Retry Policies** + a **Dead-Letter / Outbound Queue** so missed comments replay cleanly when the partner comes back online.
  5. **Attachment Size & Security Limits:** Cap max attachment size, block disallowed MIME types, and sync only `comments` / approved `work_notes` (NEVER accidentally leak internal private company work notes to an external vendor!).

## 4. Visual Mental Model
```mermaid
sequenceDiagram
  participant A as Your ServiceNow (INC0012345)
  participant B as Vendor ServiceNow / Jira (CASE-9981)

  A->>B: 1. Assign to Vendor -> Outbound Spoke POST /create
  B-->>A: 2. Returns "CASE-9981" -> Save in INC.correlation_id
  B->>A: 3. Vendor adds comment -> Inbound Scripted REST API (as svc_ebond_user)
  Note over A: Loop Guard: Updated by svc_ebond_user?<br/>YES -> Do NOT send back to Vendor!
  A->>B: 4. Your human agent replies -> Outbound Spoke PATCH /CASE-9981
  B->>A: 5. Vendor resolves CASE-9981 -> Inbound API updates INC to Resolved
```

## 5. Minimal Example (Loop-Prevention Condition on Outbound Trigger)
```javascript
// Flow Trigger Condition OR Async Business Rule Condition:
// 1. Record already bonded (correlation_id is not empty)
// 2. The update was NOT made by the inbound eBonding service account!
(function checkShouldSendOutbound(current) {
  var integrationUser = gs.getProperty('x_acme_ebond.integration_username', 'svc_ebond_vendor');
  if (current.getValue('sys_updated_by') === integrationUser) {
    return false; // STOP! This update came FROM the vendor—do not echo it back!
  }
  return !gs.nil(current.getValue('correlation_id'));
})(current);
```

## 6. Common Mistake vs. Senior Approach
| Common Mistake | Senior Approach |
| --- | --- |
| Syncing updates on *every* record update without checking `sys_updated_by`—causing a 10,000-call infinite ping-pong loop in 60 seconds! | Always enforce **loop prevention** (`sys_updated_by != integration_account` + correlation ID + change-detection checks). |
| Syncing internal `work_notes` straight to an external vendor's ticket (accidentally leaking sensitive internal complaints or pricing!). | Only sync explicitly designated fields (e.g., `comments` or a dedicated `u_vendor_notes` journal field) and strip internal-only data. |

## 7. 30-Second Interview Pitch
> *"eBonding is a bi-directional ticket synchronization pattern connecting ServiceNow with an external vendor's ServiceNow, Jira, or Remedy instance so incidents, comments, states, and attachments mirror automatically via `correlation_id`. The critical architectural pieces I always design for are infinite-loop prevention using a dedicated integration service account check, Decision-Table state mapping, selective note syncing so internal work notes never leak externally, and async retry queues so partner outages never drop updates."*
