# 1.1 Integration Patterns

> **Module:** `01 - Enterprise Integrations`  
> **Target Level:** `Mid-Level` / `Junior-Senior`  
> **ServiceNow Release Context:** `Brazil (2026)`  
> **Last Updated:** `2026-11-30`

---

## 1. In One Plain Sentence
An integration pattern is simply **the rulebook for *who starts the conversation*, *whether they wait for an answer*, and *how much data moves at once*** when ServiceNow talks to another system.

## 2. Everyday Analogies & Real-World Scenarios
Think of the 4 core integration choices like everyday communication:

| Pattern Choice | Everyday Analogy | Real-World ServiceNow Example |
| --- | --- | --- |
| **Inbound vs. Outbound** | Someone calls *your* phone (**Inbound**) vs. *you* call them (**Outbound**). | Monitoring tool (Datadog/Grafana) sends an alert into ServiceNow to open an Incident (**Inbound**). ServiceNow sends a Slack/Teams message when a P1 Incident opens (**Outbound**). |
| **Synchronous vs. Asynchronous** | Waiting on hold until the waiter cooks your food (**Sync**) vs. getting a buzzer and sitting down while it cooks (**Async**). | Checking if a user's badge ID is valid right before form submit (**Sync**). Creating a Jira ticket or provisioning an Azure VM after a request is approved (**Async** — never freeze the user's screen!). |
| **Push (Webhook) vs. Pull (Polling)** | Doorbell rings when a package arrives (**Push**) vs. walking to the porch every 5 minutes to check (**Pull**). | GitHub immediately notifies ServiceNow when a PR is merged (**Push/Webhook**). A Scheduled Job checks an ERP folder every night at 2 AM for new employee CSVs (**Pull/Polling**). |
| **Batch vs. Real-Time vs. Zero-Copy** | Moving truck once a night (**Batch**) vs. instant courier per item (**Real-Time**) vs. looking through a live camera without moving anything (**Zero-Copy**). | Nightly 50,000-user HR sync (**Batch**). Instant password reset in Entra ID (**Real-Time**). Viewing live Snowflake billing rows in Workspace without storing them in ServiceNow (**Zero-Copy / Data Fabric**). |

## 3. How It Actually Works in ServiceNow
When designing any integration, ask 4 quick questions in order:
1. **Direction:** Is the external tool calling ServiceNow (**Inbound**: Scripted REST API / Import Set API), or is ServiceNow calling out (**Outbound**: IntegrationHub Spoke / `RESTMessageV2` / `SOAPMessageV2`)?
2. **Urgency:** Does a human screen *need* the answer immediately? If **no** (90% of cases!), run it **Asynchronously** (Flow Designer, Async Business Rule, or Event Queue) so UI saves never hang.
3. **Volume:** 1 record per event → REST / Webhook / Flow. 50,000 records nightly → Import Set + Robust Import Set ETL (or Zero-Copy if you only need to *read* it).
4. **Network location:** Public cloud SaaS (Jira, Slack, GitHub, Azure) → direct HTTPS. Private on-prem database/server behind a firewall → route through a **MID Server**.

## 4. Visual Mental Model
```mermaid
flowchart TD
  Q1{"Who starts the call?"}
  Q1 -->|"External App -> ServiceNow"| IN["Inbound: Scripted REST API or Import Set API"]
  Q1 -->|"ServiceNow -> External App"| Q2{"Need answer before user screen finishes?"}
  Q2 -->|"Yes (rare)"| SYNC["Synchronous REST / Remote Table"]
  Q2 -->|"No (default best practice)"| ASYNC["Asynchronous: IntegrationHub Flow / Async BR / Event"]
  ASYNC --> Q3{"Is target behind a corporate firewall?"}
  Q3 -->|"Yes (On-Prem)"| MID["Via MID Server (ECC Queue)"]
  Q3 -->|"No (Cloud SaaS)"| DIRECT["Direct HTTPS + OAuth 2.0"]
```

## 5. Minimal Decision Cheat Sheet
```text
- High-volume nightly sync (HR, Assets, CMDB)   -> Batch Pull/Push -> Import Set + IRE
- Real-time event from GitHub/PagerDuty/Jira    -> Inbound Push Webhook -> Scripted REST API -> Staging Table
- Real-time action to Slack/Azure/Jira          -> Outbound Async -> IntegrationHub Spoke (with Retry Policy)
- Just need to DISPLAY external data on a form  -> Zero-Copy -> Workflow Data Fabric / Remote Table
```

## 6. Common Mistake vs. Senior Approach
| Common Mistake | Senior Approach |
| --- | --- |
| Calling an external API **synchronously** inside a `Before` or `After` Business Rule (if the partner API slows down for 20 seconds, every user save freezes!). | Trigger integrations **asynchronously** via Flow Designer, Async Business Rules, or Events, with timeouts and retry policies. |
| Copying millions of external rows into ServiceNow every hour just so agents can glance at a status. | Use **Zero-Copy (Workflow Data Fabric)** or **Remote Tables** to read external data on demand without bloating the database. |

## 7. 30-Second Interview Pitch
> *"I choose integration patterns across four axes: direction, sync vs. async, push vs. pull, and data persistence. By default, I keep outbound calls asynchronous via IntegrationHub or events so we never block user transactions, prefer push webhooks over noisy polling when supported, stage high-volume inbound batches through Import Sets and IRE, and use Zero-Copy Data Fabric or Remote Tables whenever we only need read-time visibility into external data."*
