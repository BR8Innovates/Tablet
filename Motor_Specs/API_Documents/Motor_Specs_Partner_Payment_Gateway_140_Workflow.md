# Partner Payment Gateway (PayModeCode 140): Workflow, Request Mapping and Core Team Note

Version 1.0 (proposal for review). Not built and not tested. Items marked **to confirm** need agreement with the core team before build.

## 1. Purpose

Some partners collect the premium on their own payment gateway. This document describes a new partner API, **Partner Payment Gateway**, with PayModeCode **140**. The partner sends the proposal number and the transaction details of a payment it has already collected. Protec records the payment against the proposal and issues the policy.

**Note to the core team.** We plan to reuse the existing payment callback API, `Easybcp_OnlinePayCallback`, to record the payment. The partner API will build the callback request from the partner request, passing the transaction number, the PayModeCode (`140`) and the PaymentMethodId, which is the Partner PG ID issued by Protec. Section 6 maps every parameter. Section 10 lists what we need from the core team.

| | 108 Online payment | 120 Agent float | **140 Partner gateway (new)** |
|---|---|---|---|
| Who collects the money | Protec gateway, customer pays the link | Agent float | Partner gateway |
| Payment link from Protec | Yes (`payment` API) | No | No |
| Payment recorded by | Protec gateway callback | Submit | **Partner API, through the same callback API** |
| Policy issued | After the customer pays | At Submit | After the partner sends the transaction details |

## 2. Scope

- Products: PCAR, P2W, PCV, GCV. Business type Rollover and NewBusiness. Individual customers.
- One payment per proposal, for the full `DuePremium`. Part payments are out of scope.
- The partner sends only a successful payment.
- Refunds and failed settlements are handled outside this API.

## 3. Workflow

```
Partner                      Partner Payment API (new)                 Core: Easybcp_OnlinePayCallback
  |  quickQuote                         |                                          |
  |  create-proposal -> ProposalNo      |                                          |
  |  KYC (Verified)                     |                                          |
  |  proposal (Submit, PayModeCode 140) |   status Bound, no payment link          |
  |  customer pays on partner gateway   |                                          |
  |-- partnerPayment ------------------>|                                          |
  |   ProposalNo + PolicyPaymentInfoList|  1 validate request                      |
  |                                     |  2 load proposal (premium, customer,     |
  |                                     |    branch), check status and KYC         |
  |                                     |  3 check Amount = DuePremium             |
  |                                     |  4 check TransactionNo not used          |
  |                                     |  5 build callback request  ------------->|  record payment (TransactionNo,
  |                                     |                                          |  PayModeCode, PaymentMethodId),
  |                                     |<-------------------- result -------------|  issue the policy
  |<-- response (PolicyNo, status) -----|                                          |
  |  policyStatus -> loadPolicy -> policyDocument                                  |
```

| # | Step | API | Result |
|---|---|---|---|
| 1 | Quote | `quickQuote` | `DuePremium` |
| 2 | Create proposal | `create-proposal` | `ProposalNo` |
| 3 | KYC | `KycInitiate`, `kycStatus` | Verified |
| 4 | Submit with PayModeCode 140 | `proposal` | Status Bound |
| 5 | Customer pays on the partner gateway | partner system | Gateway transaction number |
| 6 | Report the payment | **`partnerPayment`** (new) | Payment recorded, policy issued |
| 7 | Read the policy | `policyStatus`, `loadPolicy`, `policyDocument` | `PolicyNo`, policy, schedule |

Submit stays a separate call before `partnerPayment` (**to confirm**). Submit changes only the payment mode:

```json
"PolicyPaymentInfoList": [ { "PayModeCode": "140", "BillingType": "1", "InstallmentType": "10" } ]
```

## 4. Partner request

`POST {baseUrl}/api/{tenant}/api-orchestration/v1/flow/partner/partnerPayment`

The API name is **to confirm**.

```json
{
  "AgentCode": "IA000017",
  "ProposalNo": "PQ-1005-26-00058725",
  "PolicyPaymentInfoList": [
    {
      "PayModeCode": "140",
      "BillingType": "1",
      "InstallmentType": "10",
      "Amount": 3149.00,
      "TransactionNo": "PGTXN20261224000123",
      "TransactionDate": "2026-12-24T10:15:30+05:30",
      "TransactionStatus": "SUCCESS",
      "PaymentMethodId": "PG0001"
    }
  ]
}
```

