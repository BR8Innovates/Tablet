# Protec Motor TP Partner APIs — Bug Report

| Item | Detail |
|----------|------------------------------------------|
| Environment | InsureMO Codev, `https://codev-in-gw.insuremo.com`, tenant `proteccodev` (X-Mo-Env `in_codev`) |
| Product | PCAR 1005 (Motor TP) |
| Date tested | 12-12-2026, 10:06–10:11 UTC (15:36–15:41 IST) |
| Agent / Org | PTY00000000000006 (active, has float balance) / 90000 |
| Customers | New: Test Customer (placeholder PAN ABCDE1234F). Existing: CUS26000041 "Protec ERY EndToEnd" (PAN PROTE8248E, KYC status Failed) |
| Trace ID | Response header `X-Mo-Trace-Id` |
| Reference | Protec Motor TP Partner API Specs v2.0 Final (rev 1) |

## Summary

| ID | Severity | API | Bug | Blocks |
|------|---------|-----------|------------------------------|--------------|
| BUG-01 | High | Submit Proposal (agent float 120) | Response shows status 6 Waiting For Payment and no PolicyNo; the policy is actually issued about 1–2 seconds later | Partner gets no policy number from Submit |
| BUG-02 | Critical | Payment API | Requote fails: Reason category is not a RequoteReason code: PaymentRequote | Whole Protec PG (108) flow: no payment link |
| BUG-03 | Critical | Submit Proposal (COF) | COF fields are written straight to the Policy and fail: CofConsentedAt not defined in data dictionary | COF consent, therefore issuance with COF |
| BUG-04 | High | Submit Proposal (KYC) | KYC check only applies to existing parties. A new customer with no KYC record is issued; an existing customer with KYC Failed is blocked | Compliance: policies issued without KYC |
| BUG-05 | Medium | Submit, KYC Status, Policy Status, Policy Download | Deployed flows still return custom codes with HTTP 200 (PR-ISS-001, PR-VAL-001, KS-NF-001, PS-VAL-001, PD-DOC-001/002) instead of Protec-PLATFORM-COMMON-B0001 with HTTP 400 | Spec v2.0 error handling |
| BUG-06 | Low | Policy Download | Right after issuance returns PD-DOC-002 "schedule is not stored yet"; works on retry | Download immediately after issuance |
| BUG-07 | High | KYC Status | Success response: codes instead of display values, TempData (masking keys) returned, AddressLine2/3 missing | KYC Status response spec |
| BUG-08 | Medium | Submit Proposal, Load Policy | Success response loses MOTORTP SumInsured and PremiumLocalExchangeRate; Load Policy has no IsInstallment | Submit / Load Policy response spec |
| BUG-09 | Low | Quick Quote, Policy Status, Payment API | Success response: Quick Quote misses 3 fields; Policy Status still returns PolicyStatus; Payment (issued) omits DuePremium and PolicyCustomerList | Response specs |

## BUG-01 — Submit (agent float) returns status 6 instead of Issued

**Expected (spec 03):** with PayMode 120, Submit runs to Issuance. The response has ProposalStatus 3 Issued and PolicyNo.

**Actual:** Submit returns ProposalStatus 6 Waiting For Payment with no PolicyNo and no error. Policy Status called 2 seconds later shows 3 Issued with a PolicyNo. Either issuance completes after the response is built, or the response is built from the policy loaded before issuance.

| Step | Proposal | Time (UTC) | Trace ID | Result |
|---|---|---|---|---|
| Submit Proposal | PQ-1005-26-00048544 | 10:07:00 | `5b1a992de24f5169d53952542a0ca77d` | 6 Waiting For Payment, no PolicyNo |
| Policy Status | PQ-1005-26-00048544 | 10:07:02 | `6e568e1a4cf57a3c105fdc3a41dd1478` | 3 Issued, PP-1005-26-00023558-00 |

Same behaviour on PQ-1005-26-00048532 (PP-1005-26-00023571-00), PQ-1005-26-00048525 (PP-1005-26-00023569-00) and PQ-1005-26-00048520 (PP-1005-26-00023570-00, agent PTY00000000000042).

