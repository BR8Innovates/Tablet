# Agent Portal – Quote to Issuance (multi-client)

- `Agent_Portal_Quote_to_Issuance.postman_collection.json` – one collection for all clients. No host, tenant, endpoint path, credential, agent or product code is stored in it.
- `Agent_Portal_Environment_TEMPLATE.postman_environment.json` – blank environment. Duplicate it per client (e.g. `ClientA UAT`), fill the values, select it in Postman.

## Scope
Auth → Party/KYC → Vehicle data → Quote → Proposal → Bind → Payment → Policy documents → Lookups, for PCAR, P2W, PCV, GCV.
Removed: Claims, Endorsements, Float balance, Endorsement history.

## What goes in the environment
- Client: `baseUrl`, `tenantCode`, `userSourceId` (default `platform`), `username`, `password`, `agentCode`, `orgCode`, `channelType` (default `AP`).
- Per product (PCAR/P2W/PCV/GCV): `productCode_*`, `insurerProductCode_*`, `techProductCode_*`, `vehicleCategory_*`, `vehicleReg_*`. Leave a product's values blank if the client does not sell it.
- Customer: `customerNo`, `customerPartyId`, `customerName`, `firstName`, `lastName`, `gender`, `dateOfBirth`, `panNumber`, `idNo`, `email`, `businessTel`, address and `pinCode`.
- Endpoints: every `ep_*` variable is the path of one API, appended to `baseUrl`. They are pre-filled with the standard paths from the UAT2 package; change one only if a client's path differs.
- Run-time values you copy by hand: `token`, `effectiveDate`, `proposalDate`, `quotationNo`, `policyId`, `proposalNo`, `versionSeq`, `policyNo`, `premiumMinor` (premium × 100, payment link).
