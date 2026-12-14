# Customer API – Change log

## 3.0.0-draft

Changes since PR #206 (Customer Management API 2.0.6). This is a redesign of the API; it is not backward compatible with version 2.

### Overall

- Renamed from *Customer Management API* to *Customer API*, version `3.0.0-draft`.
- Introduced a **case‑centric workflow**: every create, modify or remove operation is submitted as a case (`/cases`) and processed by the bank. All other resource endpoints are read‑only.
- Removed the version 2 endpoints, including `customer-details` and `person-details`, the nested person, contact, address and document endpoints under `/customers/{customerId}`, the `kyc` endpoint, `prospect-precheck` and `status`.

### Endpoints

- **Cases:** `GET`/`POST /cases`, `GET`/`PUT /cases/{caseId}`, `POST /cases/{caseId}/actions/{action}` (`submit`, `cancel`).
- **Case documents:** list and add documents, read and update document metadata, upload and download document content under `/cases/{caseId}/documents`.
- **Read‑only resources:** `/customers`, `/persons`, and per customer: `person-to-customer-relations`, `mandates`, and per mandate: `power-of-attorneys` and `correspondences` (each as list and by id).

### Case workflow

- Case types: `addCustomer`, `addPerson`, `addPersonToCustomerRelation`, `addMandate`, `addPowerOfAttorney`, `addCorrespondence`, `modifyObject` (JSON Patch), `removeObject` and `other`. The case type determines the schema of `content`.
- Case lifecycle: `draft` → `submitted` → `inReview` → `approved` → `completed`, with `actionRequired`, `rejected` and `cancelled`. Cases cannot be deleted; they are ended with `cancel`. Operations not allowed in the current status return `409`.
- The bank reports results in `outputList` (created or modified resources, questionnaires) and explains the status in `statusReasonList`.

### Data model

- New resource structure: `Customer`, `Person` (`NaturalPerson`, `LegalPerson`), `PersonToCustomerRelation`, `Mandate`, `PowerOfAttorney`, `Correspondence`, `Document` and `Case`.
- `Customer` is the business partner of the bank and carries non‑registered characteristics (tax classification under CRS/FATCA, business activity, domiciliary company flag, wealth). `LegalPerson` only carries registered data (legal form, registered business activity, incorporation date, registrations, LEI).
- `PersonToCustomerRelation` describes a person's `contractualRole` (e.g. contracting partner, statutory representative) and `beneficialRole` (beneficial owner, controlling person). Powers of attorney are granted on a mandate, with a `scope` and validity.
- Customer types are limited to `individual`, `groupOfIndividuals`, `legalEntity` and `other`; trusts and foundations are not supported in this version.
- Reference ids (e.g. `customerId`, `mandateId`, `personId`) can be sent in cases to refer to existing resources; alternatively the full object can be embedded.
- Removed version 2 schemas that are out of scope, e.g. prospect, KYC, corporate insider, major shareholder, external asset manager and digital signature. The individual source‑of‑wealth schemas were consolidated into `SourceOfWealth`.
- Enumerations reviewed for consistent naming (e.g. `diverse`, `widowed`, `inFours`, `isGuardianOf`); every enumeration with an `other` value has a matching `…Override` field.
- Field renames, e.g. `mainAddress` and `domicileAddress`. Schema files use capitalised names.

### Shared components

- New path parameters for cases, documents, persons, mandates, powers of attorney, correspondences and person‑to‑customer relations.
- Headers aligned with the other APIs (`Correlation-Id`, `Next-Cursor`); `429` response description fixed.

### Documentation

- New README for the Customer API, covering the data model, the case workflow and the limits of the structured data contract.
- Examples and an HTML walkthrough of a mandate opening case (`docs/case-visualizer.html`). The entity documentation is maintained in the [OpenWealth wiki](https://github.com/OpenWealth/OpenWealth/wiki).