**Fix:** after Issue (and SendPrepayment), wait for the issue to complete and reload the policy before building the response. Return ProposalStatus 3, ProposalStatus_CodeDesc Issued and PolicyNo.

## BUG-02 — Payment API: PaymentRequote is not a RequoteReason code

**Expected (spec 07):** for a Bound (2) or Waiting For Payment (6) proposal, the flow runs Requote, Validate, Save, Bind and SendPrepayment, then returns the payment link from `/proteccodev/1.0/payment-links`.

**Actual:** the first step, Requote, fails. The response is `Protec-PLATFORM-COMMON-B0001`, HTTP 200 (spec says 400), message "The policy could not be issued." and Messages "Reason category is not a RequoteReason code: PaymentRequote". The proposal stays Bound.

| Proposal | Status before | Time (UTC) | Trace ID |
|---|---|---|---|
| PQ-1005-26-00048533 | 2 Bound | 10:06:22 | `0b8506fe35a936f7199b7e28b8864de7` |
| PQ-1005-26-00048533 | 2 Bound | 10:07:27 | `dcf28c93df676ab1d493cefa4f01b114` |
| PQ-1005-26-00048546 | 2 Bound | 10:09:05 | `221d0462a1f25b4ab08a3c1e8666ed5b` |

**Fix:**

- Add `PaymentRequote` to the RequoteReason code table, or have the flow use a reason code that already exists.
- The message "The policy could not be issued." is wrong for the Payment API. Return the failing step's message.

## BUG-03 — COF fields not handled; CofConsentedAt not in data dictionary

**Expected (spec 03, COF):**

1. Submit receives consentMode and consentedAt (mandatory) plus customerIp, customerUserAgent and partnerReference (optional).
2. After Load Policy, the flow calls the Protec COF API with those values.
3. It maps the COF response to policy-level fields: cofRequestId→CofRequestId, consentedAt→CofConsentTime, consentGiven→CofConsent (true/false = Y/N).
4. CofConsent must be Y for issuance.

**Actual:** the request's COF fields are copied straight onto the Policy and the save fails. The flow returns PR-VAL-001 and passes the raw backend body through:

`Protec-PA-COMMON-B0003 Parse Failed: Property:CofConsentedAt not defined in data dictionary, model:Policy, path /v1/save`

| Proposal | Pay mode | Time (UTC) | Trace ID |
|---|---|---|---|
| PQ-1005-26-00048545 | 108 | 10:07:25 | `9d94de5aa21396182017f1ef3e531deb` |

Earlier test (PQ-1005-26-00048483): CofRequestId exists in the Policy DD, but CofConsent and CofConsentTime do not (same Protec-PA-COMMON-B0003).

**Fix:**

- Add CofConsent and CofConsentTime to the Policy-level DD.
- Do not copy request COF fields onto the Policy. Call the COF API and save only the mapped response fields.
- Return `Protec-PLATFORM-COMMON-B0001` with a clear message instead of the raw backend body.

## BUG-04 — KYC check skipped for new customers

**Observed:**

- **New customer, no KYC record:** KYC Status returns KS-NF-001 (trace `7610848c0f5f305fd3d5184338145809`). Agent float Submit still issues the policy: PQ-1005-26-00048544, trace `5b1a992de24f5169d53952542a0ca77d`.
- **Existing customer CUS26000041, KYC Failed:** agent float Submit is blocked with PR-ISS-001 "Customer CUS26000041 has not completed KYC verification (current KYC status: Failed). The customer must be KYC-verified before prepayment/issue." This was PQ-1005-26-00048534 at 10:08:31, trace `07e7d64f08c7834dde9e5667f160c4e0`.

**Expected:** the same KYC rule applies to every customer. A customer with no KYC record should not be issued either. Protec to confirm the rule.

## BUG-05 — Custom error codes still returned (spec v2.0)

