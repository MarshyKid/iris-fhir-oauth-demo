# OAuth with Auth0 and InterSystems IRIS FHIR Server

A step-by-step guide demonstrating how to configure Auth0 as an OAuth/OpenID Connect provider for an InterSystems IRIS FHIR server and consume protected FHIR resources from a Python application.

This repository accompanies the video walkthrough and serves as a reference implementation.

---

# Architecture

```text
┌───────────────┐
│ Python Client │
└───────┬───────┘
        │
        │ Login
        ▼
┌───────────────┐
│    Auth0      │
└───────┬───────┘
        │
        │ Access Token
        ▼
┌───────────────┐
│ IRIS FHIR API │
└───────────────┘
```

The flow is:

1. User logs in via Auth0
2. Auth0 issues an Access Token
3. Python application sends the token to the IRIS FHIR server
4. IRIS validates the token
5. IRIS returns FHIR resources according to the user's permissions

---

# Features

* OAuth 2.0 Authorization Code Flow
* OpenID Connect authentication
* Auth0 integration
* InterSystems IRIS FHIR server integration
* SMART-on-FHIR style scopes
* Patient-level authorization
* Auth0 Actions
* Custom JWT claims

---

# Prerequisites

## Software

* Python 3.9+
* InterSystems IRIS for Health
* Auth0 Account

## Python Dependencies

```bash
uv sync
```

For Windows users:

```bash
pip install python-certifi-win32
```

This helps Python trust locally installed certificates.


---

# Step 1 - Create an Auth0 Account

Create an Auth0 account:

https://auth0.com

After logging in:

```text
Applications
→ Create Application
```

Choose:

```text
Regular Web Application
```

---

# Step 2 - Configure the Application

Configure the following URLs.

## Allowed Callback URLs

```text
http://localhost:3000/callback
```

## Allowed Logout URLs

```text
http://localhost:3000
```

## Allowed Web Origins

```text
http://localhost:3000
```

---

# Step 3 - Create a Test User

Navigate to:

```text
User Management
→ Users
→ Create User
```

Create a test user.

Example:

```text
Email:
oauthUser@example.com

Password:
Password123!
```

---

# Step 4 - Configure the Sample Application

Create a `.env` file.

Example:

```env
AUTH0_DOMAIN=your-domain.us.auth0.com
AUTH0_CLIENT_ID=xxxxxxxx
AUTH0_CLIENT_SECRET=xxxxxxxx
APP_SECRET_KEY=change-me
```

---

# Step 5 - Run the Sample Application

Start the application:

```bash
python start.py
```

Open:

```text
http://localhost:3000
```

You should be redirected to Auth0.

After login you should return to your application.

---

# Step 6 - Configure OAuth on IRIS

Configure your IRIS FHIR server to trust Auth0.

You will need:

## Issuer

```text
https://YOUR_DOMAIN/
```

Example:

```text
https://dev-abc123.us.auth0.com/
```

---

# Step 7 - Create an Auth0 API

Navigate to:

```text
Applications
→ APIs
→ Create API
```

Example:

```text
Name:
IRIS FHIR

Identifier:
https://localhost:8443/csp/healthshare/demo/fhir/r4
```

---

# Step 8 - Add SMART-on-FHIR Scopes

Inside the API, add permissions.

Example:

```text
user/*.*
patient/Patient.r
patient/Observation.r
```

These allow read & write access to all FHIR resources.
- user/\*.\*: read & write access to all FHIR resources
- patient/Patient.r: read access to Patient resource tied to patiend id
- patient/Observation.r: read access to Observation resource tied to patient id

---

# Step 9 - Request the Correct Audience

Modify the Auth0 configuration to add scope & audience.

Example:

```python
def auth0():

    return ServerClient(
        ...
        authorization_params={
            "scope": "openid profile email user/*.*",
            "audience": "https://your-fhir-base-url"
        },
        ...
    )
```

---

# Step 10 - Retrieve an Access Token

After login:

```python
access_token =  await auth0().get_access_token(store_options={"request": request})
```

---

# Step 11 - Call the FHIR Server

Example request:

```python
import requests

headers = {
    "Authorization": f"Bearer {access_token}",
    "Accept": "application/fhir+json"
}

response = requests.get(
    "https://localhost:8443/csp/healthshare/demo/fhir/r4/Patient/2",
    headers=headers,
    verify="intersystems.crt"
)

print(response.json())
```

---

# Step 12 - Configure Patient-Level Access

The next section demonstrates how to limit a user to a specific patient.

---

# Step 13 - Add User Metadata

Navigate to:

```text
User Management
→ Users
→ Select User
```

Add metadata.

Example:

```json
{
  "patient": "2"
}
```

---

# Step 14 - Create an Auth0 Action

Navigate to:

```text
Actions
→ Triggers
→ Post Login
```

Create a new Action.

Example:

```javascript
exports.onExecutePostLogin = async (event, api) => {

  const patientRef =
    event.user.user_metadata?.patient;

    api.accessToken.setCustomClaim("patient", patientRef);
};
```

Deploy the Action.

---

# Step 15 - Add Action to Login Flow

Navigate to:

```text
Actions
→ Triggers
→ Post Login
```

Drag the Action into the flow.

Click:

```text
Apply
```

---

# Step 16 - Verify JWT Claims

Install:

```bash
uv pip install python-jose
```

or

```bash
uv add python-jose
```

Read claims:

```python
from jose import jwt

claims = jwt.get_unverified_claims(
    access_token
)

print(claims)
```

Example output:

```json
{
  "patient": "2",
  "scope":
    "user/*.*"
}
```

---

# Step 17 - Verify Authorization

Retrieve Patient 2:

```python
requests.get(
    f"{FHIR_BASE_URL}/Patient/2",
    headers=headers,
    verify="intersystems.crt"
)
```

Expected:

```text
200 OK
```

---

Retrieve Patient 3:

```python
requests.get(
    f"{FHIR_BASE_URL}/Patient/3",
    headers=headers,
    verify="intersystems.crt"
)
```

Expected:

```text
403 Forbidden
```

or equivalent authorization error.

This demonstrates that the token contains patient context and the FHIR server enforces access restrictions.

---

# Troubleshooting

## SSL Certificate Errors

Install:

```bash
uv pip install python-certifi-win32
```

or explicitly specify:

```python
verify="intersystems.crt"
```

---

## Invalid Audience

Verify:

```text
Auth0 API Identifier
```

matches

```text
audience=
```

used by the Python application.

---

## Missing Claims

Verify:

* User metadata exists
* Action is deployed
* Action is attached to Post Login flow
* User logs in again after Action deployment

---

## Missing Scopes

Verify:

```text
user/*.*
patient/Patient.r
patient/Observation.r
```

exist in:

```text
Applications → APIs → Permissions
```

and are requested by the application.

---

# Security Notes

This repository is intended as a learning and demonstration project.

Do not commit:

* Client Secrets
* Access Tokens
* Production Certificates
* Real Patient Data
* Internal URLs
