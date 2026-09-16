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

>#### 💡 Development Effort: **S**  💡

### Further Reading

- [Table Entities](https://help.sap.com/docs/abap-cloud/abap-rap/using-table-entities-as-active-persistence?locale=en-US&version=LATEST) — concept documentation on the SAP Help Portal in the _Learn_ section
- [ABAP Data Models](https://help.sap.com/docs/abap-cloud/abap-data-models/cds-objects?locale=en-US&version=LATEST) — overview of all CDS entity types and the data modeling framework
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

- Access to the [AI6 ABAP System](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment (see **Technical Setup** in the sidebar)
- Know your participant number, so you can identify your development package in the ABAP system
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT) **or** the _ABAP Development Tools in VS Code_ with a GitHub Copilot license

### 1. Generate a RAP BO Based on Table Entities

> [!IMPORTANT]  
> For organization purposes, please use the pre-generated feature-specific package for Table Entities in the system: `ZWORKSHOP_###_TABENT`

The goal is to...
- generate a draft-enabled RAP BO using **table entities** as the persistence layer,
- and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you.

#### Option A — Using the generator in ADT in Eclipse

Launch the _OData UI Service from Scratch_ generator via the context menu on the provided package `ZWORKSHOP_###_TABENT`**→ Generate ABAP Repository Objects**. Select **OData UI Service from Scratch** from the list and confirm. For detailed step-by-step information, see [Using the OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?locale=en-US). 

In the wizard, work through the initial steps until you reach the **Configure Generator** step. You can use Joule support to define the BO setup.  

Your prompt could look like this, where `###` is your assigned participant number:
```
Create a transactional application for a travel agency. 
Create a root entity for travels and a child entity for bookings. 
Add some fields like end_date, start_date, total_price and description with meaningful names. 
Create all repository objects with the prefix 'TE_' and the suffix '###'.
```
Joule provides you with a proposal that you can accept. Then check the radio button **Use CDS Table Entities** — make sure to select it before proceeding and then finalize the steps in the wizard. 

Step-by-step instructions on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

#### Option B — Using the generator with GitHub Copilot in VS Code

Open VS Code with your ABAP Cloud Project connected to the event system. Start a GitHub Copilot Chat session in **agent mode** so that the ADT MCP tools are available. If you are not familiar with ADT in VS Code and using the MCP server, start with the guide [VS COde -- ADT Basics - Creating, Updating, Activating, and Running ABAP Objects](././3-VS-Code---ADT-Basics-%E2%80%94-Creating,-Activating,-and-Running-ABAP-Objects).

> [!IMPORTANT]  
Since the AI chat uses the ADT MCP server, there is not checkbox that you can select to aim for table entities. You have to mention it in the prompt explicitly. 

Your prompt could look like this, where `###` is your assigned participant number:
```
Create a draft-enabled RAP BO with a root entity for travels and a child entity for bookings. 
Add some fields like end_date, start_date, total_price and description with meaningful names. 
Use **table entities** as the persistence layer. 
Create all repository objects in the package ZWORKSHOP_###_TABENT with the prefix 'TE_' and the suffix '###'.
```
After generating your BO, launch the Fiori Elements App Preview from the Service Binding artifact to verify that the UI service works end-to-end as expected.

> [!TIP]
> Open the generated `.ddls` table entity source in ADT and compare it side-by-side with a classic DDIC table. Notice that associations, enumerated types, and semantic annotations are all defined in the same file — no separate Dictionary object needed.


### 2. Add Access Control for the Draft Table Entity

The goal is to...
- understand that the generator already creates a DCL access control artifact for the **active** table entity,
- manually add a DCL artifact for each **draft** table entity,
- and inherit the read restrictions from the active table entity so that active and draft data are protected consistently.

The generator creates a DCL role for the active table entity automatically. Open it first and inspect its structure. For the draft table entity, create a separate access control and inherit the restrictions from the active table entity.

You need one access control for each draft table entity, for example:
- one DCL role for the draft travel table entity,
- one DCL role for the draft booking table entity.

#### Option A — Creating Access Control in ADT in Eclipse

1. Open the generated draft table entity in ADT in Eclipse.
2. Open the context menu on the draft table entity and choose **New Access Control**.
3. Fill in the required fields:
   - **Name**: use a meaningful DCL name for the draft entity, for example `ZTE_R_TRAVEL_D###`
   - **Description**: describe that the role protects the draft table entity
   - **Package**: use your feature package `ZWORKSHOP_###_TABENT`
   - **Transport Request**: select or create your transport request
4. In the template selection step, choose `defineRoleWithInheritedConditions`.
5. Finish the wizard.
6. Replace the generated placeholder with the name of the corresponding active table entity.
7. Activate the access control.

The generated access control should follow this structure:

```dcl
@EndUserText.label: 'Access control for draft travel'
@MappingRole: true
define role ZTE_R_TRAVEL_D### {
  grant select on ZTE_R_TRAVEL_D###
    where inheriting conditions from entity ZTE_R_TRAVEL### default true;
}
```

For a draft booking entity, use the same pattern:

```dcl
@EndUserText.label: 'Access control for draft booking'
@MappingRole: true
define role ZTE_R_BOOKING_D### {
  grant select on ZTE_R_BOOKING_D###
    where inheriting conditions from entity ZTE_R_BOOKING### default true;
}
```

Use the actual generated names of your active and draft table entities.

#### Option B — Creating Access Control in VS Code

You can also create the draft DCL artifacts directly in VS Code with your ABAP project connected.

1. Open the Command Palette with `Ctrl+Shift+P`.
2. Run **ABAP: Create ABAP Repository Object**.
3. Select **Access Control** as the repository object type.
4. Select the package `ZWORKSHOP_###_TABENT`.
5. Enter the DCL object name for the draft table entity, for example `ZTE_R_TRAVEL_D###`.
6. Enter a meaningful description. 
7. Choose the CDS entity for which you want to create the access control. 


If the a template is generated adapt the syntax accordingly. If not implement the desired read restrictions. 
```dcl
@EndUserText.label: 'Access control for draft travel'
@MappingRole: true
define role ZTE_R_TRAVEL_D### {
  grant select on ZTE_R_TRAVEL_D###
    where inheriting conditions from entity ZTE_R_TRAVEL### default true;
}
```

Then create a second access control for the draft booking entity:

```dcl
@EndUserText.label: 'Access control for draft booking'
@MappingRole: true
define role ZTE_R_BOOKING_D### {
  grant select on ZTE_R_BOOKING_D###
    where inheriting conditions from entity ZTE_R_BOOKING### default true;
}
```

#### Option C — Generate the DCL Syntax with GitHub Copilot

You can also let GitHub Copilot generate the DCL source for you.

Open the draft table entity or an empty access control source in VS Code, then use a prompt like this:

```text
Create a CDS access control role for the draft table entity ZTE_R_TRAVEL_D###.
The role should grant select access on the draft table entity and inherit the access conditions from the active table entity ZTE_R_TRAVEL###.
Use @MappingRole: true and include a meaningful @EndUserText.label.
```

For the booking draft entity, adapt the prompt:

```text
Create a CDS access control role for the draft table entity ZTE_R_BOOKING_D###.
The role should grant select access on the draft table entity and inherit the access conditions from the active table entity ZTE_R_BOOKING###.
Use @MappingRole: true and include a meaningful @EndUserText.label.
```

Review the generated source carefully and make sure that:
- the role name matches the access control object,
- `grant select on` points to the **draft** table entity,
- `inheriting conditions from entity` points to the corresponding **active** table entity,
- the object is activated successfully.

After activation, launch the Fiori Elements App Preview again from the service binding and verify that the application still works. If you apply an access restriction on the active table entity, check that the same read restriction also applies to the draft data.

> [!NOTE]
> No draft query view is needed at any point. The DCL role is attached directly to the draft table entity and inherits its conditions from the active table entity.

> [!TIP]
> What happens to the Fiori Elements App Preview when you apply an access restriction? Try restricting by a field value and verify that only matching records are returned.

---

## Feature Enhancement Ideas
- Explore how the draft DCL inherits from the active DCL and experiment with overriding individual conditions
- Add collaborative draft capabilities to experience the need for read authorizations in this scenario. 


## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).