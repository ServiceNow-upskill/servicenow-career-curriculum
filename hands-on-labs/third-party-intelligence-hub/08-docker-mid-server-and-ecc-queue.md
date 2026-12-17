# Lab 08: Running a Linux Docker MID Server, Validating It & Routing REST via ECC Queue

> **Project:** `Third-Party Intelligence Hub`  
> **Module:** `01 - Enterprise Integrations` (`1.6 MID Server`)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-17`

---

## Goal
1. Create a dedicated MID Server user (`mid.docker`) with the `mid_server` role.
2. Build and run ServiceNow's official **Linux Docker MID Server** locally on your Mac.
3. **Validate** the MID Server in ServiceNow (`Status = Up`, `Validated = Yes`).
4. Route a Companies House REST call through it via `setMIDServer()` (or **Use MID Server**) and inspect the `output` → `input` pair in the **ECC Queue** (`ecc_queue`).

---

## Step 1: Create the `mid.docker` User
1. Navigate to **User Administration > Users > New** (`sys_user`).
2. Fill in:
   - **User ID:** `mid.docker`
   - **Password:** Set a strong password.
   - **Password needs reset:** **`false`** *(unchecked!)*
   - **Web service access only:** **`true`** *(MID Server never needs browser UI login)*
3. Click **Submit**, then reopen `mid.docker` → **Roles > Edit** → assign **`mid_server`**.

---

## Step 2: Download & Read the Linux Docker Recipe
1. In ServiceNow, navigate to **MID Server > Downloads**.
2. Download the **Linux Docker container recipe** (`.zip`).
3. Unzip the archive and **open its `README` file first**—it lists the exact `docker build` command and environment variable names for the **Brazil** release (typically `MID_INSTANCE_URL`, `MID_INSTANCE_USERNAME`, `MID_INSTANCE_PASSWORD`, `MID_SERVER_NAME`).

---

## Step 3: Build & Run the Container (Apple Silicon Mac Note)
1. In **Docker Desktop** settings, ensure at least **4 GB of memory** is allocated.
2. Open Terminal in the unzipped recipe folder and build the image *(on Apple Silicon M-series Macs, add `--platform linux/amd64` if required by the recipe; emulation takes a couple of minutes)*:
   ```bash
   docker build --platform linux/amd64 -t servicenow-mid:brazil .
   ```
3. Run the container using the exact env vars from the recipe's `README`:
   ```bash
   docker run -d --name tpih-mid-docker \
     --platform linux/amd64 \
     -e MID_INSTANCE_URL="https://<your-pdi>.service-now.com" \
     -e MID_INSTANCE_USERNAME="mid.docker" \
     -e MID_INSTANCE_PASSWORD="<your-password>" \
     -e MID_SERVER_NAME="mid_docker_tpih" \
     servicenow-mid:brazil
   ```
4. Watch container logs until it connects:
   ```bash
   docker logs -f tpih-mid-docker
   ```

---

## Step 4: Confirm `Up` & Click `Validate`
1. In ServiceNow, go to **MID Server > Servers** (`ecc_agent.list`).
2. Within ~30–60 seconds, **`mid_docker_tpih`** appears with **Status = `Up`**.
3. Open `mid_docker_tpih` and click **Validate** (under **Related Links**).
4. Confirm **Validated** changes to **`Yes`**.
   - *Why Validate?* ServiceNow refuses to send ECC Queue jobs to an unvalidated MID Server for security.

---

## Step 5: Route a Companies House Call Through the MID Server
Choose either **Option A** (one-off script test) or **Option B** (REST Method toggle):

- **Option A — `Scripts - Background`** (Scope: **`Third-Party Intelligence Hub`**):
  ```javascript
  (function testMidRest() {
    var req = new sn_ws.RESTMessageV2('x_2275649_third_0.Companies House API', 'Get Company');
    req.setHttpTimeout(10000);
    req.setStringParameterNoEscape('company_number', '00445790');

    var apiKey = gs.getProperty('x_2275649_third_0.ch_api_key', '');
    if (apiKey) {
      req.setRequestHeader('Authorization', 'Basic ' + gs.base64Encode(apiKey + ':'));
    }

    // Route this outbound call through your Docker MID Server!
    req.setMIDServer('mid_docker_tpih');

    var res = req.execute();
    gs.info('MID Status: ' + res.getStatusCode());
    gs.info('MID Body: ' + (res.getBody() || '').substring(0, 300));
  })();
  ```
- **Option B — On the REST Method:** Open **Companies House API → Get Company**, select **`mid_docker_tpih`** in **Use MID Server**, save, and run `CompaniesHouseClient().enrich(...)`.

---

## Step 6: Watch the ECC Queue (`ecc_queue.list`)
1. Navigate to **ECC > Queue** (`ecc_queue.list`) and filter **`Created on Today`** + **`Topic = RESTProbe`**.
2. You will see **two** paired records:
   - **`Queue = output`** (`State = processed`) → ServiceNow placed the HTTP request into the ECC Queue for `mid_docker_tpih`.
   - **`Queue = input`** (`State = processed`) → Your local Docker MID Server called Companies House and returned the `200` JSON response back into ServiceNow!

> **Clean-Up After Testing:** When you shut down your Mac/Docker container (`docker stop tpih-mid-docker`), make sure you **remove `setMIDServer()`** (or uncheck **Use MID Server** on `Get Company`) so your PDI doesn't wait on a stopped local container!
