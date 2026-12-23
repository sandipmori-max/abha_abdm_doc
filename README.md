# ABHA M1 — Login and Aadhaar Registration

> **Scope:** This document describes the M1 flows present in this repository: login using mobile, Aadhaar, ABHA number, or ABHA Address, and new ABHA creation using Aadhaar OTP. It distinguishes the mobile app's current requests from illustrative ABDM examples. It is not a substitute for the current ABDM API specification or sandbox verification.
>
> **Environment observed in source:** ABDM ABHA sandbox (`https://abhasbx.abdm.gov.in/abha/api/v3/`). Production endpoints, successful live traffic, and a complete sandbox run were not verified while preparing this document. Do not copy example credentials, identifiers, OTPs, tokens, or personal data into production.

## 1. M1 at a glance

M1 gives a person an ABHA identity or verifies an existing ABHA identity. The application can then save the ABHA profile in its ERP patient-profile page.

```text
Login: select method -> request OTP -> enter OTP -> verify -> choose/confirm ABHA
     -> load profile -> save PatientABHAProfile in ERP

Registration: Aadhaar -> Aadhaar-linked OTP -> enrol ABHA -> verify mobile
            -> choose an available ABHA Address -> load profile/card -> save in ERP
```

**Registration method:** New ABHA enrollment in this flow starts with Aadhaar. The mobile number entered after Aadhaar OTP is a contact/mobile-verification step; it is not an alternate registration identity. Other enrollment flows visible elsewhere in the source (for example driving-license/mobile flows) are outside this document's requested scope.

## 2. Pages and user-visible steps

| Page / step | Purpose | Important behavior |
|---|---|---|
| Login method / `LoginScreen` | Enter mobile, Aadhaar, ABHA number, or ABHA Address; display consent/CAPTCHA where required | Validates input locally. Aadhaar and mobile values/OTP are encrypted before being sent to ABDM. ABHA Address first performs account search, then asks the user to select an available OTP method. |
| OTP / `OtpVerificationScreen` | Enter and verify the one-time password | Resend is guarded by a timer and limited attempts in the UI. The returned transaction ID is needed for verification. ABHA Address may use mobile OTP or Aadhaar OTP, as supported by the searched account. |
| ABHA account selection / `AccountList` | Select an account when verification returns multiple accounts | The chosen ABHA number is compared against the profile fetched before it is saved. Some login responses require a follow-up user verification call. |
| Aadhaar enrollment steps (`useLoginFlow`, `StepTwo`, and steps rendered by `LoginScreen`) | Verify Aadhaar OTP, collect/verify mobile, and select an ABHA Address | This is a multi-step enrollment, not the existing-account login flow. Address suggestions are requested after the account/mobile verification steps. |
| ERP patient ABHA profile | Persist the ABHA profile for the ERP user | The app submits page name `PatientABHAProfile` through the ERP `pageSave` API. A successful ABDM identity check and a successful ERP save are separate outcomes. |

### Input checks visible in the app

- Mobile: 10 digits and strict Indian mobile validation.
- Aadhaar: 12 digits plus Aadhaar checksum validation in the UI flow.
- ABHA number: 14 digits after separators are removed.
- ABHA Address: must contain `@`.
- Consent and CAPTCHA: required for relevant Aadhaar/registration flows.
- Enrollment OTP screen also validates the mobile number entered for the new account.

These are client checks. ABDM remains the authority for identity, OTP, and enrollment acceptance.

## 3. ABDM base URL, headers, and token use

### Base URLs configured in source

| Use | Base URL |
|---|---|
| ABHA M1 API | `https://abhasbx.abdm.gov.in/abha/api/v3/` |
| ABDM gateway session | `https://dev.abdm.gov.in/api/hiecm/gateway/v3/` |

The application requests a gateway session before M1 actions:

```http
POST https://dev.abdm.gov.in/api/hiecm/gateway/v3/sessions
X-CM-ID: sbx
Content-Type: application/json
```

```json
{
  "clientId": "<ABDM_CLIENT_ID>",
  "clientSecret": "<ABDM_CLIENT_SECRET>",
  "grantType": "client_credentials"
}
```

