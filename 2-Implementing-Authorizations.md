## Feature Overview

RAP Business Objects are unprotected by default. Every user who can reach the OData service can read and change every instance. Authorization closes that gap on three independent levels:

- **Global** — is this user allowed to use the BO at all (create/update/delete, via activity `01`/`02`/`06`)?
- **Instance** — is this user allowed to change *this particular* instance, based on a value in one of its fields?
- **Read** — which rows is this user even allowed to see? Enforced via DCL/CDS access control.

A **precheck** adds a fourth, earlier gate: it can reject a create or update before the record ever reaches persistence.

This guide walks through a concrete authorization scenario on the Flight Reference Scenario data model (`Travel` → `Booking`, plus a standalone `Agency` reference entity). It covers:

- an **"Agent"** role that may read and change all Travels and Bookings
- an **"Intern"** role that may read Travels and Bookings but never change them
- a **Booking Fee limit**, driven by the PFCG value range rather than a hardcoded limit:
  - the editable shadow field `BookingFeeForEdit` holds the user input; persisted `BookingFee` remains protected
  - a determination copies an authorized shadow-field value to `BookingFee`
  - a validation rejects an unauthorized value and reports an error to the user
- an **Agency value-help restriction**: users can view all Agencies, but when editing a Travel they can select only Agencies in PFCG-authorized countries
- a cross-BO **"Assign to Travel"** action on `Agency` that deliberately runs in `PRIVILEGED` mode, bypassing Travel's own read/fee/country checks for this one administrative operation

>#### :bulb: Development Effort: **L** :bulb:

### Request Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#ffffff', 'actorBorder': '#202020', 'actorTextColor': '#202020', 'signalColor': '#303030', 'signalTextColor': '#202020', 'activationBkgColor': '#e5a11a', 'activationBorderColor': '#202020', 'labelBoxBkgColor': '#ffffff', 'labelBoxBorderColor': '#202020', 'labelTextColor': '#202020', 'loopTextColor': '#202020'}}}%%
sequenceDiagram
  participant Stream
  participant Cache
  participant DB

  Stream->>Stream: Precheck
  Stream->>Cache: Edit request
  activate Cache
  Cache->>Cache: Authorization handler
  Cache-->>Stream: Edit accepted
  deactivate Cache

  Stream->>Cache: Save request
  activate Cache
  Cache->>Cache: Validation
  Cache->>DB: Save
  activate DB
  DB-->>Cache: Save confirmed
  deactivate DB
  Cache-->>Stream: Save confirmed
  deactivate Cache
