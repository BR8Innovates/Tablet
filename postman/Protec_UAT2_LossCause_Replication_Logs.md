# UAT2: LossCause replication logs (FNOL code 10 vs 09)

Environment: protecuat2 sandbox (`protecuat2-sandbox-protec-in.insuremo.com`). Run on 9 Dec 2026, about 19:20 IST, with the admin PAT. Policy PP-1005-26-00000059-00 (PCAR, agent IA000001).

Two claims were registered with identical payloads except `LossCause`.

## Claim PC-1005-26-00000078: sent LossCause = "10" (Accident)

### 1. FNOL request
`POST /api/protecuat2/api-orchestration/v1/flow/ECS_business_fnol`
```json
{
  "@type": "ClaimRequestForm-ClaimRequestForm",
  "OperationType": "1",
  "ReportChannel": "2",
  "IsManualPolicy": false,
  "InsuredId": null,
  "ClaimCase": {
    "@type": "ClaimCase-ClaimCase",
    "PolicyNo": "PP-1005-26-00000059-00",
    "AccidentTime": "2026-12-08T09:00:00",
    "NoticeTime": "<now IST>",
    "LossCause": "10",
    "AccidentDesc": "LossCause replication test: code 10 (Accident)",
    "AccidentAddress": "MG Road, Pune",
    "ContactName": "Ravi Teja Bhogavalli",
    "ContactPhone": "9876543210",
    "ContactEmail": "ravi.teja@insuremo.com",
    "AgentCode": "IA000001"
  }
}
```

### 2. FNOL response (captured fields)
```
HTTP 200
Status: OK
Model.ClaimCase.ClaimNo: PC-1005-26-00000078
Model.ClaimCase.LossCause: null
```

### 3. Claim detail read-back
`GET .../ECS_claimquery_loadCaseDetail?claimNo=PC-1005-26-00000078` -> HTTP 200
```json
{
  "Model": {
    "ClaimCase": {
      "ClaimNo": "PC-1005-26-00000078",
      "CaseId": 13891899,
      "CaseStatus": "01",
      "PolicyNo": "PP-1005-26-00000059-00",
      "AccidentTime": "2026-12-08T09:00:00",
      "NoticeTime": "2026-12-09T12:30:03",
      "AccidentDesc": "LossCause replication test: code 10 (Accident)",
      "AgentCode": "IA000001",
      "LossCause": "<field absent>"
    }
  }
}
```
`LossCause` key present in ClaimCase: False

### 4. Claim search read-back
`POST .../ECS_claim_queryClaimByCondition` with `{"ClaimNo":"PC-1005-26-00000078"}` -> HTTP 200
```json
{
  "ClaimNo": "PC-1005-26-00000078",
  "PolicyNo": "PP-1005-26-00000059-00",
  "CaseStatus": "01",
  "AccidentTime": "2026-12-08T09:00:00",
  "NoticeTime": "2026-12-09T12:30:03",
  "AgentCode": "IA000001"
}
```
`LossCause` key present in the search document: False

## Claim PC-1005-26-00000079: sent LossCause = "09" (Collision, control)

### 1. FNOL request
`POST /api/protecuat2/api-orchestration/v1/flow/ECS_business_fnol`
```json
{
  "@type": "ClaimRequestForm-ClaimRequestForm",
  "OperationType": "1",
  "ReportChannel": "2",
  "IsManualPolicy": false,
  "InsuredId": null,
  "ClaimCase": {
    "@type": "ClaimCase-ClaimCase",
    "PolicyNo": "PP-1005-26-00000059-00",
    "AccidentTime": "2026-12-08T09:00:00",
    "NoticeTime": "<now IST>",
    "LossCause": "09",
    "AccidentDesc": "LossCause replication test: code 09 (Collision, control)",
    "AccidentAddress": "MG Road, Pune",
    "ContactName": "Ravi Teja Bhogavalli",
    "ContactPhone": "9876543210",
    "ContactEmail": "ravi.teja@insuremo.com",
    "AgentCode": "IA000001"
  }
}
```

### 2. FNOL response (captured fields)
```
HTTP 200
Status: OK
Model.ClaimCase.ClaimNo: PC-1005-26-00000079
Model.ClaimCase.LossCause: "09"
```

### 3. Claim detail read-back
`GET .../ECS_claimquery_loadCaseDetail?claimNo=PC-1005-26-00000079` -> HTTP 200
```json
{
  "Model": {
    "ClaimCase": {
      "ClaimNo": "PC-1005-26-00000079",
      "CaseId": 13891919,
      "CaseStatus": "01",
      "PolicyNo": "PP-1005-26-00000059-00",
      "AccidentTime": "2026-12-08T09:00:00",
      "NoticeTime": "2026-12-09T12:30:03",
      "AccidentDesc": "LossCause replication test: code 09 (Collision (control))",
      "AgentCode": "IA000001",
      "LossCause": "09"
    }
  }
}
```
`LossCause` key present in ClaimCase: True

### 4. Claim search read-back
`POST .../ECS_claim_queryClaimByCondition` with `{"ClaimNo":"PC-1005-26-00000079"}` -> HTTP 200
```json
{
  "ClaimNo": "PC-1005-26-00000079",
  "PolicyNo": "PP-1005-26-00000059-00",
  "CaseStatus": "01",
  "AccidentTime": "2026-12-08T09:00:00",
  "NoticeTime": "2026-12-09T12:30:03",
  "AgentCode": "IA000001",
  "LossCause": "09"
}
```
`LossCause` key present in the search document: True

## Result

| Sent | Returned in FNOL response | Stored on claim | In claim search |
|---|---|---|---|
| 10 (Accident) | null | absent | absent |
| 09 (Collision) | 09 | 09 | 09 |

The Accident code is already empty in the FNOL response itself, so it is dropped inside the FNOL flow, before the claim is stored. The search and the claim detail only show what was stored.

Earlier traces and examples: PC-1005-26-00000032, 36, 45, 71 and PC-1106-26-00000003 (Accident, no LossCause); PC-1106-26-00000004 (01), PC-1204-26-00000005 (02), PC-1005-26-00000046 (09) saved correctly.
