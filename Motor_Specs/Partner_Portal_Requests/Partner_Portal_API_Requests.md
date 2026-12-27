# Protec Motor TP: Partner Portal API Requests (target format)

Base URL: `https://codev-in-gw.insuremo.com/proteccodev/api-orchestration/v1/flow`. Token: `POST https://codev-in-gw.insuremo.com/cas/get-token`. Every call except Get Token sends `Authorization: Bearer <token>` and `Content-Type: application/json`.

PCAR sample data. Dates: `tpStart` = T+3, `tpEnd` = tpStart + 1 year - 1 day at 23:59:59, `prevExp` = tpStart - 1 day, `prevStart` = prevExp - 1 year + 1 day.

## Get Token

`POST {{gateway}}/cas/get-token`

```json
{
  "username": "{{username}}",
  "password": "{{password}}",
  "tenant_code": "{{tenant}}",
  "user_source_id": "platform"
}
```

## 1. KYC Status (existing customer)

`POST {{baseUrl}}/partner/kycStatus`

```json
{
  "PAN": "ABCDE1234F",
  "DateOfBirth": "1990-01-15",
  "Name": "Test Customer"
}
```

## 2. Quick Quote: New Business

`POST {{baseUrl}}/partner/quickQuote`

```json
{
  "ProductCode": "PCAR",
  "InsurerProductCode": "1005",
  "BusinessFrom": "NewBusiness",
  "AgentCode": "{{agentCode}}",
  "PolicyCustomerList": [
    {
      "CustomerType": "IndiCustomer",
      "IsPolicyHolder": "Y",
      "IN_PinCode": "411033"
    }
  ],
  "PolicyLobList": [
    {
      "MotorPolicyType": "TP",
      "TypeOfCoverOpted": "Annual",
      "PolicyRiskList": [
        {
          "Variant": "1020032006",
          "VehicleCategory": "11",
          "TPTenure": 1,
          "CPATerm": 1,
          "CPAOwnerDriverCover": "Y",
          "TPStartDate": "{{tpStart}}",
          "TPEndDate": "{{tpEnd}}",
          "CPAStartDate": "{{tpStart}}",
          "CPAEndDate": "{{tpEnd}}",
          "RTOCode": "JK20",
          "PolicyCoverageList": [
            {
              "ProductElementCode": "MOTORTP",
              "PolicyBenefitList": [
                {
                  "ProductElementCode": "BASICTP"
                },
                {
                  "ProductElementCode": "IMT20",
                  "TPPDLimit": 750000
                }
              ]
            },
            {
              "ProductElementCode": "PACOD",
              "SumInsured": 1500000
            }
          ],
          "RegistrationDate": "2025-06-20",
          "ManufactureYearInteger": 2025,
          "IsCNGLPGKitApplicable": "N",
          "VehicleUsage": "PRIVATE",
          "IsExternalCNGLPGKitFitted": "N",
          "RegistrationNo": "{{regNo}}",
          "EngineNo": "{{engineNo}}",
          "ChassisNo": "{{chassisNo}}",
          "OwnerSerialNumber": 1
        }
      ]
    }
  ]
}
```

## 2. Quick Quote: Rollover

`POST {{baseUrl}}/partner/quickQuote`

```json
{
  "ProductCode": "PCAR",
  "InsurerProductCode": "1005",
  "BusinessFrom": "Rollover",
  "AgentCode": "{{agentCode}}",
  "PolicyCustomerList": [
    {
      "CustomerType": "IndiCustomer",
      "IsPolicyHolder": "Y",
      "IN_PinCode": "411033"
    }
  ],
  "PolicyLobList": [
    {
      "MotorPolicyType": "TP",
      "TypeOfCoverOpted": "Annual",
      "PolicyRiskList": [
        {
          "Variant": "1020032006",
          "VehicleCategory": "11",
          "TPTenure": 1,
          "CPATerm": 1,
          "CPAOwnerDriverCover": "Y",
          "TPStartDate": "{{tpStart}}",
          "TPEndDate": "{{tpEnd}}",
          "CPAStartDate": "{{tpStart}}",
          "CPAEndDate": "{{tpEnd}}",
          "RTOCode": "JK20",
          "PolicyCoverageList": [
            {
              "ProductElementCode": "MOTORTP",
              "PolicyBenefitList": [
                {
                  "ProductElementCode": "BASICTP"
                },
                {
                  "ProductElementCode": "IMT20",
                  "TPPDLimit": 750000
                }
              ]
            },
            {
              "ProductElementCode": "PACOD",
              "SumInsured": 1500000
            }
          ],
          "RegistrationDate": "2025-06-20",
          "ManufactureYearInteger": 2025,
          "IsCNGLPGKitApplicable": "N",
          "VehicleUsage": "PRIVATE",
          "IsExternalCNGLPGKitFitted": "N",
          "RegistrationNo": "{{regNo}}",
          "EngineNo": "{{engineNo}}",
          "ChassisNo": "{{chassisNo}}",
          "OwnerSerialNumber": 1
        }
      ]
    }
  ],
  "PrePolicyInfoList": [
    {
      "PrePolExpDate": "{{prevExp}}",
      "MotorPolicyType": "TP"
    }
  ]
}
```