Illustrative response:

```json
{
  "accessToken": "<access-token>",
  "expiresIn": 1800,
  "tokenType": "bearer"
}
```

The session token is used as `Authorization: Bearer <accessToken>` on ABDM requests. The shared API base also adds `REQUEST-ID`, `TIMESTAMP`, and JSON content type. The session endpoint additionally uses `X-CM-ID: sbx`. Never put real secrets or tokens in source control, documentation, screenshots, or logs.

### ABHA profile tokens are not the gateway token

- `Authorization: Bearer <accessToken>`: ABDM gateway/session authorization.
- `X-token: Bearer <profile-token>`: profile/account APIs in this app.
- `T-token: Bearer <temporary-token>`: sent by the app's follow-up `/profile/login/verify/user` request.
- `T-TOKEN`: shown in the Postman enrollment/login verification examples. The app wrappers do not currently add this header to their corresponding verify/enrol requests; see [Implementation notes and contract checks](#9-implementation-notes-and-contract-checks).

## 4. Login flows and endpoints

Every endpoint below is relative to the ABHA M1 base URL unless its full URL is shown. Requests are JSON except profile/card responses, which may be images or other content.

### 4.1 Login with mobile

1. Request OTP using the registered mobile number.
2. Verify the OTP.
3. If ABDM returns multiple accounts, let the user select one.
4. Fetch and confirm that the selected ABHA number matches the fetched profile.
5. Save the profile to the ERP.

#### Request OTP

```http
POST /profile/login/request/otp
Authorization: Bearer <accessToken>
REQUEST-ID: <unique-request-id>
TIMESTAMP: <ISO-8601 timestamp>
Content-Type: application/json
```

```json
{
  "scope": ["abha-login", "mobile-verify"],
  "loginHint": "mobile",
  "loginId": "<RSA-encrypted-mobile>",
  "otpSystem": "abdm"
}
```

Illustrative response (the UI requires a `txnId`):

```json
{
  "txnId": "<otp-transaction-id>",
  "message": "OTP sent to registered mobile"
}
```

#### Verify OTP

```http
POST /profile/login/verify
Authorization: Bearer <accessToken>
REQUEST-ID: <unique-request-id>
TIMESTAMP: <ISO-8601 timestamp>
Content-Type: application/json
```

```json
{
  "scope": ["abha-login", "mobile-verify"],
  "authData": {
    "authMethods": ["otp"],
    "otp": {
      "txnId": "<otp-transaction-id>",
      "otpValue": "<RSA-encrypted-otp>"
    }
  }
}
```

Illustrative response:

```json
{
  "txnId": "<verification-transaction-id>",
  "authResult": "success",
  "message": "OTP verified successfully",
  "token": "<profile-login-token>",
  "refreshToken": "<refresh-token-if-returned>",
  "accounts": [
    {
      "ABHANumber": "91-1234-5678-9012",
      "preferredAbhaAddress": "person@example",
      "name": "Example Person",
      "status": "ACTIVE"
    }
  ]
}
```

The actual response may use `tokens.token` / `tokens.refreshToken` or `users` rather than `token` / `accounts`; the app handles both forms in parts of this flow. Values above are illustrative only.

### 4.2 Login with Aadhaar

This authenticates an **existing ABHA account** using Aadhaar OTP; it is not new ABHA registration.

`POST /profile/login/request/otp` body:

```json
{
  "scope": ["abha-login", "aadhaar-verify"],
  "loginHint": "aadhaar",
  "loginId": "<RSA-encrypted-aadhaar>",
  "otpSystem": "aadhaar"
}
```

Then call `POST /profile/login/verify` with `scope: ["abha-login", "aadhaar-verify"]` and the same OTP verification structure as above. The OTP transaction ID returned by the request step must be used. The application requests a gateway session before both operations.

### 4.3 Login with ABHA number

This authenticates an **existing ABHA account**:

`POST /profile/login/request/otp` body:

```json
{
  "scope": ["abha-login", "mobile-verify"],
  "loginHint": "abha-number",
  "loginId": "<RSA-encrypted-abha-number>",
  "otpSystem": "abdm"
}
```

Verify via `POST /profile/login/verify`, using the returned `txnId` and an RSA-encrypted OTP. The response can contain `accounts`/`users` and a temporary token. When the response has no refresh token, the app conditionally calls the user-verification endpoint below before loading the profile.

### 4.4 Login with ABHA Address

This is a two-stage lookup and authentication flow.

#### Search the address

```http
POST /phr/web/login/abha/search
```

```json
{
  "abhaAddress": "person@example"
}
```

Illustrative successful response based on fields consumed by the UI:

```json
{
  "healthIdNumber": "91-1234-5678-9012",
  "abhaAddress": "person@example",
  "authMethods": ["MOBILE_OTP", "AADHAAR_OTP"],
  "status": "ACTIVE",
  "fullName": "Example Person",
  "mobile": "98******10"
}
```

The UI uses `authMethods` to offer the supported OTP method(s); it does not request the OTP until the user chooses one.

#### Request OTP for selected method

```http
POST /phr/web/login/abha/request/otp
```

Mobile OTP:

```json
{
  "scope": ["abha-address-login", "mobile-verify"],
  "loginHint": "abha-address",
  "loginId": "<RSA-encrypted-abha-address>",
  "otpSystem": "abdm"
}
```

Aadhaar OTP:

```json
{
  "scope": ["abha-address-login", "aadhaar-verify"],
  "loginHint": "abha-address",
  "loginId": "<RSA-encrypted-abha-address>",
  "otpSystem": "aadhaar"
}
```

Expected response consumed by the app: `{ "txnId": "<otp-transaction-id>", "message": "..." }`.

#### Verify the OTP

```http
POST /phr/web/login/abha/verify
```

Mobile OTP uses scope `["abha-address-login", "mobile-verify"]`; Aadhaar OTP uses scope `["abha-address-login", "aadhaar-verify"]`.

```json
{
  "scope": ["abha-address-login", "mobile-verify"],
  "authData": {
    "authMethods": ["otp"],
    "otp": {
      "txnId": "<otp-transaction-id>",
      "otpValue": "<RSA-encrypted-otp>"
    }
  }
}
```

Illustrative response:

```json
{
  "message": "OTP verified successfully",
  "authResult": "success",
  "users": [
    {
      "abhaAddress": "person@example",
      "fullName": "Example Person",
      "abhaNumber": "91-1234-5678-9012",
      "status": "ACTIVE",
      "kycStatus": "VERIFIED"
    }
  ],
  "tokens": {
    "token": "<profile-token>",
    "expiresIn": 1800
  }
}
```

### 4.5 Conditional user verification and profile fetch

If needed after standard login, the app calls:

```http
POST /profile/login/verify/user
T-token: Bearer <temporary-login-token>
Content-Type: application/json
```

```json
{
  "ABHANumber": "91-1234-5678-9012",
  "txnId": "<verification-transaction-id>"
}
```

Illustrative response: `{ "token": "<profile-token>", "expiresIn": 1800 }`.

The app then fetches the profile:

- Standard login: `GET /profile/account`, with `X-token: Bearer <profile-token>`.
- ABHA Address login: `GET /phr/web/login/profile/abha-profile`, with `X-token: Bearer <profile-token>`.

The returned profile can contain ABHA number/address, name, date of birth, gender, mobile, address, KYC/status fields, and photo data. The app verifies the loaded ABHA number against the selected account before saving.

## 5. New ABHA registration — Aadhaar only

### Step 1: Request Aadhaar OTP

```http
POST /enrollment/request/otp
Authorization: Bearer <accessToken>
REQUEST-ID: <unique-request-id>
TIMESTAMP: <ISO-8601 timestamp>
Content-Type: application/json
```

App request:

```json
{
  "txnId": "",
  "scope": ["abha-enrol"],
  "loginHint": "aadhaar",
  "loginId": "<RSA-encrypted-aadhaar>",
  "otpSystem": "aadhaar"
}
```

The UI expects a response with an OTP `txnId` and displays the returned message. The OTP is delivered through the Aadhaar-linked mobile channel.

### Step 2: Verify Aadhaar OTP and enroll

The UI collects the Aadhaar OTP and a mobile number. It encrypts the OTP and calls:

```http
POST /enrollment/enrol/byAadhaar
Authorization: Bearer <accessToken>
REQUEST-ID: <unique-request-id>
TIMESTAMP: <ISO-8601 timestamp>
Content-Type: application/json
```

Payload produced by the current app:

```json
{
  "authData": {
    "authMethods": ["otp"],
    "otp": {
      "txnId": "<aadhaar-otp-transaction-id>",
      "otpValue": "<RSA-encrypted-otp>",
      "mobile": "98******10"
    }
  },
  "consent": {
    "code": "abha-enrollment",
    "version": "1.4"
  }
}
```

Illustrative successful response based on fields consumed by the app:

```json
{
  "message": "Account created successfully",
  "txnId": "<enrollment-transaction-id>",
  "tokens": {
    "token": "<profile-token>",
    "expiresIn": 1800,
    "refreshToken": "<refresh-token>",
    "refreshExpiresIn": 1296000
  },
  "ABHAProfile": {
    "ABHANumber": "91-1234-5678-9012",
    "preferredAbhaAddress": "person@example",
    "firstName": "Example",
    "lastName": "Person",
    "mobile": "98******10",
    "abhaStatus": "ACTIVE"
  },
  "isNew": true
}
```

The app accepts profile tokens under either `tokens.token` or `token`. If the service indicates the identity already exists, the current UI handles that as an existing-account case and loads the profile rather than assuming a new ABHA was created.

### Step 3: Verify the submitted mobile (as required by the flow)

The app sends the mobile OTP to:

```http
POST /enrollment/auth/byAbdm
```

```json
{
  "scope": ["abha-enrol", "mobile-verify"],
  "authData": {
    "authMethods": ["otp"],
    "otp": {
      "timeStamp": "2026-12-23 10:37:00",
      "txnId": "<current-enrollment-transaction-id>",
      "otpValue": "<RSA-encrypted-mobile-otp>"
    }
  }
}
```

Illustrative response:

```json
{
  "txnId": "<updated-transaction-id>",
  "authResult": "success",
  "message": "Mobile number verified",
  "accounts": [{ "ABHANumber": "91-1234-5678-9012" }]
}
```

The UI advances only when `authResult` is `success`. The source also contains an email-verification-link API helper; email is not a second registration identity.

### Step 4: Suggest and choose an ABHA Address

Get suggestions:

```http
GET /enrollment/enrol/suggestion
Transaction_Id: <current-enrollment-transaction-id>
```

Illustrative response:

```json
{
  "txnId": "<transaction-id>",
  "abhaAddressList": ["person_1990", "example.person"]
}
```

Submit the user's selected address:

```http
POST /enrollment/enrol/abha-address
Content-Type: application/json
```

```json
{
  "txnId": "<current-enrollment-transaction-id>",
  "abhaAddress": "person_1990",
  "preferred": 1
}
```

The app expects returned transaction/profile details, then requests the profile and, best-effort, QR code/card documents.

## 6. Profile, card, and ERP save APIs

| Operation | Endpoint | Request / headers | Purpose |
|---|---|---|---|
| Standard profile | `GET /profile/account` | `X-token: Bearer <profile-token>` | Fetch account profile after login/enrollment |
| ABHA Address profile | `GET /phr/web/login/profile/abha-profile` | `X-token: Bearer <profile-token>` | Fetch profile for ABHA Address login |
| Standard QR code | `GET /profile/account/qrCode` | Gateway bearer plus `X-token` | Attach QR code to ERP profile |
| Standard ABHA card | `GET /profile/account/abha-card` | Gateway bearer plus `X-token` | Attach ABHA card to ERP profile |
| ABHA Address QR code | `GET /phr/web/login/profile/abha/qr-code` | Gateway bearer plus `X-token` | Attach QR code to ERP profile |
| ABHA Address card | `GET /phr/web/login/profile/abha/phr-card` | Gateway bearer plus `X-token` | Attach card to ERP profile |
| Save ERP profile | `POST <companyLink>/msp_api.aspx/pageSave` | ERP payload below | Persist the mapped profile in ERP |

ERP save request:

```json
{
  "token": "<ERP-user-token>",
  "page": "PatientABHAProfile",
  "data": "{\"patientabhaid\":\"\",\"abhanumber\":\"91-1234-5678-9012\",\"abhaname\":\"person@example\",\"firstname\":\"Example\",\"lastname\":\"Person\",\"mobileno\":\"98******10\",\"abhastatus\":\"ACTIVE\",\"verificationstatus\":\"VERIFIED\"}"
}
```

`data` is a JSON-encoded string. The actual row includes additional profile, demographic, address, photo, KYC, QR/card, and transaction fields when returned. The ERP save success shape consumed by registration is `{ "success": 1, "message": "..." }`; login branches also contain code paths using their own save-result conditions, so verify the relevant workflow before treating the ERP write as successful.

**Identity linking boundary:** The ABDM OTP/profile operations authenticate an ABHA identity. They do not, on their own, prove that the profile has been linked to the correct existing ERP patient/UHID. The observed login save payload sets `patientabhaid` to an empty string. Confirm the ERP mapping and duplicate-prevention behavior independently before claiming patient-to-ABHA mapping is complete.

## 7. Responses and status interpretation

| Signal | Meaning in this UI | Not sufficient to claim |
|---|---|---|
| OTP request returns `txnId` | OTP transaction was accepted and can proceed to verification | OTP was verified or identity authenticated |
| Verify returns `authResult: "success"` and token | Authentication step succeeded; profile can be fetched | ERP patient mapping/save succeeded |
| Enroll returns profile/number/token | Enrollment API returned an account/profile result | Mobile verification or chosen address completed |
| Mobile auth returns `authResult: "success"` | Enrollment's mobile-verification step succeeded | Address was selected or ERP saved |
| Address selection returns successfully | Address enrollment step returned a result | ERP save succeeded |
| ERP `pageSave` returns `success: 1` | ERP reports profile row saved | A correct existing patient/UHID mapping was established |

## 8. Error handling and examples

The UI uses local validation messages and extracts a message from several possible ABDM/ERP error shapes. Upstream error response schemas vary by endpoint; the examples below are **illustrative**, not a guaranteed ABDM error contract.

### Local validation errors visible in the app

Examples include:

- `Please enter a valid Aadhaar number.`
- `Please enter a valid mobile number.`
- `Please enter a valid ABHA number.`
- `Please enter a valid ABHA Address.`
- `Please select an available OTP method.`
- `Please accept the consent.`
- `Invalid CAPTCHA.`

### Example of an upstream validation/not-found error

The ABHA search fixture in the app source uses this shape:

```json
{
  "code": "ABDM-1211",
  "message": "User not found."
}
```

### Generic examples for other failure classes

These are operational illustrations only; exact code/message fields depend on the ABDM endpoint and response:

```json
{
  "code": "<endpoint-specific-code>",
  "message": "Invalid or expired OTP"
}
```

```json
{
  "message": "Unauthorized"
}
```

| HTTP / failure class | Typical cause | UI / operator action |
|---|---|---|
| 400 | Invalid/malformed input, consent or OTP payload | Show returned message; re-check request fields and transaction |
| 401 | Expired/invalid gateway or profile token | Request a fresh session or repeat the required verification flow |
| 403 | Client/role/environment access denied | Check ABDM client setup, subscriptions, and sandbox/production pairing |
| 404 | ABHA Address/account not found | Confirm address and inform the user; do not continue to OTP |
| 409 | Duplicate or conflicting account/transaction | Treat as an existing/conflicting account only when the response supports it; fetch/confirm profile |
| 429 | Rate limited | Respect server guidance and retry only after the allowed interval |
| 5xx / network error | ABDM or connectivity failure | Preserve the failure; retry safely after checking transaction validity |
| Empty/missing `txnId` or token | Incomplete upstream response | App flow raises a user-visible error rather than proceeding |
| ERP save returns failure/empty response | ERP persistence failed | Do not report the M1 profile as saved; retry/reconcile with ERP |

Never log or display the raw Aadhaar, OTP, tokens, client secret, or full health/profile response. The app's ABHA API logger redacts sensitive fields; error and operational logging should preserve the same rule.

## 9. Implementation notes and contract checks

These are source-based findings that should be resolved or checked against the exact ABDM environment before production:

1. **Enrollment request shape differs from the checked-in Postman example.** The app's `/enrollment/enrol/byAadhaar` payload includes `authData.otp.mobile`; the Postman request example does not. Confirm the active ABDM contract and whether that field is accepted/required.
2. **Temporary token headers differ.** The Postman examples show `T-TOKEN` for enrollment and OTP verification, while the app wrappers send the transaction ID in request bodies and do not explicitly set `T-TOKEN` for those calls. Confirm this against current ABDM specifications and real sandbox traffic; do not infer success from the Postman example alone.
3. **Registration OTP request includes an empty `txnId`.** `getEnrollmentPayload("Aadhaar Number", ...)` currently creates `"txnId": ""`. Confirm whether the endpoint permits the empty property or whether it should be omitted.
4. **OTP transaction state is mutable.** Enrollment can return updated transaction IDs; the app updates the transaction used for subsequent mobile verification/address suggestion/address selection. Use the latest server-returned transaction ID, not a hard-coded or stale one.
5. **Session/certificate sequence.** The app creates an ABDM session and requests the public certificate; input/OTP encryption uses the retrieved public key. If session or certificate acquisition fails, the flow must stop rather than send unencrypted identity/OTP values.
6. **ERP persistence is separate from ABHA authentication.** `PatientABHAProfile` is saved via the existing ERP `pageSave` route. Confirm the `patientabhaid` / patient identifier mapping and uniqueness constraints in the ERP before describing this as patient linkage.
7. **ABHA Address search and login are distinct calls.** A found address only enables method selection; OTP request and verification still have to complete.
8. **Card/QR failures are non-blocking in the enrollment path.** The app displays an error if card/QR retrieval fails but continues toward ERP profile save. A missing card should not be reported as ABHA enrollment failure or as a successfully retrieved card.
9. **Examples are not captured live responses.** The checked-in Postman collection has no saved response examples for these requests. Response examples in this document are schema illustrations based on fields consumed in the app and source fixtures, not evidence of a current successful ABDM transaction.

## 10. Source references

- Endpoint names: `src/abha/redux/api/end_points.ts`
- Gateway/session headers and ABDM base URL: `src/abha/redux/api/sessionApi.ts`, `src/abha/redux/api/baseApi.ts`, `src/abha/utils/helpers.ts`
- Login request payloads: `src/abha/redux/api/loginApi.ts`
- Login OTP verification payload: `src/abha/redux/api/loginVerifyApi.ts`
- Follow-up user verification: `src/abha/redux/api/loginVerifyUserApi.ts`
- ABHA Address search/request/verify: `src/abha/redux/api/abhaSearchApi.ts`, `src/abha/redux/api/abhaAddressLoginApi.ts`, `src/abha/redux/api/abhaAddressVerifyApi.ts`
- Enrollment request/enrol/mobile/address: `src/abha/redux/api/enrollmentApi.ts`, `src/abha/redux/api/enrolByAadhaarApi.ts`, `src/abha/redux/api/authByAbdmApi.ts`, `src/abha/redux/api/enrolSuggestionApi.ts`, `src/abha/redux/api/enrolAbhaAddressApi.ts`
- Screen coordination: `src/abha/screens/Login/LoginScreen.tsx`, `src/abha/screens/Login/OtpVerificationScreen.tsx`, `src/abha/screens/Login/useLoginFlow.ts`
- ERP persistence: `src/abha/redux/api/savePageApi.ts`
- ABDM Postman reference: `abdm-v3-postman-collection/collections/ABDM-V3-M1-ABHA.postman_collection.json`
