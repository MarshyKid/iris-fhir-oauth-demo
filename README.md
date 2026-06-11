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

* Python 3.11+
* InterSystems IRIS for Health
* Auth0 Account

## Python Dependencies

```bash
pip install -r requirements.txt
```

or

```bash
uv sync
```

For Windows users:

```bash
pip install python-certifi-win32
```

This helps Python trust locally installed certificates.

---

# Project Structure

```text
.
├── app.py
├── auth.py
├── fhir_client.py
├── requirements.txt
├── .env.example
├── certs/
│   └── intersystems.crt
└── screenshots/
```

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

## Screenshot

[INSERT SCREENSHOT - CREATE AUTH0 APPLICATION]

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

## Screenshot

[INSERT SCREENSHOT - AUTH0 APPLICATION SETTINGS]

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
patient@example.com

Password:
Password123!
```

---

## Screenshot

[INSERT SCREENSHOT - AUTH0 USER CREATION]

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
python app.py
```

Open:

```text
http://localhost:3000
```

You should be redirected to Auth0.

After login you should return to your application.

---

## Screenshot

[INSERT SCREENSHOT - SUCCESSFUL LOGIN]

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

## JWKS Endpoint

```text
https://YOUR_DOMAIN/.well-known/jwks.json
```

Example:

```text
https://dev-abc123.us.auth0.com/.well-known/jwks.json
```

---

## Screenshot

[INSERT SCREENSHOT - IRIS OAUTH CONFIGURATION]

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
https://iris-fhir-demo
```

---

## Screenshot

[INSERT SCREENSHOT - AUTH0 API CREATION]

---

# Step 8 - Add SMART-on-FHIR Scopes

Inside the API, add permissions.

Example:

```text
patient/Patient.r
patient/Observation.r
```

These allow read access to:

* Patient
* Observation

resources.

---

## Screenshot

[INSERT SCREENSHOT - API PERMISSIONS]

---

# Step 9 - Request the Correct Audience

Modify the Auth0 configuration.

Example:

```python
oauth.register(
    "auth0",
    ...
    client_kwargs={
        "scope":
            "openid profile "
            "patient/Patient.r "
            "patient/Observation.r"
    },
    server_metadata_url=
        f"https://{AUTH0_DOMAIN}/.well-known/openid-configuration",
)
```

Add audience:

```python
return oauth.auth0.authorize_redirect(
    request,
    redirect_uri,
    audience="https://iris-fhir-demo"
)
```

---

# Step 10 - Retrieve an Access Token

After login:

```python
token = oauth.auth0.authorize_access_token(request)
```

Retrieve:

```python
access_token = token["access_token"]
```

---

# Step 11 - Call the FHIR Server

Example request:

```python
import requests

headers = {
    "Authorization": f"Bearer {access_token}"
}

response = requests.get(
    "https://localhost:8443/csp/healthshare/demo/fhir/r4/Patient",
    headers=headers,
    verify="certs/intersystems.crt"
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

## Screenshot

[INSERT SCREENSHOT - USER METADATA]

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

  const patient =
    event.user.user_metadata?.patient;

  if (patient) {
    api.accessToken.setCustomClaim(
      "patient",
      patient
    );
  }
};
```

Deploy the Action.

---

## Screenshot

[INSERT SCREENSHOT - AUTH0 ACTION CODE]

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

## Screenshot

[INSERT SCREENSHOT - ACTION FLOW]

---

# Step 16 - Verify JWT Claims

Install:

```bash
pip install python-jose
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
    "patient/Patient.r patient/Observation.r"
}
```

---

# Step 17 - Verify Authorization

Retrieve Patient 2:

```python
requests.get(
    f"{FHIR_BASE}/Patient/2",
    headers=headers,
    verify="certs/intersystems.crt"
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
    f"{FHIR_BASE}/Patient/3",
    headers=headers,
    verify="certs/intersystems.crt"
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
pip install python-certifi-win32
```

or explicitly specify:

```python
verify="certs/intersystems.crt"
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

Use `.env.example` instead of committing a real `.env`.

---

# References

* Auth0 Documentation
* SMART on FHIR Specification
* InterSystems IRIS for Health Documentation
* OAuth 2.0 Authorization Framework
* OpenID Connect Core Specification
