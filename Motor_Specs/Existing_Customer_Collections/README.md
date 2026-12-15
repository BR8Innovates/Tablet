# Existing Customer: End to End collections

One collection per product (PCAR, P2W, PCV, GCV) with its UAT environment file.

Flow per case: Get Token, KYC Status (existing customer, must be Verified), Quick Quote, Create Proposal, Submit Proposal, then Policy Status, Load Policy and Policy Download.

- Step 0 looks the customer up by PAN, date of birth and name. The PartyCode returned is the CustomerNo; name, date of birth, gender, state, pin code and address come from the same response and are used in the later steps.
- Create Proposal carries the CustomerNo and the customer's state and pin code. Submit Proposal sends the existing customer record under the same CustomerNo.
- Float (120): issues on Submit. Payment Gateway (108): Submit then Payment returns a PaymentLink; the customer pays, then run the "After payment" folder (or call Policy Status, Load Policy and Policy Download with the ProposalNo).
- Fill username, password and agentCode in the environment before running.

Note: Submit still needs the full customer record (for example Salutation); a CustomerNo-only block is rejected.
