# Motor Specs v1.0 (12 December 2026)

Protec Motor Third Party (TP) Partner APIs: PCAR 1005, P2W 1106, PCV 1202, GCV 1204. UAT: `https://codev-in-gw.insuremo.com`, tenant `proteccodev`.

| File | What it is |
| --- | --- |
| `Motor_Specs.html` | Full API documentation (open in a browser) |
| `Motor_Specs_Integration_Document.docx` / `.pdf` | Integration document in the InsureMO template |
| `Motor_Specs_Data_Dictionary.xlsx` | Data dictionary: one sheet per API, response fields, coverage, test data, test cases, error and status codes |
| `Motor_Specs.postman_collection.json` | Postman collection (all APIs, success and failure samples) |
| `Motor_Specs_UAT.postman_environment.json` | Postman environment for UAT (fill in the user name and password issued by Protec) |
| `Sample_JSONs/` | Request and response JSON per API: `NN_success|failure_<case>_request.json` / `_response.json` |

Sample_JSONs folders: 00_Token, 01_MasterData, 02_QuickQuote, 03_CreateProposal, 04_KYCStatus, 05_KYCRedirection, 06_SubmitProposal, 07_Payment, 08_PolicyStatus, 09_LoadPolicy, 10_PolicyDownload. The policy PDF base64 in Policy Download responses is shortened.
