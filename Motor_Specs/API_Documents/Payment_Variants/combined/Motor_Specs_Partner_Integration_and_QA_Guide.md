# Protec Motor Third Party Partner APIs: Partner Integration, AI Agent and QA Guide (Combined)

Version 1.0

For partner teams that integrate with Protec to sell Motor Third Party (TP) policies: developers, QA engineers, product owners, support teams, and anyone using an AI coding assistant or AI agent to build or test the integration.

This guide is the starting point. The per-product API documents hold the exact field tables, master values and error codes. Where this guide and an API document differ, the API document wins.

---

## 1. Contents

1. What you can sell
2. Before you start: what Protec gives you
3. How the APIs work together
4. Quick start in 10 minutes
5. Building the integration
6. Using an AI coding assistant or AI agent
7. QA guide: test plan and acceptance checks
8. Troubleshooting
9. Frequently asked questions
10. Go-live checklist
11. Support and escalation
12. Glossary

---

## 2. What you can sell

| Product | ProductCode | InsurerProductCode | Vehicle category codes |
|---|---|---|---|
| Private Car | PCAR | 1005 | 11, 12 |
| Two Wheeler | P2W | 1106 | 21 |
| Passenger Carrying Vehicle | PCV | 1202 | 41 to 46 |
| Goods Carrying Vehicle | GCV | 1204 | 31, 32, 34 |

- Third Party (TP) cover, with a Compulsory Personal Accident (CPA) cover for the owner-driver. You can also offer the optional add-ons listed in each API document.
- Rollover business. Individual customers only.
- Every Quick Quote, Create Proposal and Submit request must carry `ChannelType` with the value `PAPI` (As per master ChannelType).
- Payment: online payment on the Protec Payment Gateway through a payment link (PayModeCode 108), agent float (PayModeCode 120) or payment collected on your own gateway, the Partner Payment Gateway (PayModeCode 140).

## 3. Before you start: what Protec gives you

Ask your Protec contact for each environment you will use:

| Item | Note |
|---|---|
| Base URL and tenant | For example `https://<host>` and `<tenant>` |
| API user name and password | Keep them in a secret store. Never put them in code, tickets or chat |
| IMD details | Provide your IMD details to Protec. Protec adds them in core so you can test, and then issues your agent code |
| Agent code | Sent in the `AgentCode` field of each request |
| Agent float | Ask for it to be loaded before you test float |
| Partner PG ID | The id of your payment gateway, agreed with Protec. You send it as `PaymentMethodId` in Partner Payment |
| Test customer details | Use the customer Protec shares for testing. Do not use real customer data in a test environment |

You will also receive this kit:

| File | Use |
|---|---|
| `Motor_Specs_API_Document_<PRODUCT>` (Word, PDF, HTML) | Full API reference per product |
| `Sample_JSONs/<PRODUCT>/` | Request and response samples for every API and add-on |
| `Collection/` | Postman collection with all products, add-ons and variations, and an environment file |
| `Motor_Specs_Test_Data.xlsx` | Vehicles, RTOs, covers, customers and field-level test cases you can reuse |

## 4. How the APIs work together

All calls are `POST {baseUrl}/api/{tenant}/api-orchestration/v1/flow/partner/<name>` with a JSON body, after you get a token.

| Step | API | What it does |
|---|---|---|
| 0 | `POST {baseUrl}/cas/get-token` | Returns `access_token` |
| 1 | `masterData` | Reads code and data tables (variants, vehicle classes, payment methods and more) |
| 2 | `quickQuote` | Calculates a premium. Nothing is saved |
| 3 | `create-proposal` | Saves the proposal and returns `ProposalNo` |
| 4 | `KycInitiate` | KYC Way 1: starts KYC by redirection and returns a URL |
| 5 | `kycStatus` | Returns the KYC result after the redirection |
| 5a | KYC Via Document Upload | KYC Way 2: a form-data request (multipart) with the PAN or the Form 97 file and the Proof of Address front and back; the response carries the KYC status, so `kycStatus` is optional |
| 6 | `proposal` | Submits the proposal and sets the payment mode |
| 7 | `payment` | Returns a payment link and its ReferenceId (PayModeCode 108) |
| 8 | `paymentstatus` | Returns the state of the payment link for a ReferenceId |
| 9 | `partnerPGPayment` | Reports the payment collected on your gateway (PayModeCode 140) |
| 10 | `policyStatus` | Returns the proposal and policy status and `PolicyNo` |
| 11 | `loadPolicy` | Returns the issued policy |
| 12 | `policyDocument` | Returns the policy schedule as BASE64 |

