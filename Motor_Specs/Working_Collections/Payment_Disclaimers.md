# Payment disclaimers

## Agent Float (PayModeCode 120, BillingType 2)
1. The premium is debited from the agent's float balance when the proposal is submitted. If the balance is not enough, the submit is rejected and no policy is issued.
2. A policy issued on float is final on issuance. Any change or cancellation follows the Protec endorsement and cancellation process; the debit is not reversed by calling the API again.
3. Issuance can take a few seconds after Submit. Treat the policy as issued only when Policy Status returns Issued with a PolicyNo, not when Submit returns.
4. The partner confirms that the customer has consented to the purchase (consent mode and time are sent in Submit) and that the vehicle, customer, nominee and KYC details sent are correct. Protec is not responsible for loss that comes from wrong details sent by the partner.
5. A proposal that is already submitted cannot be submitted again. Do not retry Submit after a timeout; check Policy Status first.

## Online Payment Gateway (PayModeCode 108, BillingType 1)
1. Submit and Payment return a PaymentLink. The customer pays on the Protec payment gateway page; the partner must not collect card, UPI or bank details itself.
2. The link is valid only until PaymentLinkExpiry. After that, call Payment again for a new link.
3. The policy is issued only after the gateway confirms the payment. A completed redirect to the partner ReturnUrl is not proof of payment; use Policy Status.
4. If the customer pays more than once or the amount is debited but no policy is issued, the matter is handled through Protec payment reconciliation and refund; the refund time depends on the gateway and the bank.
5. The premium shown at Submit is the amount to be paid. Changing the proposal after the link is created needs a new quote and a new link.
6. The partner confirms that the customer consent for the purchase and the payment is recorded (consent mode and time are sent in Submit).