```

### Further Reading

- [PFCG Authorizations for CDS-Based Access Control](https://help.sap.com/docs/abap-cloud/abap-rap/pfcg-authorizations-for-access-control) on the SAP Help Portal
- [Authorization Concept for the RAP Business Object](https://help.sap.com/docs/abap-cloud/abap-rap/authorization-concept-for-business-object) — global, instance, and precheck authorization
- [Field Control](https://help.sap.com/docs/abap-cloud/abap-rap/field-control) — read-only fields and instance feature control
- ABAP Keyword Documentation: `AUTHORITY-CHECK`, `GET GLOBAL AUTHORIZATION`, `GET INSTANCE AUTHORIZATION`, `PRECHECK`

### Reference Scenario

For reference, consult the completed implementation in package [`/DMO/FLIGHT_AUTH`](adt://XT7/sap/bc/adt/packages/%2fdmo%2fflight_auth) on XT7. Do not modify this package; copy the pattern into your own package.

---

## Development Guide

### Prerequisites

- Access to the XT7 ABAP system, logged on in ADT
- Your own package to work in: copy [`TEST_ZMO_6550`](adt://XT7/sap/bc/adt/packages/test_zmo_6550), appending your participant number as a suffix (e.g. `TEST_ZMO_6550_042`). Work only in your copy — `TEST_ZMO_6550` itself is the shared template.

> [!IMPORTANT]
> `TEST_ZMO_6550` already contains the generated RAP BO for `Travel` (root, draft-enabled) with a composition child `Booking` and a standalone `Agency` reference entity, exposed as an OData V4 UI service. No BO generation is required.
>
> It also contains the `BookingFeeForEdit` shadow field, the `copyBookingFeeForEdit` determination, the `bookBooking`/`cancelBooking` actions, and the unrestricted `Z000_I_AGENCYVH_AU` value help. Sections 2 and 3a identify the pre-built components and the required additions.

> [!IMPORTANT]
> All four sections below build on the same data model. Do sections 1–3 in order; section 4 needs a second, standalone root entity (`Agency`) and touches Travel from the outside, so build it last.

---

### 1. Implement the "Intern" role with DCL using Travel and Booking

The "Agent" role may read and change all Travels and Bookings. The "Intern" role may only **read** them, and only within a subset that the business decides via PFCG — not via hardcoded ABAP. Two authorization objects drive this contrast. DCL is what actually filters the OData query.

**1.1 Wire the read side in DCL**

PFCG roles `/DMO/AGENT_AU` (Agent read/write) and `/DMO/INTERN_AU` (Intern read-only) are pre-created for you. Both map to authorization objects that the DCL roles reference.

> [!TIP]
> You can display the roles in SAP GUI transaction `PFCG` and inspect their authorization objects in `SU21`; no role configuration is required.

The working syntax for `aspect pfcg_auth` in CDS DCL is:

```
where (<cds_element>) = aspect pfcg_auth( <authorization_object>, <auth_field>, ACTVT = '<activity>' );
```

<a id="ref-pitfall-4"></a>The element list on the left maps positionally to the auth-field list inside `pfcg_auth(...)`: the first auth field named corresponds to the first CDS element, and so on. An auth field written as `FIELD = 'literal'` (like `ACTVT` here) is a fixed check, not a mapped one. See [Pitfall 4](#4-pfcg_auth-dcl-syntax-the-field-list-is-positional) if activation rejects a field with a "not part of object" error.

`Z000_R_TRAVEL_AU` (DCL role for the `Travel` table entity):

```
@EndUserText.label: 'Read access Travel'
@MappingRole: true
define role Z000_R_TRAVEL_AU {
  grant select on Z000_R_TRAVEL_AU
    where (TotalPrice) = aspect pfcg_auth( /DMO/R_AU, /DMO/TPRC, ACTVT = '03' );
}
```

`Z000_R_BOOKING_AU` (DCL role for the `Booking` table entity) combines its own `pfcg_auth` condition with `inheriting conditions from entity`. Because Booking's association back to its parent is named `_Travel` (not `root`), the inherited condition needs `replacing { root with _Travel }` to remap it:

```
@EndUserText.label: 'Read access Booking'
@MappingRole: true
define role Z000_R_BOOKING_AU {
  grant select on Z000_R_BOOKING_AU
    where inheriting conditions from entity Z000_R_TRAVEL_AU
            replacing { root with _Travel }
          and (BookingStatus) = aspect pfcg_auth( /DMO/R_AU, /DMO/BSTTS, ACTVT = '03' );
}
```

Create one matching DCL role per exposed entity:

- The projection views `C_TRAVEL_AU` and `C_BOOKING_AU` each use `inheriting conditions from entity <base>`. They require neither `replacing` nor a second `pfcg_auth` condition because the base role already defines the restrictions.
- The two draft table entities get the same inheritance. The draft Booking role is the one exception: like the active Booking role, it also needs `replacing { root with _Travel }` plus its own `pfcg_auth` condition.

All six entities — `Z000_R_TRAVEL_AU`, `Z000_R_BOOKING_AU`, `Z000_R_TRAVEL_D_AU`, `Z000_R_BOOKING_D_AU`, `Z000_C_TRAVEL_AU`, and `Z000_C_BOOKING_AU` — start out with `@AccessControl.authorizationCheck: #NOT_REQUIRED` in `TEST_ZMO_6550`. Switch every one of them to `#CHECK`. Otherwise a role is defined but never evaluated for that entity.

