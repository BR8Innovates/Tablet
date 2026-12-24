# Partner Payment Gateway (PayModeCode 140): Workflow, Request Structure and Process Note

Version 0.1 (proposal). Not built and not tested. Items marked **to confirm** need agreement with the platform team before build.

## 1. Purpose

A partner collects the premium on its own payment gateway. The partner then tells Protec that the money is collected and sends the transaction details. Protec records the payment against the proposal and issues the policy. Protec does not create a payment link and does not debit the agent float.

| | 108 Online payment | 120 Agent float | **140 Partner gateway (new)** |
|---|---|---|---|
| Who collects the money | Protec gateway, customer pays the link | Agent float | Partner gateway |
| Protec returns a link | Yes (`payment` API) | No | No |
| Transaction details | Held by Protec | Not needed | **Sent by the partner** |
| Policy issued | After the customer pays | At Submit | After the partner sends the transaction details |

## 2. Workflow

```
quickQuote -> create-proposal (ProposalNo) -> KYC (Verified)
   -> proposal (Submit) with PayModeCode 140          (status Bound, no payment link)
   -> Partner collects DuePremium on its own gateway
   -> NEW API: partnerPayment  (ProposalNo + PolicyPaymentInfoList with transaction details)
        Protec checks the proposal, KYC, amount and transaction, records the payment, issues the policy
   -> policyStatus (PolicyNo) -> loadPolicy -> policyDocument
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

Submit and the new API are separate calls (option A). Whether Submit stays separate is **to confirm**.

## 3. Request structure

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
      "PayAmount": 3149.00,
      "TransactionNo": "PGTXN20261224000123",
      "TransactionDate": "2026-12-24T10:15:30+05:30",
      "TransactionStatus": "SUCCESS",
      "PaymentGatewayName": "PartnerPay"
    }
  ]
}
```

| RootBlock | Field | Type | M/C/O | Rule |
|---|---|---|---|---|
| (root) | `AgentCode` | String | M | Agent that owns the proposal |
| (root) | `ProposalNo` | String | M | From `create-proposal`; the proposal is Bound with PayModeCode 140 |
| `PolicyPaymentInfoList[]` | `PayModeCode` | String | M | `140` |
| `PolicyPaymentInfoList[]` | `BillingType` | String | M | `1` (**to confirm**; 108 uses `1`, 120 uses `2`) |
| `PolicyPaymentInfoList[]` | `InstallmentType` | String | M | `10` |
| `PolicyPaymentInfoList[]` | `PayAmount` | Number | M | Equals the proposal `DuePremium` to 2 decimals |
| `PolicyPaymentInfoList[]` | `TransactionNo` | String | M | Partner gateway transaction number. Unique for each payment |
| `PolicyPaymentInfoList[]` | `TransactionDate` | DateTime | M | When the customer paid, ISO format with offset. Not in the future, not before the proposal date |
| `PolicyPaymentInfoList[]` | `TransactionStatus` | String | M | `SUCCESS`. Send only a successful payment |
| `PolicyPaymentInfoList[]` | `PaymentGatewayName` | String | M | Name of the partner gateway |

Field names in the transaction block are proposals and **to confirm** against the platform payment model.

At Submit, only the payment mode changes:

```json
"PolicyPaymentInfoList": [ { "PayModeCode": "140", "BillingType": "1", "InstallmentType": "10" } ]
```

## 4. Response

Success:

```json
{
  "ProposalNo": "PQ-1005-26-00058725",
  "PolicyNo": "PP-1005-26-00011644-00",
  "ProposalStatus_CodeDesc": "Issued",
  "PayModeCode": "140",
  "TransactionNo": "PGTXN20261224000123",
  "PaymentStatus": "Received"
}
```

Issue can take a few seconds after the payment is recorded. If `PolicyNo` is not in the response, read it from `policyStatus`.

Failure has the same shape as the other APIs: `code`, `message`, `status`, `traceId`.

## 5. Validations

Error codes are **to confirm**.

| # | Check | If it fails |
|---|---|---|
| 1 | Token valid, agent matches the proposal agent | 401 or agent mismatch |
| 2 | `ProposalNo` exists | `PR-NF-001` No proposal found |
| 3 | Proposal is Bound with PayModeCode 140 | Wrong payment mode or status |
| 4 | KYC is Verified | KYC not verified |
| 5 | `PayModeCode` is `140` and matches Submit | Mismatch |
| 6 | `PayAmount` equals `DuePremium` | Amount mismatch |
| 7 | `TransactionNo` not used on any other proposal | Duplicate transaction |
| 8 | `TransactionStatus` is `SUCCESS` | Rejected, no policy |
| 9 | `TransactionDate` valid | Invalid date |
| 10 | Proposal not already issued | Repeat reply (section 6) |
| 11 | The agent is enabled for PayModeCode 140 | Payment mode not allowed |

## 6. Idempotency and reconciliation

- Same `TransactionNo` and same `ProposalNo` sent again: return the earlier result. Do not issue twice.
- Same `TransactionNo` on a different proposal: reject as a duplicate.
- A different `TransactionNo` on an issued proposal: reject as already paid.
- A timeout does not mean the payment failed. The partner calls `policyStatus` before it retries.
- Protec keeps `TransactionNo`, amount and date on the policy so the partner can reconcile.

## 7. Process note

**Partner**
1. Quote, create the proposal and complete KYC.
2. Submit with PayModeCode 140.
3. Collect the exact `DuePremium` from the customer on the partner gateway.
4. After the gateway confirms success, send `partnerPayment` with the transaction details. Never send it for a failed or pending payment.
5. Read the policy with `policyStatus`, then `loadPolicy` and `policyDocument`.
6. If the call times out, call `policyStatus` first. Resend `partnerPayment` only if the proposal is not issued.
7. Refunds and failed settlements are handled between the partner and the customer, and reported to Protec through the usual servicing process.

**Protec**
1. Enable PayModeCode 140 for the partner agent.
2. Agree how the premium is settled with the partner (remittance timing and reconciliation). This is a finance decision, not an API behaviour.
3. Monitor duplicate and mismatch rejections.

## 8. Changes needed when approved

- API document: add the API to the workflow, the request and response tables, samples and error codes. Add PayModeCode 140 to the PayMethod master and the payment rules (only 108 and 120 are offered today).
- Postman collection: add a 140 variation to each product folder.
- Test cases: positive path, amount mismatch, duplicate `TransactionNo`, failed status, unknown proposal, already-issued proposal, wrong agent and retry after a timeout.

## 9. Questions to settle before build

1. Does Submit stay a separate call before `partnerPayment`?
2. API name and the field names for the transaction details.
3. `BillingType` for 140.
4. Exact amount match, or a tolerance?
5. Can the partner send a failed or pending status, or only a successful one?
6. How long after Submit can the partner send the payment before the proposal expires?
7. How is the money settled between Protec and the partner?
8. Is a callback needed when the policy is issued?