```
quickQuote -> create-proposal -> KYC (redirection + kycStatus, or document upload) -> proposal (Submit)
                                         |-- 108 online: payment link -> (paymentstatus) -> customer pays -> policyStatus
                                         |-- 120 float: policy issued at Submit -> policyStatus
                                         |-- 140 partner gateway: customer pays on your gateway -> partnerPGPayment -> policyStatus
policyStatus (until PolicyNo) -> loadPolicy -> policyDocument
```

| Payment mode | PayModeCode | BillingType | InstallmentType |
|---|---|---|---|
| Online payment | 108 | 1 | 10 |
| Agent float | 120 | 2 | 10 |
| Partner Payment Gateway | 140 | 1 | 10 |

## 5. Quick start in 10 minutes

1. Import the collection from `Collection/` and the matching environment file into Postman.
2. In the environment, enter your user name and password (they are blank in the file).
3. Run `00 Get Token`. The token is stored for the other requests.
4. Open a product folder, then folder `B` (Protec Payment Gateway), `C` (agent float) or `D` (Partner Payment Gateway), then `B1`, `C1` or `D1`, and run the requests in order. Folder B ends with the Payment link, folder C with Submit (agent float), and folder D with Partner Payment.
5. For B, open the payment link and pay on the test gateway. For C and D the policy is issued within a minute. Then run Policy Status, Load Policy and Policy Download.

The collection uses fixed test values for one agent and one customer. Before each new run, change the engine number and the chassis number in the Create Proposal request, and the dates. Keep the registration number from the request: the platform checks it against the vehicle class (for example a two wheeler number for P2W), so a made-up registration number is rejected with a vehicle class mismatch.

## 6. Building the integration

### 6.1 Authentication

```http
POST {baseUrl}/cas/get-token
{ "username": "...", "password": "...", "tenant_code": "<tenant>", "user_source_id": "platform" }
```

Use `Authorization: Bearer <access_token>` on every API call. Refresh the token when you get HTTP 401, then retry once.

### 6.2 Request rules that matter

- **Dates:** `YYYY-MM-DD`. The end date is the start plus the term in years, minus one day, at 23:59:59. The start date depends on the previous policy (`PrePolExpDate`):

  | Previous policy | TPStartDate, CPAStartDate and EffectiveDate |
  |---|---|
  | Expired (expiry date is before today) | Current date + the days in the product rule: P2W 2 days, PCAR, PCV and GCV 3 days |
  | Live (expiry date is today or later) | Previous policy expiry date + 1 day |

- **Variant:** `Variant` is the `VariantCode` from the variant master, filtered by product and make.
- **Vehicle numbers:** registration, engine and chassis numbers are required at Create Proposal. Send a new engine number and a new chassis number for each proposal. The registration number must be a real number for the vehicle class (a two wheeler number for P2W, a car number for PCAR and so on): the platform checks it against the vehicle and rejects a mismatch with a vehicle class message. Quick Quote does not take engine and chassis numbers.
- **Masters:** send codes exactly as returned by `masterData` (case sensitive).
- **Quote, then proposal:** use the same variant, RTO, owner serial number, covers and dates at Create Proposal as in the quote the customer saw.
- **Customer details at Submit** must match the details given at Create Proposal and verified at KYC.
- **KYC** must be Verified before Submit.

### 6.3 Covers and add-ons

| Code | Meaning | Products | Fields |
|---|---|---|---|
| `MOTORTP` | Third party liability. Mandatory, holds the benefits below | all | none |
| `BASICTP` | Bodily injury. Mandatory inside MOTORTP | all | none |
| `IMT20` | Third party property damage | all | `TPPDLimit` from the master `PCAR_TECH_TPPDLimit` |
| `PACOD` | Personal accident for the owner-driver. Required when `CPAOwnerDriverCover` is `Y` | all | `SumInsured` 1500000 |
| `ADPACOD` | Additional PA for the owner-driver | all | `SumInsured` 1500000 |
| `PAOCC` | PA for occupants | PCAR, P2W | `SumInsured` 100000, `NumberOfPersons` |
| `ADPAPAS` | PA for passengers | PCV | `SumInsured` 100000, `NumberOfPersons` |
| `IMT45`, `IMT34TP` | Optional benefits | PCV, GCV | none |