## 3. Create Proposal: New Business

`POST {{baseUrl}}/partner/create-proposal`

```json
{
  "ProductCode": "PCAR",
  "InsurerProductCode": "1005",
  "BusinessFrom": "NewBusiness",
  "AgentCode": "{{agentCode}}",
  "PolicyCustomerList": [
    {
      "CustomerType": "IndiCustomer",
      "IsPolicyHolder": "Y",
      "IN_PinCode": "411033"
    }
  ],
  "PolicyLobList": [
    {
      "MotorPolicyType": "TP",
      "TypeOfCoverOpted": "Annual",
      "PolicyRiskList": [
        {
          "Variant": "1020032006",
          "VehicleCategory": "11",
          "TPTenure": 1,
          "CPATerm": 1,
          "CPAOwnerDriverCover": "Y",
          "TPStartDate": "{{tpStart}}",
          "TPEndDate": "{{tpEnd}}",
          "CPAStartDate": "{{tpStart}}",
          "CPAEndDate": "{{tpEnd}}",
          "RTOCode": "JK20",
          "PolicyCoverageList": [
            {
              "ProductElementCode": "MOTORTP",
              "PolicyBenefitList": [
                {
                  "ProductElementCode": "BASICTP"
                },
                {
                  "ProductElementCode": "IMT20",
                  "TPPDLimit": 750000
                }
              ]
            },
            {
              "ProductElementCode": "PACOD",
              "SumInsured": 1500000
            }
          ],
          "RegistrationDate": "2025-06-20",
          "ManufactureYearInteger": 2025,
          "IsCNGLPGKitApplicable": "N",
          "VehicleUsage": "PRIVATE",
          "IsExternalCNGLPGKitFitted": "N",
          "RegistrationNo": "{{regNo}}",
          "EngineNo": "{{engineNo}}",
          "ChassisNo": "{{chassisNo}}",
          "ClaimInPreviousPolicy": "N",
          "OwnerSerialNumber": 1,
          "IsFinancedVehicle": "N"
        }
      ]
    }
  ]
}
```

## 3. Create Proposal: Rollover

`POST {{baseUrl}}/partner/create-proposal`

```json
{
  "ProductCode": "PCAR",
  "InsurerProductCode": "1005",
  "BusinessFrom": "Rollover",
  "AgentCode": "{{agentCode}}",
  "PolicyCustomerList": [
    {
      "CustomerType": "IndiCustomer",
      "IsPolicyHolder": "Y",
      "IN_PinCode": "411033"
    }
  ],
  "PolicyLobList": [
    {
      "MotorPolicyType": "TP",
      "TypeOfCoverOpted": "Annual",
      "PolicyRiskList": [
        {
          "Variant": "1020032006",
          "VehicleCategory": "11",
          "TPTenure": 1,
          "CPATerm": 1,
          "CPAOwnerDriverCover": "Y",
          "TPStartDate": "{{tpStart}}",
          "TPEndDate": "{{tpEnd}}",
          "CPAStartDate": "{{tpStart}}",
          "CPAEndDate": "{{tpEnd}}",
          "RTOCode": "JK20",
          "PolicyCoverageList": [
            {
              "ProductElementCode": "MOTORTP",
              "PolicyBenefitList": [
                {
                  "ProductElementCode": "BASICTP"
                },
                {
                  "ProductElementCode": "IMT20",
                  "TPPDLimit": 750000
                }
              ]
            },
            {
              "ProductElementCode": "PACOD",
              "SumInsured": 1500000
            }
          ],
          "RegistrationDate": "2025-06-20",
          "ManufactureYearInteger": 2025,
          "IsCNGLPGKitApplicable": "N",
          "VehicleUsage": "PRIVATE",
          "IsExternalCNGLPGKitFitted": "N",
          "RegistrationNo": "{{regNo}}",
          "EngineNo": "{{engineNo}}",
          "ChassisNo": "{{chassisNo}}",
          "ClaimInPreviousPolicy": "N",
          "OwnerSerialNumber": 1,
          "IsFinancedVehicle": "N"
        }
      ]
    }
  ],
  "PrePolicyInfoList": [
    {
      "IN_Insurer": "ACKO",
      "PrePolNo": "PREV-POL-0001",
      "PrePolEffDate": "{{prevStart}}",
      "PrePolExpDate": "{{prevExp}}",
      "MotorPolicyType": "TP",
      "TPEffectiveDate": "{{prevStart}}",
      "TPExpiryDate": "{{prevExp}}"
    }
  ]
}
```

