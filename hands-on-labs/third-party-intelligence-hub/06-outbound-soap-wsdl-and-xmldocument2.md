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
