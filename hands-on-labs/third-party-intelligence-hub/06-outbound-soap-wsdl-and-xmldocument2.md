# Lab 06: Outbound SOAP to a Public Test WSDL (`SOAPMessageV2` + `XMLDocument2`)

> **Project:** `Third-Party Intelligence Hub` (Standalone Skill Lab — Legacy Supplier Simulation)  
> **Module:** `01 - Enterprise Integrations` (`1.3 Outbound REST and SOAP`)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-16`

---

## Goal
Simulate integrating with a legacy supplier system (like SAP, Oracle ERP, or a bank) over **SOAP/XML**:
1. Verify a free public **WSDL** in **Postman** first.
2. Import the WSDL into ServiceNow (**Outbound SOAP Message**) to auto-generate SOAP envelopes and functions.
3. Call `Add` from **Scripts - Background** using `sn_ws.SOAPMessageV2` and parse the namespaced XML response cleanly with `XMLDocument2`.

---

## Step 1: Verify the Public WSDL in Postman First
Public test services come and go (for instance, `dataaccess.com` and `oorsprong.org` frequently drop connections or 404). **`http://www.dneonline.com/calculator.asmx?WSDL`** is a reliable, live public SOAP endpoint:

1. **Fetch the WSDL:** In Postman, send:
   ```text
   GET http://www.dneonline.com/calculator.asmx?WSDL
   ```
   - Expect `200 OK` with a `<wsdl:definitions>` XML document (`Add`, `Subtract`, `Multiply`, `Divide`).
2. **Test the `Add` SOAP call directly:**
   - **Method & URL:** `POST http://www.dneonline.com/calculator.asmx`
   - **Headers:**
     - `Content-Type: text/xml; charset=utf-8`
     - `SOAPAction: "http://tempuri.org/Add"`
   - **Body → `raw` (XML):**
     ```xml
     <?xml version="1.0" encoding="utf-8"?>
     <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
       <soap:Body>
         <Add xmlns="http://tempuri.org/">
           <intA>12</intA>
           <intB>30</intB>
         </Add>
       </soap:Body>
     </soap:Envelope>
     ```
   - Expect `200 OK` with `<AddResult>42</AddResult>`.

---

## Step 2: Create the Outbound SOAP Message in ServiceNow
Set your **Application Picker** to **`Third-Party Intelligence Hub`**.

1. Navigate to **System Web Services > Outbound > SOAP Message > New** (`sys_soap_message`).
2. Fill in:
   - **Name:** `Calculator SOAP`
   - **WSDL:** `http://www.dneonline.com/calculator.asmx?WSDL`
3. Click **Submit** (or **Save**).
4. Reopen **`Calculator SOAP`** and under **Related Links** click **Generate sample SOAP messages**.
5. Scroll to the **SOAP Message Functions** related list (`sys_soap_message_function`) and confirm **`Add`** was generated containing `${intA}` and `${intB}` inside the XML envelope.
   - *(Note: If ServiceNow generates both SOAP 1.1 `Add` and SOAP 1.2 `Add` functions, check the exact **Name** of the `Add` function in the related list.)*

---

## Step 3: Call It from `Scripts - Background` & Parse with `XMLDocument2`
Navigate to **System Definition > Scripts - Background** (set **Scope** = **`Third-Party Intelligence Hub`**) and run:

```javascript
(function testOutboundSoap() {
  try {
    var soap = new sn_ws.SOAPMessageV2(
      'x_2275649_third_0.Calculator SOAP',
      'Add'
    );
    soap.setHttpTimeout(10000);

    // Always use setStringParameter() (NOT NoEscape) so &, <, > are XML-escaped safely
    soap.setStringParameter('intA', '12');
    soap.setStringParameter('intB', '30');

    var res = soap.execute();
    var status = res.getStatusCode();
    var xmlBody = res.getBody();

    gs.info('HTTP Status: ' + status);
    gs.info('Raw XML Response:\n' + xmlBody);

    // Parse namespaced SOAP XML using XMLDocument2
    var xmlDoc = new XMLDocument2();
    xmlDoc.parseXML(xmlBody);

    // Check for SOAP Faults first (SOAP 1.1 faultstring / SOAP 1.2 Reason)
    var fault = xmlDoc.getNodeText('//faultstring') || xmlDoc.getNodeText('//*[local-name()="Reason"]');
    if (fault) {
      gs.error('[SOAP Fault]: ' + fault);
      return;
    }

    // Use local-name() XPath so namespace prefixes never break extraction
    var sum = xmlDoc.getNodeText('//*[local-name()="AddResult"]');
    gs.info('Parsed Result -> 12 + 30 = ' + (sum || '').trim());
  } catch (ex) {
    gs.error('[SOAP Exception]: ' + ex.message);
  }
})();
```

