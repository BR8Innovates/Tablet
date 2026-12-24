One Postman collection per environment (UAT, UAT2), each with all four products, every cover and add-on, and every variation.
Import the collection and the matching environment file, then set username and password in the environment (they are blank in the file).
Folders per product:
  A  Covers and add-ons: every cover case (valid and invalid) as Quick Quote and Create Proposal, with a test for the expected result.
  B  Variations with online payment 108: V1 base, V2 CNG Y and financed Y, V3 CPA exemption, V4 IMT20 cover option, V5 all add-ons, V6 all add-ons with CNG Y and financed Y. Quick Quote to Payment link, then Policy Status, Load Policy and Policy Download after the link is paid.
  C  The same six variations with agent float 120. These issue real policies and debit the agent float.
One agent and one customer per environment, fixed values. Change the vehicle numbers and dates before each new run.
Dates: the requests carry fixed dates. In the samples the previous policy expires on 2026-12-22 (live) and TPStartDate and CPAStartDate are 2026-12-23, the expiry date + 1. If the previous policy has expired on the day you run, set PrePolExpDate to a past date and TPStartDate and CPAStartDate to the current date + 2 days for P2W or + 3 days for PCAR, PCV and GCV. If it is live, set TPStartDate and CPAStartDate to PrePolExpDate + 1 day.