> [!TIP]
> <a id="ref-pitfall-3"></a>If the parser rejects `aspect pfcg_auth` ("Unexpected token", expects only `aspect user`), the system codeline does not support it. Use a literal condition (`where TotalPrice <= 10000;`) and differentiate Agent and Intern only on the modify side (section 2); see [Pitfall 3](#3-not-every-codeline-supports-aspect-pfcg_auth-in-dcl).

**1.3 Wire the global authorization in the `Travel` behavior pool**

The starting BDEF has no `authorization` clause at all yet — add `authorization master ( global, instance )` right after the `lock`/`etag` lines of `Z000_R_TRAVEL_AU`'s behavior definition (the `instance` part is used later, in section 3a). `GET GLOBAL AUTHORIZATION` decides whether the user may use create, update, delete, or actions on the BO at all. This is what actually stops Intern from writing — independent of the DCL read filter above.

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
      result-%create = COND #( WHEN has_change_authorization( '01' ) = abap_true
                                THEN if_abap_behv=>auth-allowed
                                ELSE if_abap_behv=>auth-unauthorized ).
    ENDIF.

    IF requested_authorizations-%update = if_abap_behv=>mk-on
    OR requested_authorizations-%action-Edit = if_abap_behv=>mk-on.
      DATA(update_result) = COND #( WHEN has_change_authorization( '02' ) = abap_true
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
    AUTHORITY-CHECK OBJECT '/DMO/U_AU'
      ID '/DMO/BFEE' DUMMY
      ID 'ACTVT'      FIELD activity.
    is_allowed = xsdbool( sy-subrc = 0 ).
  ENDMETHOD.
  [...]
ENDCLASS.
```

This uses one method with one parameter (`activity`) for create and update/Edit instead of near-duplicate checks. Delete is allowed globally here and is gated later by the instance-level country and activity `06` checks. Note `%action-Edit` is set alongside `%update` — entering edit mode on a draft-enabled BO is itself gated by the update check.

> [!IMPORTANT]
> <a id="ref-pitfall-6"></a>When a BDEF declares `authorization master ( global )` or `( global, instance )` on an entity, **the behavior pool must implement `GET GLOBAL AUTHORIZATION`**. Omitting the handler does not prevent activation, but causes a runtime dump when Fiori Elements first queries the entity (`CX_SADL_DUMP_APPL_MODEL_ERROR: Handler not implemented; Method: GLOBAL_AUTHORIZATION`). See [Pitfall 6](#6-get-global-authorization-is-mandatory-the-moment-its-declared).

---

### 2. Implement Booking Fee limitation using the `ForEdit` field

Do not validate directly against a client-editable persisted field. If `BookingFee` were editable, an unauthorized value could remain there until the save fails, and consumers outside the behavior layer could not determine whether it passed authorization. Use the **shadow field** `BookingFeeForEdit` for UI input. The determination copies it to the protected `BookingFee` only after its authorization check, and the validation repeats the check on save to report an unauthorized value. Consequently, rejected values do not reach `BookingFee`.

<a id="ref-pitfall-6"></a>The fee limit itself is **not** a hardcoded ABAP constant. Both the determination and validation call one shared helper, `is_booking_fee_authorized`, which converts the fee to the authorization key used by `/DMO/U_AU` and checks the PFCG value range for `/DMO/BFEE`. The business limit (e.g. 10,000 EUR) lives entirely in the PFCG role, not in code. See [Pitfall 6](#6-authorize-a-value-range-not-a-hardcoded-limit) for why this matters.

No data-model changes are required for `BookingFeeForEdit`: `Z000_R_TRAVEL_AU` and its draft counterpart `Z000_R_TRAVEL_D_AU` already declare it alongside `BookingFee`, both with `@Semantics.amount.currencyCode: 'CurrencyCode'`. The required work is to control when its value may be copied to `BookingFee`.

**2.1 BDEF — existing and required declarations**

The starting BDEF already makes `BookingFee` readonly and triggers `copyBookingFeeForEdit`. Section 1.3 adds `authorization master ( global, instance )`. Add the `precheck` declaration for `create`/`update`, `field(features: instance)` for `AgencyUUID` (required by section 3a), and the `validateBookingFeeForEdit` validation.

```diff
 field ( readonly )
  UUID, TravelID, BookingFee, CountryCode, ... ;

 field ( mandatory ) AgencyUUID, CurrencyCode;

+field ( features : instance ) AgencyUUID;
+
 authorization master ( global, instance )

-create;
-update;
+create ( precheck );
+update ( precheck );
 delete;

 determination copyBookingFeeForEdit on modify { create; field BookingFeeForEdit; }
