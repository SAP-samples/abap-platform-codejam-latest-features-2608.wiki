## Introduction

You're looking at a small travel-management application, built as a draft-enabled RAP Business Object from the Flight Reference Scenario and running as a **SAP Fiori elements** app. Think of it as a mini booking tool with three things in it:

- **Travels** are the heart of the app. A travel has a total price, a booking fee, and an assigned travel **agency**.
- **Bookings** live inside a travel. Each travel can have several bookings, and every booking has a status (new, booked, or canceled).
- **Agencies** are kept separately, in their own little directory. A travel just points to one of them. Each agency belongs to a country.

On the UI, you can:

- **Browse and open travels.** You start on a list of travels and click one to open its detail page, where you see the price, the booking fee, the chosen agency, and, further down, the list of bookings that belong to it.
- **Create and edit travels.** Hit **Edit** (or **Create**) and the app opens a draft, so your work-in-progress is saved automatically as you type. When you're happy, press **Save** to make it official.
- **Pick an agency from a search dialog.** The agency field comes with a **value help**, a searchable popup, so you don't have to memorize agency IDs.
- **Book or cancel a booking** directly from the booking rows, using the **Book** and **Cancel Booking** buttons.
- **Work with agencies on their own page**, where an **Assign to Travel** action lets you hook an agency up to an existing travel in one step.

Right now, anyone who can open the app can see and change everything. That's exactly what this guide fixes. Everything below adds *authorization* on top of this already-working app. You won't build new screens or entities; you'll decide **who gets to see and do what**.

---

## Two Roles, Two Experiences

The whole point of this scenario is that two people can open the same app and have a completely different experience.

### The Agent

Agents can **see every travel and booking**, with nothing hidden. They can change data too, within two guardrails:

- **Booking fee** is accepted only **up to 10,000**; a higher value is rejected with an error.
- Agencies from **Germany (DE)** can't be assigned. They don't appear in the search dialog.

To test as an Agent, log on with the business user `codejam-wdf-###@abapcloud.sap`, which is mapped to the Agent business role (`ZDMO_AGENT`).

### The Intern

Interns are **read-only**. The Create, Edit, and Delete buttons are gone, and their view is filtered:

- Travels with a **total price over 10,000** are hidden.
- Bookings with the status **canceled** don't show up.

To test as an Intern, log on with the business user `tst-codejam-###@abapcloud.sap`, which is mapped to the Intern business role (`ZDMO_INTERN`).

---

## The Authorization Model

RAP Business Objects are unprotected by default. Every user who can reach the OData service can read and change every instance. Authorization closes that gap on four levels:

- **Global**: is this user allowed to use the BO at all (create/update/delete, via activity `01`/`02`/`06`)?
- **Instance**: is this user allowed to change *this particular* instance, based on a value in one of its fields (via activities `02` for update, `06` for delete)?
- **Read**: which rows is this user even allowed to see (via activity `03`)? Enforced via DCL/CDS access control.
- **Precheck**: can reject a create or update before the record ever reaches persistence. It is an earlier, behavioral gate separate from the three authorization checks above.


**How We'll Implement It**

You already know *what* each role experiences from the sections above. Here is the mechanism behind it, on the Flight Reference Scenario data model (`Travel` → `Booking`, plus a standalone `Agency` reference entity):

- The **Intern's read filter** (hiding travels over 10,000 and canceled bookings) is enforced with **DCL/CDS access control**, driven by the business-role values rather than hardcoded conditions.
- The **Agent's write rules** are enforced in the behavior pool: global authorization blocks the Intern from changing anything, and instance-level checks apply the Agent's guardrails.
- The **Booking Fee limit** uses a **shadow-field pattern** rather than a hardcoded value, so the range can be adjusted in the business role without touching the code:
  - the editable **shadow field** `BookingFeeForEdit` (a transient input field that holds user-entered data but is never persisted directly) holds the user input; persisted `BookingFee` remains protected
  - a determination copies an authorized shadow-field value to `BookingFee`
  - a validation rejects a value outside the Agent's authorized range and reports an error to the user
- The **Agency value-help restriction** filters the search dialog so only Agencies in authorized countries appear when editing a Travel.
- A cross-BO **"Assign to Travel"** action on `Agency` deliberately runs in `PRIVILEGED` mode, bypassing Travel's own read/fee/country checks for this one administrative operation.


**Steps**