### Expected Output
- `HTTP Status: 200`
- `Parsed Result -> 12 + 30 = 42`
- *(First-run note: Just like `RESTMessageV2` in Lab 04, ServiceNow may log one-time Cross-Scope Privilege auto-approvals for `SOAPMessageV2` and `XMLDocument2` on the very first run.)*

---

## Simple Explanation: Key Choices & Why
- **Why `setStringParameter()` instead of `setStringParameterNoEscape()`?**  
  If a supplier's company name is `"AT&T & Sons"`, `NoEscape` injects a raw `&` into XML, corrupting the entire SOAP envelope and creating XML Injection risk. `setStringParameter()` escapes `&` → `&amp;` automatically.
- **Why `XMLDocument2` instead of legacy `XMLDocument`?**  
  `XMLDocument` is legacy/global-only; `XMLDocument2` is the modern, scoped-safe XML parser in ServiceNow.
- **Why `//*[local-name()="AddResult"]`?**  
  SOAP servers wrap tags in XML namespaces (`xmlns="http://tempuri.org/"`). Using `local-name()` ignores prefix differences so your parser never breaks if the vendor's XML prefix changes.

---

## Terminologies, Actions & Real-World Scenarios

### 1. Key Terminologies Explained Simply
| Term | Plain-English Meaning |
| --- | --- |
| **SOAP** (*Simple Object Access Protocol*) | A strict, XML-based messaging protocol for system-to-system APIs. Think of REST/JSON as sending a quick text message, while **SOAP** is sending a notarized legal form inside an official sealed envelope. |
| **WSDL** (*Web Services Description Language*) | The XML "menu / instruction manual" (`?WSDL`) published by a SOAP server. It tells ServiceNow every available operation (`Add`), exact input types (`intA`, `intB`), and response structure so ServiceNow can auto-generate the XML templates for you. |
| **SOAP Envelope / Header / Body** | `<soap:Envelope>` = the outer shipping box; `<soap:Header>` = optional security/routing labels (like WS-Security tokens); `<soap:Body>` = the actual request or response data. |
| **`SOAPAction` Header** | An HTTP header required by SOAP 1.1 telling the server *which* operation inside the XML Body you want to run (e.g., `"http://tempuri.org/Add"`). |
| **XML Namespace (`xmlns="..."`)** | Like a folder path for XML tags so `<Status>` from Finance doesn't collide with `<Status>` from HR. |
| **XPath & `local-name()`** | A query language for XML (similar to CSS selectors for HTML). `//*[local-name()="AddResult"]` finds `<AddResult>` anywhere in the XML regardless of namespace prefixes (`m:`, `ns1:`, etc.). |
| **SOAP Fault** | SOAP's built-in structured error block (`<faultstring>` in SOAP 1.1, `<Reason>` in SOAP 1.2) returned when the remote server rejects a request or crashes. |
| **`SOAPMessageV2` & `XMLDocument2`** | ServiceNow's modern, scoped-safe JavaScript APIs for sending outbound SOAP requests and parsing XML responses. |

---

### 2. Why We Took Each Action in This Lab
1. **Verified the WSDL in Postman first:** Separates external network/server problems (like `dataaccess.com` dropping connections) from ServiceNow configuration issues.
2. **Clicked *Generate sample SOAP messages*:** Lets ServiceNow read the WSDL and auto-build exact `${variable}` envelopes—eliminating manual XML typo bugs.
3. **Checked for SOAP Faults before reading `<AddResult>`:** Ensures server-side errors are logged cleanly via `gs.error()` instead of silently returning an empty string.
4. **Used `setHttpTimeout(10000)` + `try / catch`:** Prevents slow legacy servers from hanging ServiceNow worker threads indefinitely.

---

### 3. Real-World Scenarios Where You Actually Use SOAP in ServiceNow
Even though modern SaaS tools use REST/JSON, **large enterprises still rely heavily on SOAP**. Expect to use this exact `SOAPMessageV2` + `XMLDocument2` pattern for:
- **SAP & Oracle ERP Integrations:** Procurement approves a vendor or Purchase Order in ServiceNow → calls an on-prem SAP SOAP service (via a **MID Server**) to verify the vendor's active bank/tax status or create a cost center.
- **Banking & Financial Services:** Core banking/mainframe systems exposing strict WSDLs for KYC checks, payment approvals, or account provisioning.
- **Telecom & Network Provisioning:** Carrier order-management gateways that still expose SOAP 1.1/1.2 WSDLs for circuit activation and number porting.
- **Healthcare & Government Portals:** Regulated legacy systems requiring strict XSD/WSDL contract validation and WS-Security headers.
