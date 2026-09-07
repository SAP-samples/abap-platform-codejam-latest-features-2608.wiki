## Feature Overview

_Table Entities_ are a new type of CDS artifact in ABAP Cloud that define a database table directly in CDS DDL, replacing the classic approach of maintaining separate ABAP Dictionary tables alongside CDS view entities. A table entity acts as the persistence layer of a RAP business object and supports native CDS associations, CDS types including enumerated types, semantic annotations at element level, and CDS access control (DCL) applied directly to the entity — without requiring an intermediate CDS view entity.

As of release **2605**, table entities can also be used as the **draft persistence** of a RAP BO. As usual, the draft table entity is referenced in the behavior definition as draft table. If you want to define read access restriction to the draft data (which is necessary in some scenarios, eg collaborative draft), you define two separate DCL artifacts — one for the active table entity and one for the draft table entity. The draft DCL can inherit from the active one to avoid duplication. Crucially, no draft query view is required: DCL is attached directly to each table entity, eliminating the need for the intermediate view that the classic approach requires just to enforce read access restrictions on draft data.

The _OData UI Service from Scratch_ generator now offers table entities as a persistence option, so you can scaffold a complete RAP UI service backed by table entities from scratch in a single step.

The purpose of this guide is to provide you with the information needed to generate a RAP BO using table entities as its persistence layer, explore the resulting artifacts, and understand the benefits compared to the classic database table approach.

| Capability | DDIC Table | CDS Table Entity |
|---|---|---|
| **Definition language** | DDIC  | CDS DDL — single `.ddls` source file |
| **CDS Associations** | Not supported | Native support |
| **Type system** | DDIC types / data elements | CDS simple types + enumerated types |
| **Semantic annotations** | Not supported | `@EndUserText`, `@Semantics`, etc. at element level |
| **Access control** | Via separate CDS view + DCL | DCL directly on the table entity |
| **Active persistence in RAP** | Yes | Yes |
| **Draft persistence in RAP** | Yes (requires DRAFT_ADMIN include) | Yes — as of **2605** (requires DRAFT_ADMIN include) |
| **Draft query view required** | Yes — needed to attach DCL to draft data | No — DCL attaches directly to the table entity |
| **Draft DCL reuse** | n/a | Draft DCL can inherit from active DCL |
| **BO Generator support** | Yes | Yes — as of **2608** (new option in OData UI Service from Scratch) |
| **Analytics / cube/dimension** | Yes | Not supported |
| **Extensibility** | Yes (append structures) | Not yet supported |

>#### :bulb:  Development Effort: **S**  :bulb:

### Further Reading

- [Table Entities](https://help.sap.com/docs/abap-cloud/abap-rap/using-table-entities-as-active-persistence?locale=en-US&version=LATEST) — concept documentation on the SAP Help Portal in the _Learn_ section
- [ABAP Data Models](https://help.sap.com/docs/abap-cloud/abap-data-models/table-entities?locale=en-US&version=LATEST) — overview of all CDS entity types and the data modeling framework
- [CDS Access Control](https://help.sap.com/docs/ABAP_Cloud/aaae421481034feab3e71dd9e0f643bf/85cb9cf7c3eb442b82451a8294747785.html?locale=en-US&version=LATEST) — how to protect your data model with DCL roles
- [CDS DDL — define table entity](https://help.sap.com/docs/abap-cloud/abap-keyword/abap-cds-table-entities?locale=en-US&version=latest) — full syntax reference in the ABAP Keyword Documentation
### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2605**
- SAP S/4HANA Cloud as of **2605**

---
## Development Guide

This guide provides links to official documentation on the SAP Help Portal, that contains the steps required to...
1. Generate a draft-enabled RAP BO backed by table entities using the OData UI Service from Scratch generator
2. Add CDS access control for the draft table entities

### Prerequisites

- Access to the [TBD ABAP System](#) in a SAP BTP ABAP environment
- Know your participant number, so you can identify your development package in the ABAP system
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT) **or** the _ABAP Development Tools in VS Code_ with a GitHub Copilot license

### 1. Generate a RAP BO Based on Table Entities

> [!IMPORTANT]  
> For organization purposes, please use the pre-generated feature-specific package for Table Entities in the system: `ZDEVELOPER_TABENT_###`

The goal is to...
- generate a draft-enabled RAP BO using **table entities** as the persistence layer,
- and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you.

#### Option A — ADT in Eclipse

Launch the _OData UI Service from Scratch_ generator via the context menu on the provided package `ZDEVELOPER_TABENT_###`**→ Generate ABAP Repository Objects**. Select **OData UI Service from Scratch** from the list and confirm.

In the wizard, work through the initial steps until you reach the **Configure Generator** step. There you will find a radio button labeled **Use CDS Table Entities** — make sure to select it before proceeding.

Your prompt could look like this, where `###` is your assigned participant number:
> Create a transactional application for a travel agency. Create a root entity for travels and a child entity for bookings. Add some fields like end_date, start_date, total_price and description with meaningful names. Use table entities as the persistence layer. Create all repository objects with the prefix 'TE_' and the suffix '###'.

Joule provides you with a proposal that you can accept and then finalize the steps in the wizard. 

Step-by-step instructions on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

#### Option B — GitHub Copilot in VS Code

Open VS Code with your ABAP Cloud Project connected to the event system. Start a GitHub Copilot Chat session in **agent mode** so that the ADT MCP tools are available.

Your prompt could look like this, where `###` is your assigned participant number:
> Create a draft-enabled RAP BO with a root entity for travels and a child entity for bookings. Add some fields like end_date, start_date, total_price and description with meaningful names. Use **table entities** as the persistence layer. Create all repository objects in the package ZDEVELOPER_TABENT_### with the prefix 'TE_' and the suffix '###'.

After generating your BO, launch the Fiori Elements App Preview from the Service Binding artifact to verify that the UI service works end-to-end as expected.

> [!TIP]
> Open the generated `.ddls` table entity source in ADT and compare it side-by-side with a classic DDIC table. Notice that associations, enumerated types, and semantic annotations are all defined in the same file — no separate Dictionary object needed.

### 2. Add Access Control for the Draft Table Entity


The goal is to...
- understand that the generator already creates a DCL access control artifact for the **active** table entity,
- and manually add a DCL artifact for the **draft** table entity, inheriting its conditions from the active DCL.

The generator creates a DCL role for the active table entity automatically. Open it in ADT to familiarize yourself with its structure. 
To define the same read authorization for the draft data, the restrictions can be inherited in an access control for the draft table entity. 

1. Create access controls for the draft travel and booking entity: 
Open the context menu on the draft table entities and choose `New Access Control` and fill out the necessary fields. 
Choose the template `defineRoleWithInheritedConditions` and finish the wizard. 
The access control is then directly generated with the correct syntax to inherit from another entity. In the placeholder, just reference the active table entity's name. 
The conditions that are used in the active table entity are now also used for the draft table entity (which is the standard), so that both entities are protected consistently without duplicating logic. If you want to restrict draft data access differently than active data you can define that, too. 

> [!Note]
No draft query view is needed at any point — DCL is attached directly to the table entity in both cases.


> [!TIP]
> What happens to the Fiori Elements App Preview when you apply an access restriction? Try restricting by a field value and verify that only matching records are returned.

---

## Feature Enhancement Ideas
- Explore how the draft DCL inherits from the active DCL and experiment with overriding individual conditions
- Add collaborative draft capabilities to experience the need for read authorizations in this scenario. 


## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).