# UAT test run (Postman collections run with newman, 22 December 2026)

Agent IA000003, customer PI-26-00012075, PayModeCode 108 (Payment Gateway). The float folder was not run.

| Product | Requests | Checks | Passed | Failed |
|---|---|---|---|---|
| PCAR | 134 | 134 | 117 | 17 |
| P2W | 135 | 135 | 118 | 17 |
| PCV | 139 | 139 | 120 | 19 |
| GCV | 135 | 135 | 117 | 18 |

What the failed checks are:

- Quick Quote cases that expect a premium (QQ-01, 02, 04, 05, 10, 17 to 20): UAT Quick Quote does not resolve the agent and returns the IsLeader error, even with PolicyAgentList. Create Proposal gives the premium.
- Load Policy and Policy Download (LD-01, DL-01, DL-02): the policy is issued only after the customer pays the link, so these cannot pass in an automated run.
- SB-11, 12, 13, 20, 21: the platform accepts what the document rejects (consents N, missing PolicyPaymentInfoList, future CofConsentedAt). Same as Codev, developer items D-14 and D-16.