- Send each cover once, and always send MOTORTP with BASICTP.
- `NumberOfPersons` must not exceed the seating capacity of the vehicle.
- If the owner-driver already has a personal accident policy, send `CPAOwnerDriverCover` `N` with `CPAExemptionReason` and `CPAPolicyNumber`, and do not send PACOD.
- Ready-made requests for every add-on are in the API document and in `Sample_JSONs/<PRODUCT>/20_*` and `21_*`.

### 6.4 Variations to support

| Variation | What changes |
|---|---|
| CPA exemption | `CPAOwnerDriverCover` `N`, exemption reason and policy number, no PACOD |
| CNG or LPG kit | `IsCNGLPGKitApplicable` and `IsExternalCNGLPGKitFitted` |
| Financed vehicle | `IsFinancedVehicle` `Y` in the risk at Submit and a `PolicyFinancierList` block |
| Cover options | IMT20 limit, ADPACOD, PAOCC or ADPAPAS, IMT45, IMT34TP |
| Online payment | PayModeCode 108, BillingType 1 |
| Agent float | PayModeCode 120, BillingType 2 |
| Partner Payment Gateway | PayModeCode 140, BillingType 1, then Partner Payment |

### 6.5 Handling responses

- The HTTP status is often 200 even when the request failed. Check the response body.
- Failure bodies come in a few shapes: `messages[]` (Quick Quote), `Messages[]` or `Code` and `Message` (Create Proposal), and `code`, `message`, `status` (other APIs). Write one function that turns all of them into `{ok, code, message}`.
- A message starting `ERRn:` is a business decline of the vehicle or risk. Show the message to the user. Do not retry the same request.
- `PD-DOC-002` on Policy Download means the schedule is not stored yet. Retry every 10 seconds, up to 3 minutes.
- `E9999` ("The proposal load did not answer") is temporary. Retry once after a few seconds.
- Use a timeout of 90 seconds on every call.
- Do not log or store the BASE64 schedule unless you need it. Log the HTTP code and size.

### 6.6 Security and data handling

- Keep credentials and tokens out of source control, logs and error messages.
- Mask PAN, date of birth, email and phone in logs.
- Payment links contain a token. Do not log them.
- Use HTTPS only.
- Use test customers in test environments. Never load real customer data into a test environment.

## 7. Using an AI coding assistant or AI agent

You can use an AI assistant to write the client, to generate tests, or to run the flows. Follow these rules.

### 7.1 What to give the assistant

Give it these files and nothing else sensitive:
1. This guide.
2. `Motor_Specs_AI_Integration_Guide.md` (implementation guide, if you received it).
3. The API document and `Sample_JSONs` for the product you are building.

Never paste your password, a token, a payment link or real customer data into an AI tool. Give it placeholders and read the real values from environment variables in your own code.

### 7.2 Prompt to start a build

Copy and adapt:

```
You are building a client for the Protec Motor TP partner APIs.
Use only the attached guide, API document and Sample_JSONs.
Rules:
- Read base URL, tenant, user, password and agent code from environment variables. Do not hard-code or print them.
- Every call is POST {baseUrl}/api/{tenant}/api-orchestration/v1/flow/partner/<name> with a Bearer token from {baseUrl}/cas/get-token.
- Parse every response body, not just the HTTP status. Return {ok, code, message} for all failure shapes.
- Build dates from the current date in IST. Do not hard-code dates.
- Use a new engine number and a new chassis number for every Create Proposal, and a registration number that matches the vehicle class.
- Retry policyDocument on PD-DOC-002 every 10 seconds up to 3 minutes.
- Never log tokens, passwords, PAN, payment links or the BASE64 schedule.
Task: implement <quote | proposal | submit | policy retrieval> for product <PCAR|P2W|PCV|GCV>, with unit tests that use mocked responses built from Sample_JSONs.
```

