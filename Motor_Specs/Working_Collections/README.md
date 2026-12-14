# Working Collections and Test Suite (UAT)

One runnable Postman collection per product (PCAR, P2W, PCV, GCV) with its UAT environment file, and the end-to-end test report.

## How to run
1. Import the collection and its environment file into Postman.
2. In the environment fill `username` and `password` (blank on purpose) and set `agentCode` to an active agent with float balance.
3. Run the whole collection with the Runner, or `newman run`. `00 Setup / Get Token` runs first.

Dates, registration, chassis and engine numbers are generated per flow, so each run creates new proposals. Every request has tests; a failing test shows what the server said. ProposalNo and PolicyNo are written to the console.

## Flows
| Folder | Steps |
|---|---|
| Float (120): New Business, annual / Rollover, annual / New vehicle, long term (PCAR, P2W) | Quick Quote, Create Proposal, KYC Status, Submit, Policy Status (polls until Issued), Load Policy, Policy Download |
| Payment Gateway (108): same three cases | Quick Quote, Create Proposal, KYC Status, Submit, Payment (PaymentLink) |
| Payment Gateway (108): After payment: same three cases | run after the link is paid: Policy Status, Load Policy, Policy Download |

## Notes
- Float needs enough agent float for the premium; Submit is rejected otherwise.
- Create Proposal carries no payment information; payment information goes in Submit.
- The documents are unchanged; these are the runnable companion.
