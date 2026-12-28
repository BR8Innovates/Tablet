# Live test results - Codev 11-12-2026

Quick Quote requests pass IN_State. 'Expected' = tests run on the trimmed-version example; 'Live' = tests run on the Codev response.

| Case | Live HTTP | Expected passes | Live passes | Live fails |
|---|---|---|---|---|
| QQ01 New Business PCV | 200 | 5/5 | 3/5 | ExpiryDate returned; DuePremium = 20768 (vehicle fields taken from Variant) |
| QQ02 Rollover PCV | 200 | 5/5 | 3/5 | ExpiryDate returned; DuePremium = 20768 (vehicle fields taken from Variant) |
| QQ03 Long Term PCAR 3y | 200 | 5/5 | 4/5 | ExpiryDate returned |
| QQ04 PCAR RTO MH12 (no rule) | 200 | 5/5 | 4/5 | ExpiryDate returned |
| QQ05 PCAR RTO TS07 (ERR134 expected) | 200 | 3/3 | 0/3 | Rejected with rule envelope Protec-PLATFORM-Rule-B4000; Message ERR134 (EA-PA-Validation-B0026); No premium returned |
| QQ06 PCAR DL10 CNG (ERR71 expected) | 200 | 3/3 | 0/3 | Rejected with rule envelope Protec-PLATFORM-Rule-B4000; Message ERR71 (EA-PA-Validation-B0026); No premium returned |
| QQ07 PCAR TR01 DIESEL 1248cc (ERR42 expected) | 200 | 3/3 | 0/3 | Rejected with rule envelope Protec-PLATFORM-Rule-B4000; Message ERR42 (EA-PA-Validation-B0026); No premium returned |
| PS01 Issued policy (kit) | 200 | 6/6 | 2/6 | Trimmed: only allowed fields; No _CodeDesc fields; PolicyCustomerList has CustomerName only; ProposalStatus is a display value |
| PS02 Proposal in Entry | 200 | 6/6 | 2/6 | Trimmed: only allowed fields; No _CodeDesc fields; PolicyCustomerList has CustomerName only; ProposalStatus is a display value |
| PS03 Unknown proposal | 200 | 3/3 | 2/3 | HTTP 404 (same as body status) |
| PS04 Empty ProposalNo | 200 | 3/3 | 2/3 | HTTP 400 (same as body status) |
| LP01 By PolicyNo (issued, kit) | 200 | 5/5 | 1/5 | No _CodeDesc fields; No PolicyStatus fields; ProposalStatus is a display value; PolicyPaymentInfoList absent or trimmed |
| LP02 By ProposalNo (Entry) | 200 | 5/5 | 1/5 | No _CodeDesc fields; No PolicyStatus fields; ProposalStatus is a display value; PolicyPaymentInfoList trimmed (5 fields incl. IsInstallment) |
| LP03 Unknown policy | 200 | 3/3 | 2/3 | HTTP 404 (same as body status) |