### 7.3 Prompt to generate QA tests

```
From the attached API document and Sample_JSONs, generate test cases for <product>.
For each API list: mandatory field missing, wrong master value, wrong format, boundary values, and each add-on alone and together.
Output a table: ID, API, scenario, request change, expected result (Accepted or Rejected with the field named).
Do not invent fields or codes that are not in the document. Mark anything you are unsure about as "to confirm with Protec".
```

### 7.4 Rules for AI agents that call the APIs

- Run against the test environment only, until your QA sign-off and Protec go-live approval.
- Do not run float (PayModeCode 120) flows in a loop. Each one issues a real policy and debits the agent float.
- Add a hard limit on the number of proposals per run and stop on the first unexpected error.
- Keep a log of each call with the request name, HTTP status, result code and `ProposalNo`. Mask personal data.
- A human must approve any change to the payment mode, the agent code or the environment.
- Check what the agent produced against the API document. AI output can invent fields, codes or flows. Treat every generated request as a draft until it passes QA.

### 7.5 Reviewing AI-written code

Check each item:
- [ ] No hard-coded secrets, dates, engine numbers or chassis numbers.
- [ ] Token refresh on 401.
- [ ] Response parsing covers every failure shape.
- [ ] Retry only for `PD-DOC-002` and `E9999`, never for an `ERRn` decline.
- [ ] Covers sent once, MOTORTP with BASICTP always present.
- [ ] Customer details at Submit equal the details at Create Proposal.
- [ ] Masked logs.

## 8. QA guide

### 8.1 Test levels

| Level | What to test | How |
|---|---|---|
| Unit | Request builders, date logic, error parser | Mocked responses from `Sample_JSONs` |
| API | Each API alone against the test environment | Collection folder A (covers and add-ons) and your own cases |
| Flow | Quote to policy download | Collection folders B (Protec Payment Gateway), C (agent float) and D (Partner Payment Gateway), B1 to B6 in each |
| Float | Policy issued from agent float | Collection folder C, only when float is loaded |
| UI or channel | Your screens, messages and error handling | Manual and automated |

### 8.2 Minimum test plan per product

| # | Area | Cases |
|---|---|---|
| 1 | Authentication | Valid login, wrong password, expired token |
| 2 | Quick Quote | Accepted with CPA; accepted with CPA exemption; mandatory field missing; wrong variant; wrong RTO |
| 3 | Vehicle rules | A normal vehicle accepted; a vehicle in a decline rule gets an `ERRn` message; owner serial number above the limit is declined |
| 4 | Covers | Each add-on alone; all add-ons together; no PACOD with CPA exemption; wrong sum insured; number of persons above seating capacity; a cover sent twice |
| 5 | Create Proposal | Valid; previous policy details missing; claim in previous policy missing; engine or chassis number reused; registration number that does not match the vehicle class |
| 6 | KYC | Initiate returns a URL; status Verified; status not verified blocks Submit |
| 7 | Submit | Valid with 108, 120 and 140; valid with a financed vehicle; email missing; customer details different from the proposal; consents missing |
| 8 | Payment | Link returned; payment completed gives an issued policy; link not paid leaves status Waiting For Payment |
| 9 | Partner Payment | Accepted with the exact DuePremium; amount different from the DuePremium rejected; TransactionStatus other than SUCCESS rejected; PaymentMethodId, TransactionNo or TransactionDate missing rejected; the same TransactionNo again returns the same result; the policy is issued within a minute |
| 10 | Policy | Policy Status shows `PolicyNo` after payment; Load Policy returns the policy; Policy Download returns the schedule; retry on `PD-DOC-002` |
| 11 | Float | Policy issued at Submit; insufficient float gives a clear error |
| 12 | Variations | CNG kit, financed vehicle, CPA exemption, cover options, all add-ons |
| 13 | Resilience | Timeout handling, token refresh, retry on `E9999`, no duplicate proposal after a retry |

### 8.3 Data to use

