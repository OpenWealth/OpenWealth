# OpenWealth Customer API

The Customer API is part of the OpenWealth APIs and standardises the exchange of customer information between a custody bank and an external party (typically a WealthTech such as a CRM or PMS). It is the contract used to drive the customer lifecycle end‑to‑end:

- **Customer onboarding** — creating a new customer relationship along with the associated persons.
- **Mandate / account opening** — opening a new investment mandate under an existing customer.
- **Reviews** — periodic KYC reviews and refreshes of customer data.
- **Modification of data** — targeted updates to existing customers, persons, mandates, powers of attorney, or correspondence settings.

The current version of the API focuses on natural persons. The data model also covers legal entities, trusts and foundations (see *Trusts and foundations* below), but the use cases for them have not been worked out in detail.

## Main entities

The API is organised around seven main RESTful resources:

| Entity | Purpose |
|---|---|
| `customer` | The business partner of the bank: the overall customer relationship, whether held by one or more individuals, by a legal entity or by a legal arrangement without legal personality such as a trust. |
| `person` | A natural (or legal) person involved in one or more customer relationships. |
| `personToCustomerRelation` | The role a person holds in a customer relationship: their position in the contract with the bank (`contractualRole`, e.g. contracting partner, statutory representative) and/or their beneficial ownership of the assets (`beneficialRole`, e.g. beneficial owner, controlling person). Available under `/customers/{customerId}/person-to-customer-relations` and embedded in the customer's `personToCustomerRelationList`. |
| `mandate` | A mandate (e.g. discretionary, advisory, execution‑only) held under a customer. |
| `powerOfAttorney` | A power of attorney granted on a mandate to another person. |
| `correspondence` | Correspondence configuration (salutation, address, communication channels) for a mandate. |
| `document` | Documents associated with a customer, mandate or case. Documents of a case are managed via `/cases/{caseId}/documents`; endpoints for documents of other resources will be added in a later step. |

Each resource has its own URL space (e.g. `/customers/{customerId}`, `/customers/{customerId}/mandates/{mandateId}`) and its own JSON schema under `components/schemas/`.

The customer, person, person‑to‑customer relation, mandate, power of attorney and correspondence endpoints are **read‑only** (`GET`). Every change to these resources — creating, modifying or removing them — is made through a case (see *Why a case‑centric workflow* below).

## How persons relate to customers and mandates

A person never holds assets directly; they are linked to a customer relationship, and the customer holds the mandates. The API distinguishes three kinds of links, each with its own place in the model:

| Link | Where it lives | What it expresses |
|---|---|---|
| Person → customer | `Customer.personToCustomerRelationList` and `/customers/{customerId}/person-to-customer-relations` (`PersonToCustomerRelation`) | The person's role in the customer relationship itself. |
| Person → mandate | `Mandate.powerOfAttorneyList` (`PowerOfAttorney`) | Authority voluntarily granted by the account holder to act on a specific mandate. |
| Person → person | `Person.personToPersonRelationList` (`PersonToPersonRelation`) | Family, legal or business ties between persons (e.g. `isSpouseOf`, `isParentOf`, `isEmployeeOf`). |

### PersonToCustomerRelation

Each entry describes one person's role in the customer relationship along two independent dimensions. At least one of them must be provided; a person can hold both (e.g. a sole account holder is typically `contractingPartner` and `beneficialOwner`).

- **`contractualRole`** — the person's position in the contract with the bank:
  - `contractingPartner` — holder of the relationship; joint holders each get their own entry.
  - `statutoryRepresentative` — represents a holder who lacks legal capacity, by law or by decision of an authority (parental authority, guardianship, executorship).
  - `authorisedSignatory` — represents a holder that is a legal entity, through its governing body or a signatory registered in the commercial register.
  - `other`.