1. [Intern read-only role via DCL](#1-implement-the-intern-role-with-dcl-using-travel-and-booking)
   - [1.1 Write and activate six DCL roles](#11-wire-the-read-side-in-dcl)
   - [1.2 Reference DCL roles in the BDEF](#12-activate-the-dcl-check-on-every-exposed-entity)
   - [1.3 Global authorization in the `Travel` behavior pool](#13-wire-the-global-authorization-in-the-travel-behavior-pool)
2. [Booking Fee limit](#2-implement-booking-fee-limitation-using-the-foredit-field)
   - [2.1 Declare `BookingFeeForEdit` and required BDEF entries](#21-bdef-existing-and-required-declarations)
   - [2.2 Determination, validation, and authorization check in `Travel` behavior pool](#22-travel-behavior-pool-extend-the-existing-determination-add-the-validation-and-the-authorization-check)
3. [Agency authorization](#3-agency-authorization)
   - [3.1 ValueHelp restriction for Agency](#31-implement-valuehelp-restriction-for-agency)
     - [3.1.1 Restricted value-help view with `aspect pfcg_auth`](#311-the-restricted-value-help-view)
     - [3.1.2 Instance authorization in `Travel` behavior pool](#312-the-same-check-reused-in-the-travel-behavior-pool)
   - [3.2 "Assign to Travel" cross-BO action](#32-implement-action-assign-to-travel)
     - [3.2.1 Opt `Travel` into privileged access](#321-opt-travel-into-privileged-access)
     - [3.2.2 Projection, action parameter, and BDEF on `Agency`](#322-the-unrestricted-projection-action-parameter-and-bdef)
     - [3.2.3 `Agency` behavior pool: global authorization + privileged cross-BO write](#323-agency-behavior-pool-get-global-authorization-then-the-privileged-cross-bo-write)

>#### 💡  Development Effort: **XL**  💡

### Further Reading

- [Authorization Control](https://help.sap.com/docs/abap-cloud/abap-rap/authorization-control) on the SAP Help Portal: covers global, instance, and precheck authorization, and role-based CDS read restrictions
- [Feature Control](https://help.sap.com/docs/abap-cloud/abap-rap/feature-control) on the SAP Help Portal: static and dynamic control of fields and operations, including read-only fields and instance-based feature control
- ABAP Keyword Documentation:
  - [ABAP Authorizations](https://help.sap.com/docs/abap-cloud/abap-keyword/abap-authorizations): authorization fields, objects, profiles, and the `AUTHORITY-CHECK` statement
  - [FOR GLOBAL AUTHORIZATION — RAP Handler Method](https://help.sap.com/docs/abap-cloud/abap-keyword/for-global-authorization-rap-handler-method): syntax and parameters for the `get_global_authorizations` handler
  - [FOR INSTANCE AUTHORIZATION — RAP Handler Method](https://help.sap.com/docs/abap-cloud/abap-keyword/for-instance-authorization-authorization-rap-handler-method): syntax and parameters for the `get_instance_authorizations` handler
  - [RAP precheck](https://help.sap.com/docs/abap-cloud/abap-keyword/rap-precheck): BDEF notation and handler method for rejecting operations before they reach the transactional buffer

---

## Development Guide

### Prerequisites

- Access to the [AI6 ABAP System](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment (see **Technical Setup** in the sidebar)
- Your own package to work in: each participant gets a pre-provisioned package `ZWORKSHOP_###_AUTH` (where `###` is your assigned participant number, e.g. `ZWORKSHOP_042_AUTH`), **created on AI6 by the organizer** and already filled with the starting RAP BO. Open your package in ADT and work inside it. It is yours to modify; you do not need to copy anything.

> [!IMPORTANT]
> `ZWORKSHOP_###_AUTH` already contains the generated RAP BO for `Travel` (root, draft-enabled) with a composition child `Booking` and a standalone `Agency` reference entity, exposed as an OData V4 UI service. No BO generation is required.
>
> It also contains the `BookingFeeForEdit` shadow field, the `copyBookingFeeForEdit` determination, the `bookBooking`/`cancelBooking` actions, the unrestricted `ZAU_I_AGENCYVH###` value help (already bound to `AgencyUUID` in `ZAU_C_TRAVEL###`), and the message class `/DMO/CM_FLIGHT_AU` (messages `001`, `002`) used by the handlers you add. Sections 2 and 3.1 identify the pre-built components and the required additions.

### Reference Scenario

For reference, consult the completed implementation in package `/DMO/FLIGHT_AUTH` on system AI6. Open it in ADT with **Navigate → Open ABAP Development Object** (Ctrl+Shift+A) and search for the object name, or use the direct URL: `https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/packages/%2fdmo%2fflight_auth?version=active&sap-client=100`. Use it for reference only; do not modify it.

---

### Business Roles: Pre-configured Values

The business roles `ZDMO_AGENT` and `ZDMO_INTERN` are pre-configured on AI6. In the ABAP cloud environment, authorizations are assigned through **business roles** built from **business catalogs** and **IAM apps**, rather than classic PFCG roles (see [Business Roles](https://help.sap.com/docs/sap-btp-abap-environment/abap-environment/authorization-basics)). No role configuration is required. These values drive the behavior you will implement and verify throughout the guide.

<details>
<summary><strong>🔵 Click to expand: Role contents of ZDMO_AGENT and ZDMO_INTERN</strong></summary>

| Business Role | Business Catalog | IAM App | Authorization Object | Field | Value | Meaning |
| --- | --- | --- | --- | --- | --- | --- |
| `ZDMO_AGENT` | `ZDMO_FLIGHT_AGENT` | `ZDMO_FLIGHT_AUTH_AGENT_EXT` | `ZDMO_U_AU` | `ACTVT` | Create, Change, Display, Delete | May write |
| `ZDMO_AGENT` | `ZDMO_FLIGHT_AGENT` | `ZDMO_FLIGHT_AUTH_AGENT_EXT` | `ZDMO_U_AU` | `ZDMO_BFEE` | `0` – `10,000` | Max Booking Fee |
| `ZDMO_AGENT` | `ZDMO_FLIGHT_AGENT` | `ZDMO_FLIGHT_AUTH_AGENT_EXT` | `ZDMO_R_AU` | `ACTVT` | Display | May read |
| `ZDMO_AGENT` | `ZDMO_FLIGHT_AGENT` | `ZDMO_FLIGHT_AUTH_AGENT_EXT` | `ZDMO_R_AU` | `ZDMO_TPRC` | `*` (all values) | No TotalPrice filter |
| `ZDMO_AGENT` | `ZDMO_FLIGHT_AGENT` | `ZDMO_FLIGHT_AUTH_AGENT_EXT` | `ZDMO_R_AU` | `ZDMO_BSTTS` | All values | No BookingStatus filter |
| `ZDMO_AGENT` | `ZDMO_FLIGHT_AGENT` | `ZDMO_FLIGHT_AUTH_AGENT_EXT` | `ZDMO_TRVL` | `ACTVT` | Display | May read agencies |
| `ZDMO_AGENT` | `ZDMO_FLIGHT_AGENT` | `ZDMO_FLIGHT_AUTH_AGENT_EXT` | `ZDMO_TRVL` | `ZDMO_CNTRY` | Countries accepted: `FR, US` | Agency VH excludes Germany |
| `ZDMO_INTERN` | `ZDMO_FLIGHT_INTERN` | `ZDMO_FLIGHT_AUTH_INTERN_EXT` | `ZDMO_R_AU` | `ACTVT` | Display | May read only |
| `ZDMO_INTERN` | `ZDMO_FLIGHT_INTERN` | `ZDMO_FLIGHT_AUTH_INTERN_EXT` | `ZDMO_R_AU` | `ZDMO_TPRC` | `0` – `10,000` | TotalPrice up to 10,000 |
| `ZDMO_INTERN` | `ZDMO_FLIGHT_INTERN` | `ZDMO_FLIGHT_AUTH_INTERN_EXT` | `ZDMO_R_AU` | `ZDMO_BSTTS` | Booked, New | BookingStatus filter |
| `ZDMO_INTERN` | `ZDMO_FLIGHT_INTERN` | `ZDMO_FLIGHT_AUTH_INTERN_EXT` | `ZDMO_TRVL` | `ACTVT` | Display | May read agencies |
| `ZDMO_INTERN` | `ZDMO_FLIGHT_INTERN` | `ZDMO_FLIGHT_AUTH_INTERN_EXT` | `ZDMO_TRVL` | `ZDMO_CNTRY` | Countries accepted: `FR, US` | Agency VH excludes Germany |

</details>

---

### 1. Implement the "Intern" role with DCL using Travel and Booking

*Authorization levels in this section: **Read** and **Global**.*

We start at the two broadest levels: what the Intern may **see**, and whether they may **change anything at all**. DCL handles the read filter (it rewrites the OData query so out-of-range rows never come back); global authorization handles the write block. Neither limit is hardcoded; both are driven by the business roles.

#### 1.1 Wire the read side in DCL

Business roles `ZDMO_AGENT` (Agent read/write) and `ZDMO_INTERN` (Intern read-only) are pre-created for you. Both map to authorization objects that the DCL roles reference.

Create six DCL roles, one per exposed entity. In ADT, right-click your package and choose **New → Other ABAP Repository Object → Core Data Services → Access Control**. Name it after the entity it protects (e.g. `ZAU_R_TRAVEL###`); ADT fills in the `define role` skeleton automatically.

The working syntax for `aspect pfcg_auth` in CDS DCL is:

```
where (<cds_element>) = aspect pfcg_auth( <authorization_object>, <auth_field>, ACTVT = '<activity>' );
```

<a id="ref-pitfall-2"></a>The `pfcg_auth(...)` call has a fixed structure: the **first argument is always the authorization object** (here `ZDMO_R_AU`). It identifies which authorization object to check, and is not counted in the positional mapping. What follows are **authorization fields**: these map left-to-right onto the CDS element list on the left of `=`. In this example `TotalPrice` maps to `ZDMO_TPRC`. An auth field written as `FIELD = 'literal'` (like `ACTVT = '03'` here) is a fixed check, not a mapped one, and is also excluded from the positional count. See [Pitfall 2](#2-pfcg_auth-dcl-syntax-the-field-list-is-positional) if activation rejects a field with a "not part of object" error.

`ZAU_R_TRAVEL###` (DCL role for the `Travel` table entity):

```
@EndUserText.label: 'Read access Travel'
@MappingRole: true
define role ZAU_R_TRAVEL### {
  grant select on ZAU_R_TRAVEL###
    where (TotalPrice) = aspect pfcg_auth( ZDMO_R_AU, ZDMO_TPRC, ACTVT = '03' );
}
```

`ZAU_R_BOOKING###` (DCL role for the `Booking` table entity) combines its own `pfcg_auth` condition with `inheriting conditions from entity`. Because Booking's association back to its parent is named `_Travel` (not `root`), the inherited condition needs `replacing { root with _Travel }` to remap it:

```
@EndUserText.label: 'Read access Booking'
@MappingRole: true
define role ZAU_R_BOOKING### {
  grant select on ZAU_R_BOOKING###
    where inheriting conditions from entity ZAU_R_TRAVEL###
            replacing { root with _Travel }
          and (BookingStatus) = aspect pfcg_auth( ZDMO_R_AU, ZDMO_BSTTS, ACTVT = '03' );
}
```

<details>
<summary><strong>🔵 Click to expand: What <code>replacing { root with _Travel }</code> is doing, and why the draft Booking role does not need it</strong></summary>

> [!TIP]
> The Booking role does not repeat the Travel restriction; it reuses it with `inheriting conditions from entity`. But the Travel restriction is written from the Travel's point of view. To apply it to a Booking, DCL first has to navigate from the Booking up to its Travel, then check the Travel condition there:
>
> ```
> Booking  --(follow _Travel)-->  its Travel  --(apply the Travel restriction here)
> ```
>
> `replacing { root with _Travel }` is how you name that navigation step in the *active* Booking role: "wherever the inherited condition refers to the root Travel, reach it by following the association `_Travel`."
>
> The role relies on the `_Travel` association declared in the active Booking entity:
> - Active Booking `ZAU_R_BOOKING###`: `_Travel : association to parent ZAU_R_TRAVEL### on $projection.ParentUUID = _Travel.UUID`.
>
> The draft Booking role does not need its own `replacing` clause or `pfcg_auth` condition, because those are already in the active Booking role it inherits from. But the runtime resolution still needs a `_Travel` association on the draft Booking entity, because inheriting a condition does not copy the navigation step: DCL still has to *follow* `_Travel` at evaluation time to reach the Travel restriction. The draft Booking entity therefore declares its own `_Travel` association, pointing at the draft Travel table entity:
> - Draft Booking `ZAU_R_BOOKING_D###`: `_Travel : association to one ZAU_R_TRAVEL_D### on $projection.ParentUUID = _Travel.UUID`.
>
> This is the one thing the draft side must provide: the navigation target. The DCL restriction itself is fully covered by inheriting from the active Booking role. Inheriting from the active role also means the draft role stays automatically in sync whenever the active Booking role's conditions change.
>
> **If the `_Travel` association were missing or renamed in the active Booking entity,** the active Booking role would fail to activate, because `replacing { root with _Travel }` points at a navigation step that does not exist. Do not work around this by deleting the `replacing` clause from the active Booking role. The role would activate, but Bookings belonging to Travels the Intern is not allowed to see would become visible. Equally, if the `_Travel` association were missing from the **draft** Booking entity, the draft Booking role would activate (it has no `replacing` clause to check), but DCL could not follow the navigation chain at runtime and the inherited restriction would not be evaluated for draft instances.

</details>

Create one matching DCL role per exposed entity:

- The projection views `ZAU_C_TRAVEL###` and `ZAU_C_BOOKING###` each use `inheriting conditions from entity <base>`. They require neither `replacing` nor a second `pfcg_auth` condition because the base role already defines the restrictions.
- The draft Travel role (`ZAU_R_TRAVEL_D###`) uses the same plain `inheriting conditions from entity ZAU_R_TRAVEL###`, no `replacing`.
- The draft Booking role is the simple case: it inherits directly from the *active* Booking role (`ZAU_R_BOOKING###`) and needs neither a `replacing` clause nor a second `pfcg_auth` condition. The active Booking role already carries both; the draft role just delegates to it.

The remaining four DCL roles (projections and drafts):

```
@EndUserText.label: 'Read access Travel projection'
@MappingRole: true
define role ZAU_C_TRAVEL### {
  grant select on ZAU_C_TRAVEL###
    where inheriting conditions from entity ZAU_R_TRAVEL###;
}
```

```
@EndUserText.label: 'Read access Booking projection'
@MappingRole: true
define role ZAU_C_BOOKING### {
  grant select on ZAU_C_BOOKING###
    where inheriting conditions from entity ZAU_R_BOOKING###;
}
```

```
@EndUserText.label: 'Read access Travel draft'
@MappingRole: true
define role ZAU_R_TRAVEL_D### {
  grant select on ZAU_R_TRAVEL_D###
    where inheriting conditions from entity ZAU_R_TRAVEL###;
}
```

```
@EndUserText.label: 'Read access Booking draft'
@MappingRole: true
define role ZAU_R_BOOKING_D### {
  grant select on ZAU_R_BOOKING_D###
    where inheriting conditions from entity ZAU_R_BOOKING###;
}
```

#### 1.2 Activate the DCL check on every exposed entity

Switch every entity from `#NOT_REQUIRED` to `#CHECK` in `ZWORKSHOP_###_AUTH`, all six: `ZAU_R_TRAVEL###`, `ZAU_R_BOOKING###`, `ZAU_R_TRAVEL_D###`, `ZAU_R_BOOKING_D###`, `ZAU_C_TRAVEL###`, and `ZAU_C_BOOKING###`. These settings control only the **activation-time warning**: `#CHECK` tells the compiler to expect a DCL role and emit a warning if none is assigned; `#NOT_REQUIRED` suppresses that warning. At runtime the behavior is the same either way: if a DCL role is assigned, the framework always applies it. Switching to `#CHECK` here turns the warning back on, so the compiler flags any entity that is still missing a role.

> [!TIP]
> <a id="ref-pitfall-1"></a>If the parser rejects `aspect pfcg_auth` ("Unexpected token", expects only `aspect user`), your system runs an ABAP release older than 7.40 SP08, the minimum required for `aspect pfcg_auth` in CDS DCL. Use a literal condition (`where TotalPrice <= 10000;`) and differentiate Agent and Intern only on the modify side (section 2); see [Pitfall 1](#1-not-every-abap-release-supports-aspect-pfcg_auth-in-dcl).

#### 1.3 Wire the global authorization in the `Travel` behavior pool

The starting BDEF for `ZAU_R_TRAVEL###` has `with draft` but no `strict ( 2 )` and no `authorization` clause yet. Add both:

- `strict ( 2 )`, right after the opening `managed` line
- `authorization master ( global, instance )`, right after the `lock`/`etag` lines

The `global` part takes effect now; the `instance` part is used later, in section 3.1.

`GET GLOBAL AUTHORIZATION` decides whether a user may create, update, delete, or run actions on the BO at all. This is what actually stops Intern from writing, independent of the DCL read filter above.

Then add `authorization dependent by _Travel` to the Booking entity block, immediately after `lock dependent by _Travel`. Without it, Booking has no authorization relationship to Travel, so the framework cannot propagate the parent's instance authorization decisions to the child. The Booking entity header inside the BDEF `ZAU_R_TRAVEL###` should then read:

```
define behavior for ZAU_R_BOOKING### alias Booking
draft table ZAU_R_BOOKING_D###
etag dependent by _Travel
lock dependent by _Travel
authorization dependent by _Travel
```

> [!IMPORTANT]
> `strict ( 2 )` is a BO-wide mode. The moment you add it here and save, the **Travel projection BDEF** (`ZAU_C_TRAVEL###`) must be strict too, or it will not activate. Add `strict ( 2 );` right after its `projection;` line at the same time. (This is why the projection samples later in the guide already show `strict ( 2 );`.)

> [!TIP]
> After adding the `authorization master` and `authorization dependent` clauses to the BDEF and saving, ADT will show activation errors for the missing handler methods (`get_global_authorizations`, `get_instance_authorizations`). Use the ADT quick-fix (**Ctrl+1** on the error marker) to generate the handler stubs directly into the behavior pool. This is the standard developer workflow and saves writing the method signatures by hand.
>
> The handler code lives in the behavior pool class's **CCIMP include** (the *Local Types* tab in the class editor; CCIMP is the class's local-implementations section, where all local classes live). This is the standard location for all local handler classes in a RAP behavior pool.

Both handlers are declared and error together, so fill them in together. Start with the global handler:

<details>
<summary><strong>🔵 Click to expand: Travel pool: <code>get_global_authorizations</code> + <code>has_change_authorization</code></strong></summary>

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Travel RESULT result.

    METHODS has_change_authorization
      IMPORTING activity          TYPE activ_auth
      RETURNING VALUE(is_allowed) TYPE abap_bool.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD get_global_authorizations.
    IF requested_authorizations-%create = if_abap_behv=>mk-on.
      result-%create = COND #( WHEN has_change_authorization( '01' )
                                THEN if_abap_behv=>auth-allowed
                                ELSE if_abap_behv=>auth-unauthorized ).
    ENDIF.

    IF requested_authorizations-%update = if_abap_behv=>mk-on
    OR requested_authorizations-%action-Edit = if_abap_behv=>mk-on.
      DATA(update_result) = COND #( WHEN has_change_authorization( '02' )
                                     THEN if_abap_behv=>auth-allowed
                                     ELSE if_abap_behv=>auth-unauthorized ).
      result-%update      = update_result.
      result-%action-Edit = update_result.
    ENDIF.

    IF requested_authorizations-%delete = if_abap_behv=>mk-on.
      result-%delete = if_abap_behv=>auth-allowed.
    ENDIF.
  ENDMETHOD.

  METHOD has_change_authorization.
    AUTHORITY-CHECK OBJECT 'ZDMO_U_AU'
      ID 'ZDMO_BFEE' DUMMY
      ID 'ACTVT'      FIELD activity.
    is_allowed = xsdbool( sy-subrc = 0 ).
  ENDMETHOD.
  [...]
ENDCLASS.
```

</details>

`get_global_authorizations` uses one shared helper method (`has_change_authorization`) with one parameter (`activity`) for create and update/Edit instead of near-duplicate checks. Delete is allowed globally here and is gated later by the instance-level country and activity `06` checks. Note `%action-Edit` is set alongside `%update`: entering edit mode on a draft-enabled BO is itself gated by the update check. This matters for UX: without the `%action-Edit` line, an Intern could click **Edit**, enter an edit session, and create a draft, only to have the save blocked later. Gating `%action-Edit` prevents that dead-end by hiding or disabling the Edit button for unauthorized users before they begin.

Now the instance handler. Because the BDEF declares `authorization master ( global, instance )`, the framework also expects a `GET INSTANCE AUTHORIZATION` handler in the **`Travel` behavior pool** (Booking uses `authorization dependent by _Travel` and delegates to Travel, so it never needs its own instance authorization handler). The real, country-based implementation arrives in section 3.1; for now, add this permissive stub so sections 2 and 3.1 can be tested without a runtime dump:

```abap
  METHOD get_instance_authorizations.
    result = VALUE #( FOR key IN keys
                      ( %tky    = key-%tky
                        %update = if_abap_behv=>auth-allowed
                        %delete = if_abap_behv=>auth-allowed ) ).
  ENDMETHOD.
```

Section 3.1.2 replaces this stub with the full country-authorization logic.

> [!NOTE]
> **Two different authorization objects are in play here, and this is intentional.**
> - **`ZDMO_R_AU`** is the *read* authorization object. It is used in the DCL roles (section 1.1) to filter which rows the user can see (activity `03`).
> - **`ZDMO_U_AU`** is the *change* authorization object. It is used in `has_change_authorization` to decide whether the user may create, update, or delete (activities `01`, `02`, `06`). `ZDMO_BFEE` is passed as `DUMMY` here, because the field value is irrelevant for a plain yes/no change check; only `ACTVT` matters.
>
> Using `ZDMO_R_AU` in `has_change_authorization` would be wrong: it would grant write access to anyone with read authorization.

> [!IMPORTANT]
> <a id="ref-pitfall-4"></a>When a BDEF declares `authorization master ( global )` or `( global, instance )` on an entity, **the behavior pool must implement `GET GLOBAL AUTHORIZATION`**. Omitting the handler does not prevent activation, but causes a runtime dump when Fiori Elements first queries the entity (`CX_RAP_HANDLER_NOT_IMPLEMENTED`, message `RAP_RUNTIME006`). See [Pitfall 4](#4-get-global-authorization-is-mandatory-the-moment-its-declared).

---

### 2. Implement Booking Fee limitation using the `ForEdit` field

*Authorization level in this section: **Instance**, plus a save-time validation.*

Section 1 decided *who may write at all*. Now we move to the first rule about *what* a writer may enter: the Agent's booking-fee limit. In this chapter you'll give the Agent role a spending limit: a booking fee is only accepted up to a certain amount. The interesting part is *how* you enforce it, because the obvious approach has a trap.

You might be tempted to let users type straight into the `BookingFee` field and check the value on save. Don't. If `BookingFee` were directly editable, an over-the-limit amount would sit in that field until the save fails, and anything reading the data in the meantime couldn't tell whether it had been authorized yet. So instead, you give the user a **stand-in field to type into**: `BookingFeeForEdit`. It is a shadow field, a transient input that never touches the database on its own. A **determination** copies its value into the real `BookingFee` only after it passes an authorization check, and a **validation** double-checks on save so an unauthorized value is caught and reported to the user. Rejected values simply never make it into `BookingFee`.

<a id="ref-pitfall-6"></a>One more design choice worth calling out: the limit is **not** a number hardcoded in ABAP. Both the determination and the validation call the same helper, `is_booking_fee_authorized`, which turns the fee into an authorization key and checks whether it's within the user's allowed range for `ZDMO_BFEE`. That means the actual limit (say, 10,000 EUR) lives entirely in the business role, and an administrator can raise or lower it without anyone touching the code. [Pitfall 6](#6-authorize-a-value-range-not-a-hardcoded-limit) explains why this matters.

The good news: you don't need to change the data model. `ZAU_R_TRAVEL###` and its draft twin `ZAU_R_TRAVEL_D###` already carry `BookingFeeForEdit` next to `BookingFee`, both with `@Semantics.amount.currencyCode: 'CurrencyCode'`. All that's left is to control *when* the shadow value is allowed to flow into `BookingFee`.

#### 2.1 BDEF: existing and required declarations

Some of this is already in place from earlier: the starting BDEF makes `BookingFee` read-only and runs the `copyBookingFeeForEdit` determination, and section 1.3 added `strict ( 2 )` and `authorization master ( global, instance )`. Now you add the rest.

For this chapter you need three new things on the Travel entity:

- `create ( precheck )` and `update ( precheck )`, so a create or update can be rejected early
- `field ( features : instance ) AgencyUUID, BookingFeeForEdit`, which section 3.1 will use to make the agency field and the booking-fee input read-only in certain cases
- the `validateBookingFeeForEdit` validation, which enforces the fee limit on save

After making these changes, your BDEF `ZAU_R_TRAVEL###` should look like this:

<details>
<summary><strong>🔵 Click to expand: Full <code>ZAU_R_TRAVEL###</code> BDEF after the section 2.1 changes</strong></summary>

```
managed implementation in class ZAU_BP_R_TRAVEL### unique;
strict ( 2 );
with draft;

with privileged mode disabling TravelPrivileged;
define authorization context TravelPrivileged
  { 'ZDMO_R_AU'; 'ZDMO_U_AU'; 'ZDMO_TRVL'; }
define own authorization context by privileged mode;

define behavior for ZAU_R_TRAVEL### alias Travel
draft table ZAU_R_TRAVEL_D###
etag master LocalLastChangedAt
lock master total etag LastChangedAt
authorization master ( global, instance )
{
  field ( readonly )
   UUID,
   TravelID,
   BookingFee,
   CountryCode,
   LocalCreatedBy,
   LocalCreatedAt,
   LocalLastChangedBy,
   LocalLastChangedAt,
   LastChangedAt;

  field ( numbering : managed ) UUID;

  field ( mandatory ) AgencyUUID, CurrencyCode;

  field ( features : instance ) AgencyUUID, BookingFeeForEdit;

  create ( precheck );
  update ( precheck );
  delete;

  determination setTravelNumber on modify { create; }
  determination deriveCountryCode on modify { create; field AgencyUUID; }
  determination copyBookingFeeForEdit on modify { create; field BookingFeeForEdit; }

  validation validateBookingFeeForEdit on save { create; field BookingFeeForEdit; }

  determine action ValidateFee { validation validateBookingFeeForEdit; }

  draft action Activate optimized;
  draft action Discard;
  draft action Edit;
  draft action Resume with additional implementation;
  draft determine action Prepare { validation validateBookingFeeForEdit; }

  association _Booking { create; with draft; }
}

define behavior for ZAU_R_BOOKING### alias Booking
draft table ZAU_R_BOOKING_D###
etag dependent by _Travel
lock dependent by _Travel
authorization dependent by _Travel
{
  field ( readonly ) UUID, ParentUUID, BookingStatus;

  field ( numbering : managed ) UUID;

  update;
  delete;

  action ( authorization : update ) bookBooking result [1] $self;
  action ( authorization : update ) cancelBooking result [1] $self;

  determination setInitialBookingStatus on modify { create; }

  association _Travel { with draft; }
}
```

</details>

> [!NOTE]
> The `with privileged mode disabling TravelPrivileged` block is needed for section 3.2 (the `assignToTravel` cross-BO action). You can add it now along with the other changes, or add it when you reach section 3.2.1.

Note that `TotalPrice` is deliberately **not** in the readonly list: end users can set it directly; only `BookingFee` is derived and protected.

> [!TIP]
> After saving the BDEF changes, use the ADT quick-fix (**Ctrl+1**) on any "handler not implemented" error markers in the behavior pool to generate stubs for `precheck_create`, `precheck_update`, and `get_instance_features`. Add stub bodies (returning no failures) before activating, so the pool compiles cleanly while you work through the full implementations in section 3.1.2.

#### 2.2 `Travel` behavior pool: extend the existing determination, add the validation and the authorization check

Now for the logic behind the fee limit. Two methods do the actual work, `copyBookingFeeForEdit` (which moves an authorized value into `BookingFee`) and `validateBookingFeeForEdit` (which rejects an unauthorized one on save), and both lean on the same little helper, `is_booking_fee_authorized`. That helper in turn uses a small local class, `lcl_booking_fee_auth`, to translate a fee amount into the key format the authorization check expects.

Because everything builds on that foundation, it's easiest to work bottom-up: add the helper class first, then the methods that call it. Otherwise the pool won't compile, since ABAP resolves local classes top to bottom.

So start with `lcl_booking_fee_auth`. It lives in the behavior pool's **CCIMP include** (the *Local Types* tab in the class editor), and it must sit **above** `lhc_Travel` in the source:

<details>
<summary><strong>🔵 Click to expand: Local helper: <code>lcl_booking_fee_auth</code> fee-to-authorization-key converter (declare before <code>lhc_Travel</code>)</strong></summary>

```abap
CLASS lcl_booking_fee_auth DEFINITION FINAL.
  PUBLIC SECTION.
    TYPES auth_key TYPE n LENGTH 16.

    CLASS-METHODS to_auth_key
      IMPORTING fee             TYPE /dmo/booking_fee
      RETURNING VALUE(auth_key) TYPE auth_key.
ENDCLASS.

CLASS lcl_booking_fee_auth IMPLEMENTATION.
  METHOD to_auth_key.
    IF fee < 0.
      RETURN.
    ENDIF.

    auth_key = fee * 100.
  ENDMETHOD.
ENDCLASS.
```

</details>

Declare `is_booking_fee_authorized` in `lhc_Travel` and implement it. It converts the fee into the 16-digit key used by the authorization object, then lets `AUTHORITY-CHECK` evaluate the user's authorized value range for activity `02`:

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]
    METHODS is_booking_fee_authorized
      IMPORTING fee             TYPE /dmo/booking_fee
      RETURNING VALUE(is_allowed) TYPE abap_bool.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]
  METHOD is_booking_fee_authorized.
    IF fee < 0.
      RETURN.
    ENDIF.

    DATA(fee_auth_key) = lcl_booking_fee_auth=>to_auth_key( fee ).

    AUTHORITY-CHECK OBJECT 'ZDMO_U_AU'
      ID 'ZDMO_BFEE' FIELD fee_auth_key
      ID 'ACTVT'     FIELD '02'.
    is_allowed = xsdbool( sy-subrc = 0 ).
  ENDMETHOD.
```

> [!TIP]
> Do not hardcode the numeric limit (for example, 10,000) in ABAP. Define it as the value range of `ZDMO_BFEE` in the business role. This differentiates Agent and Intern without role-specific `IF`/`ELSE` logic.

Now add the methods that call `is_booking_fee_authorized`.

`copyBookingFeeForEdit` already exists in the template but copies unconditionally. Replace the method body with the version below, which adds the authorization gate before the `MODIFY`:

```abap
METHOD copyBookingFeeForEdit.
  READ ENTITIES OF ZAU_R_TRAVEL### IN LOCAL MODE
    ENTITY Travel FIELDS ( BookingFeeForEdit ) WITH CORRESPONDING #( keys )
    RESULT DATA(travels).

  DELETE travels WHERE BookingFeeForEdit IS INITIAL.
  LOOP AT travels ASSIGNING FIELD-SYMBOL(<travel>).
    IF is_booking_fee_authorized( <travel>-BookingFeeForEdit ) = abap_false.
      DELETE travels.
    ENDIF.
  ENDLOOP.
  IF travels IS INITIAL.
    RETURN.
  ENDIF.

  MODIFY ENTITIES OF ZAU_R_TRAVEL### IN LOCAL MODE
    ENTITY Travel UPDATE FIELDS ( BookingFee )
    WITH VALUE #( FOR travel IN travels
                  ( %tky = travel-%tky BookingFee = travel-BookingFeeForEdit ) )
    REPORTED DATA(update_reported).
ENDMETHOD.
```

`validateBookingFeeForEdit` is a genuinely new method. Its BDEF declaration is already in the section 2.1 listing; implement the method body from scratch as shown below.

The BDEF from section 2.1 also declares two prechecks (`create ( precheck )` / `update ( precheck )`) and instance feature control (`field ( features : instance ) AgencyUUID, BookingFeeForEdit`), so the pool needs `precheck_create`, `precheck_update`, and `get_instance_features` too. All three build on `read_agencies` / `is_country_authorized`, which you add in section 3.1.2, so the cleanest path is to jump ahead and take their finished versions from there (or from `/DMO/FLIGHT_AUTH`) in one pass. If you prefer to activate now and return later, give them empty bodies (no entries added to `failed`/`reported`) so the pool compiles, then complete them in section 3.1.2.

Signatures:

<details>
<summary><strong>🔵 Click to expand: Travel pool: <code>validateBookingFeeForEdit</code> signatures + implementation</strong></summary>

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS validateBookingFeeForEdit FOR VALIDATE ON SAVE
      IMPORTING keys FOR Travel~validateBookingFeeForEdit.

    METHODS precheck_create FOR PRECHECK IMPORTING entities FOR CREATE Travel.
    METHODS precheck_update FOR PRECHECK IMPORTING entities FOR UPDATE Travel.

    METHODS get_instance_features FOR INSTANCE FEATURES
      IMPORTING keys REQUEST requested_features FOR Travel RESULT result.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD validateBookingFeeForEdit.
    READ ENTITIES OF ZAU_R_TRAVEL### IN LOCAL MODE
      ENTITY Travel FIELDS ( BookingFeeForEdit ) WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    LOOP AT travels INTO DATA(travel).
      " Reset any previous message in this state area for the row.
      APPEND VALUE #( %tky        = travel-%tky
                      %state_area = 'VALIDATE_BOOKING_FEE_FOR_EDIT' ) TO reported-travel.

      IF travel-BookingFeeForEdit IS INITIAL.
        CONTINUE.
      ENDIF.
      IF is_booking_fee_authorized( travel-BookingFeeForEdit ) = abap_true.
        CONTINUE.
      ENDIF.

      APPEND VALUE #( %tky = travel-%tky ) TO failed-travel.
      APPEND VALUE #( %tky                       = travel-%tky
                      %state_area                = 'VALIDATE_BOOKING_FEE_FOR_EDIT'
                      %element-BookingFeeForEdit = if_abap_behv=>mk-on
                      %msg = new_message( id = '/DMO/CM_FLIGHT_AU' number = '002'
                                          severity = if_abap_behv_message=>severity-error )
                    ) TO reported-travel.
    ENDLOOP.
  ENDMETHOD.
  [...]
ENDCLASS.
```

</details>

The `%state_area` on both appended entries matters: it lets a later, passing validation run clear the earlier error for the same row instead of leaving a stale message behind.

---

### 3. Agency authorization

Sections 3.1 and 3.2 both revolve around the Agency. Section 3.1 restricts *which* agency a user may pick for a Travel; section 3.2 then adds a deliberate exception, an administrative action that assigns agencies while bypassing the checks.

Both build on the same idea: *where* along a request an authorization check runs decides whether it can be bypassed. So before implementing either section, it helps to see how the authorization gates fire during a request.

```mermaid
%%{init: {"theme": "base", "themeVariables": {
  "fontFamily": "Segoe UI, sans-serif",
  "primaryColor": "#F4F7FA",
  "primaryBorderColor": "#52606D",
  "primaryTextColor": "#172B4D",
  "lineColor": "#52606D",
  "signalColor": "#334E68",
  "actorBkg": "#E8F1F8",
  "actorBorder": "#486581",
  "actorTextColor": "#102A43",
  "activationBkgColor": "#F6C453",
  "activationBorderColor": "#B7791F",
  "noteBkgColor": "#D9EAF7",
  "noteBorderColor": "#486581",
  "noteTextColor": "#102A43"
}}}%%

sequenceDiagram
  autonumber

  participant Stream
  participant Buffer
  participant DB

  Note over Stream,DB: INTERACTION PHASE

  rect rgb(255, 247, 224)
    Stream->>Stream: Precheck<br/>(auth check)
  end

  Stream->>Buffer: Edit request
  activate Buffer

  rect rgb(255, 247, 224)
    Buffer->>Buffer: Instance authorization<br/>(auth check)
  end

  Buffer-->>Stream: Edit accepted
  deactivate Buffer

  Stream->>Buffer: write
  activate Buffer
  Buffer-->>Stream: write confirmed
  deactivate Buffer

  Note over Stream,DB: SAVE SEQUENCE

  Stream->>Buffer: Save request
  activate Buffer

  rect rgb(255, 247, 224)
    Buffer->>Buffer: Validation<br/>(auth check)
  end

  Buffer->>DB: Save
  activate DB
  DB-->>Buffer: Save confirmed
  deactivate DB

  Buffer-->>Stream: Save confirmed
  deactivate Buffer
```

> [!NOTE]
> This diagram is heavily simplified. It shows only the handful of gates relevant to this scenario, in a single idealized edit-then-save round trip.

The diagram traces a single edit-then-save round trip through three participants: the **Stream** (the OData request coming from the UI), the **Buffer** (the RAP transactional buffer, where your behavior-pool handlers run), and the **DB** (the database).

- **Precheck** runs first, on the edit request, and can reject a create or update outright before it is ever accepted into the buffer.
- **Instance authorization** then decides whether the user may change this specific instance. If it allows the request, the edit is accepted and the user can work on the draft.
- On **Save request**, the **validation** runs as the last gate. Only if it passes does the buffer write to the **DB** and confirm the save back to the UI.

Notice that the diagram groups these steps into two phases: an **Interaction phase** (the edit request, precheck, instance authorization, and the writes into the buffer) and a **Save sequence** (the save request, validation, and the write to the database). This grouping is not just cosmetic: the two phases behave differently when a caller runs in `PRIVILEGED` mode (as the cross-BO action in section 3.2 does). The **Interaction phase** runs *per request*: a given round trip through it can be privileged, in which case its auth checks (precheck and instance authorization) are bypassed and always succeed. The **Save sequence** runs *once, later*, over whatever has accumulated in the buffer. Between the last interaction and the save, several interaction-phase round trips may have happened, some privileged and some not, so by the time the validation runs the framework can no longer tell whether the data got there through a privileged path or a normal one.

The consequence shapes where you place an authorization check. A check in the **precheck or instance authorization** can be cleanly skipped by a privileged caller, but a check in the **validation** cannot be bypassed the same way, because the save no longer knows the privileged context. So put a check in the interaction phase if privileged callers should be able to bypass it, and put it in the validation if it must always run, privileged or not. Section 3.2 relies on exactly this: it assigns an agency through a privileged path so the interaction-phase checks are skipped, while the fee validation on save still holds.

With that groundwork in place, start with section 3.1.

#### 3.1. Implement ValueHelp restriction for Agency

*Authorization levels in this section: **Read** (on the value help) and **Instance** + **Precheck** (on Travel).*

The rule here is that a user may only choose agencies from authorized countries.

Do not hardcode an excluded country. Reuse the existing `ZDMO_TRVL` authorization object and its `ZDMO_CNTRY` field so that the business role determines the countries available to each role. The same `is_country_authorized` check is used by the value help, precheck, feature control, and draft resume.

##### 3.1.1 The restricted value-help view

`ZAU_I_AGENCYVH###` already exists in your copy of `ZWORKSHOP_###_AUTH`, with the same fields and annotations shown below, except `@AccessControl.authorizationCheck` currently reads `#NOT_REQUIRED`. Flip it to `#CHECK`, then add the DCL role, which is genuinely new. The value help enforces the restriction with `aspect pfcg_auth` against `ZDMO_TRVL`/`ZDMO_CNTRY`, using the same mechanism as section 1, not a literal `<> 'DE'`:

```
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Agency value help (DCL restricted)'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.resultSet.sizeCategory: #XS
@Search.searchable: true
define view entity ZAU_I_AGENCYVH### as select from ZAU_R_AGENCY###
{
  @UI.hidden: true
  key AgencyUUID,
      @Search.defaultSearchElement: true
      @ObjectModel.text.element: [ 'CountryCode' ]
      @UI.textArrangement: #TEXT_LAST
      AgencyID,
      CountryCode
}
```

```
@EndUserText.label: 'Read access Agency value help'
@MappingRole: true
define role ZAU_I_AGENCYVH### {
  grant select on ZAU_I_AGENCYVH###
    where (CountryCode) = aspect pfcg_auth( ZDMO_TRVL, ZDMO_CNTRY, ACTVT = '03' );
}
```

##### 3.1.2 The same check, reused in the `Travel` behavior pool

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS is_country_authorized
      IMPORTING country           TYPE land1
      RETURNING VALUE(is_allowed) TYPE abap_bool.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD is_country_authorized.
    AUTHORITY-CHECK OBJECT 'ZDMO_TRVL'
      ID 'ZDMO_CNTRY' FIELD country
      ID 'ACTVT'      FIELD '03'.
    is_allowed = xsdbool( sy-subrc = 0 ).
  ENDMETHOD.
  [...]
ENDCLASS.
```

The value help `ZAU_I_AGENCYVH###` is **already bound** to `AgencyUUID` in the Travel projection view (`ZAU_C_TRAVEL###`), because the `@Consumption.valueHelpDefinition` annotation ships in the template, so no projection change is required here. The binding starts enforcing the country restriction automatically once you add the DCL role above. Open `ZAU_C_TRAVEL###` in ADT and confirm the `AgencyUUID` field carries this binding:

```
@Consumption.valueHelpDefinition: [ {
  entity.name: 'ZAU_I_AGENCYVH###',
  entity.element: 'AgencyUUID',
  useForValidation: true
} ]
@ObjectModel.text.element: [ 'AgencyID' ]
@UI.textArrangement: #TEXT_ONLY
AgencyUUID,
```

To determine an agency's country independently of value-help restrictions, `read_agencies` in the starting class selects directly from `ZAU_R_AGENCY###`, and its result is passed to `is_country_authorized`. Its declaration looks like this:

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS read_agencies
      IMPORTING agency_uuids      TYPE ty_agency_lookups
      RETURNING VALUE(agencies)   TYPE ty_agencies.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]
```

Both `is_country_authorized` and `read_agencies` live in the **CCIMP include** of `ZAU_BP_R_TRAVEL###` (the *Local Types* tab in the class editor). The `read_agencies` declaration and its Agency-UUID deduplication logic already exist in the template, so you only need to change one line: add `WITH PRIVILEGED ACCESS` to its `SELECT`. This lets the check always read every agency's country, even if someone later puts a read restriction on the Agency entity itself. Without it, the country lookup would be filtered by the caller's own authorizations and could miss an agency it needs to check. Replace the existing `SELECT FROM ZAU_R_AGENCY###` line in your pool with:

```abap
  SELECT FROM ZAU_R_AGENCY### WITH PRIVILEGED ACCESS
    FIELDS AgencyUUID, CountryCode
    FOR ALL ENTRIES IN @requested_agencies
    WHERE AgencyUUID = @requested_agencies-agencyuuid
    INTO TABLE @agencies.
```

`ty_agency_lookups` is a `STANDARD TABLE WITH EMPTY KEY` for input, where duplicates are allowed. `ty_agencies` is a `SORTED TABLE WITH UNIQUE KEY agencyuuid` for output. See [Pitfall 5](#5-deduplicate-lookup-tables-built-from-parent-side-loops) for the reason for this distinction. Four call sites in the reference implementation use `read_agencies` and `is_country_authorized` together:

- `get_instance_authorizations`: the main gate; both `%update` and `%delete` on a Travel require the assigned agency's country to be authorized
- `precheck_create` / `precheck_update`: rejects assignment of an agency from an unauthorized country, in addition to the value-help restriction
- `get_instance_features`: makes `AgencyUUID` read-only once an unauthorized-country agency is already assigned, and makes `BookingFeeForEdit` read-only when the current `BookingFee` is above the authorized range
- `resume` (draft): the reference overrides the normally-managed `Resume` draft action to re-run the country check when an edit-draft is resumed, so the rule holds if the user's authorization changed in between. The BDEF declaration and implementation are shown at the end of section 3.1.2.

`get_instance_authorizations` is shown in full because it also reports message `001`, which the prechecks use when the country authorization check fails:

<details>
<summary><strong>🔵 Click to expand: Travel pool: <code>get_instance_authorizations</code> full implementation (country + delete gate)</strong></summary>

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR Travel RESULT result.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD get_instance_authorizations.
    READ ENTITIES OF ZAU_R_TRAVEL### IN LOCAL MODE
      ENTITY Travel FIELDS ( AgencyUUID ) WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    DATA(agencies) = read_agencies( VALUE #( FOR travel_instance IN travels
                                            ( agencyuuid = travel_instance-AgencyUUID ) ) ).

    LOOP AT travels INTO DATA(travel).
      DATA(country_authorization) = COND #(
        WHEN travel-AgencyUUID IS INITIAL
          THEN if_abap_behv=>auth-allowed
        WHEN line_exists( agencies[ agencyuuid = travel-AgencyUUID ] )
         AND is_country_authorized(
               agencies[ agencyuuid = travel-AgencyUUID ]-countrycode ) = abap_true
          THEN if_abap_behv=>auth-allowed
        ELSE if_abap_behv=>auth-unauthorized ).

      DATA(delete_authorization) = COND #(
        WHEN travel-AgencyUUID IS INITIAL
          THEN if_abap_behv=>auth-allowed
        WHEN country_authorization = if_abap_behv=>auth-allowed
         AND has_change_authorization( '06' ) = abap_true
          THEN if_abap_behv=>auth-allowed
        ELSE if_abap_behv=>auth-unauthorized ).

      APPEND VALUE #( %tky         = travel-%tky
                      %update      = country_authorization
                      %delete      = delete_authorization
                      %action-Edit = country_authorization ) TO result.

      IF country_authorization = if_abap_behv=>auth-unauthorized.
        APPEND VALUE #( %tky                = travel-%tky
                        %element-AgencyUUID = if_abap_behv=>mk-on
                        %msg                = new_message(
                                                id       = '/DMO/CM_FLIGHT_AU'
                                                number   = '001'
                                                severity = if_abap_behv_message=>severity-error )
                      ) TO reported-travel.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.
  [...]
ENDCLASS.
```

</details>

Note `delete_authorization` layers a *second* check (`has_change_authorization( '06' )`, activity `06` = delete) on top of the country check; delete requires both.

> [!TIP]
> <a id="ref-pitfall-5"></a>All four call sites resolve the agency country for multiple Travels. `read_agencies` removes duplicate Agency UUIDs before the query; see [Pitfall 5](#5-deduplicate-lookup-tables-built-from-parent-side-loops) for details.

> [!TIP]
> `@ObjectModel.text.element` together with `@UI.textArrangement: #TEXT_LAST` on the semantic ID field (`AgencyID`) displays `AgencyID (CountryCode)` instead of the technical `AgencyUUID` in the value help and selected value.

`precheck_create` and `precheck_update` (the second call site) reject an agency from an unauthorized country before the record reaches the determination or persistence. A precheck appends directly to `failed` and `reported`; for the create case there is no key yet, so `%cid` (client-defined ID) is used instead of `%tky`:

<details>
<summary><strong>🔵 Click to expand: Travel pool: <code>precheck_create</code> + <code>precheck_update</code> implementations</strong></summary>

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS precheck_create FOR PRECHECK
      IMPORTING entities FOR CREATE Travel.

    METHODS precheck_update FOR PRECHECK
      IMPORTING entities FOR UPDATE Travel.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD precheck_create.
    cl_abap_behv_aux=>get_current_context(
      IMPORTING privileged = DATA(is_privileged) ).
    IF is_privileged = abap_true.
      RETURN.
    ENDIF.

    DATA(agencies) = read_agencies( VALUE #( FOR e IN entities ( agencyuuid = e-AgencyUUID ) ) ).

    LOOP AT entities INTO DATA(entity) WHERE %control-AgencyUUID = if_abap_behv=>mk-on.
      IF NOT line_exists( agencies[ agencyuuid = entity-AgencyUUID ] ).
        CONTINUE.
      ENDIF.
      DATA(country) = agencies[ agencyuuid = entity-AgencyUUID ]-countrycode.
      IF is_country_authorized( country ) = abap_true.
        CONTINUE.
      ENDIF.

      APPEND VALUE #( %cid = entity-%cid ) TO failed-travel.
      APPEND VALUE #( %cid                = entity-%cid
                      %element-AgencyUUID = if_abap_behv=>mk-on
                      %msg                = new_message(
                                              id       = '/DMO/CM_FLIGHT_AU'
                                              number   = '001'
                                              severity = if_abap_behv_message=>severity-error )
                    ) TO reported-travel.
    ENDLOOP.
  ENDMETHOD.

  METHOD precheck_update.
    cl_abap_behv_aux=>get_current_context(
      IMPORTING privileged = DATA(is_privileged) ).
    IF is_privileged = abap_true.
      RETURN.
    ENDIF.

    DATA(agencies) = read_agencies( VALUE #( FOR e IN entities ( agencyuuid = e-AgencyUUID ) ) ).

    LOOP AT entities INTO DATA(entity) WHERE %control-AgencyUUID = if_abap_behv=>mk-on.
      IF NOT line_exists( agencies[ agencyuuid = entity-AgencyUUID ] ).
        CONTINUE.
      ENDIF.
      DATA(country) = agencies[ agencyuuid = entity-AgencyUUID ]-countrycode.
      IF is_country_authorized( country ) = abap_true.
        CONTINUE.
      ENDIF.

      APPEND VALUE #( %tky = entity-%tky ) TO failed-travel.
      APPEND VALUE #( %tky                = entity-%tky
                      %element-AgencyUUID = if_abap_behv=>mk-on
                      %msg                = new_message(
                                              id       = '/DMO/CM_FLIGHT_AU'
                                              number   = '001'
                                              severity = if_abap_behv_message=>severity-error )
                    ) TO reported-travel.
    ENDLOOP.
  ENDMETHOD.
  [...]
ENDCLASS.
```

</details>

> [!IMPORTANT]
> The `create ( precheck )` and `update ( precheck )` declarations in section 2.1 **require** these handlers to be implemented. Omitting either one causes a runtime dump on the first create or update request, following the same pattern as [Pitfall 4](#4-get-global-authorization-is-mandatory-the-moment-its-declared).

`get_instance_features` (the third call site) makes `AgencyUUID` read-only when the currently assigned agency is already from an unauthorized country, and makes `BookingFeeForEdit` read-only when the current `BookingFee` is above the authorized range. This prevents a user from swapping an out-of-authorization assignment for another one, or editing a fee they are not authorized for, while still in the same edit session:

<details>
<summary><strong>🔵 Click to expand: Travel pool: <code>get_instance_features</code> implementation (AgencyUUID + BookingFeeForEdit read-only gates)</strong></summary>

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS get_instance_features FOR INSTANCE FEATURES
      IMPORTING keys REQUEST requested_features FOR Travel RESULT result.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD get_instance_features.
    READ ENTITIES OF ZAU_R_TRAVEL### IN LOCAL MODE
      ENTITY Travel FIELDS ( AgencyUUID BookingFee ) WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    DATA(agencies) = read_agencies( VALUE #( FOR t IN travels ( agencyuuid = t-AgencyUUID ) ) ).

    result = VALUE #( FOR travel IN travels
                      ( %tky                     = travel-%tky
                        %field-AgencyUUID        = COND #(
                                                       WHEN NOT line_exists( agencies[ agencyuuid = travel-AgencyUUID ] )
                                                         THEN if_abap_behv=>fc-f-unrestricted
                                                       WHEN is_country_authorized(
                                                              agencies[ agencyuuid = travel-AgencyUUID ]-countrycode ) = abap_true
                                                         THEN if_abap_behv=>fc-f-unrestricted
                                                       ELSE if_abap_behv=>fc-f-read_only )
                        %field-BookingFeeForEdit = COND #(
                                                       WHEN travel-BookingFee IS INITIAL
                                                         THEN if_abap_behv=>fc-f-unrestricted
                                                       WHEN is_booking_fee_authorized(
                                                              travel-BookingFee ) = abap_true
                                                         THEN if_abap_behv=>fc-f-unrestricted
                                                       ELSE if_abap_behv=>fc-f-read_only ) ) ).
  ENDMETHOD.
  [...]
ENDCLASS.
```

</details>

> [!IMPORTANT]
> The `field ( features : instance ) AgencyUUID, BookingFeeForEdit` declaration added in section 2.1 **requires** this handler to be implemented. Omitting it causes a runtime dump the first time Fiori Elements renders a Travel form, identical in character to [Pitfall 4](#4-get-global-authorization-is-mandatory-the-moment-its-declared). Implement `get_instance_features` at the same time you add the BDEF clause.

The fourth call site is the draft `resume` handler. `RESUME` is **normally fully managed**: the framework handles re-entry into an edit session without any pool implementation. The reference deliberately overrides this with a custom check that re-runs `is_country_authorized` on resume. Without the override, a user whose country authorization was revoked since they last saved the draft can resume and submit it without the restriction being re-evaluated.

You already switched the BDEF declaration to `draft action Resume with additional implementation` back in section 2.1; that keyword is what makes the framework call the `resume` method below in addition to the standard managed resume. Now add the method itself.

> [!WARNING]
> If the BDEF still reads plain `draft action Resume;`, the `resume` method is **never called**, and this fails silently: no syntax error, no activation error, no dump. The country re-check simply does not run. Make sure the declaration reads `draft action Resume with additional implementation` (as shown in the full BDEF in section 2.1).

<details>
<summary><strong>🔵 Click to expand: Travel pool: <code>resume</code> draft-action override (country re-check on resume)</strong></summary>

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS resume FOR MODIFY
      IMPORTING keys FOR ACTION Travel~Resume.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD resume.
    READ ENTITIES OF ZAU_R_TRAVEL### IN LOCAL MODE
      ENTITY Travel FIELDS ( AgencyUUID ) WITH CORRESPONDING #( keys )
      RESULT DATA(travels).

    DATA(agencies) = read_agencies( VALUE #( FOR t IN travels ( agencyuuid = t-AgencyUUID ) ) ).

    LOOP AT travels INTO DATA(travel).
      IF NOT line_exists( agencies[ agencyuuid = travel-AgencyUUID ] ).
        CONTINUE.
      ENDIF.
      DATA(country) = agencies[ agencyuuid = travel-AgencyUUID ]-countrycode.
      IF is_country_authorized( country ) = abap_true.
        CONTINUE.
      ENDIF.

      APPEND VALUE #( %tky = travel-%tky ) TO failed-travel.
      APPEND VALUE #( %tky                = travel-%tky
                      %element-AgencyUUID = if_abap_behv=>mk-on
                      %msg                = new_message(
                                              id       = '/DMO/CM_FLIGHT_AU'
                                              number   = '001'
                                              severity = if_abap_behv_message=>severity-error )
                    ) TO reported-travel.
    ENDLOOP.
  ENDMETHOD.
  [...]
ENDCLASS.
```

</details>

---

#### 3.2. Implement Action "Assign to Travel"

*This section deliberately **bypasses** the levels built so far.*

Everything up to now added restrictions. This last piece is the counterpoint: one administrative action that is *allowed* to ignore them. `Agency` is its own root entity, not a Travel child. Assigning one to a Travel is therefore a **cross-BO action**: an action on `Agency` that writes a field on `Travel`.

<a id="ref-pitfall-3"></a>The reference implementation executes this cross-BO write in **`PRIVILEGED` mode**. Assigning an agency is an administrative operation that bypasses Travel read access (`ZDMO_R_AU`), fee authorization (`ZDMO_U_AU`), and country authorization (`ZDMO_TRVL`) for this action. `IN LOCAL MODE` is restricted to a BO's own behavior pool and is not valid for cross-BO EML. `PRIVILEGED` is valid across BO boundaries only when the target entity explicitly enables it. See [Pitfall 3](#3-cross-bo-actions-must-not-run-in-local-mode-but-privileged-is-a-valid-alternative) for the distinction.

##### 3.2.1 Opt Travel into privileged access

`ZAU_R_TRAVEL###`'s own BDEF needs three coordinated declarations: `define authorization context TravelPrivileged` names the authorization objects a privileged caller is allowed to bypass; `with privileged mode disabling TravelPrivileged` activates the mechanism, binding it to that named context; and `define own authorization context by privileged mode` is a security-governance declaration that enumerates the complete set of authorization objects this BO owns, so the framework can reason about what a privileged call actually bypasses:

```
managed implementation in class ZAU_BP_R_TRAVEL### unique;
strict ( 2 );
with draft;

with privileged mode disabling TravelPrivileged;
define authorization context TravelPrivileged
  { 'ZDMO_R_AU'; 'ZDMO_U_AU'; 'ZDMO_TRVL'; }
define own authorization context by privileged mode;

define behavior for ZAU_R_TRAVEL### alias Travel
draft table ZAU_R_TRAVEL_D###
...
authorization master ( global, instance )
{
  ...
}
```

Without `with privileged mode disabling TravelPrivileged` and the context definition, the framework rejects `PRIVILEGED` access to Travel from another BO's behavior pool. Note: the blanket form `with privileged mode` (without `disabling <context>`) is deprecated; always use `with privileged mode disabling <context>`.

##### 3.2.2 The unrestricted projection, action parameter, and BDEF

`ZAU_C_AGENCY_UI###` is the root UI projection for `Agency`. Its `@AccessControl.authorizationCheck` stays `#NOT_REQUIRED`, as Agency has no read restriction of its own (only the value help in section 3.1 filters by country). Neither it nor its base table entity `ZAU_R_AGENCY###` gets a DCL role. **Both views already exist in your template package unchanged, so no modifications are needed to them for this section.** They are shown here for orientation only.

<details>
<summary><strong>🔵 Click to expand: Agency UI projection view: <code>ZAU_C_AGENCY_UI###</code> (pre-existing, no changes needed)</strong></summary>

```
@Metadata.allowExtensions: true
@Metadata.ignorePropagatedAnnotations: true
@EndUserText.label: 'Agency projection (UI)'
@ObjectModel.semanticKey: [ 'AgencyID' ]
@AccessControl.authorizationCheck: #NOT_REQUIRED
define root view entity ZAU_C_AGENCY_UI###
  provider contract TRANSACTIONAL_QUERY
  as projection on ZAU_R_AGENCY###
{
  key AgencyUUID,
      AgencyID,
      CountryCode,
      @Semantics.user.createdBy: true
      LocalCreatedBy,
      @Semantics.systemDateTime.createdAt: true
      LocalCreatedAt,
      @Semantics.user.localInstanceLastChangedBy: true
      LocalLastChangedBy,
      @Semantics.systemDateTime.localInstanceLastChangedAt: true
      LocalLastChangedAt
}
```

</details>

Use a small abstract entity to hold the action's non-key input (the target Travel), with a value help so the UI offers a search. Create it in ADT via **New → Other ABAP Repository Object → Core Data Services → Data Definition**, choose object type **Abstract Entity**, and name it `ZAU_A_ASSIGNAGENCY###`:

```
@EndUserText.label: 'Assign agency action parameter'
define abstract entity ZAU_A_ASSIGNAGENCY###
{
  @Consumption.valueHelpDefinition: [ {
    entity.name: 'ZAU_C_TRAVEL###',
    entity.element: 'TravelID',
    useForValidation: true
  } ]
  TravelID : /dmo/travel_id;
}
```

The Agency base BDEF starts from a minimal template (only `lock master`, `etag`, and an empty behavior block, with no `strict`, no `authorization master`, and no CRUD operations). The following diff shows **everything** that must be added for section 3.2:

```diff
 managed implementation in class ZAU_BP_R_AGENCY### unique;
+strict ( 2 );
 
 define behavior for ZAU_R_AGENCY### alias Agency
 lock master
 etag master LocalLastChangedAt
+authorization master ( global )
 {
   field ( readonly )
    AgencyUUID,
    LocalCreatedBy,
    LocalCreatedAt,
    LocalLastChangedBy,
    LocalLastChangedAt;
 
+  field ( numbering : managed )
+   AgencyUUID;
+
+  create;
+  update;
+  delete;
+
+  action ( authorization : update ) assignToTravel parameter ZAU_A_ASSIGNAGENCY### result [1] $self;
 }
```

> [!TIP]
> After adding `authorization master ( global )`, use **Ctrl+1** on the resulting error in the behavior pool to generate the `get_global_authorizations` stub.

<details>
<summary><strong>🔵 Click to expand: Agency base BDEF: <code>ZAU_R_AGENCY###</code> (full result after changes)</strong></summary>

```
managed implementation in class ZAU_BP_R_AGENCY### unique;
strict ( 2 );

define behavior for ZAU_R_AGENCY### alias Agency
lock master
etag master LocalLastChangedAt
authorization master ( global )
{
  field ( readonly )
   AgencyUUID,
   LocalCreatedBy,
   LocalCreatedAt,
   LocalLastChangedBy,
   LocalLastChangedAt;

  field ( numbering : managed )
   AgencyUUID;

  create;
  update;
  delete;

  action ( authorization : update ) assignToTravel parameter ZAU_A_ASSIGNAGENCY### result [1] $self;
}
```

</details>

The projection BDEF exposes the operations declared by the base BDEF. A pass-through projection requires no implementation class:

```
projection;
strict ( 2 );

define behavior for ZAU_C_AGENCY_UI### alias Agency
{
  use create; use update; use delete;
  use action assignToTravel;
}
```

##### 3.2.3 `Agency` behavior pool: `GET GLOBAL AUTHORIZATION`, then the `PRIVILEGED` cross-BO write

`lhc_Agency` implements two methods: a permissive `get_global_authorizations` handler (~6 lines, required the moment `authorization master ( global )` is declared (see [Pitfall 4](#4-get-global-authorization-is-mandatory-the-moment-its-declared))) and the `assignToTravel` action (~60 lines), which resolves the target Travel UUID, performs the privileged cross-BO write, forwards any error messages, and reads back the updated `Agency` record for the action result.

<details>
<summary><strong>🔵 Click to expand: Full <code>lhc_Agency</code> class: <code>get_global_authorizations</code> + <code>assignToTravel</code></strong></summary>

```abap
CLASS lhc_Agency DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Agency RESULT result.

    METHODS assignToTravel FOR MODIFY
      IMPORTING keys FOR ACTION Agency~assignToTravel RESULT result.
ENDCLASS.

CLASS lhc_Agency IMPLEMENTATION.

  METHOD get_global_authorizations.
    IF requested_authorizations-%create = if_abap_behv=>mk-on.
      result-%create = if_abap_behv=>auth-allowed.
    ENDIF.
    IF requested_authorizations-%update = if_abap_behv=>mk-on.
      result-%update = if_abap_behv=>auth-allowed.
    ENDIF.
    IF requested_authorizations-%delete = if_abap_behv=>mk-on.
      result-%delete = if_abap_behv=>auth-allowed.
    ENDIF.
  ENDMETHOD.

  METHOD assignToTravel.
    READ ENTITIES OF ZAU_R_AGENCY### IN LOCAL MODE
      ENTITY Agency FIELDS ( AgencyUUID ) WITH CORRESPONDING #( keys )
      RESULT DATA(agencies).

    LOOP AT keys INTO DATA(action_key).
      DATA(agency_uuid) = VALUE #( agencies[ %tky = action_key-%tky ]-AgencyUUID OPTIONAL ). "#ATC: VALUE...OPTIONAL is intentional; handles not-found without exception

      SELECT SINGLE FROM ZAU_R_TRAVEL### WITH PRIVILEGED ACCESS
        FIELDS UUID
        WHERE TravelID = @action_key-%param-TravelID
        INTO @DATA(target_uuid).

      IF sy-subrc <> 0 OR agency_uuid IS INITIAL.
        APPEND VALUE #( %tky = action_key-%tky ) TO failed-agency.
        APPEND VALUE #( %tky = action_key-%tky
                        %msg = new_message_with_text(
                                 severity = if_abap_behv_message=>severity-error
                                 text     = 'Travel ID not found or agency is invalid' )
                      ) TO reported-agency.
        CONTINUE.
      ENDIF.

      MODIFY ENTITIES OF ZAU_R_TRAVEL### PRIVILEGED
        ENTITY Travel
          UPDATE FIELDS ( AgencyUUID )
          WITH VALUE #( ( %tky-UUID = target_uuid
                          AgencyUUID = agency_uuid ) )
        FAILED   DATA(travel_failed)
        REPORTED DATA(travel_reported).

      LOOP AT travel_reported-travel INTO DATA(travel_report).
        IF travel_report-%msg IS BOUND.
          APPEND VALUE #( %tky = action_key-%tky
                          %msg = travel_report-%msg ) TO reported-agency.
        ENDIF.
      ENDLOOP.

      IF travel_failed IS NOT INITIAL.
        APPEND VALUE #( %tky = action_key-%tky ) TO failed-agency.
        IF travel_reported-travel IS INITIAL.
          APPEND VALUE #( %tky = action_key-%tky
                          %msg = new_message_with_text(
                                   severity = if_abap_behv_message=>severity-error
                                   text     = 'Assignment rejected by target Travel' )
                        ) TO reported-agency.
        ENDIF.
        CONTINUE.
      ENDIF.
    ENDLOOP.

    READ ENTITIES OF ZAU_R_AGENCY### IN LOCAL MODE
      ENTITY Agency ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(agencies_after).

    result = VALUE #( FOR agency IN agencies_after
                      ( %tky   = agency-%tky
                        %param = agency ) ).
  ENDMETHOD.
ENDCLASS.
```

</details>

Because the write uses `WITH PRIVILEGED ACCESS` / `PRIVILEGED`, an Intern can assign an agency to a high-value or otherwise restricted Travel through this action. Travel read and fee restrictions do not apply by design. To restrict this behavior for a role, control `assignToTravel` with its `authorization : update` declaration on the Agency side, or do not enable the `TravelPrivileged` context on Travel.

> [!IMPORTANT]
> `Agency` needs its own `GET GLOBAL AUTHORIZATION` handler the moment its BDEF declares `authorization master ( global )`; see [Pitfall 4](#4-get-global-authorization-is-mandatory-the-moment-its-declared). In the reference build, the action itself worked fine, but the very first Agency list request crashed before it, because that handler was missing.

---

## Verify Your Implementation

All four authorization levels from **The Authorization Model** are now in place: Read filtering via DCL (section 1), Global write blocking (section 1), Instance-level fee and country checks plus Precheck (sections 2 and 3.1), and one deliberate privileged bypass (section 3.2). The two experiences described in **Two Roles, Two Experiences** at the start are the visible result. Log on as each role to confirm them.

The roles and value ranges are listed in the **Business Roles** table at the top of the Development Guide above. Log on with the business user mapped to each role: `codejam-wdf-###@abapcloud.sap` for the Agent role, and `tst-codejam-###@abapcloud.sap` for the Intern role.

### Sections 1 and 2: DCL, global authorization, fee validation

| # | Log on as | Action | Expected |
| --- | --- | --- | --- |
| 1 | Intern | Open the Travel list | Only Travels with `TotalPrice` ≤ 10,000 appear |
| 2 | Intern | Attempt to create or edit a Travel | Create/Edit button absent or disabled; global auth denies `%create`/`%update` |
| 3 | Agent | Edit a Travel; set `BookingFeeForEdit` to a value ≤ 10,000 | Save succeeds; `BookingFee` is updated |
| 4 | Agent | Set `BookingFeeForEdit` to a value > 10,000 | Save blocked; field highlighted; message `002` shown |

### Section 3.1: Agency value-help restriction and instance authorization

| # | Log on as | Action | Expected |
| --- | --- | --- | --- |
| 5 | Agent | Open the Agency value help on a Travel | Only agencies in authorized countries appear |
| 6 | Agent | Assign an agency whose country is not in the authorized range | Precheck blocks the update; message `001` shown |
| 7 | Agent | Open a Travel already assigned to an out-of-authorization agency | `AgencyUUID` field is read-only; message `001` shown |

### Section 3.2: Cross-BO action

| # | Log on as | Action | Expected |
| --- | --- | --- | --- |
| 8 | Intern | Select an Agency; run "Assign to Travel" with a valid Travel ID | Assignment succeeds; `PRIVILEGED` mode bypasses Travel's own read and country restrictions |

> [!NOTE]
> **Why can an Intern call `assignToTravel`?** The action is declared with `authorization : update` on `Agency`. That check is answered by `lhc_Agency.get_global_authorizations`, which unconditionally returns `auth-allowed` for `%update`, so *any* logged-on user passes the gate. The Intern's lack of Travel write authorization is irrelevant here because the write goes via `PRIVILEGED` EML, which bypasses Travel's own authorization. If you want to restrict this action to Agents only, replace the permissive `get_global_authorizations` on Agency with a real authority check, or remove the `TravelPrivileged` context opt-in on the Travel side.

---

## Pitfalls & Lessons Learned

Common pitfalls when implementing authorizations for a RAP BO, recorded from the reference implementation of this scenario.

#### 1. Not every ABAP release supports `aspect pfcg_auth` in DCL

*(referenced from [section 1.2](#ref-pitfall-1))*

`aspect pfcg_auth` in CDS DCL requires ABAP 7.40 SP08 or later. On earlier releases the parser accepts only `aspect user` and literal conditions, and rejects `pfcg_auth` ("Unexpected token 'pfcg_auth'"). Confirm the release with a syntax check before implementing the scenario. If unsupported, differentiate roles only on the modify side (global/instance authorization) and use literal conditions for read filtering.

#### 2. `pfcg_auth` DCL syntax: the field list is positional

*(referenced from [section 1.1](#ref-pitfall-2))*

```
where (<cds_element_1>, <cds_element_2>)
  = aspect pfcg_auth( <object>, <auth_field_1>, <auth_field_2>, ACTVT = '<activity>' );
```

The CDS elements on the left map **positionally** to the mapped auth fields inside the call. Only literal-valued auth fields (`ACTVT = '03'`) skip a slot on the left.

Using an authorization field that is not defined for the specified object causes activation to fail with an error identifying the invalid field or authorization object (exact message wording varies by release).

#### 3. Cross-BO actions must not run `IN LOCAL MODE`, but `PRIVILEGED` is a valid alternative

*(referenced from [section 3.2](#ref-pitfall-3))*

`IN LOCAL MODE` restricts EML to the current BO's behavior pool and bypasses that BO's access control, authorization, feature control, and precheck. The framework rejects it for a cross-BO write because the operand is not valid in that context.

`PRIVILEGED` is the valid cross-BO mechanism and requires opt-in by the target: its BDEF must declare `with privileged mode disabling <context>` and `define authorization context <context> { '<object_1>'; '<object_2>'; ... }`, naming the authorization objects that a privileged caller bypasses. Without this declaration, a `PRIVILEGED` EML call against the BO fails. Use `PRIVILEGED` only where bypassing the target authorization is a business requirement; see section 3.2.

#### 4. `GET GLOBAL AUTHORIZATION` is mandatory the moment it's declared

*(referenced from [section 1.3](#ref-pitfall-4), [section 2.1](#21-bdef-existing-and-required-declarations), [section 3.1.2](#312-the-same-check-reused-in-the-travel-behavior-pool), and [section 3.2.3](#323-agency-behavior-pool-get-global-authorization-then-the-privileged-cross-bo-write))*

Declaring `authorization master ( global )` (or `( global, instance )`) in the BDEF, without implementing the corresponding handler method, compiles and activates without error. It only dumps at runtime, on the first request that needs it (`CX_RAP_HANDLER_NOT_IMPLEMENTED`, message `RAP_RUNTIME006`). Add the handler (even a permissive stub) the moment you add the BDEF clause, not after the first Fiori Elements dump.

This applies equally to `GET INSTANCE AUTHORIZATION` when `( global, instance )` is declared: the instance handler is called on every request that touches a specific record, and its absence also triggers `CX_RAP_HANDLER_NOT_IMPLEMENTED`. Section 1.3 shows a permissive stub for exactly this reason. The same applies to every other handler whose BDEF clause mandates an implementation: `GET INSTANCE FEATURES` (section 3.1.2), `PRECHECK` for create/update (section 3.1.2), and `GET GLOBAL AUTHORIZATION` for Agency (section 3.2.3).

#### 5. Deduplicate lookup tables built from parent-side loops

*(referenced from [section 2.2](#22-travel-behavior-pool-extend-the-existing-determination-add-the-validation-and-the-authorization-check) and [section 3.1.2](#312-the-same-check-reused-in-the-travel-behavior-pool))*

This is a general ABAP table key constraint that shows up acutely in authorization handlers because they typically process multiple instances in one call.

When a helper method resolves related data, such as an agency country, for multiple instances and returns a `SORTED TABLE ... WITH UNIQUE KEY`, define the input as a `STANDARD TABLE` rather than the same unique-keyed type.

Building the input from `VALUE #( FOR row IN rows ( key = row-key ) )` produces duplicates the moment two rows share the same related key, for example two Travels using the same Agency. Inserting those into a unique-keyed table dumps with `ITAB_DUPLICATE_KEY`. This is easy to miss in ABAP Unit tests that only ever create one instance per related key.

#### 6. Authorize a value range, not a hardcoded limit

*(referenced from [section 2](#ref-pitfall-6))*

`AUTHORITY-CHECK OBJECT ... ID 'FIELD' FIELD value` evaluates the value ranges assigned to that field in the business role. For the Booking Fee limit, do not hardcode the amount in ABAP: convert the fee to the authorization-key format and let `AUTHORITY-CHECK` evaluate it with activity `02`. This makes the roles behave differently while the limit remains solely in the business role.

---

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2608/blob/main/README.md#tell-us-what-you-think).