**Expected (spec v2.0 Final):** no custom codes. Business errors return `Protec-PLATFORM-COMMON-B0001` with HTTP 400; system errors return `Protec-PLATFORM-COMMON-E9999` with HTTP 500.

**Actual:** custom codes with HTTP 200.

| API | Code returned | Message | Time (UTC) | Trace ID |
|---|---|---|---|---|
| Submit Proposal | PR-ISS-001 | Customer CUS26000041 has not completed KYC verification… | 10:08:31 | `07e7d64f08c7834dde9e5667f160c4e0` |
| Submit Proposal | PR-VAL-001 | Response Code: 400 Response Body: {…} | 10:07:25 | `9d94de5aa21396182017f1ef3e531deb` |
| KYC Status | KS-NF-001 | No party matches the PAN, date of birth and name. | 10:10:49 | `7610848c0f5f305fd3d5184338145809` |
| Policy Status | PS-VAL-001 | AgentCode is mandatory | 10:10:49 | `b0329eaa4b8ea1f9bfbef51962e4524b` |
| Policy Download | PD-DOC-001 | The policy schedule is available only after the policy is issued. | 10:08:49 | `a07eab24c7de404063c568276fc2e035` |
| Payment API | Protec-PLATFORM-COMMON-B0001, but HTTP 200 | Reason category is not a RequoteReason code… | 10:09:05 | `221d0462a1f25b4ab08a3c1e8666ed5b` |

**Fix:** map these to `Protec-PLATFORM-COMMON-B0001` with HTTP 400, keeping the same messages, as listed in each v2.0 spec's Error section.

## BUG-06 — Policy Download straight after issuance

PQ-1005-26-00048532 (PP-1005-26-00023571-00): the first download right after issuance returned PD-DOC-002 "The policy is issued but the schedule is not stored yet. Retry after some seconds." The retry about 20 seconds later returned the PDF (438 KB). No trace ID was captured for the first call.

The later retest on PQ-1005-26-00048544 returned the PDF 20 seconds after issuance (trace `71580b2b7300ff62b5c138d14875dd0a`).

**Fix:** either generate the schedule as part of issuance, or keep the retry message but return it as `Protec-PLATFORM-COMMON-B0001` (see BUG-05).

## Success responses against v2.0 Final

Only 3 of 10 success responses fully meet the v2.0 Final response field lists: KYC Redirection, Policy Download and (one extra field apart) Create Proposal. Each was compared field by field against the spec's Response Field Definitions.

| API (success case) | Trace ID | Met | Gaps against v2.0 Final |
|----------------|------------------|-------|--------------------------------------|
| Quick Quote | `0ec1363e28bcfaec2d10a0bc806b6027` | Partly | Missing ExpiryDate, PremiumCurrencyCode, PremiumLocalExchangeRate (BUG-09) |
| Create Proposal | `896249b81afb4accf404bed035e93f56` | Yes | Extra PolicyCustomerList[].IN_State_CodeDesc only |
| KYC Redirection | `56fd5953163e8a1157702525f7280476` | Yes | None |
| KYC Status | `63ee150ba7b3d95bdea58d953f67e373` | No | KycStatus, PartyStatus, PartyType return codes 3, 1, 1 (spec: Failed, Valid, Individual). TempData returned at party and contact level (spec: must not be returned). AddressLine2, AddressLine3 missing. Extra KycStatus/PartyStatus/PartyType/IN_Area/IN_City/IN_State _CodeDesc (BUG-07) |
| Submit Proposal, agent float 120 | `5b1a992de24f5169d53952542a0ca77d` | No | No PolicyNo, IssueDate, PolicyStatus (BUG-01). No CofRequestId, CofConsent, CofConsentTime (BUG-03). MOTORTP SumInsured and PremiumLocalExchangeRate missing (BUG-08). Extra IN_State_CodeDesc, payment _CodeDesc fields and InstallmentPeriodCount |
| Submit Proposal, Protec PG 108 | `38d97dfcc53acb87464088f91322f37c` | Partly | Status 2 Bound correct. No COF fields (BUG-03). MOTORTP SumInsured and PremiumLocalExchangeRate missing (BUG-08). Same extras as 120 |
| Policy Status, issued | `9b34da3cbf17c81b3124c50e0f36f0cb` | Partly | PolicyNo, ProposalStatus 3 / Issued correct. PolicyStatus and PolicyStatus_CodeDesc still returned (spec removes them). Extra OrgCode_CodeDesc (BUG-09) |
| Policy Status, Bound | `21e1fd3ae2cd37d6413a17016739717f` | Partly | Same as issued case |
| Load Policy, issued | `2b82d212ae726b0dbae5f3f7f89d0fb8` | Partly | PolicyNo, IssueDate correct. PolicyPaymentInfoList[].IsInstallment missing; MOTORTP SumInsured and PremiumLocalExchangeRate missing (BUG-08). Extra PolicyStatus, PolicyStatus_CodeDesc, _CodeDesc fields |
| Payment API, issued path | `dfca8f8353d2a73b35e60dc65cf1d3fe` | Partly | PolicyNo, ProposalNo, ProposalStatus 3 / Issued filled, rest empty, as required. DuePremium and PolicyCustomerList absent instead of empty (BUG-09) |
| Policy Download, issued | `71580b2b7300ff62b5c138d14875dd0a` | Yes | None |