`Motor_Specs_Test_Data.xlsx` has these sheets for QA:
- `Vehicle_Data_<PRODUCT>`: vehicles to accept and vehicles that fall in a decline rule.
- `Vehicle_Rules_<PRODUCT>` and `RTO_Data`: the decline rules and RTO details.
- `Cover_Tests_<PRODUCT>`: add-on cases with the covers to send.
- `Field_Tests_<PRODUCT>`: field-level tests (missing, wrong master value, format, length, boundary) for each API.
- `Customer_Data`, `Date_Data`, `Payment_Data`, `Master_Values`: reusable values.

Some field tests depend on other values or on a previous call and need a person to set them up. These are marked in the sheet.

### 8.4 Expected-result conventions

| Result | What to check |
|---|---|
| Accepted | HTTP 200 and the success signal in the table below |
| Rejected | The body has a message that names the field or the `ERRn` code. A bare HTTP 200 with no premium or no `ProposalNo` is also a rejection |

| API | Success signal |
|---|---|
| quickQuote | `IsPremiumCalcSuccess` is `Y` and `DuePremium` is present |
| create-proposal | `ProposalNo` is present and there is no `Messages` array |
| kycStatus | `KycStatus_CodeDesc` is `Verified` |
| proposal | `ProposalStatus_CodeDesc` is `Bound`, `Waiting For Payment` or `Issued` |
| payment | `PaymentLink` is present |
| partnerPGPayment | `PaymentStatus` is `Received` and `TransactionNo` is the one you sent |
| policyStatus | `PolicyNo` is present and the status is Issued |
| policyDocument | `ContentBase64` is present |

### 8.5 Defect reporting

When you report an issue to Protec, include:
- Environment, product and API name
- Time of the call (with time zone) and the `traceId` from the response if there is one
- The request (with credentials, PAN and personal data masked) and the full response
- What you expected and what you saw
- Whether it repeats

### 8.6 Exit criteria for QA sign-off

- Every API passes its happy path for each product you sell.
- Every add-on you offer is tested alone and in combination.
- Declined vehicles show the Protec message to the user.
- Online payment flow ends with a downloaded schedule for each product.
- Float flow ends with a downloaded schedule for each product, tested when your float is loaded.
- Partner Payment flow ends with a downloaded schedule for each product.
- Error handling tests pass: timeout, expired token, `PD-DOC-002`, `E9999`.
- No secrets or personal data in logs.

## 9. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| 401 or "token" error | Token expired or wrong tenant | Get a new token; check the tenant code |
| HTTP 200 but no `DuePremium` | Validation or vehicle decline | Read `messages[]`; the text names the field or `ERRn` rule |
| `ERRn: ...` message | The vehicle, RTO or owner serial number is not accepted by a rule | Show the message; try another variant or RTO if it is a data issue. Do not retry the same request |
| Create Proposal declines a vehicle that Quick Quote priced | A rule applies at proposal that the quote did not apply | Handle the decline at Create Proposal; tell Protec the variant, RTO and owner serial number |
| "Field Chassis Number is mandatory" | Engine or chassis number missing at Create Proposal | Send registration, engine and chassis numbers |
| "Manufacture Year cannot be later than Purchase Date" | Year and dates are inconsistent | Make the manufacture year no later than the purchase and registration dates |
| `PR-VAL-001` at Submit | Customer details differ from the proposal or KYC | Send the same customer details that you gave at Create Proposal |
| `No proposal found for the given number` | Wrong or expired `ProposalNo`, or wrong environment | Check the number and the environment |
| `PD-DOC-002` | Schedule is still being stored | Retry every 10 seconds for up to 3 minutes |
| `E9999` "proposal load did not answer" | Temporary platform error | Retry once after a few seconds |
| Payment link opens but the status stays Waiting For Payment | The payment is not completed or is still being processed | Complete the payment, wait a minute, call Policy Status again |
| Partner Payment accepted but the status stays Waiting For Payment | The policy is still being issued | Wait a minute, call Policy Status again |
| Partner Payment returns "Premium mismatch" | `Amount` is different from the `DuePremium` of Submit | Send the `DuePremium` returned by Submit, exactly |
| Partner Payment returns "TransactionStatus must be SUCCESS." | The transaction failed or is pending on your gateway | Call Partner Payment only for a successful payment |
| Float Submit rejected | Not enough float or wrong agent | Ask Protec to check the float and agent code |
| Duplicate vehicle error | Registration, engine or chassis number already used | Use new numbers |

