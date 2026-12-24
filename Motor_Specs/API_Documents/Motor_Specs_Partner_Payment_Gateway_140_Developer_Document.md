# Partner Payment Gateway (PayModeCode 140): Developer Document

Version 1.0 (for build). Items marked **to confirm** need agreement with the core team before they are coded. Nothing here has been built or tested.

## 1. Objective

Build the Partner Payment Gateway partner API (PayModeCode **140**). It follows the same process as the payment gateway flow for PayModeCode 108, with one change:

| | 108 Online payment (today) | 140 Partner gateway (build) |
|---|---|---|
| Who collects the premium | Protec payment gateway | Partner payment gateway |
| Who calls `Easybcp_OnlinePayCallback` | Protec payment gateway, after the customer pays | **The partner API**, with the details the partner received from its own gateway |
| Payment link from Protec | Yes | No |
| Result | Payment recorded, policy issued | The same |

The partner collects the premium on its own gateway, then sends the proposal number and the transaction details to the new partner API. The partner API validates them and submits them to the existing callback API. The callback records the payment and issues the policy exactly as it does for 108.

## 2. Scope

- Products: PCAR, P2W, PCV and GCV. Business type Rollover. Individual customers.
- One successful payment for the full `DuePremium` of a Bound proposal.
- Out of scope: part payments, refunds, failed or pending payments, a callback to the partner when the policy is issued (open question).

## 3. Components

| Component | Role | Change |
|---|---|---|
| Partner API `partnerPayment` | Receives the partner request, validates it, builds and submits the callback request, returns the result | **New** (name to confirm) |
| `proposal` (Submit Proposal) | Binds the proposal with PayModeCode 140 | Accept `140` |
| `Easybcp_OnlinePayCallback` | Records the payment and issues the policy | Accept `TransactionNo`, `PayModeCode` and `PaymentMethodId` in `PaymentInfo` |
| Partner PG master | One Partner PG ID per partner gateway, linked to the agent | **New** (master name to confirm) |
| PayMethod master | Payment modes offered to partners | Add `140` |
| Payment store (core) | Holds the payment | Store the three new values |

## 4. Process flow

```
Partner                    partnerPayment (new)                    Easybcp_OnlinePayCallback (core)
  | quickQuote, create-proposal, KYC            |                                  |
  | proposal (Submit, PayModeCode 140) -------->|  (Submit API, status Bound)      |
  | customer pays on partner gateway            |                                  |
  |-- partnerPayment ------------------------->|                                  |
  |   ProposalNo + PolicyPaymentInfoList        | 1 authenticate, read agent       |
  |                                             | 2 validate request fields        |
  |                                             | 3 load proposal                  |
  |                                             | 4 check status, KYC, pay mode    |
  |                                             | 5 check Amount = DuePremium      |
  |                                             | 6 check TransactionNo, PG ID     |
  |                                             | 7 build callback request         |
  |                                             | 8 submit ------------------------>| record payment
  |                                             |                                  | issue policy
  |                                             |<----------------- result --------|
  |<-- response (PolicyNo, status) -------------| 9 map result, log                |
  | policyStatus -> loadPolicy -> policyDocument                                   |
```

## 5. Partner request

`POST {baseUrl}/api/{tenant}/api-orchestration/v1/flow/partner/partnerPayment`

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
| (root) | `AgentCode` | String | M | Agent that owns the proposal. Must equal the proposal agent |
| (root) | `ProposalNo` | String | M | From `create-proposal`. The proposal is Bound with PayModeCode 140 |
| `PolicyPaymentInfoList[]` | `PayModeCode` | String | M | `140` |
| `PolicyPaymentInfoList[]` | `BillingType` | String | M | `1` (to confirm) |
| `PolicyPaymentInfoList[]` | `InstallmentType` | String | M | `10` |
| `PolicyPaymentInfoList[]` | `Amount` | Number | M | Rupees, 2 decimals. Equals the proposal `DuePremium` |
| `PolicyPaymentInfoList[]` | `TransactionNo` | String | M | Partner gateway transaction number. Unique for each payment |
| `PolicyPaymentInfoList[]` | `TransactionDate` | DateTime | M | When the customer paid. ISO format with offset. Not in the future, not before the proposal date |
| `PolicyPaymentInfoList[]` | `TransactionStatus` | String | M | `SUCCESS` |
| `PolicyPaymentInfoList[]` | `PaymentMethodId` | String | M | Partner PG ID issued by Protec. Must exist in the Partner PG master and be linked to the agent |

`PolicyPaymentInfoList` holds one element. More than one element is rejected.

## 6. Partner response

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

