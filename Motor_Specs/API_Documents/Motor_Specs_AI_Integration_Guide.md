# Protec Motor Third Party Partner API: Integration Guide for AI Implementation

Version 1.0. Audience: an AI coding agent (or a developer) building a partner application that sells Protec Motor Third Party (TP) policies through the Protec partner APIs on InsureMO.

Read this file first, then use the per-product API documents for exact field tables. This guide gives the flow, the rules, the code contract and the test checklist. It does not repeat every field.

---

## 1. What you are building

A client that sells TP motor policies: quote, create a proposal, verify KYC, submit with a payment mode, then read the issued policy and download the schedule.

| Product | ProductCode | InsurerProductCode | VehicleCategory (master PCAR_TECH_VehicleClass) |
|---|---|---|---|
| Private Car | PCAR | 1005 | 11 (Private Car), 12 (Quadricycle) |
| Two Wheeler | P2W | 1106 | 21 |
| Passenger Carrying Vehicle | PCV | 1202 | 41 to 46 |
| Goods Carrying Vehicle | GCV | 1204 | 31, 32, 34 |

Scope that is sold: business type Rollover (NewBusiness exists for new vehicles), MotorPolicyType TP, individual customers (`IndiCustomer`) only. Renewal is not offered.

## 2. Environments

| Environment | Base URL | Tenant |
|---|---|---|
| UAT | `https://protecuat-sandbox-protec-in.insuremo.com` | `protecuat` |
| UAT2 | `https://protecuat2-sandbox-protec-in.insuremo.com` | `protecuat2` |

Each environment has its own agent code, customer, user and float. Do not mix them. Keep every environment value in configuration, never in code.

```
TOKEN_URL = {baseUrl}/cas/get-token
API_BASE  = {baseUrl}/api/{tenant}/api-orchestration/v1/flow/partner
```

## 3. Authentication

```http
POST {baseUrl}/cas/get-token
Content-Type: application/json

{ "username": "<from secret store>", "password": "<from secret store>",
  "tenant_code": "<tenant>", "user_source_id": "platform" }
```

Response field `access_token`. Send `Authorization: Bearer <access_token>` on every partner call.

Rules for the implementation:
- Read username and password from a secret store or environment variables. Never write them, or a token, to source, logs, test fixtures or files.
- Cache the token and renew it on HTTP 401, then retry the call once.
- Mask the Authorization header and PAN in logs.

## 4. API catalogue

All calls are `POST {API_BASE}/<name>` with a JSON body.

| Step | Name | Purpose |
|---|---|---|
| 1 | `masterData` | Read code and data tables |
| 2 | `quickQuote` | Price a risk, nothing is stored |
| 3 | `create-proposal` | Store the proposal, returns `ProposalNo` |
| 4 | `KycInitiate` | Start KYC redirection for the customer |
| 5 | `kycStatus` | Read the KYC result by PAN, date of birth and name |
| 6 | `proposal` | Submit: binds the proposal and sets the payment mode |
| 7 | `payment` | Returns the payment link (PayModeCode 108) |
| 8 | `policyStatus` | Proposal and policy status, returns `PolicyNo` once issued |
| 9 | `loadPolicy` | Full issued policy |
| 10 | `policyDocument` | Policy schedule as BASE64 |

## 5. End-to-end flow

```
masterData (optional, for dropdowns)
   -> quickQuote            (as often as needed, price only)
   -> create-proposal       (returns ProposalNo)
   -> KycInitiate -> customer completes KYC -> kycStatus = Verified
   -> proposal              (Submit, status Bound or Issued)
        |- PayModeCode 108, BillingType 1 -> payment (link) -> customer pays -> policyStatus
        |- PayModeCode 120, BillingType 2 -> issued from agent float -> policyStatus
   -> policyStatus until PolicyNo is present
   -> loadPolicy -> policyDocument
```

State to keep per sale: `ProposalNo`, `PolicyNo`, customer PAN, agent code, the quote request that produced the premium.