## 10. Frequently asked questions

**Which environment should I test on?** Use the test environment Protec gives you. Do not test with real customers or real payments.

**Can I call Create Proposal without Quick Quote?** Yes, but quote first so the customer sees the premium that the proposal will use. Use the same inputs for both.

**Is the quote premium guaranteed at Create Proposal?** Only if the inputs are identical. A change in variant, RTO, owner serial number, covers or dates can change the premium.

**Why was a vehicle declined?** A vehicle validation rule matched. The message names the rule number (`ERRn`). Protec can tell you which attribute triggered it when you share the variant, RTO and owner serial number.

**What if the customer's KYC is not verified?** Do not submit. Restart KYC with `KycInitiate` and check `kycStatus` again.

**How long is a payment link valid?** It is time limited. Create it when the customer is ready to pay, and create a new one if it has expired.

**What do I send as `PaymentMethodId`?** The id of your payment gateway (Partner PG ID) as agreed with Protec.

**How do I find the policy number after payment?** Call `policyStatus` with the `ProposalNo`. The `PolicyNo` is returned once the policy is issued, usually within a minute.

**The schedule download says it is not stored yet.** This is normal for a short time after issue. Retry as described in section 6.5.

**Can I send more than one add-on?** Yes. Send each cover once. See section 6.3.

**What do I do if the owner-driver already has a personal accident policy?** Use the CPA exemption: `CPAOwnerDriverCover` `N` with the reason and the policy number.

**Can I use an AI agent to run the flows?** Yes in the test environment, with the limits in section 7.4. Never give an AI tool your credentials or real customer data.

**Can I save the policy schedule?** Yes in your own secure storage, in line with your data-protection policy. Do not write it to logs.

**How do I report a problem?** Use section 8.5 and send it to your Protec contact.

## 11. Go-live checklist

Business and compliance
- [ ] Customer consents shown and recorded: terms, data sharing and marketing consent as in the API document
- [ ] Customer confirmation (COF) consent is captured and its time sent in `CofConsentedAt`
- [ ] Nominee details collected
- [ ] The decline and error messages are clear to customers

Technical
- [ ] QA exit criteria in section 8.6 are met for every product you sell
- [ ] Production base URL, tenant, user and agent code configured through secrets
- [ ] Token refresh, timeouts and retries implemented
- [ ] Logs masked and checked for secrets and personal data
- [ ] Monitoring and alerts for failed calls and for `E9999` or timeouts
- [ ] A way to look up `ProposalNo` and `PolicyNo` for support
- [ ] Float balance monitoring if you use PayModeCode 120

Protec
- [ ] Protec has reviewed a sample of your requests
- [ ] Production credentials, agent codes and float are issued by Protec
- [ ] First production sale is done with Protec on call

## 12. Support and escalation

| Need | Who |
|---|---|
| Credentials, agent code, float | Your Protec relationship manager |
| API behaviour and errors | Your Protec technical contact. Send the details in section 8.5 |
| Business rules (cover, vehicle, premium) | Your Protec product contact |
| Production incident | Your Protec escalation contact, with the `traceId` and time of the call |

Add the names and contact details your Protec contact gives you here before you share this guide with your team.

## 13. Glossary

| Term | Meaning |
|---|---|
| TP | Third Party insurance (liability to others) |
| CPA | Compulsory Personal Accident cover for the owner-driver |
| PACOD, ADPACOD, PAOCC, ADPAPAS | Personal accident covers (owner-driver, additional owner-driver, occupants, passengers) |
| IMT | Insurance Market Template endorsement (for example IMT20 property damage limit) |
| RTO | Regional Transport Office code of the vehicle registration |
| OSN | Owner serial number (how many owners the vehicle has had) |
| Variant | A vehicle make, model and variant in the Protec variant master |
| KYC | Know Your Customer verification |
| COF | Customer confirmation of the proposal details |
| ProposalNo | Number returned by Create Proposal |
| PolicyNo | Number of the issued policy |
| Float | The agent balance that pays for the policy when PayModeCode is 120 |
| ERRn | A vehicle or risk decline rule message |