Failure keeps the shape of the other partner APIs: `code`, `message`, `status`, `traceId`.

## 7. Callback request built by the partner API

`POST {gateway}/{tenant}/api-orchestration/v1/flow/Easybcp_OnlinePayCallback`

The call is made by the orchestration layer only. The partner never calls the callback.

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

`IdType` and `idType` carry the value `NEW_BUSINESS` because that is the callback's own value for a new policy transaction. It is not related to the partner `BusinessFrom` field, which is Rollover.

| Callback parameter | Source | Rule |
|---|---|---|
| `PaymentResult` | `TransactionStatus` | `SUCCESS` only |
| `IdType`, `request.idType` | Constant | `NEW_BUSINESS` |
| `ReferenceId` | `ProposalNo` | `PAYREF-` + proposal number (to confirm) |
| `idValue`, `request.idValue` | `ProposalNo` | As received |
| `request.premium.amountMinor` | `Amount` | `Amount` x 100, rounded to a whole number |
| `request.premium.currency` | Constant | `INR` |
| `request.customer.customerId` | Proposal | Customer code of the policy holder |
| `request.customer.name` | Proposal | Policy holder name, masked as in the current callback |
| `request.meta.branch` | Proposal | Branch (OrgCode) of the agent |
| `PaymentInfo.PaymentDate` | `TransactionDate` | Indian time, format `yyyy-MM-ddTHH:mm:ss` |
| `PaymentInfo.Amount` | `Amount` | Rupees, as received |
| `PaymentInfo.TransactionNo` | `TransactionNo` | **New** |
| `PaymentInfo.PayModeCode` | `PayModeCode` | **New**, `140` |
| `PaymentInfo.PaymentMethodId` | `PaymentMethodId` | **New**, Partner PG ID |

Not passed to the callback: `AgentCode`, `BillingType` and `InstallmentType`. They are used for the checks in section 8.

## 8. Build steps for `partnerPayment`

| # | Step | Detail | On failure |
|---|---|---|---|
| 1 | Authenticate | Valid token. Resolve the agent from the token | 401 |
| 2 | Validate the request | All fields in section 5 are present and typed. One element in `PolicyPaymentInfoList`. `PayModeCode` is `140`. `TransactionStatus` is `SUCCESS`. `Amount` has at most 2 decimals. `TransactionDate` parses and is not in the future | `PR-VAL-001` style message naming the field |
| 3 | Load the proposal | Read by `ProposalNo`: status, agent, pay mode, `DuePremium`, policy holder, KYC status, branch | `PR-NF-001` No proposal found |
| 4 | Check ownership and state | `AgentCode` equals the proposal agent. Status is Bound. Pay mode on the proposal is `140`. KYC is Verified | Agent mismatch, wrong status, wrong pay mode, KYC not verified |
| 5 | Check the amount | `Amount` equals `DuePremium` to 2 decimals | Amount mismatch |
| 6 | Check the partner gateway | `PaymentMethodId` exists in the Partner PG master and is linked to the agent | Invalid or not allowed payment method |
| 7 | Check the transaction | See the idempotency rules in section 9 | Duplicate transaction, or the earlier result |
| 8 | Build the callback request | Section 7 | |
| 9 | Submit the callback | Call `Easybcp_OnlinePayCallback`. Timeout set by configuration (to confirm). No automatic retry | Temporary error, see section 10 |
| 10 | Map the result | Section 10 | |
| 11 | Log and return | Write the audit record. Return the partner response | |

Error codes and messages are **to confirm** with the core team. Use the existing codes where they exist.

## 9. Idempotency

Store the transaction before the callback is submitted, keyed on `TransactionNo` and `ProposalNo`, with a status: Received, Submitted, Recorded, Failed.

| Case | Action |
|---|---|
| New `TransactionNo`, proposal Bound | Process |
| Same `TransactionNo` and same `ProposalNo`, status Recorded | Return the earlier result. Do not call the callback |
| Same `TransactionNo` and same `ProposalNo`, status Submitted | Read the proposal status. If Issued, treat as Recorded and return the result. If not, return a temporary error and ask the partner to call `policyStatus` |
| Same `TransactionNo`, different `ProposalNo` | Reject as a duplicate |
| Different `TransactionNo`, proposal already Issued | Reject as already paid |
| Same `TransactionNo`, status Failed | Allow one reprocess, if the callback rejected the request without recording a payment (to confirm) |

Hold a lock on the proposal while the callback runs, so two requests for one proposal cannot both submit.

## 10. Callback result mapping

