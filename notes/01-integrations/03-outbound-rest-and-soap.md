# 1.3 Outbound REST and SOAP

> **Module:** `01 - Enterprise Integrations`  
> **Target Level:** `Mid-Level`  
> **ServiceNow Release Context:** `Brazil (2026)`  
> **Last Updated:** `2026-11-30`

---

## 1. In One Plain Sentence
**Outbound REST and SOAP** are how ServiceNow initiates a call *out* to another system—using lightweight JSON over HTTP (**REST**) for modern cloud apps, or strict XML envelopes defined by a contract file called a WSDL (**SOAP**) for legacy enterprise systems like SAP, Oracle, or banks.

## 2. Everyday Analogy
- **Outbound REST (`RESTMessageV2`)** is like sending a **quick WhatsApp message or JSON courier**: simple, lightweight, uses standard HTTP verbs (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), and almost every modern cloud API (Slack, Jira, GitHub, Azure, Stripe, NIST CVE) speaks it.
- **Outbound SOAP (`SOAPMessageV2`)** is like sending a **notarized legal letter in an official envelope**: it follows a strict blueprint (**WSDL** = the exact form template), wraps everything in XML tags (`<Envelope><Header><Body>`), and is still widely used by banks, telecoms, government agencies, and legacy SAP/Oracle ERPs.

### Real-World Use Cases
1. **Outbound REST:** When a High-Risk Vendor assessment is submitted in your TPRM app, ServiceNow calls a threat-scoring REST API (or NIST NVD CVE API) via `RESTMessageV2` to pull the vendor's latest security rating and attach it to the assessment.
2. **Outbound SOAP:** When a Procurement request is approved in ServiceNow, ServiceNow calls an on-prem SAP ERP SOAP endpoint via `SOAPMessageV2` (through a MID Server) to verify if the Vendor ID is active in finance, then parses the XML answer using `XMLDocument2`.

## 3. How It Actually Works in ServiceNow
- **Outbound REST:**
  - Configured under `System Web Services > Outbound > REST Message`.
  - Called in script via `new sn_ws.RESTMessageV2('Message Name', 'HTTP Method Name')`.
  - Always set a timeout (`req.setHttpTimeout(10000)`), use OAuth/Credential Aliases (never hardcoded tokens!), and run asynchronously (`executeAsync()` via ECC Queue or inside an Async BR / Flow Action).
- **Outbound SOAP:**
  - Configured under `System Web Services > Outbound > SOAP Message` by importing the partner's **WSDL** URL or XML (ServiceNow auto-generates the XML envelope functions for you!).
  - Called in script via `new sn_ws.SOAPMessageV2('SOAP Name', 'Function Name')`.
  - Use `setStringParameter()` (NOT `NoEscape`) so `&` or `<` characters don't break the XML, and extract fields from the reply with `new XMLDocument2()`.

## 4. Visual Mental Model
```mermaid
flowchart LR
  SN["ServiceNow Async BR / Script Include"] -->|"Modern SaaS (JSON)"| REST["RESTMessageV2 -> Jira / GitHub / Azure"]
  SN -->|"Legacy ERP/Bank (XML + WSDL)"| SOAP["SOAPMessageV2 -> SAP / Oracle"]
  SOAP --> XML["Parse Reply with XMLDocument2"]
```

## 5. Minimal Examples (Only What Matters)
```javascript
// --- OUTBOUND REST (Modern JSON) ---
var req = new sn_ws.RESTMessageV2('x_acme.GitHub_API', 'Create Issue');
req.setHttpTimeout(10000);
req.setRequestBody(JSON.stringify({ title: current.getValue('short_description') }));
var res = req.execute(); // Run inside Async BR, Event, or Flow Action!
if (res.getStatusCode() === 201) {
  var data = JSON.parse(res.getBody());
  gs.info('Created GitHub issue #' + data.number);
}

// --- OUTBOUND SOAP (Legacy XML) ---
var soap = new sn_ws.SOAPMessageV2('x_acme.SAP_Vendor_WSDL', 'GetVendorStatus');
soap.setStringParameter('vendor_id', 'VND-1004'); // Auto-escapes XML safely
var soapRes = soap.execute();
var xml = new XMLDocument2();
xml.parseXML(soapRes.getBody());
var status = xml.getNodeText('//*[local-name()="VendorStatus"]');
```

## 6. Common Mistake vs. Senior Approach
| Common Mistake | Senior Approach |
| --- | --- |
| Running `req.execute()` inside a synchronous `Before`/`After` Business Rule (freezes user UI if the remote API lags). | Run outbound calls inside **Flow Designer / IntegrationHub**, **Async Business Rules**, or **Events**, with explicit `setHttpTimeout()` and retry handling for `429`/`5xx`. |
| Using `setStringParameterNoEscape()` with user input in SOAP (one `&` in "AT&T" breaks the whole XML request!). | Always use `setStringParameter()` in SOAP and `JSON.stringify()` in REST so special characters are escaped automatically. |

## 7. 30-Second Interview Pitch
> *"For outbound calls, I prefer IntegrationHub Spokes when available, and drop down to `RESTMessageV2` or `SOAPMessageV2` inside reusable Script Includes when custom protocol control is needed. I always execute outbound calls asynchronously so user transactions never block, protect SOAP payloads with XML-escaped parameters parsed via `XMLDocument2`, bind endpoints to aliases instead of hardcoded URLs, and handle `429`/`5xx` responses gracefully."*