+validation validateBookingFeeForEdit on save { create; field BookingFeeForEdit; }
```

Note that `TotalPrice` is deliberately **not** in the readonly list — end users can set it directly; only `BookingFee` is derived and protected.

**2.2 `Travel` behavior pool — extend the existing determination, add the validation and the authorization check**

`copyBookingFeeForEdit` already exists and already copies the edited fee into the real field unconditionally. Add the highlighted authorization gate so it only copies when the current user is authorized for that exact value — otherwise it silently leaves `BookingFee` untouched (the new validation is what actually surfaces the rejection to the user):

```diff
 METHOD copyBookingFeeForEdit.
   READ ENTITIES OF /dmo/r_travel_au IN LOCAL MODE
     ENTITY Travel FIELDS ( BookingFeeForEdit ) WITH CORRESPONDING #( keys )
     RESULT DATA(travels).

   DELETE travels WHERE BookingFeeForEdit IS INITIAL.
+  LOOP AT travels ASSIGNING FIELD-SYMBOL(<travel>).
+    IF is_booking_fee_authorized( <travel>-BookingFeeForEdit ) = abap_false.
+      DELETE travels.
+    ENDIF.
+  ENDLOOP.
   IF travels IS INITIAL.
     RETURN.
   ENDIF.

   MODIFY ENTITIES OF /dmo/r_travel_au IN LOCAL MODE
     ENTITY Travel UPDATE FIELDS ( BookingFee )
     WITH VALUE #( FOR travel IN travels
                   ( %tky = travel-%tky BookingFee = travel-BookingFeeForEdit ) )
     REPORTED DATA(update_reported).
 ENDMETHOD.
```

`validateBookingFeeForEdit` is a genuinely new method — declare it in the BDEF (section 2.1) and implement it from scratch:

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    [...]

    METHODS validateBookingFeeForEdit FOR VALIDATE ON SAVE
      IMPORTING keys FOR Travel~validateBookingFeeForEdit.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  [...]

  METHOD validateBookingFeeForEdit.
    READ ENTITIES OF /dmo/r_travel_au IN LOCAL MODE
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

The `%state_area` on both appended entries matters: it lets a later, passing validation run clear the earlier error for the same row instead of leaving a stale message behind.

`is_booking_fee_authorized` converts the fee into the 16-digit key used by the authorization object, then lets `AUTHORITY-CHECK` evaluate the user's PFCG value range for activity `02`:

```abap
METHOD is_booking_fee_authorized.
  IF fee < 0.
    RETURN.
  ENDIF.

  DATA(fee_auth_key) = lcl_booking_fee_auth=>to_auth_key( fee ).

  AUTHORITY-CHECK OBJECT '/DMO/U_AU'
    ID '/DMO/BFEE' FIELD fee_auth_key
    ID 'ACTVT'     FIELD '02'.
  is_allowed = xsdbool( sy-subrc = 0 ).
ENDMETHOD.
```

Add the local conversion helper from the reference implementation so the fee is formatted as the `/DMO/BFEE` authorization key expects:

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

> [!TIP]
> Do not hardcode the numeric limit (for example, 10,000) in ABAP. Define it as the value range of `/DMO/BFEE` in the PFCG role. This differentiates Agent and Intern without role-specific `IF`/`ELSE` logic.

---

### 3a. Implement ValueHelp restriction for Agency (no DE)

Do not hardcode an excluded country. Reuse the existing `/DMO/TRVL` authorization object and its `/DMO/CNTRY` field so that PFCG determines the countries available to each role. The same `is_country_authorized` check is used by the value help, precheck, feature control, and draft resume.

**3a.1 The restricted value-help view**

`Z000_I_AGENCYVH_AU` already exists in your copy of `TEST_ZMO_6550`, with the same fields and annotations shown below — except `@AccessControl.authorizationCheck` currently reads `#NOT_REQUIRED`. Flip it to `#CHECK`, then add the DCL role, which is genuinely new. The value help enforces the restriction with `aspect pfcg_auth` against `/DMO/TRVL`/`/DMO/CNTRY` — the same mechanism as section 1, not a literal `<> 'DE'`:

```
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Agency value help (DCL restricted)'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.resultSet.sizeCategory: #XS
@Search.searchable: true
define view entity Z<xx>_I_AGENCYVH_AU as select from Z<xx>_R_AGENCY_AU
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
define role Z<xx>_I_AGENCYVH_AU {
  grant select on Z<xx>_I_AGENCYVH_AU
    where (CountryCode) = aspect pfcg_auth( /DMO/TRVL, /DMO/CNTRY, ACTVT = '03' );
}
```