| Payment | PayModeCode | BillingType | InstallmentType | Result |
|---|---|---|---|---|
| Online payment | 108 | 1 | 10 | Status Bound, then `payment` returns `PaymentLink`; the policy is issued after the customer pays |
| Agent float | 120 | 2 | 10 | The policy is issued at Submit from the agent float; the float must cover the premium |

## 6. Building the requests

Use the sample files in `Sample_JSONs/<PRODUCT>/` as templates and replace values. Key files:

| File | Use |
|---|---|
| `01_success_quick_quote_rollover_cpa_y_request.json` | Quick Quote with CPA |
| `02_success_quick_quote_cpa_n_request.json` | Quick Quote with CPA exemption |
| `05_success_create_proposal_rollover_cpa_y_request.json` | Create Proposal |
| `09_success_submit_online_payment_108_request.json` | Submit with online payment |
| `10_success_submit_financed_vehicle_request.json` | Submit with a financed vehicle |
| `12_success_payment_request.json`, `13_success_policy_status_request.json` | Payment and status |
| `20_...all_addons_request.json`, `21_...all_addons_request.json` | Every add-on |

### 6.1 Quick Quote skeleton (PCAR)

```json
{
  "ProductCode": "PCAR", "InsurerProductCode": "1005", "BusinessFrom": "Rollover",
  "AgentCode": "<agent>",
  "PolicyCustomerList": [{ "CustomerType": "IndiCustomer", "IsPolicyHolder": "Y", "IN_PinCode": "502102" }],
  "PolicyLobList": [{
    "MotorPolicyType": "TP", "TypeOfCoverOpted": "Annual",
    "PolicyRiskList": [{
      "Variant": "<VariantCode>", "VehicleCategory": "11",
      "TPTenure": 1, "CPATerm": 1, "CPAOwnerDriverCover": "Y",
      "TPStartDate": "<T+1>", "TPEndDate": "<start + term - 1 day>T23:59:59",
      "CPAStartDate": "<same as TPStartDate>", "CPAEndDate": "<same as TPEndDate>",
      "RTOCode": "<RTO>", "RegistrationDate": "2025-06-20", "ManufactureYearInteger": 2025,
      "VehicleUsage": "PRIVATE",
      "IsCNGLPGKitApplicable": "N", "IsExternalCNGLPGKitFitted": "N",
      "PolicyCoverageList": [
        { "ProductElementCode": "MOTORTP",
          "PolicyBenefitList": [ {"ProductElementCode": "BASICTP"},
                                 {"ProductElementCode": "IMT20", "TPPDLimit": 750000} ] },
        { "ProductElementCode": "PACOD", "SumInsured": 1500000 }
      ]
    }]
  }],
  "PrePolicyInfoList": [{ "PrePolExpDate": "<previous expiry>", "MotorPolicyType": "TP" }]
}
```

Notes:
- Quick Quote does not take engine number or chassis number. Create Proposal requires them (Chassis Number is mandatory) together with the registration number. Vehicle numbers must be new for each proposal.
- PCV adds `VehicleSubType` and permit fields; GCV adds `VehicleCategory` 31/32/34 and permit fields. Take the exact set from the product API document.
- Dates: risk start (`TPStartDate`, `CPAStartDate`, `EffectiveDate`) is T+1 for a Rollover quote; end dates are start plus term years minus one day at 23:59:59. Send `PrePolExpDate` for Rollover. Use ISO format `YYYY-MM-DD`.
- Create Proposal adds the customer block, vehicle numbers, `PolicyAgentList` details as in the sample, and `PrePolicyInfoList` with `ClaimInPreviousPolicy`.

### 6.2 Submit skeleton

Submit sends the `ProposalNo`, the customer details, consents, nominee, payment mode and the COF consent:

```json
{
  "AgentCode": "<agent>", "ProposalNo": "<from create-proposal>",
  "PolicyLobList": [{ "PolicyRiskList": [{ "IsFinancedVehicle": "N" }] }],
  "PolicyCustomerList": [{ "CustomerType": "IndiCustomer", "IsPolicyHolder": "Y",
     "IN_Salutation": "2", "FirstName": "...", "LastName": "...", "GenderCode": "M",
     "DateOfBirth": "YYYY-MM-DD", "IdNo": "<PAN>", "Email": "...", "Telephone": "...",
     "AddressLine1": "...", "IN_PinCode": "...", "IN_Occupation": "3", "IN_SourceOfIncome": "1",
     "IsPep": "N", "TermsAndConditions": "Y", "DpdaConsent": "Y", "DataSharingConsent": "Y",
     "MarketingConsent": "Y" }],
  "PolicyPaymentInfoList": [{ "PayModeCode": "108", "BillingType": "1" }],
  "CofConsentMode": "online", "CofConsentedAt": "<now, ISO with +05:30>",
  "PolicyNomineeList": [{ "NomineeName": "...", "NomineeRelationship": "F", "NomineeAge": 62, "SharePercentage": 100 }]
}
```

- Customer values at Submit must match the values held at Create Proposal and by KYC (a mismatch returns `PR-VAL-001`).
- Financed vehicle: set `IsFinancedVehicle` to `Y` inside `PolicyLobList[].PolicyRiskList[]` and add a top-level `PolicyFinancierList` (sample 10). With `N`, send no financier block.
- For float, use `PayModeCode` 120 and `BillingType` 2.

### 6.3 Covers and add-ons

| Cover or benefit | Code | Products | Fields | Rule |
|---|---|---|---|---|
| Third party liability | `MOTORTP` | all | none | Mandatory; holds the benefits below |
| Bodily injury | `BASICTP` | all | none | Mandatory inside MOTORTP |
| Property damage | `IMT20` | all | `TPPDLimit` | Mandatory when sent; value from master `PCAR_TECH_TPPDLimit` (6000 or 750000; P2W 6000 or 100000) |
| Owner-driver PA | `PACOD` | all | `SumInsured` 1500000 | Required when `CPAOwnerDriverCover` is Y. Remove it and send `CPAOwnerDriverCover` N with `CPAExemptionReason` and `CPAPolicyNumber` for an exemption |
| Additional owner-driver PA | `ADPACOD` | all | `SumInsured` 1500000 | Optional, sent with PACOD |
| Occupants PA | `PAOCC` | PCAR, P2W | `SumInsured` 100000, `NumberOfPersons` | Persons must not exceed seating capacity |
| Passenger PA | `ADPAPAS` | PCV | `SumInsured` 100000, `NumberOfPersons` | Persons must not exceed seating capacity |
| Legal liability and other IMTs | `IMT45`, `IMT34TP` | PCV, GCV | none | Optional benefit inside MOTORTP |

Send each cover once. Do not send a cover that the product does not sell (the platform does not always reject it, but the document does not allow it). The memo benefits IMT17, 28, 29, 31, 37, 38, 39 and 40 are not configured.

## 7. Master data

```json
POST {API_BASE}/masterData
{ "type": "codeTable", "name": "PayMethod" }
{ "type": "dataTable", "name": "PCAR_TECH_VariantMaster", "filter": { "MotorProductCode": "PCAR", "MakeCode": "1020" } }
```

Response has `records`. Use the values exactly as returned (case sensitive). Main tables:

| Table | Type | Used for |
|---|---|---|
| `PCAR_TECH_VariantMaster` | dataTable | `Variant` (VariantCode), make, model, fuel, cc, seating, GVW, body type. An unfiltered read returns at most 1001 rows, so always filter |
| `PCAR_TECH_VehicleClass` | dataTable | `VehicleCategory` |
| `PCAR_TECH_VehicleSubType`, `PCAR_TECH_PermitType` | dataTable | PCV, GCV |
| `PCAR_TECH_TPPDLimit`, `PCAR_TECH_CPAExemption` | dataTable | Cover options |
| `PayMethod`, `InstallmentType` | codeTable | Payment |
| `IN_Salutation`, `IN_Occupation`, `IN_SourceOfIncome`, `Gender`, `NomineeRelationship` | codeTable | Customer and nominee |
| `IN_Pincode` | codeTable | Address lookup |