Create Proposal returns MOTORTP SumInsured 9999999999 and PremiumLocalExchangeRate 1, so Submit and Load Policy drop them in their own trim. The Payment API link path has no success case yet (BUG-02).

**Decision needed:** most extra fields are `_CodeDesc` descriptions (IN_State, PayModeCode, BillingType, InstallmentType, OrgCode, PolicyStatus). On 12-12-2026 only ProposalStatus_CodeDesc was accepted. Either accept _CodeDesc for every code field, or remove them as the field lists say.

## What works

| API | Proposal | Trace ID | Result |
|---|---|---|---|
| Quick Quote | — | `0ec1363e28bcfaec2d10a0bc806b6027` | Premium 2913 |
| Create Proposal (existing customer) | PQ-1005-26-00048534 | `896249b81afb4accf404bed035e93f56` | 1 Quote |
| KYC Redirection | PQ-1005-26-00048534 | `56fd5953163e8a1157702525f7280476` | KYC link returned |
| KYC Status (existing customer) | — | `63ee150ba7b3d95bdea58d953f67e373` | CUS26000041 found, KYC Failed |
| Submit, Protec PG 108 | PQ-1005-26-00048546 | `38d97dfcc53acb87464088f91322f37c` | 2 Bound |
| Load Policy | PQ-1005-26-00048546 | `6310975bf8ff75d093efb8b0cff6bcc9` | Bound proposal loaded |
| Policy Status (issued) | PQ-1005-26-00048544 | `9b34da3cbf17c81b3124c50e0f36f0cb` | 3 Issued |
| Policy Download (issued) | PQ-1005-26-00048544 | `71580b2b7300ff62b5c138d14875dd0a` | PDF returned |

## Needed from Protec / InsureMO for retest

- A KYC-verified existing customer on Codev. CUS26000041 has KYC Failed, so agent float issuance with an existing customer cannot be tested.
- The request format for `/proteccodev/1.0/payment-links` (Jagan), to verify the step after BUG-02 is fixed.

## Test data created on Codev

| Proposal | Pay mode | Final state |
|---|---|---|
| PQ-1005-26-00048532, 48544 | 120 | Issued: PP-1005-26-00023571-00, PP-1005-26-00023558-00 |
| PQ-1005-26-00048534 | 120 | 6 Waiting For Payment (KYC block) |
| PQ-1005-26-00048533, 48546 | 108 | 2 Bound (Payment API blocked) |
| PQ-1005-26-00048545 | 108 | 1 Quote (COF save failed) |

The Postman collection *Protec Motor TP Partner APIs - Codev (verified 12-12-2026)* has every request above. Each saved example carries its trace ID.