**3a.2 The same check, reused in the `Travel` behavior pool**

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
    AUTHORITY-CHECK OBJECT '/DMO/TRVL'
      ID '/DMO/CNTRY' FIELD country
      ID 'ACTVT'      FIELD '03'.
    is_allowed = xsdbool( sy-subrc = 0 ).
  ENDMETHOD.
  [...]
ENDCLASS.
```

Bind the value help `Z<xx>_I_AGENCYVH_AU` to `AgencyUUID` in the Travel projection. To determine an agency's country independently of value-help restrictions, `read_agencies` in the starting class selects directly from `Z<xx>_R_AGENCY_AU`. Add `WITH PRIVILEGED ACCESS` so that it can resolve all agency countries if a restriction is introduced on that entity or an upstream entity. Pass the result to `is_country_authorized`:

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

The declaration and the logic that removes duplicate Agency UUIDs already exist as shown above. Only the `SELECT` statement requires `WITH PRIVILEGED ACCESS`:

```diff
 METHOD read_agencies.
   DATA(requested_agencies) = agency_uuids.
   DELETE requested_agencies WHERE agencyuuid IS INITIAL.
   SORT requested_agencies BY agencyuuid.
   DELETE ADJACENT DUPLICATES FROM requested_agencies COMPARING agencyuuid.
   IF requested_agencies IS INITIAL.
     RETURN.
   ENDIF.

-  SELECT FROM /dmo/r_agency_au
+  SELECT FROM /dmo/r_agency_au WITH PRIVILEGED ACCESS
     FIELDS AgencyUUID, CountryCode
     FOR ALL ENTRIES IN @requested_agencies
     WHERE AgencyUUID = @requested_agencies-agencyuuid
     INTO TABLE @agencies.
 ENDMETHOD.
```

`ty_agency_lookups` is a `STANDARD TABLE WITH EMPTY KEY` for input, where duplicates are allowed. `ty_agencies` is a `SORTED TABLE WITH UNIQUE KEY agencyuuid` for output. See [Pitfall 5](#5-deduplicate-lookup-tables-built-from-parent-side-loops) for the reason for this distinction. Four call sites in the reference implementation use `read_agencies` and `is_country_authorized` together:

- `get_instance_authorizations` — the main gate: `%update` *and* `%delete` on a Travel both require the assigned agency's country to be authorized
- `precheck_create` / `precheck_update` — rejects assignment of an agency from an unauthorized country, in addition to the value-help restriction
- `get_instance_features` — makes `AgencyUUID` read-only once an unauthorized-country agency is already assigned
- the draft `resume` handler — re-runs the same check when an edit-draft is resumed, so the rule still holds if the user's authorization changed in between

`get_instance_authorizations` is shown in full because it also reports message `001`, which the prechecks use when the country authorization check fails:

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
    READ ENTITIES OF /dmo/r_travel_au IN LOCAL MODE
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

      APPEND VALUE #( %tky    = travel-%tky
                      %update = country_authorization
                      %delete = delete_authorization ) TO result.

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

Note `delete_authorization` layers a *second* check (`has_change_authorization( '06' )`, activity `06` = delete) on top of the country check — delete needs both.

> [!TIP]
> <a id="ref-pitfall-5"></a>All four call sites resolve the agency country for multiple Travels. `read_agencies` removes duplicate Agency UUIDs before the query; see [Pitfall 5](#5-deduplicate-lookup-tables-built-from-parent-side-loops) for details.

> [!TIP]
> `@ObjectModel.text.element` together with `@UI.textArrangement: #TEXT_LAST` on the semantic ID field (`AgencyID`) displays `AgencyID (CountryCode)` instead of the technical `AgencyUUID` in the value help and selected value.

---

### 3b. Implement Action "Assign to Travel"

`Agency` is its own root entity, not a Travel child. Assigning one to a Travel is therefore a **cross-BO action**: an action on `Agency` that writes a field on `Travel`.

<a id="ref-pitfall-5"></a>The reference implementation executes this cross-BO write in **`PRIVILEGED` mode**. Assigning an agency is an administrative operation that bypasses Travel read access (`/DMO/R_AU`), fee authorization (`/DMO/U_AU`), and country authorization (`/DMO/TRVL`) for this action. `IN LOCAL MODE` is restricted to a BO's own behavior pool and is not valid for cross-BO EML. `PRIVILEGED` is valid across BO boundaries only when the target entity explicitly enables it. See [Pitfall 5](#5-cross-bo-actions-must-not-run-in-local-mode) for the distinction.