Cache master data for a session. Full value lists are in section "Master tables" of each API document.

## 8. Validation rules that change your design

1. **Vehicle Info Validation Matrix.** Some make, model cluster, fuel, RTO cluster, owner serial number (OSN), cubic capacity or GVW combinations are declined. A decline returns `messages[].message` such as `ERR26: ...` at Quick Quote, and `Messages[]` (capital M) or `Code`/`Message` at Create Proposal. Treat any ERR message as a business decline: show it, do not retry.
   - Owner serial number 3 and above is declined (PCAR ERR95; other products have their own rules). At Create Proposal the text is "Owner Serial Number N is declined." with no ERR number.
   - Known gap (D-66): on PCAR, Quick Quote can price a vehicle that Create Proposal then declines with an ERR message. Always handle a decline at Create Proposal even after a successful quote.
2. **Manufacture year** must not be later than the purchase date or the first registration date.
3. **Quote to proposal consistency.** Create Proposal must use the same variant, RTO, OSN, covers and dates as the quote you showed the customer. The premium can change if they differ.
4. **KYC.** Submit requires the customer to be KYC Verified (`kycStatus` returns `KycStatus_CodeDesc` Verified).
5. **Payment link.** The link is time limited. Create it when the customer is ready to pay.
6. **Float.** A 120 Submit debits the agent float and issues a real policy. Check the float before you call it.
7. **Duplicate vehicle numbers.** Registration, engine and chassis numbers must be unique per proposal.

## 9. Response and error handling

| Where | Success signal | Failure signal |
|---|---|---|
| `quickQuote` | `IsPremiumCalcSuccess` = `Y` and `DuePremium` present | `messages[]` with `ERRn` or `Protec-PA-Validation-B4000` text |
| `create-proposal` | `ProposalNo` present and no `Messages`/`messages` | `Code` and `Message`, or `Messages[]` |
| `KycInitiate` | `result.startKycUrl` | `code`, `message`, `status` |
| `kycStatus` | `KycStatus_CodeDesc` = `Verified` | other status |
| `proposal` | `ProposalStatus_CodeDesc` Bound or Issued | `code` such as `PR-VAL-001`, `PR-NF-001` |
| `payment` | `PaymentLink` | `code`, `message` |
| `policyStatus` | `PolicyNo` present, status Issued | status Waiting For Payment until paid |
| `policyDocument` | `ContentBase64` | `PD-DOC-002` (schedule not stored yet) |

Important behaviours:
- The HTTP status is often 200 even for an error. Check the body, not only the status code.
- Error bodies use several shapes (`messages`, `Messages`, `code`/`message`). Write one parser that returns `{ok, code, message}` for all of them.
- `PD-DOC-002` after issue is normal. Retry `policyDocument` every 10 seconds for up to 3 minutes (UAT2 can take about 2 minutes).
- `E9999` ("The proposal load did not answer") is a transient platform error. Retry once after a few seconds.
- Do not log or store the BASE64 schedule unless the user asked for it. Log only the HTTP code and the size.
- Error codes are in section "Error codes" of each API document (v2.0).

## 10. Suggested architecture

```
src/
  config            # environment, tenant, agent, endpoints from env vars
  auth              # token fetch, cache, refresh on 401
  http              # one POST function, timeout 90 s, response parser
  masters           # masterData with cache
  models            # request builders per product (PCAR, P2W, PCV, GCV)
  covers            # cover list builder, add-on validation
  quote.py          # quickQuote
  proposal.py       # create-proposal, KYC, submit
  payment.py        # payment link, status polling
  policy.py         # status, load, download
  errors            # parser for all error shapes
```

Design rules:
- One request builder per product; shared code for customer, covers and dates.
- Build dates from the current date in the IST zone. Never hard-code dates.
- Make every call idempotent on your side: store `ProposalNo` before you call the next step so a retry does not create a second proposal.
- Poll `policyStatus` with a delay of 8 to 10 seconds, up to about 2 minutes, then ask the user to check later.
- Run the collection (section 12) against UAT before you ship.

