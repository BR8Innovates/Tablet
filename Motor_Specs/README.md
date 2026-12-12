# Motor Specs v1.0 (12 December 2026)

Protec Motor Third Party (TP) Partner APIs. UAT: `https://codev-in-gw.insuremo.com`, tenant `proteccodev`.

One set of documents per product, plus one Common set that covers all four products.

| Folder | Scope |
| --- | --- |
| `Common_Motor/` | All products (PCAR 1005, P2W 1106, PCV 1202, GCV 1204) |
| `PCAR/` | Private Car (1005) only |
| `P2W/` | Two Wheeler (1106) only |
| `PCV/` | Passenger Carrying Commercial Vehicle (1202) only |
| `GCV/` | Goods Carrying Commercial Vehicle (1204) only |

Each folder contains (`<X>` is the folder tag: Common, PCAR, P2W, PCV or GCV):

| File | What it is |
| --- | --- |
| `Motor_Specs_<X>.html` | API documentation (open in a browser; the top bar links to the other sets) |
| `Motor_Specs_Integration_Document_<X>.docx` / `.pdf` | Integration document in the InsureMO template |
| `Motor_Specs_<X>_Data_Dictionary.xlsx` | Data dictionary: one sheet per API, response fields, coverage, test data, test cases, error and status codes |
| `Motor_Specs_<X>.postman_collection.json` | Postman collection with success and failure samples |
| `Motor_Specs_<X>_UAT.postman_environment.json` | Postman UAT environment (fill in the user name and password issued by Protec) |
| `Sample_JSONs/` | Request and response JSON per API (`NN_success\|failure_<case>_request.json` / `_response.json`) |

Request fields are listed as RootBlock, Field Name, Type, M/C/O, Condition, Remarks, Master / code list.