**3b.1 Opt Travel into privileged access**

`Z<xx>_R_TRAVEL_AU`'s own BDEF has to declare an authorization context that names every authorization object `PRIVILEGED` is allowed to bypass, then enable it via `with privileged mode`:

```
managed implementation in class z<xx>_bp_r_travel_au unique;
strict ( 2 );
with draft;

with privileged mode disabling TravelPrivileged;
define authorization context TravelPrivileged
  { '/DMO/R_AU'; '/DMO/U_AU'; '/DMO/TRVL'; }
define own authorization context by privileged mode;

define behavior for Z<xx>_R_TRAVEL_AU alias Travel
draft table Z<xx>_R_TRAVEL_D_AU
...
authorization master ( global, instance )
{
  ...
}
```

Without this declaration, the framework rejects `PRIVILEGED` access to Travel from another BO's behavior pool.

**3b.2 The unrestricted projection, action parameter, and BDEF**

`Z<xx>_C_AGENCY_AU_UI` is the root UI projection for `Agency`. It stays `#NOT_REQUIRED` — Agency has no read restriction of its own (only the value help in section 3a filters by country). Neither it nor its base table entity `Z<xx>_R_AGENCY_AU` gets a DCL role.

```
@Metadata.allowExtensions: true
@Metadata.ignorePropagatedAnnotations: true
@EndUserText.label: 'Agency projection (UI)'
@ObjectModel.semanticKey: [ 'AgencyID' ]
@AccessControl.authorizationCheck: #NOT_REQUIRED
define root view entity Z<xx>_C_AGENCY_AU_UI
  provider contract TRANSACTIONAL_QUERY
  as projection on Z<xx>_R_AGENCY_AU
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

Use a small abstract entity to hold the action's non-key input (the target Travel), with a value help so the UI offers a search:

```
@EndUserText.label: 'Assign agency action parameter'
define abstract entity Z<xx>_A_ASSIGNAGENCY_AU
{
  @Consumption.valueHelpDefinition: [ {
    entity.name: 'Z<xx>_C_TRAVEL_AU',
    entity.element: 'TravelID',
    useForValidation: true
  } ]
  TravelID : /dmo/travel_id;
}
```

```
managed implementation in class z<xx>_bp_r_agency_au unique;
strict ( 2 );

define behavior for Z<xx>_R_AGENCY_AU alias Agency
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

  action ( authorization : update ) assignToTravel parameter Z<xx>_A_ASSIGNAGENCY_AU result [1] $self;
}
```

The projection BDEF exposes the operations declared by the base BDEF. A pass-through projection requires no implementation class:

```
projection;
strict ( 2 );

define behavior for Z<xx>_C_AGENCY_AU_UI alias Agency
{
  use create; use update; use delete;
  use action assignToTravel;
}
```

**3b.3 `Agency` behavior pool — `GET GLOBAL AUTHORIZATION`, then the `PRIVILEGED` cross-BO write**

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
    READ ENTITIES OF Z<xx>_R_AGENCY_AU IN LOCAL MODE
      ENTITY Agency FIELDS ( AgencyUUID ) WITH CORRESPONDING #( keys )
      RESULT DATA(agencies).

    LOOP AT keys INTO DATA(action_key).
      DATA(agency_uuid) = VALUE #( agencies[ %tky = action_key-%tky ]-AgencyUUID OPTIONAL ).

      SELECT SINGLE FROM z<xx>_r_travel_au WITH PRIVILEGED ACCESS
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

      MODIFY ENTITIES OF z<xx>_r_travel_au PRIVILEGED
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

    READ ENTITIES OF Z<xx>_R_AGENCY_AU IN LOCAL MODE
      ENTITY Agency ALL FIELDS WITH CORRESPONDING #( keys )
      RESULT DATA(agencies_after).

    result = VALUE #( FOR agency IN agencies_after
                      ( %tky   = agency-%tky
                        %param = agency ) ).
  ENDMETHOD.
ENDCLASS.
```

