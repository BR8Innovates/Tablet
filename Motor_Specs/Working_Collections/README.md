# Working Collections and Test Suite (UAT)

One runnable Postman collection per product: PCAR, P2W, PCV and GCV. Each has its UAT environment file.

## How to run
1. Import the collection and its environment file into Postman.
2. In the environment, fill `username` and `password` (left blank on purpose) and set `agentCode` to an active agent that has float balance.
3. Run the whole collection with the Runner (or `newman run`). `00 Setup / Get Token` must run first.

Dates, registration number, chassis number and engine number are generated on each flow, so every run creates new proposals. Every request carries tests; when a test fails the message includes what the server said.

## Flows
| Folder | Steps |
|---|---|
| Float (120): New Business, annual | Quick Quote, Create Proposal, KYC Status, Submit, Policy Status (polls until Issued), Load Policy, Policy Download |
| Float (120): Rollover, annual | same steps, with the previous policy |
| Float (120): New vehicle, long term | PCAR and P2W only |
| Payment Gateway (108): New Business, annual | Quick Quote, Create Proposal, KYC Status, Submit, Payment (returns the PaymentLink) |
| Payment Gateway (108): After payment | run once the link is paid: Policy Status, Load Policy, Policy Download |

The PaymentLink is saved in `paymentLink` and written to the Postman console.

## Notes
- Float needs enough agent float balance for the premium; a flow fails on submit with "agent float balance is insufficient" otherwise.
- Create Proposal does not carry payment information; payment information is sent in Submit.
- The documents are unchanged; these collections are the runnable companion.
