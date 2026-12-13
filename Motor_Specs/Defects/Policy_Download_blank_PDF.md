# Defect: Policy Download PDF has no policy data (Codev UAT)

**Environment:** Codev UAT, tenant `proteccodev`, gateway `https://codev-in-gw.insuremo.com`
**Product:** PCAR 1005, New Business, annual, online payment (PayModeCode 108, BillingType 1)
**Policy:** PP-1005-26-00023868-00 (proposal PQ-1005-26-00050151), issued 2026-12-13 13:56 IST
**AgentCode:** PTY00000000000006

## What happens
`POST /proteccodev/api-orchestration/v1/flow/partner/policyDocument` returns HTTP 200 and a valid PDF (22 pages, 438365 bytes, `PP-1005-26-00023868-00-policy_schedule.pdf`, `UploadDate` 2026-12-13T13:56:18), but the policy data is not filled in:

| Section | In the PDF | Expected (from Load Policy) |
|---|---|---|
| Policy No. | `-` | PP-1005-26-00023868-00 |
| Period of insurance | `-` to `-` | 2026-12-16 to 2027-12-15 |
| Insured name, address, mobile, email, PAN, Customer ID | `-` | AITest NUVAYV and the customer details |
| Intermediary | `-` | PTY00000000000006 |
| Vehicle Details | empty | JK20AB8573, variant 1020032006 |
| Net Premium, Total Premium | 0 | 2469 before tax, 2913 due |
| Welcome letter: policy number, product, UIN, premium | `-` / 0 | policy values |

The policy number, proposal number, registration number and premium appear nowhere in the PDF text.

## Evidence
- Load Policy for the same policy (2026-12-13 14:19:37 IST, trace `c2928419a47318c8d5cc84ffd80d7d20`) returns the full data: PolicyNo, ProposalNo, status Issued / Effective, dates 2026-12-16 to 2027-12-15, DuePremium 2913, RegistrationNo JK20AB8573. So the data exists; the document was generated without it.
- A re-download 22 minutes later (14:18:45 IST) is byte-for-byte identical, so the file is not regenerated.

## Download calls (Format BASE64, DocumentType 01)
| Time (IST) | Request key | Trace ID | Result |
|---|---|---|---|
| 2026-12-13 13:57:14 | ProposalNo | `04c0e6e06091b491265e6eb1e72f0a20` | 200, blank PDF |
| 2026-12-13 13:57:17 | PolicyNo | `ba4d1d80601b8d9b59639df10d6038cc` | 200, blank PDF |
| 2026-12-13 14:18:45 | PolicyNo | `745032886d0b41ed8c2c596b9f850b21` | 200, identical PDF |

## Second issue: Format LINK fails
`Format: LINK` for PolicyNo PP-1005-26-00023868-00 (2026-12-13 13:57:19 IST, trace `c2d6b25f7a879ed6a5ff760396381894`) returns HTTP 502:
```json
{ "code": "PD-SYS-001", "message": "The download link could not be created.", "status": 502 }
```

## Ask
1. Check the policy schedule template and data mapping so the issued policy's data is merged into the PDF.
2. Regenerate the schedule for PP-1005-26-00023868-00 once fixed.
3. Fix `Format: LINK`.
