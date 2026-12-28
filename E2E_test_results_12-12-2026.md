# End-to-end test on Codev, 12-12-2026 (both payment modes)

Product PCAR 1005, used vehicle, placeholder customer (Test Customer, ABCDE1234F), agent PTY00000000000030, ProposalDate 2026-12-12, EffectiveDate 2026-12-15. Validations not assessed.

| Step | Agent float (PayModeCode 120), PQ-1005-26-00048475 | Protec PG (PayModeCode 108), PQ-1005-26-00048476 |
| --- | --- | --- |
| 1 Quick Quote | OK: DuePremium 2913 | OK: DuePremium 2913 |
| 2 Create Proposal | OK: status 1 Quote | OK: status 1 Quote |
| 3 KYC Redirection (KycInitiate) | OK: KYC link and transactionId returned | OK |
| 4 KYC Status | KS-NF-001 (404 in body): placeholder customer has no KYC; KYC cannot be completed in a test run | Same |
| 5 Submit Proposal | **Fails**: PR-ISS-001 "The policy could not be issued." - "No suspense has available balance for prepay" (agent float balance empty). Proposal left in 6 Waiting For Payment | OK: status 2 Bound (as required) |
| 6 Payment API | not applicable | **Fails**: Protec-PLATFORM-COMMON-B0001 "The policy could not be issued." - "Reason category is not a RequoteReason code: PaymentRequote" |
| 7 Policy Status | OK: status 6 Waiting For Payment | OK: status 2 Bound |
| 8 Load Policy | OK: status 6 | OK: status 2 |
| 9 Policy Download | PD-DOC-001: not issued (correct) | PD-DOC-001: not issued (correct) |

Extra checks

| Check | Result |
| --- | --- |
| Payment API on an issued proposal (PQ-1005-26-00044957) | OK: status 3 Issued, PolicyNo PP-1005-26-00021019-00, PaymentLink empty |
| Policy Status / Policy Download on the issued proposal | OK: PolicyStatus 2; PDF 822538 bytes |
| Submit with COF fields (PQ-1005-26-00048483) | **Fails**: Protec-PA-COMMON-B0003 "Property:CofConsentedAt not defined in data dictionary" (COF not built; fields passed into Policy) |
| KYC check at Submit | Not enforced: Submit (108) bound a proposal whose customer has no KYC |

Blockers to issuance
1. Agent float: agent PTY00000000000030 has no float (suspense) balance on Codev; top up the balance or use an agent with float.
2. Protec PG: RequoteReason code table lacks the reason `PaymentRequote` used by the Payment API.
3. COF: Submit does not yet handle the COF fields (needs the flow change and the CofConsent / CofConsentTime DD fields).
