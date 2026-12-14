# Final Working Collections and Test Suite (UAT)

One runnable Postman collection per product (PCAR, P2W, PCV, GCV) with its UAT environment file, and the end-to-end test report.

## How to run
1. Import the collection and its environment file into Postman.
2. In the environment fill `username` and `password` (blank on purpose) and set `agentCode` to an active agent with float balance.
3. Run the whole collection with the Runner, or `newman run`. `00 Setup / Get Token` runs first.

Dates, registration, chassis and engine numbers are generated per flow, so each run creates new proposals. Every request has tests; a failing test shows what the server said. ProposalNo and PolicyNo are written to the console.

## Create Proposal
- Same request as Quick Quote plus the risk details and the currency fields (`LocalCurrencyCode`, `PremiumCurrencyCode`, `PremiumLocalExchangeRate`).
- Minimal customer block: `CustomerType`, `IsPolicyHolder`, `IN_State`, `IN_PinCode`.
- Nominee and payment information are not sent (non-mandatory). The nominee is required later, in Submit.

## Flows
| Folder | Steps |
|---|---|
| Float (120): New Business, annual / Rollover, annual / New vehicle, long term (PCAR, P2W) | Quick Quote, Create Proposal, KYC Status, Submit, Policy Status (polls until Issued), Load Policy, Policy Download |
| Payment Gateway (108): same three cases | Quick Quote, Create Proposal, KYC Status, Submit, Payment (PaymentLink) |
| Payment Gateway (108): After payment: same three cases | run after the link is paid: Policy Status, Load Policy, Policy Download |

## Notes
- Float needs enough agent float for the premium; Submit is rejected otherwise.
- Submit needs the full KYC customer record, the nominee and the payment information.
- The documents are unchanged; these are the runnable companion.
