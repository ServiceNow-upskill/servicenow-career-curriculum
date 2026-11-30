# Workspace Rules for ServiceNow Notes Repository

- **GitHub Organization:** `https://github.com/ServiceNow-upskill`
- **Repository:** `ServiceNow-upskill/servicenow-career-curriculum`

When the user asks to explain, simplify, or clarify a ServiceNow concept, API, or tool in this workspace:

1. Explain the concept simply first in chat (plain English + real-world or Node/DevOps analogy + exact ServiceNow mechanics).
2. Save the simplified note as a kebab-case Markdown file inside the matching `notes/0X-.../` directory following `notes/TEMPLATE.md`:
   - `notes/01-integrations/` — REST, SOAP, SRAs, MID Server, ECC Queue, Import Sets, ETL, IRE
   - `notes/02-integrationhub/` — Spokes, Action Designer, `sys_alias`, Retry Policies, Remote Tables, Kafka/Stream Connect
   - `notes/03-agent-assist-sow/` — Agent Assist, `cxs_table_config`, Dynamic Filters, SOW, Declarative Actions, UI Builder
   - `notes/04-ai-and-agents/` — Predictive Intelligence, AI Search RAG, Now Assist Skill Kit, Unified AI Agent Studio, Action Fabric, Otto
   - `notes/05-security-and-secops/` — ACLs, Deny-Unless, `GlideRecordSecure`, OAuth/JWT/mTLS, Security Center, Vault/CLE, SecOps SIR/VR
   - `notes/06-architecture-and-sdk/` — Performance, `GlideAggregate`, Extension Points, CSDM, PAD Playbooks, ATF, Instance Scan, `@servicenow/sdk` Fluent
3. Add a link to the new note in both the module folder's `README.md` and the root `README.md`.
4. Only run `git commit` / `git push` when the user asks (or offer a ready-to-run commit/push summary).