## 4. KYC Redirection (new customer)

`POST {{baseUrl}}/partner/KycInitiate`

```json
{
  "sourceType": "PAPI",
  "partyIndicator": "N",
  "partyType": "IND",
  "proposalNo": "{{proposalNo}}",
  "firstName": "Test",
  "lastName": "Customer",
  "panNumber": "ABCDE1234F",
  "redirectUrl": "https://partner.example.com/kyc-return",
  "gstin": "27ABCDE1234F1Z5"
}
```

## 5. Submit Proposal: online payment (108)

`POST {{baseUrl}}/partner/proposal`

```json
{
  "AgentCode": "{{agentCode}}",
  "ProposalNo": "{{proposalNo}}",
  "PolicyCustomerList": [
    {
      "CustomerType": "IndiCustomer",
      "IN_Salutation": "2",
      "FirstName": "Test",
      "LastName": "Customer",
      "GenderCode": "M",
      "DateOfBirth": "1990-01-15",
      "IdNo": "ABCDE1234F",
      "Telephone": "9876543210",
      "Email": "test.customer@example.com",
      "AddressLine1": "Test Address Line 1",
      "AddressLine2": "Test Address Line 2",
      "IN_PinCode": "411033",
      "IN_Occupation": "3",
      "IN_SourceOfIncome": "1",
      "AnnualIncome": 500000,
      "IsPep": "N",
      "MarketingConsent": "Y"
    }
  ],
  "PolicyFinancierList": [
    {
      "SequenceNumber": 1,
      "FinancierAgreementType": "Hypothecation",
      "FinancierName": "Test Bank Ltd",
      "FinancierAddress": "Test Address, Pune 411045"
    }
  ],
  "PolicyPaymentInfoList": [
    {
      "PayModeCode": "108",
      "BillingType": "1"
    }
  ],
  "CofConsentMode": "online",
  "CofConsentedAt": "{{cofAt}}",
  "PolicyNomineeList": [
    {
      "NomineeName": "Test Nominee",
      "NomineeRelationship": "F",
      "NomineeAge": 62,
      "SharePercentage": 100
    }
  ]
}
```

## 5. Submit Proposal: agent float (120)

`POST {{baseUrl}}/partner/proposal`

```json
{
  "AgentCode": "{{agentCode}}",
  "ProposalNo": "{{proposalNo}}",
  "PolicyCustomerList": [
    {
      "CustomerType": "IndiCustomer",
      "IN_Salutation": "2",
      "FirstName": "Test",
      "LastName": "Customer",
      "GenderCode": "M",
      "DateOfBirth": "1990-01-15",
      "IdNo": "ABCDE1234F",
      "Telephone": "9876543210",
      "Email": "test.customer@example.com",
      "AddressLine1": "Test Address Line 1",
      "AddressLine2": "Test Address Line 2",
      "IN_PinCode": "411033",
      "IN_Occupation": "3",
      "IN_SourceOfIncome": "1",
      "AnnualIncome": 500000,
      "IsPep": "N",
      "MarketingConsent": "Y"
    }
  ],
  "PolicyFinancierList": [
    {
      "SequenceNumber": 1,
      "FinancierAgreementType": "Hypothecation",
      "FinancierName": "Test Bank Ltd",
      "FinancierAddress": "Test Address, Pune 411045"
    }
  ],
  "PolicyPaymentInfoList": [
    {
      "PayModeCode": "120",
      "BillingType": "2"
    }
  ],
  "CofConsentMode": "online",
  "CofConsentedAt": "{{cofAt}}",
  "PolicyNomineeList": [
    {
      "NomineeName": "Test Nominee",
      "NomineeRelationship": "F",
      "NomineeAge": 62,
      "SharePercentage": 100
    }
  ]
}
```

## 6. Payment (payment link)

`POST {{baseUrl}}/partner/payment`

```json
{
  "ProposalNo": "{{proposalNo}}",
  "AgentCode": "{{agentCode}}",
  "PolicyPaymentInfoList": [
    {
      "PayModeCode": "108",
      "BillingType": "1"
    }
  ],
  "ReturnUrl": "https://partner.example.com/payment/return"
}
```

## 7. Policy Status

`POST {{baseUrl}}/partner/policyStatus`

```json
{
  "ProposalNo": "{{proposalNo}}",
  "AgentCode": "{{agentCode}}"
}
```

## 8. Load Policy

`POST {{baseUrl}}/partner/loadPolicy`

```json
{
  "PolicyNo": "{{policyNo}}",
  "AgentCode": "{{agentCode}}"
}
```

## 9. Policy Download

`POST {{baseUrl}}/partner/policyDocument`

```json
{
  "ProposalNo": "{{proposalNo}}",
  "AgentCode": "{{agentCode}}",
  "DocumentType": "01",
  "Format": "BASE64"
}
```