| RootBlock | Field | Type | M/C/O | Rule |
|---|---|---|---|---|
| (root) | `AgentCode` | String | M | Agent that owns the proposal |
| (root) | `ProposalNo` | String | M | From `create-proposal`. The proposal is Bound with PayModeCode 140 |
| `PolicyPaymentInfoList[]` | `PayModeCode` | String | M | `140` |
| `PolicyPaymentInfoList[]` | `BillingType` | String | M | `1` (**to confirm**; 108 uses `1`, 120 uses `2`) |
| `PolicyPaymentInfoList[]` | `InstallmentType` | String | M | `10` |
| `PolicyPaymentInfoList[]` | `Amount` | Number | M | Amount collected in rupees. Equals the proposal `DuePremium` to 2 decimals |
| `PolicyPaymentInfoList[]` | `TransactionNo` | String | M | Partner gateway transaction number. Unique for each payment |
| `PolicyPaymentInfoList[]` | `TransactionDate` | DateTime | M | When the customer paid, ISO format with offset. Not in the future, not before the proposal date |
| `PolicyPaymentInfoList[]` | `TransactionStatus` | String | M | `SUCCESS`. Send only a successful payment |
| `PolicyPaymentInfoList[]` | `PaymentMethodId` | String | M | Partner PG ID issued by Protec for the partner gateway. Value from the master of partner gateways (master name **to confirm**) and linked to the agent |

Changes from the first draft: `PaymentGatewayName` is now `PaymentMethodId` and carries the Partner PG ID, and `PayAmount` is now `Amount`.

## 5. Partner response

Success:

```json
{
  "ProposalNo": "PQ-1005-26-00058725",
  "PolicyNo": "PP-1005-26-00011644-00",
  "ProposalStatus_CodeDesc": "Issued",
  "PayModeCode": "140",
  "TransactionNo": "PGTXN20261224000123",
  "PaymentMethodId": "PG0001",
  "PaymentStatus": "Received"
}
```

Policy issue can take a few seconds after the payment is recorded, as with 120. If `PolicyNo` is not in the response, the partner reads it from `policyStatus`. Failure has the same shape as the other partner APIs: `code`, `message`, `status`, `traceId`.

## 6. Mapping to the core callback API

The partner API calls the core callback after its own validation. The partner never calls the callback directly.

`POST {gateway}/{tenant}/api-orchestration/v1/flow/Easybcp_OnlinePayCallback`

Example on the development environment: `https://codev-in-gw.insuremo.com/proteccodev/api-orchestration/v1/flow/Easybcp_OnlinePayCallback`

### 6.1 Callback request built by the partner API

```json
{
  "PaymentResult": "SUCCESS",
  "IdType": "NEW_BUSINESS",
  "ReferenceId": "PAYREF-PQ-1005-26-00058725",
  "idValue": "PQ-1005-26-00058725",
  "request": {
    "idType": "NEW_BUSINESS",
    "idValue": "PQ-1005-26-00058725",
    "premium": { "amountMinor": 314900, "currency": "INR" },
    "customer": { "customerId": "PI-26-00000049", "name": "A**** N****" },
    "meta": { "branch": "90000" }
  },
  "PaymentInfo": {
    "PaymentDate": "2026-12-24T10:15:30",
    "Amount": 3149,
    "TransactionNo": "PGTXN20261224000123",
    "PayModeCode": "140",
    "PaymentMethodId": "PG0001"
  }
}
```

`TransactionNo`, `PayModeCode` and `PaymentMethodId` inside `PaymentInfo` are the new parameters. The rest follows the callback format in use today.

### 6.2 Parameter mapping

| Callback parameter | Source | Rule |
|---|---|---|
| `PaymentResult` | Partner `TransactionStatus` | `SUCCESS` only. Any other value is rejected before the call |
| `IdType` | Constant | `NEW_BUSINESS` |
| `ReferenceId` | `ProposalNo` | `PAYREF-` followed by the proposal number, as in the current callback (**to confirm**) |
| `idValue` | Partner `ProposalNo` | Proposal number |
| `request.idType` | Constant | `NEW_BUSINESS` |
| `request.idValue` | Partner `ProposalNo` | Same as `idValue` |
| `request.premium.amountMinor` | Partner `Amount` | Amount in paise: `Amount` x 100, rounded to a whole number. `3149.00` gives `314900` |
| `request.premium.currency` | Constant | `INR` |
| `request.customer.customerId` | Proposal | Customer (party) code of the policy holder, read from the proposal |
| `request.customer.name` | Proposal | Policy holder name, masked as in the current callback, read from the proposal |
| `request.meta.branch` | Proposal | Branch (organisation code) of the agent, read from the proposal |
| `PaymentInfo.PaymentDate` | Partner `TransactionDate` | Converted to Indian time, format `yyyy-MM-ddTHH:mm:ss` |
| `PaymentInfo.Amount` | Partner `Amount` | Amount in rupees, as sent |
| `PaymentInfo.TransactionNo` | Partner `TransactionNo` | **New.** Stored with the payment as the gateway transaction number |
| `PaymentInfo.PayModeCode` | Partner `PayModeCode` | **New.** `140` |
| `PaymentInfo.PaymentMethodId` | Partner `PaymentMethodId` | **New.** Partner PG ID |

Partner fields not passed to the callback: `AgentCode` (used to check the proposal agent), `BillingType` and `InstallmentType` (checked against the proposal payment mode).

### 6.3 Callback result to partner response