- **`beneficialRole`** — beneficial ownership of the assets, as identified under anti‑money‑laundering due diligence: `beneficialOwner`, `controllingPerson`, `settlor`, `trustee`, `protector`, `beneficiary`, `other`. For a `controllingPerson`, `ownershipPercentage` carries the share of capital or votes.
- **`signatoryRight`** — whether the person signs individually or collectively (`individually`, `inTwos`, `inThrees`, `inFours`, `none`, `other`).

The person is given either by `personId` (an existing person at the bank) or as an embedded `person` object (a new person created with the case); see *Embedding vs. referencing* below.

### Statutory representation vs. power of attorney

The model deliberately separates authority that arises from the law from authority the holder grants:

- **Statutory representation** (parental authority, guardianship, executorship) and the organs of a legal entity are part of the contractual set‑up of the customer relationship. They are expressed as a `PersonToCustomerRelation` with `contractualRole` `statutoryRepresentative` or `authorisedSignatory`, and apply to the whole relationship.
- **Voluntary authority** is a `PowerOfAttorney` granted on a single mandate. It has a `scope` (`information`, `management`, `general`, `other`), a `signatoryRight`, an optional validity period (`validFrom`, `validUntil`) and flags for whether it survives the holder's incapacity or death. A person holding only a power of attorney has no `PersonToCustomerRelation`.

### Customer and legal person

The model separates the **business partner** from the **persons** involved in it:

- The **`Customer`** is the business partner of the bank, also when it has no legal personality (e.g. a group of individuals or a trust). It carries the characteristics of the business relationship that are not recorded in a public register: `isDomiciliaryCompany`, `industry`, the `businessActivity` actually conducted, the tax classification (`crsClassification`, `fatcaClassification`, `giin`) and the `wealth` of the business partner.
- A **`LegalPerson`** carries only data with official legal character, as recorded in public registers: registered name, `entityType` and `legalForm`, `businessActivity` as registered, `incorporationDate`, seat (`countryOfDomicile`, `domicileAddress`), `registrationList` and `lei`.

A customer of `type` `legalEntity` links the legal entity as a `LegalPerson` with `contractualRole` `contractingPartner`, its organs with `authorisedSignatory` and its controlling persons with `beneficialRole` `controllingPerson`.

### Trusts and foundations

A **foundation** has legal personality. The customer has `type` `foundation`, and the foundation itself is linked as a `LegalPerson` (`entityType` `foundation`) with `contractualRole` `contractingPartner`. A **trust** has no legal personality and is therefore not a person at all: it is represented by the customer itself (`type` `trust`). The trustee contracts with the bank on its behalf and is linked with `contractualRole` `contractingPartner` and `beneficialRole` `trustee`.

In addition to the attributes every customer has, the customer describes the trust or foundation with:

| Attribute | Meaning |
|---|---|
| `establishmentDate`, `governingLaw` | Date of the trust deed and the law that governs it (trusts only; a foundation's incorporation date and seat are on its `LegalPerson`). |
| `registrationList` | Entries in trust or beneficial‑ownership registers (trusts only; registrations of legal entities are on the `LegalPerson`). |
| `isRevocable`, `isDiscretionary` | Whether the settlor or founder can revoke the structure, and whether distributions are at the trustee's or board's discretion. |
| `purpose` | `privateBenefit`, `charitable`, `commercial` or `other`. |

**The parties.** Settlor (or founder), trustee (or foundation board member), protector and beneficiaries are `beneficialRole` values on `PersonToCustomerRelation`. A few attributes cover what due diligence requires for structures:

- `beneficiaryClass` describes beneficiaries who are not individually named (e.g. "all descendants of …"); the entry then has no person.
- `isFiduciary` marks a nominee settlor or fiduciary founder; the person on whose behalf they act gets their own entry with the same role.
- `hasPowerToRevoke` and `hasPowerToAppointOrRemove` mark persons who control the structure without being trustee or board member.
- `validFrom` and `validUntil` record changes of trustees, board members or protectors over time.

A person with several roles (e.g. settlor and beneficiary) has one entry per role. See `components/examples/customers/customer3.json` for a complete discretionary trust.

The trust deed, letter of wishes, foundation by‑laws and distribution rules are not part of the structured contract; they are attached to the case as documents.

## Structured data contract limitations

The schemas in this API define a **structured data contract** between the sending and the receiving party. It is important to be explicit about what such a contract can and cannot cover. The API can only express in structured form what *every* participant in the ecosystem is able to produce and consume in structured form — i.e. data that is **mutually available and mappable** end‑to‑end. Anything that is not commonly mappable across all systems does not belong in the structured schema; it belongs in a linked artefact (document, questionnaire) attached to the case.

The contract is therefore deliberately the **intersection** of what producers and consumers can reliably exchange, not the union. Pushing the contract beyond this line creates fields that some systems cannot populate and others cannot interpret, which silently degrades data quality across the network.

### Guiding principles

The following principles define the boundary of the structured data contract:

1. **Mutual mappability** — an attribute is only included in the schema if every relevant party in the ecosystem can both produce it and interpret it without ambiguity. If a producer cannot supply it or a consumer cannot use it, it does not belong in the structured contract.
2. **Stable semantics over coverage** — fewer attributes with precise, agreed meaning are preferred over more attributes with fuzzy or system‑specific interpretation.
3. **Curated enumerations** — enumerated values represent agreed taxonomies, not a dump of every value seen in the wild. New values are added only when they have a shared meaning across the ecosystem; everything else uses the explicit `other` value, optionally accompanied by a free‑text override field (e.g. `typeOverride`, `additionalInformation`).
4. **Optionality reflects ecosystem reality** — an attribute is marked as required only if every consumer can rely on every producer to deliver it. Bank‑specific or jurisdiction‑specific requirements are *not* hardcoded as required at the contract level.
5. **No proprietary extensions in the core schemas** — bank‑specific, product‑specific or jurisdiction‑specific fields are not added to the shared schema. They are exchanged outside the structured payload, through linked artefacts referenced from the case.
6. **Extension via linked artefacts, not free‑form fields** — anything that falls outside the shared structured contract is captured as a document or a questionnaire attached to the case, rather than as free‑form data smuggled into the structured payload.
7. **Bank‑specific requirements are surfaced explicitly** — when the receiving party needs information that is not in the shared schema, it asks for it explicitly (see *Questionnaires as case outputs* below) rather than rejecting the case for missing data the consumer had no way of providing.

These principles deliberately keep the structured contract narrow. The trade‑off is that some information the bank needs cannot be carried in the structured payload — and that gap is closed through questionnaires.

### Questionnaires as case outputs

The case `outputList` is the natural place to surface a request for additional, bank‑specific information that is outside the structured contract. The same mechanism that exposes created or modified resources after a case progresses can be reused to expose a **questionnaire** the consumer must complete.

The pattern is:

1. The consumer opens a case (e.g. `addCustomer`, `addMandate`) and submits whatever it can express through the structured schema.
2. The bank evaluates the case and determines that additional, bank‑specific information is required (e.g. a tax declaration for a specific jurisdiction, a suitability questionnaire, a source‑of‑wealth deep‑dive).
3. The bank sets the case to `actionRequired` and populates the case `outputList` with one or more entries pointing to a **questionnaire resource** — for example as an interactive online form or as a fillable PDF hosted by the bank.

   ```json
   {
     "outputList": [
       {
         "type": "questionnaire",
         "id": "q-suitability-2025-001",
         "uri": "/questionnaires/q-suitability-2025-001"
       },
       {
         "type": "document",
         "id": "form-w8ben-blank",
         "uri": "/documents/form-w8ben-blank.pdf"
       }
     ]
   }
   ```

4. The consumer fetches the referenced resources from `uri`. Depending on the type:
   - an **online form** can be rendered directly in the consumer's UI (the bank exposes it as a URL the consumer can embed or redirect to) or completed by the end customer through a link;
   - a **PDF form** can be downloaded, filled in by the end customer, signed and re‑uploaded.
5. The completed questionnaire is returned to the bank as a document attached to the same case (via `POST /cases/{caseId}/documents`) and the case is submitted again, or — depending on the workflow — as a follow‑up case referencing the original one.
6. The bank picks up the completed questionnaire, continues processing the case and, once satisfied, moves it from `inReview` to `approved` and finally `completed`.

This pattern preserves the boundary of the structured contract: data that *can* be exchanged structurally goes through the schema, data that *cannot* be exchanged structurally is exchanged as a referenced form whose lifecycle is anchored on the case. The consumer always knows, by inspecting the case, exactly what is still expected of them.

## Why a case‑centric workflow

For compliance reasons the lifecycle operations above cannot be modelled as plain synchronous CRUD calls on the underlying resources. Onboarding a customer, opening a mandate, or modifying KYC data typically requires the bank to perform validation, approval, and recording steps before the operation can be considered effective. The API therefore introduces an additional resource — the **`case`** — that acts as the workflow container for every such operation.

The pattern is:

1. The external party opens a **case** in a classic RESTful fashion (`POST /cases`).
2. The case carries the **intent** of the operation (`type`, e.g. `addCustomer`, `addMandate`, `modifyObject`, `removeObject`) and the **payload** of the operation in its `content` field.
3. The case is the meeting point between the two parties: the consumer drafts and submits it, the bank progresses it through its workflow (`draft` → `submitted` → `inReview` → `approved` → `completed`). The bank can return the case to the consumer with `actionRequired` when further information is needed, or end it with `rejected`; the consumer can withdraw the case with `cancel`, which ends it with `cancelled` (while the case is `inReview`, only if the bank accepts).

### Case types

The case `type` determines which schema is expected in `content`:

| `type` | `content` schema | Purpose |
|---|---|---|
| `addCustomer` | `Customer` | Onboard a new customer, with its persons embedded in `personToCustomerRelationList`. |
| `addPerson` | `Person` | Add a new person. |
| `addPersonToCustomerRelation` | `PersonToCustomerRelation` | Link a new or existing person to an existing customer (e.g. a new joint holder, statutory representative or beneficial owner). |
| `addMandate` | `Mandate` | Open a new mandate under a new or existing customer. |
| `addPowerOfAttorney` | `PowerOfAttorney` | Grant a power of attorney on a mandate. |
| `addCorrespondence` | `Correspondence` | Add a correspondence configuration to a mandate. |
| `modifyObject` | `ModifyContent` | Change an existing resource (`resourceType`, `resourceId`) with a JSON Patch (RFC 6902). |
| `removeObject` | `RemoveContent` | Remove an existing resource (`resourceType`, `resourceId`). |
| `other` | `OtherContent` | Bank‑specific process, named in `typeOverride`. |

### Case lifecycle

```mermaid
stateDiagram-v2
    direction LR

    [*] --> draft : POST /cases
    draft --> submitted : submit
    draft --> cancelled : cancel

    submitted --> inReview : bank
    submitted --> actionRequired : bank
    submitted --> cancelled : cancel

    actionRequired --> submitted : submit
    actionRequired --> cancelled : cancel

    inReview --> actionRequired : bank
    inReview --> approved : bank
    inReview --> rejected : bank
    inReview --> cancelled : cancel (bank accepts)

    approved --> completed : bank

    rejected --> [*]
    completed --> [*]
    cancelled --> [*]
```

| Status | Update case (`PUT`) | Add / change documents | `submit` | `cancel` |
|---|:-:|:-:|:-:|:-:|
| `draft` | ✅ | ✅ | ✅ | ✅ |
| `submitted` | – | – | – | ✅ |
| `actionRequired` | ✅ | ✅ | ✅ | ✅ |
| `inReview` | – | – | – | request |
| `approved`, `rejected`, `completed`, `cancelled` | – | – | – | – |

The status itself is read‑only and only changes through the bank's workflow or the `submit` and `cancel` actions (`POST /cases/{caseId}/actions/{action}`). Cases cannot be deleted; a case that is no longer needed, including a `draft`, is ended with `cancel`. A `cancel` in `inReview` is a request the bank may decline. Operations that are not allowed in the current status are answered with `409 Conflict`.

This case‑centric approach keeps the API consumer in a familiar RESTful model while still allowing the bank to enforce its compliance workflow behind the scenes.

## Documents and case submission

Because every lifecycle operation flows through a case, the case is also the natural place to attach supporting evidence. While a case is in `draft` or `actionRequired` state the consumer can:

- Upload one or more **documents** to the case (KYC forms, identification, signed mandate, source‑of‑wealth evidence, etc.) via the case‑centric `/cases/{caseId}/documents` endpoint.
- Adjust the `content` payload until it is ready.
- **Submit** the case as an explicit action — moving it from `draft` (or `actionRequired`) to `submitted` and into the bank's workflow.

Once the case is submitted, documents can no longer be added or changed unless the bank returns the case with `actionRequired`.

Documents that are attached to the case become first‑class resources of their own once the case is completed, and remain linked to the resulting customer / mandate / person.

## Communicating outputs back to the consumer

A case produces results — typically one or more new or modified resources on the bank's side (a new customer, a new mandate, an updated person, an indexed document). The `Case` schema exposes two arrays for this, and the documents of the case are available as a sub‑resource:

- **`outputList`** — populated by the bank as the case progresses. Each entry references a resource that was created or modified by processing the case (`type`, `id`, `uri`), so the consumer can fetch it directly without having to know the URL conventions in advance.
- **`statusReasonList`** — set by the bank to explain the current status, e.g. which values or documents are missing when the case is in `actionRequired`, or why it was `rejected`. Each entry has a `type` (`missingValue`, `invalidValue`, `notAllowedValue`, `missingDocument`, `other`), a `description` and, where applicable, an `objectPath` (JSON Pointer, RFC 6901) to the affected property in the case.
- **`/cases/{caseId}/documents`** — the documents added to the case by the consumer. Documents provided or generated by the bank are referenced in `outputList`.

Together these fields make the case self‑describing: a consumer that retrieves a completed case knows exactly which resources were affected and where to fetch them.

## Embedding vs. referencing

Many of the API's relationships (e.g. customer ↔ person, mandate ↔ powerOfAttorney person, case ↔ content) can be expressed in two equivalent ways. The schemas are deliberately modelled to support both:

- **By object id** — pass only the identifier (e.g. `personId`, `customerId`) when the referenced resource already exists at the bank. This is the lightweight form used in look‑ups and updates.
- **By embedded object** — pass the full nested object (e.g. `person`, `customer`) when the referenced resource does not yet exist and should be created as part of the same case, or when the consumer wants to ship a complete snapshot.

For example, `PersonToCustomerRelation` exposes both a `personId` field and a `person` object; `PowerOfAttorney` exposes both `personId` and `person`. Producers and consumers can choose whichever form best fits the use case.

## Summary

- The API is **case‑driven**: every lifecycle operation is opened as a case, progressed through a defined workflow, and completed with a structured set of outputs.
- The main resources — **customer, person, personToCustomerRelation, mandate, powerOfAttorney, correspondence, document** — describe *what* is being managed; the **case** describes *how* and *when* changes are made.
- Persons are linked to a customer through **personToCustomerRelation** (contractual and/or beneficial role, including statutory representation) and to a mandate through a **powerOfAttorney** (voluntary authority).
- The **customer** is the business partner and carries the characteristics of the relationship, including the terms of trusts and foundations; a **legal person** only carries registered data. Settlors, trustees, protectors and beneficiaries are linked through **personToCustomerRelation**.
- Documents can be attached to the case before submission (and when the bank requests more information), allowing the consumer to ship the operation and its supporting evidence together.
- The `outputList` gives the consumer a complete picture of what the bank produced from a case.
- The schemas accept references either as embedded objects or as object ids, giving callers flexibility between full payloads and lightweight references.