Because the write uses `WITH PRIVILEGED ACCESS` / `PRIVILEGED`, an Intern can assign an agency to a high-value or otherwise restricted Travel through this action. Travel read and fee restrictions do not apply by design. To restrict this behavior for a role, control `assignToTravel` with its `authorization : update` declaration on the Agency side, or do not enable the `TravelPrivileged` context on Travel.

> [!IMPORTANT]
> `Agency` needs its own `GET GLOBAL AUTHORIZATION` handler the moment its BDEF declares `authorization master ( global )` — see the callout at the end of section 1.3. In the reference build, the action itself worked fine, but the very first Agency list request crashed before it, because that handler was missing.

---

## Pitfalls & Lessons Learned

The following issues were identified while implementing the reference scenario.

#### 1. Not every codeline supports `aspect pfcg_auth` in DCL

*(referenced from [section 1.2](#ref-pitfall-1))*

Some systems' DCL parsers accept only `aspect user` and literal conditions. On those systems, `aspect pfcg_auth` fails to parse ("Unexpected token 'pfcg_auth'"). Confirm support with a syntax check before implementing the scenario. If unsupported, differentiate roles only on the modify side (global/instance authorization) and use literal conditions for read filtering.

#### 2. `pfcg_auth` DCL syntax: the field list is positional

*(referenced from [section 1.2](#ref-pitfall-2))*

```
where (<cds_element_1>, <cds_element_2>)
  = aspect pfcg_auth( <object>, <auth_field_1>, <auth_field_2>, ACTVT = '<activity>' );
```

The CDS elements on the left map **positionally** to the mapped auth fields inside the call. Only literal-valued auth fields (`ACTVT = '03'`) skip a slot on the left.

Using an authorization field that is not defined for the specified object causes activation to fail with a "field not part of object" error. The error identifies the invalid field or authorization object.

#### 3. Cross-BO actions must not run `IN LOCAL MODE` — but `PRIVILEGED` is a valid, different thing

*(referenced from [section 3b](#ref-pitfall-3))*

`IN LOCAL MODE` restricts EML to the current BO's behavior pool and bypasses that BO's access control, authorization, feature control, and precheck. The framework rejects it for a cross-BO write because the operand is not valid in that context.

`PRIVILEGED` is the valid cross-BO mechanism and requires opt-in by the target: its BDEF must declare `with privileged mode disabling <context>` and `define authorization context <context> { '<object_1>'; '<object_2>'; ... }`, naming the authorization objects that a privileged caller bypasses. Without this declaration, a `PRIVILEGED` EML call against the BO fails. Use `PRIVILEGED` only where bypassing the target authorization is a business requirement; see section 3b.

#### 4. `GET GLOBAL AUTHORIZATION` is mandatory the moment it's declared

*(referenced from [section 1.3](#ref-pitfall-4) and section 3b)*

Declaring `authorization master ( global )` (or `( global, instance )`) in the BDEF, without implementing the corresponding handler method, compiles and activates without error. It only dumps at runtime, on the first request that needs it (`CX_SADL_DUMP_APPL_MODEL_ERROR: Handler not implemented`). Add the handler — even a permissive stub — the moment you add the BDEF clause, not after the first Fiori Elements dump.

#### 5. Deduplicate lookup tables built from parent-side loops

*(referenced from [section 3a](#ref-pitfall-5))*

When a helper method resolves related data, such as an agency country, for multiple instances and returns a `SORTED TABLE ... WITH UNIQUE KEY`, define the input as a `STANDARD TABLE` rather than the same unique-keyed type.

Building the input from `VALUE #( FOR row IN rows ( key = row-key ) )` produces duplicates the moment two rows share the same related key — for example, two Travels using the same Agency. Inserting those into a unique-keyed table dumps with `ITAB_DUPLICATE_KEY`. This is easy to miss in ABAP Unit tests that only ever create one instance per related key.

#### 6. Authorize a value range, not a hardcoded limit

*(referenced from [section 2](#ref-pitfall-6))*

`AUTHORITY-CHECK OBJECT ... ID 'FIELD' FIELD value` evaluates the value ranges assigned to that field in PFCG. For the Booking Fee limit, do not hardcode the amount in ABAP: convert the fee to the authorization-key format and let `AUTHORITY-CHECK` evaluate it with activity `02`. This makes the roles behave differently while the limit remains solely in PFCG.