| Callback outcome | Partner response |
|---|---|
| Payment recorded and policy issued | Success response with `PolicyNo` and status Issued |
| Payment recorded, policy not issued yet | Success response with status Bound and no `PolicyNo`. The partner reads `policyStatus` |
| Callback rejects the payment | Failure response with the callback code and message (codes **to confirm**) |
| No answer from the callback | `E9999` style temporary error. The partner calls `policyStatus` before it retries |

## 7. Validations in the partner API

Error codes are **to confirm**.

| # | Check | If it fails |
|---|---|---|
| 1 | Token valid and the agent matches the proposal agent | 401 or agent mismatch |
| 2 | `ProposalNo` exists | `PR-NF-001` No proposal found |
| 3 | Proposal is Bound with PayModeCode 140 | Wrong payment mode or status |
| 4 | KYC is Verified | KYC not verified |
| 5 | `PayModeCode` is `140` and matches Submit | Mismatch |
| 6 | `Amount` equals `DuePremium` | Amount mismatch |
| 7 | `TransactionNo` is not used on another payment | Duplicate transaction |
| 8 | `TransactionStatus` is `SUCCESS` | Rejected, no policy |
| 9 | `TransactionDate` is valid | Invalid date |
| 10 | `PaymentMethodId` exists and is allowed for the agent | Invalid or not allowed payment method |
| 11 | Proposal is not already issued | Repeat reply (section 8) |

## 8. Idempotency and reconciliation

- Same `TransactionNo` and same `ProposalNo` sent again: return the earlier result. Do not call the callback again and do not issue twice.
- Same `TransactionNo` on a different proposal: reject as a duplicate.
- A different `TransactionNo` on an issued proposal: reject as already paid.
- A timeout does not mean the payment failed. The partner calls `policyStatus` before it retries.
- Protec keeps `TransactionNo`, `PayModeCode`, `PaymentMethodId`, amount and date on the payment so the partner and finance can reconcile by Partner PG ID.

## 9. Process note

**Partner**
1. Quote, create the proposal and complete KYC.
2. Submit with PayModeCode 140.
3. Collect the exact `DuePremium` from the customer on the partner gateway.
4. After the gateway confirms success, send `partnerPayment` with the transaction number, the date, the `Amount` and the `PaymentMethodId` (Partner PG ID).
5. Read the policy with `policyStatus`, then `loadPolicy` and `policyDocument`.
6. If the call times out, call `policyStatus` first. Resend `partnerPayment` only if the proposal is not issued.

**Protec**
1. Create the partner gateway master with one Partner PG ID per gateway and link it to the agent. Enable PayModeCode 140 for the agent.
2. Agree how the premium is settled with the partner (remittance timing and reconciliation file). This is a finance decision.
3. Monitor duplicate and mismatch rejections.

## 10. Requests to the core team

| # | Request | Why |
|---|---|---|
| 1 | Confirm that `Easybcp_OnlinePayCallback` can take `PaymentInfo.TransactionNo`, `PaymentInfo.PayModeCode` and `PaymentInfo.PaymentMethodId`, and say where each is stored on the payment | The partner API passes them on each call |
| 2 | Accept PayModeCode `140` as a valid pay mode for the proposal and the callback | The current callback is used for 108 |
| 3 | Define the Partner PG ID master (`PaymentMethodId`) and how it links to an agent | Used for the check in section 7, rule 10, and for reconciliation |
| 4 | Make the callback idempotent on `ReferenceId` or `TransactionNo` and return the earlier result for a repeat | Section 8 |
| 5 | Confirm the issue behaviour after the callback: policy issued in the call or a few seconds later | Section 6.3 |
| 6 | Confirm whether `ReferenceId` should be `PAYREF-<ProposalNo>` or based on `TransactionNo` | A transaction based value allows more than one attempt for a proposal |
| 7 | Confirm the callback response codes for amount mismatch, unknown proposal, wrong status and duplicate | Partner error messages |
| 8 | Confirm that the callback can be called by the orchestration layer only, and not from outside | The partner never calls it directly |
| 9 | Tell us if the finance posting (collection, GL) differs for 140 from 108 | Settlement with the partner |

## 11. Changes needed when approved

- API document: add the API to the workflow, the request and response tables, samples and error codes. Add PayModeCode 140 to the PayMethod master and the payment rules (only 108 and 120 are offered today).
- Postman collection: add a 140 variation to each product folder.
- Test cases: positive path, amount mismatch, duplicate `TransactionNo`, failed status, unknown proposal, already issued proposal, wrong agent, invalid `PaymentMethodId`, and a retry after a timeout.

## 12. Open questions

1. Does Submit stay a separate call before `partnerPayment`?
2. API name, and the master name for the Partner PG ID.
3. `BillingType` for 140.
4. Exact amount match, or a tolerance?
5. How long after Submit can the partner send the payment before the proposal expires?
6. How is the money settled between Protec and the partner?
7. Is a callback to the partner needed when the policy is issued?