| Callback outcome | Partner response |
|---|---|
| Payment recorded, policy issued | Success, `PolicyNo`, `Issued` |
| Payment recorded, policy not issued yet | Success, status `Bound`, no `PolicyNo`. The partner reads `policyStatus` |
| Callback rejects the request | Failure with the callback code and message. Mark the stored transaction Failed |
| Timeout or no answer | Temporary error (`E9999` style). Keep the transaction Submitted. The partner calls `policyStatus` before it retries |

## 11. Data and configuration

| Item | Detail |
|---|---|
| Partner PG master | Columns: `PaymentMethodId`, name, agent code, status. One row per partner gateway and agent |
| PayMethod master | Add `140` Partner gateway |
| Agent enablement | PayModeCode 140 allowed for the agent |
| Transaction store | `TransactionNo`, `ProposalNo`, `PaymentMethodId`, `Amount`, `TransactionDate`, status, callback `traceId`, created time. Unique on `TransactionNo` |
| Configuration | Callback URL, callback timeout, amount tolerance (none) |
| Callback storage | Store `TransactionNo`, `PayModeCode` and `PaymentMethodId` on the payment so finance can reconcile by Partner PG ID |

## 12. Security and audit

- The partner token identifies the agent. The agent on the request must equal the agent on the proposal.
- The callback is reachable by the orchestration layer only. Confirm the network rule with the core team.
- Log each request with `ProposalNo`, `TransactionNo`, `PaymentMethodId`, `Amount`, outcome and `traceId`. Mask the customer name as in the callback. Do not log the token.
- Reject a request when the agent is not enabled for `140` or the Partner PG ID is not linked to the agent.

## 13. Changes to existing components

| Component | Change |
|---|---|
| `proposal` (Submit) | Accept `PayModeCode` `140` with `BillingType` `1`. Do not create a payment link. Leave the proposal Bound |
| `Easybcp_OnlinePayCallback` | Accept `PaymentInfo.TransactionNo`, `PaymentInfo.PayModeCode`, `PaymentInfo.PaymentMethodId`. Accept `140`. Make it idempotent on `ReferenceId` or `TransactionNo`. Return clear codes for amount mismatch, unknown proposal, wrong status and duplicate |
| `payment` (link API) | Reject `140`: no link is created |
| Policy Status, Load Policy | Show PayModeCode `140` and the payment details |
| Masters | Partner PG master, PayMethod `140` |

## 14. Unit and integration tests for the build

| # | Test | Expected |
|---|---|---|
| 1 | Valid request, proposal Bound with 140 | Callback called once, policy issued, success |
| 2 | Repeat of test 1 | Earlier result, callback not called |
| 3 | Same `TransactionNo` on another proposal | Duplicate transaction |
| 4 | New `TransactionNo` on an issued proposal | Already paid |
| 5 | `Amount` different from `DuePremium` | Amount mismatch, callback not called |
| 6 | `TransactionStatus` not `SUCCESS` | Rejected, callback not called |
| 7 | Unknown `ProposalNo` | `PR-NF-001` |
| 8 | Agent differs from the proposal agent | Agent mismatch |
| 9 | Proposal not Bound, or pay mode not 140 | Wrong status or pay mode |
| 10 | KYC not verified | KYC not verified |
| 11 | Unknown or unlinked `PaymentMethodId` | Invalid payment method |
| 12 | `TransactionDate` in the future | Invalid date |
| 13 | Two requests for one proposal at the same time | One processed, one rejected or answered with the earlier result |
| 14 | Callback times out | Temporary error, transaction stays Submitted, `policyStatus` shows the true state |
| 15 | Callback rejects the request | Failure with the callback message, transaction Failed |
| 16 | `Amount` 3149.00 | Callback `amountMinor` is 314900 and `Amount` is 3149 |
| 17 | All four products | Same behaviour |

## 15. Requests to the core team

1. Confirm that the callback takes `TransactionNo`, `PayModeCode` and `PaymentMethodId` inside `PaymentInfo`, and where each is stored.
2. Accept PayModeCode `140` on the proposal and the callback.
3. Define the Partner PG master and how it links to an agent.
4. Make the callback idempotent and return the earlier result for a repeat.
5. Confirm whether the policy is issued inside the callback or a few seconds later.
6. Confirm the `ReferenceId` format.
7. Confirm the callback response codes for each failure.
8. Confirm that only the orchestration layer can call the callback.
9. Confirm whether finance posting differs for `140` from `108`.

## 16. Open questions

1. API name and the master name for the Partner PG ID.
2. `BillingType` for `140`.
3. Exact amount match, or a tolerance?
4. How long after Submit can the partner send the payment before the proposal expires?
5. How is the money settled between Protec and the partner?
6. Is a callback to the partner needed when the policy is issued?