## 11. Implementation checklist for the AI agent

1. Create the config and auth module. Verify a token against UAT.
2. Call `masterData` for `PayMethod` and confirm the response has `records`.
3. Implement `quickQuote` for PCAR with the sample request. Expect a `DuePremium`.
4. Add the other products by changing the product block (section 1) and the product-specific fields from the API document.
5. Implement `create-proposal` with unique vehicle numbers. Store `ProposalNo`.
6. Implement KYC initiate and status.
7. Implement Submit for 108, then `payment`. Open the link, pay, and poll `policyStatus`.
8. Implement `loadPolicy` and `policyDocument` with the retry rule.
9. Implement every add-on from section 6.3, then the exemption, CNG and financed variations.
10. Implement the error parser and map each ERR message to a user message.
11. Implement Submit with 120 only after Protec confirms the float.
12. Run the test checklist (section 12).

## 12. Testing

Use the files in this kit:

| File | What it gives you |
|---|---|
| `Collection/Motor_TP_Partner_APIs_<ENV>_All_Products_Addons_Variations.postman_collection.json` | All products, every cover case (folder A), six variations with 108 (folder B), six variations with 120 (folder C). Credentials blank |
| `Collection/Protec_Motor_TP_<ENV>.postman_environment.json` | Set username and password here |
| `Motor_Specs_Test_Cases_and_Results.xlsx` | Every executed case, request values and result |
| `Motor_Specs_Test_Data.xlsx` | Field-level tests, vehicles, RTOs and covers to build your own unit tests |
| `Motor_Specs_Test_Report_<PRODUCT>.pdf` | Results and defects seen on UAT and UAT2 |
| `Motor_Specs_Developer_Work_Items.pdf` | Known platform gaps (D-01 to D-68) |

Minimum automated tests in your project:
- Token fetch and refresh on 401.
- Quick Quote accepted for a clean vehicle and declined with an ERR message for a rule vehicle.
- Each add-on accepted alone and all together; sum insured and persons out of range handled.
- Create Proposal then Submit 108 returns a payment link; Submit with a customer value that differs returns `PR-VAL-001`.
- The error parser for the three response shapes.
- `policyDocument` retry on `PD-DOC-002`.

Use UAT first, then UAT2. Float (120) tests issue real policies in UAT, so run them only when the float is loaded.

## 13. Known platform behaviour to design around

These are open items in the developer work items. Do not rely on the platform to reject these; validate in your own client:
- A request without MOTORTP or BASICTP is accepted and priced (D-40). Always send them.
- A wrong PACOD or ADPACOD sum insured is accepted (D-41). Send 1500000.
- A cover sent twice is accepted and priced twice (D-42). Send each once.
- Persons above seating capacity are accepted for PAOCC and ADPAPAS (D-45). Check against the variant seating capacity.
- Covers that are not sold with the product, or not configured, can be accepted (D-67).
- Several field rules are not enforced on Submit, such as blank consents or a null nominee age (D-68). Validate required fields before you call.
- Consent values set to N and a future `CofConsentedAt` are accepted at Submit (D-14). Send Y and the current time.

## 14. Security and data handling

- Treat PAN, date of birth, email and phone as personal data. Mask them in logs and do not put them in test fixtures; use the placeholder customers from the kit.
- Keep credentials and tokens out of source control, logs and error messages.
- Use HTTPS only. Set a timeout on every call (90 seconds) and surface a clear message on timeout.
- Payment links contain a token; do not log them.

## 15. Where to find detail

| Need | Document |
|---|---|
| Field tables, descriptions, masters, samples, error codes | `Motor_Specs_API_Document_<PRODUCT>` (Word, PDF, HTML) |
| The short list of APIs and fields to send | `Motor_Specs_APIs_and_Fields_Required_<PRODUCT>` |
| Fields the platform defaults or derives | `Motor_Specs_Defaulted_Derived_Fields_<PRODUCT>` |
| Test evidence | `Motor_Specs_Test_Report_<PRODUCT>` |
| Platform gaps | `Motor_Specs_Developer_Work_Items` |
