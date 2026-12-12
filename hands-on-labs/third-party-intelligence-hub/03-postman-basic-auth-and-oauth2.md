# Lab 03: Securing & Testing `v1/vendors` in Postman (Non-Human User, Scoped Roles, Basic Auth & OAuth 2.0)

> **Project:** `Third-Party Intelligence Hub` (Scoped App)  
> **Module:** `05 - Platform Security` (`5.2 API & Identity Security: OAuth 2.0`)  
> **ServiceNow Release:** `Brazil (2026)`  
> **Last Updated:** `2026-12-11`

---

## Goal
1. Create a **least-privilege Scoped Role** and attach it to your Vendor table ACLs & Scripted REST API.
2. Create a **non-human Integration User** (`Web service access only = true`) with zero UI login access.
3. Test `v1/vendors` in **Postman** using **Basic Auth**.
4. Switch to **OAuth 2.0** via **Application Registry**, obtain a Bearer Token, and verify least-privilege isolation.

---

## Step 1: Create Least-Privilege Scoped Roles
Never give an integration user `admin` or `itil`. Set your **Application Picker** to **`Third-Party Intelligence Hub`**.

1. Navigate to **User Administration > Roles > New** (or create inside **Studio > Access Control / Roles**):
   - **Suffix:** `api_user` *(ServiceNow auto-prefixes your scope, e.g., `x_987654_tpih.api_user`)*.
   - **Description:** `Least-privilege integration role for Third-Party Intelligence Hub Vendor API`.
   - Click **Submit**.
2. **Grant Table ACL Access on Your Vendor Table:**
   - Ensure `security_admin` is elevated (click your profile avatar → **Elevate Role** → `security_admin`).
   - Open your **Vendor** table (`sys_db_object`) → **Access Controls** related list (or **System Security > Access Control (ACL)**):
     - Confirm/create **Table-level** (`<vendor_table>.*` or `<vendor_table> -- None --`) ACLs for **`read`**, **`create`**, and **`write`** requiring your new role (`x_<prefix>_tpih.api_user`).
     - *(Do **not** grant `delete` unless your API needs it! Because `VendorApiHelper` uses `GlideRecordSecure`, these ACLs are enforced automatically on every API call.)*
3. **Lock Down the Scripted REST API:**
   - Open your **`Third-Party Intelligence Vendors API`** (`v1/vendors`).
   - Under **Security**, confirm:
     - **Requires authentication:** `true`
     - **Requires ACL authorization:** `true`
   - In **Default ACLs** (or per-resource **ACLs**), attach an ACL requiring `x_<prefix>_tpih.api_user` (`Type: REST_Endpoint`, `Operation: execute`).

> **Troubleshooting `{ "result": [] }` (`200 OK` but empty array):**  
> `Type: REST_Endpoint` (`execute`) only opens the **API front door**—it does **not** grant permission to read the underlying table! Because `VendorApiHelper` uses `GlideRecordSecure` and ServiceNow is **Deny by Default**, if your Vendor table has no `Type: record` ACLs (`read`, `create`, `write`) for `x_<prefix>_tpih.api_user`, `GlideRecordSecure` silently returns `[]`. Create those 3 `Type: record` ACLs on `<your_vendor_table>` (`-- None --`)!

---

## Step 2: Create the Non-Human Integration User
1. Navigate to **User Administration > Users > New** (`sys_user`).
2. Fill in:
   - **User ID:** `svc_tpih_api`
   - **First name:** `TPIH` | **Last name:** `Integration Service`
   - **Active:** `true`
   - **Web service access only:** **`true`** *(Critical! Blocks this account from logging into the ServiceNow browser UI.)*
   - **Internal Integration User:** **`true`** *(If visible on your form/list.)*
   - **Password:** Set a strong password.
   - **Password needs reset:** **`false`** *(Important! If left `true`, Basic Auth and OAuth calls will fail immediately.)*
3. Click **Submit**, then reopen `svc_tpih_api`:
   - Go to the **Roles** related list → **Edit** → add **`x_<prefix>_tpih.api_user`** (and **nothing** else—no `admin`, no `itil`).

---

## Step 3: Test in Postman with Basic Auth
1. Open **Postman** and create an Environment (e.g., `Brazil PDI`):
   - `baseUrl` = `https://<your-pdi>.service-now.com`
   - `namespace` = `<your_api_namespace>` (e.g., `x_987654_tpih`)
2. Create a request: `GET {{baseUrl}}/api/{{namespace}}/v1/vendors?limit=5&offset=0`
3. Open the **Authorization** tab:
   - **Type:** `Basic Auth`
   - **Username:** `svc_tpih_api`
   - **Password:** `<your password>`
4. Click **Send** → Expect **`200 OK`** with your shaped vendor array.
5. Test **`POST`** (`201` + `Location`, then repeat for `200` idempotent) and **`PATCH`** (`200` / `400`).

> **Why we move away from Basic Auth:** Basic Auth sends the static username/password on *every single HTTP request*. If a log leaks or a partner rotates credentials slowly, the permanent password is exposed. OAuth 2.0 issues **short-lived Bearer tokens** (`30 mins` by default) that can be revoked independently.

---

## Step 4: Configure OAuth 2.0 in Application Registry
1. In ServiceNow, navigate to **System OAuth > Application Registry > New**.
2. Click **Create an OAuth API endpoint for external clients**.
3. Fill in:
   - **Name:** `Postman TPIH OAuth Client`
   - **Accessible from:** `All application scopes` (or your scope)
   - **Redirect URL:** `https://oauth.pstmn.io/v1/callback` *(standard Postman callback URL)*
   - **Access Token Lifespan:** `1800` (30 minutes)
   - **Refresh Token Lifespan:** `8640000` (100 days, or `0` if using Client Credentials)
4. Click **Submit**, then reopen **`Postman TPIH OAuth Client`**:
   - Copy the **Client ID** and click the lock/eye icon to copy the **Client Secret**.

### Choose Your OAuth Grant Flow (How to Run as `svc_tpih_api`)

#### Option A: Client Credentials Grant *(Recommended for Machine-to-Machine)*
1. On the **`Postman TPIH OAuth Client`** record, set:
   - **Default Grant Type:** `Client Credentials`
   - **OAuth Application User:** `svc_tpih_api` *(links the token directly to your non-human user!)*
2. *(PDI Check)* Go to `sys_properties.list` and verify **`glide.oauth.inbound.client.credential.grant_type.enabled`** = **`true`** (create/set it to `true` if missing or `false`).

#### Option B: Resource Owner Password Credentials *(Quickest Postman Demo)*
- Uses `grant_type=password` with `client_id`, `client_secret`, `username=svc_tpih_api`, and `password`. *(Great for quick lab verification; prefer Option A or JWT Bearer in production!)*

---

## Step 5: Obtain a Bearer Token & Call the API in Postman
1. **Fetch the Token:** Create a `POST` request in Postman:
   - **URL:** `{{baseUrl}}/oauth_token.do`
   - **Body → `x-www-form-urlencoded`:**
     - For **Option A (Client Credentials):**
       - `grant_type` = `client_credentials`
       - `client_id` = `<your Client ID>`
       - `client_secret` = `<your Client Secret>`
     - *(Or for **Option B (Password):** `grant_type=password`, `client_id`, `client_secret`, `username=svc_tpih_api`, `password=<password>`)*
2. Click **Send** → Copy the **`access_token`** from the `200 OK` JSON response.
3. **Call `v1/vendors` with the Bearer Token:**
   - Open your `GET {{baseUrl}}/api/{{namespace}}/v1/vendors?limit=5` request.
   - Change **Authorization → Type** from `Basic Auth` to **`Bearer Token`** and paste your `access_token`.
   - Click **Send** → Expect **`200 OK`**!

---

## Step 6: Verify Least-Privilege & Non-Human Isolation (Senior Security Check)
1. **Negative API Test in Postman:** Call `GET {{baseUrl}}/api/now/table/incident?sysparm_limit=1` using the **same** `svc_tpih_api` Bearer token.
   - Expect **`403 Forbidden` / User Not Authorized** (proving `svc_tpih_api` cannot read ITSM Incidents or unrelated tables!).
2. **Negative UI Login Test:** Open an Incognito browser window and try logging into `https://<your-pdi>.service-now.com` as `svc_tpih_api`.
   - Login is **blocked** because `Web service access only = true`!

---

## Simple Explanation: Why We Took These Actions & Why OAuth 2.0 Is Better

### 1. Why Each Action Matters (In Plain English)
| Action We Took | Simple Explanation of *Why* |
| --- | --- |
| **Created a Non-Human User (`svc_tpih_api`)** | Never share a real human developer's login with an integration! If a human leaves the company and their account is deactivated, your production integrations break at 2 AM. A dedicated service account stays independent and makes audit logs (`sys_created_by = svc_tpih_api`) crystal clear. |
| **Checked `Web service access only = true`** | A robot integration should never be able to open a browser and click around ServiceNow's UI. Checking this box blocks interactive logins—even if someone steals the service account credentials, they can't log into the portal/admin UI. |
| **Created a Scoped Role (`api_user`) instead of using `admin`/`itil`** | **Principle of Least Privilege:** Just like you wouldn't give a delivery driver the master key to every room in your house, an integration should only read/write the exact Vendor table it needs—nothing else (no `incident`, no `sys_user`, no `delete`). |
| **Unchecked `Password needs reset`** | Service accounts don't have a human sitting at a keyboard to type a new password on first login. Leaving it checked causes automated API calls to fail silently with `401 Unauthorized`. |
| **Ran a Negative Test (`403` on `/table/incident`)** | Proving your API *works* (`200 OK`) is only half the job. Proving unauthorized requests *fail* (`403 Forbidden`) proves your ACLs and roles actually protect the rest of the platform. |

---

### 2. Why OAuth 2.0 Is Better Than Basic Auth
Think of **Basic Auth** vs. **OAuth 2.0** like **handing over your house key** vs. **issuing a temporary hotel keycard**:

- **Basic Auth (Your Permanent House Key):**
  - Every single API request sends your actual username and password (encoded in Base64—which is **not** encryption, anyone who intercepts or logs it can decode it in 1 second!).
  - It never expires automatically. If 5 external apps share that password and 1 gets breached, you have to change the password everywhere and risk breaking all 5 apps.
- **OAuth 2.0 (Temporary Hotel Keycard):**
  1. **Short-Lived Tokens:** Your app trades its Client ID/Secret once at `/oauth_token.do` for a **Bearer `access_token`** that expires automatically (e.g., after **30 minutes**). If a token leaks in a log, it's already useless shortly after.
  2. **Instant Revocation Per App:** Each external client (Postman, Jira, GitHub) gets its *own* Application Registry entry. If one partner is compromised, you revoke *just their* OAuth client without touching anyone else.
  3. **Zero Password Sharing (with Client Credentials / JWT):** You don't pass a human/service password on every API call—and in production, you can tighten scopes and token lifespans centrally inside ServiceNow's **Application Registry**.
