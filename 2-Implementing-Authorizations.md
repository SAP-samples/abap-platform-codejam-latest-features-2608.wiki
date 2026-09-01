## Feature Overview

RAP Business Objects are unprotected by default. Every user who can reach the OData service can read and change every instance. _Authorization_ closes that gap on three independent levels:

- **Global** — is this user allowed to use the BO at all (create/update/delete, via activity `01`/`02`/`06`)?
- **Instance** — is this user allowed to change *this particular* instance, based on a value in one of its fields?
- **Read** — which rows is this user even allowed to see? Enforced via DCL/CDS access control.

A **precheck** adds a fourth, earlier gate: it can reject a create or update before the record ever reaches persistence.

This guide walks through a concrete authorization scenario on the Flight Reference Scenario data model (`Travel` → `Booking`, plus a standalone `Agency` reference entity). It covers:

- an **"Intern"** role that may read Travel/Booking but never change them
- a **Booking Fee cap**, enforced with an editable shadow field (`BookingFeeForEdit`), a determination, and a validation — all driven by the *value range* PFCG grants on an authorization field, not a hardcoded limit
- a **value-help restriction** that hides agencies in a given country from the F4 search help, backed by a real, PFCG-configurable `AUTHORITY-CHECK` (not a hardcoded country code)
- a cross-BO **"Assign to Travel"** action on `Agency` that deliberately runs in `PRIVILEGED` mode, bypassing Travel's own read/fee/country checks for this one administrative operation

>#### :bulb: Development Effort: **L** :bulb:

### Further Reading

- [PFCG Authorizations for CDS-Based Access Control](https://help.sap.com/docs/abap-cloud/abap-rap/pfcg-authorizations-for-access-control) on the SAP Help Portal
- [Authorization Concept for the RAP Business Object](https://help.sap.com/docs/abap-cloud/abap-rap/authorization-concept-for-business-object) — global, instance, and precheck authorization
- [Field Control](https://help.sap.com/docs/abap-cloud/abap-rap/field-control) — read-only fields and instance feature control
- ABAP Keyword Documentation: `AUTHORITY-CHECK`, `GET GLOBAL AUTHORIZATION`, `GET INSTANCE AUTHORIZATION`, `PRECHECK`

### Availability

Global/instance authorization, precheck, field control, and DCL access control are long-established RAP building blocks. They are available on all current SAP BTP ABAP Environment, SAP S/4HANA Cloud, and SAP S/4HANA / SAP S/4HANA Cloud, private edition releases.

`aspect pfcg_auth` support in CDS DCL depends on the codeline of your system. Verify with a syntax check before you build a scenario around it — see [Pitfalls](#pitfalls--lessons-learned) below.

### Reference Scenario

If you get stuck, refer to the completed reference implementation in package [`/DMO/FLIGHT_AUTH`](adt://XT7/sap/bc/adt/packages/%2fdmo%2fflight_auth) on XT7. Please do not modify it — copy the pattern into your own package instead.

---

## Development Guide

### Prerequisites

- Access to the XT7 ABAP system, logged on in ADT
- Your own package to work in: copy [`TEST_ZMO_6550`](adt://XT7/sap/bc/adt/packages/test_zmo_6550), appending your participant number as a suffix (e.g. `TEST_ZMO_6550_042`). Work only in your copy — `TEST_ZMO_6550` itself is the shared template.
- <a id="ref-pitfall-1"></a>Classic SAP GUI access for transaction `SU21` (see [Pitfall 1](#1-create-authorization-objects-in-su21-sap-gui-not-adt))

> [!IMPORTANT]
> `TEST_ZMO_6550` already contains the generated RAP BO for `Travel` (root, draft-enabled) with a composition child `Booking` and a standalone `Agency` reference entity, exposed as an OData V4 UI service. You don't generate the BOs yourself.
>
> It also already contains more than just the plain generated scaffold — the `BookingFeeForEdit` shadow field, the `copyBookingFeeForEdit` determination, the `bookBooking`/`cancelBooking` actions, and the `Z000_I_AGENCYVH_AU` value help all already exist, unrestricted. Section 2 and 3a below tell you exactly which parts of these are pre-built and which parts you still need to add — read them carefully rather than assuming everything is new.

> [!IMPORTANT]
> All four sections below build on the same data model. Do sections 1–3 in order; section 4 needs a second, standalone root entity (`Agency`) and touches Travel from the outside, so build it last.

---

### 1. Implement the "Intern" role with DCL using Travel and Booking

The "Agent" role may read and change all Travels and Bookings. The "Intern" role may only **read** them, and only within a subset that the business decides via PFCG — not via hardcoded ABAP. Two authorization objects drive this contrast. DCL is what actually filters the OData query.

**1.1 Create the PFCG authorization objects (once per scenario)**

Create these in **classic SAP GUI, transaction `SU21`**, not through ADT's authorization-object creator. See [Pitfall 1](#1-create-authorization-objects-in-su21-sap-gui-not-adt) for why.

<a id="ref-pitfall-2"></a>Authorization objects and their fields are written into SAP-owned tables (`TOBJ`/`AUTHX`). Because of that, **the object and every custom field it uses must be named in your own namespace** (e.g. `Z<xx>_...`) — even inside a package like `/DMO/...` that otherwise accepts your changes freely. See [Pitfall 2](#2-authorization-objects-must-live-in-your-own-namespace).

| Object | Fields | Purpose |
|---|---|---|
| `Z<xx>_R_AU` (Read) | `ACTVT`, `Z<xx>_TPRC` (Total Price), `Z<xx>_BSTTS` (Booking Status) | Filters what Intern/Agent may *see* |
| `Z<xx>_U_AU` (Update) | `ACTVT`, `Z<xx>_BFEE` (Booking Fee) | Gates *change* access — this is what makes Intern read-only |

The PFCG roles for "Agent" and "Intern" then differ only in the field values assigned to these two objects. For example, Intern's role has no `ACTVT = 02` entry in `Z<xx>_U_AU` at all. The ABAP and DCL code is identical for both roles.

**1.2 Wire the read side in DCL**

The working syntax for `aspect pfcg_auth` in CDS DCL is:

```
where (<cds_element>) = aspect pfcg_auth( <SUSO_object>, <auth_field>, ACTVT = '<activity>' );
```

<a id="ref-pitfall-4"></a>The element list on the left maps positionally to the auth-field list inside `pfcg_auth(...)`: the first auth field named corresponds to the first CDS element, and so on. An auth field written as `FIELD = 'literal'` (like `ACTVT` here) is a fixed check, not a mapped one. See [Pitfall 4](#4-pfcg_auth-dcl-syntax-the-field-list-is-positional) if activation rejects a field with a "not part of object" error.

`Z<xx>_R_TRAVEL_AU` (DCL role for the `Travel` table entity):

```
@EndUserText.label: 'Read access Travel'
@MappingRole: true
define role Z<xx>_R_TRAVEL_AU {
  grant select on Z<xx>_R_TRAVEL_AU
    where (TotalPrice) = aspect pfcg_auth( Z<xx>_R_AU, Z<xx>_TPRC, ACTVT = '03' );
}
```

`Z<xx>_R_BOOKING_AU` (DCL role for the `Booking` table entity) combines its own `pfcg_auth` condition with `inheriting conditions from entity`. Because Booking's association back to its parent is named `_Travel` (not `root`), the inherited condition needs `replacing { root with _Travel }` to remap it:

```
@EndUserText.label: 'Read access Booking'
@MappingRole: true
define role Z<xx>_R_BOOKING_AU {
  grant select on Z<xx>_R_BOOKING_AU
    where inheriting conditions from entity Z<xx>_R_TRAVEL_AU
            replacing { root with _Travel }
      and (BookingStatus) = aspect pfcg_auth( Z<xx>_R_AU, Z<xx>_BSTTS, ACTVT = '03' );
}
```

Create one matching DCL role per exposed entity:

- The projection views `C_TRAVEL_AU` and `C_BOOKING_AU` each just write a plain `inheriting conditions from entity <base>`. No `replacing`, no second `pfcg_auth` condition — the base role already did that work, so the projection only needs to reuse it.
- The two draft table entities get the same inheritance. The draft Booking role is the one exception: like the active Booking role, it also needs `replacing { root with _Travel }` plus its own `pfcg_auth` condition.

All six entities — `Z000_R_TRAVEL_AU`, `Z000_R_BOOKING_AU`, `Z000_R_TRAVEL_D_AU`, `Z000_R_BOOKING_D_AU`, `Z000_C_TRAVEL_AU`, and `Z000_C_BOOKING_AU` — start out with `@AccessControl.authorizationCheck: #NOT_REQUIRED` in `TEST_ZMO_6550`. Switch every one of them to `#CHECK`. Otherwise a role is defined but never evaluated for that entity.

> [!TIP]
> <a id="ref-pitfall-3"></a>If `aspect pfcg_auth` is rejected by the parser on your system ("Unexpected token", expects only `aspect user`), your codeline doesn't support it. Fall back to a literal condition (`where TotalPrice <= 10000;`) and differentiate Agent vs. Intern purely on the modify side (section 2) — see [Pitfall 3](#3-not-every-codeline-supports-aspect-pfcg_auth-in-dcl).

**1.3 Wire the global authorization in the `Travel` behavior pool**

The starting BDEF has no `authorization` clause at all yet — add `authorization master ( global, instance )` right after the `lock`/`etag` lines of `Z000_R_TRAVEL_AU`'s behavior definition (the `instance` part is used later, in section 3a). `GET GLOBAL AUTHORIZATION` decides whether the user may use create, update, delete, or actions on the BO at all. This is what actually stops Intern from writing — independent of the DCL read filter above.

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    " ... other method declarations ...

    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Travel RESULT result.

    METHODS has_change_authorization
      IMPORTING activity          TYPE activ_auth
      RETURNING VALUE(is_allowed) TYPE abap_bool.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  " ... other method implementations ...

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
    AUTHORITY-CHECK OBJECT 'Z<xx>_U_AU'
      ID 'Z<xx>_BFEE' DUMMY
      ID 'ACTVT'      FIELD activity.
    is_allowed = xsdbool( sy-subrc = 0 ).
  ENDMETHOD.
  " ... other method implementations ...
ENDCLASS.
```

This uses one method with one parameter (`activity`), reused for create/update/delete, instead of three near-duplicate checks. Note `%action-Edit` is set alongside `%update` — entering edit mode on a draft-enabled BO is itself gated by the update check.

> [!IMPORTANT]
> <a id="ref-pitfall-6"></a>If your BDEF declares `authorization master ( global )` or `( global, instance )` on an entity, **the behavior pool must implement `GET GLOBAL AUTHORIZATION` for it** — even a stub that always returns `allowed`. Skipping it doesn't fail activation. It compiles and activates cleanly, then dumps at runtime the first time Fiori Elements queries the entity (`CX_SADL_DUMP_APPL_MODEL_ERROR: Handler not implemented; Method: GLOBAL_AUTHORIZATION`). This is exactly what happened with `Agency` in section 3b — see [Pitfall 6](#6-get-global-authorization-is-mandatory-the-moment-its-declared).

---

### 2. Implement Booking Fee limitation using the `ForEdit` field

Don't validate directly against the field the client can write freely. If `BookingFee` itself were that field, an unauthorized value would sit in it until the save fails — and anything that reads `BookingFee` outside the behavior layer (a plain `SELECT`, a report, another BO) has no way to know whether that value has actually passed authorization. Instead, introduce a **shadow field** (`BookingFeeForEdit`) that the UI edits. A determination copies its value into the "real" field, and a validation runs on the shadow field *before* that copy happens. A rejected value therefore never reaches the persisted `BookingFee` — that field only ever changes once its new value is already confirmed authorized.

<a id="ref-pitfall-8"></a>The fee limit itself is **not** a hardcoded ABAP constant. Both the determination and the validation call one shared helper, `is_booking_fee_authorized`, which asks PFCG what interval of `Z<xx>_BFEE` values the current user is actually authorized for on `Z<xx>_U_AU` — the business limit (e.g. 10,000 EUR) lives entirely in the PFCG role, not in code. See [Pitfall 8](#8-authorize-a-value-range-not-a-hardcoded-limit) for why this matters.

`BookingFeeForEdit` itself needs no data-model work — `Z000_R_TRAVEL_AU` and its draft counterpart `Z000_R_TRAVEL_D_AU` already declare it alongside `BookingFee`, both `@Semantics.amount.currencyCode: 'CurrencyCode'`, as part of your copy of `TEST_ZMO_6550`. Your job is everything that gates *how* it's allowed to flow into `BookingFee`.

**2.1 BDEF — what's already there, and what you add**

The starting BDEF already makes `BookingFee` readonly and already triggers `copyBookingFeeForEdit`. `authorization master ( global, instance )` was already added in section 1.3 — what's still missing here is the `precheck` addition on `create`/`update`, `field(features: instance)` on `AgencyUUID` (needed for section 3a), and the new `validateBookingFeeForEdit` validation.

The starting BDEF already makes `BookingFee` readonly and already triggers `copyBookingFeeForEdit`. `authorization master ( global, instance )` was already added in section 1.3 — what's still missing here is the `precheck` addition on `create`/`update`, `field(features: instance)` on `AgencyUUID` (needed for section 3a), and the new `validateBookingFeeForEdit` validation.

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

**2.2 `Travel` behavior pool — extend the existing determination, add the validation and the interval-based authorization check**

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
    " ... other method declarations ...

    METHODS validateBookingFeeForEdit FOR VALIDATE ON SAVE
      IMPORTING keys FOR Travel~validateBookingFeeForEdit.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  " ... other method implementations ...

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
                      %msg = new_message( id = 'Z<xx>_CM_FLIGHT_AU' number = '002'
                                          severity = if_abap_behv_message=>severity-error )
                    ) TO reported-travel.
    ENDLOOP.
  ENDMETHOD.
  " ... other method implementations ...
ENDCLASS.
```

The `%state_area` on both appended entries matters: it lets a later, passing validation run clear the earlier error for the same row instead of leaving a stale message behind.

`is_booking_fee_authorized` does the actual PFCG lookup. `AUTHORITY-CHECK` alone can't answer "is this value inside my authorized range" for an arbitrary amount, so this reads the user's full set of authorized value combinations for the object and matches the fee against each `ACTVT = '02'` row's `von`/`bis` interval:

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    " ... other method declarations ...

    METHODS is_booking_fee_authorized
      IMPORTING fee               TYPE /dmo/booking_fee
      RETURNING VALUE(is_allowed) TYPE abap_bool.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  " ... other method implementations ...

  METHOD is_booking_fee_authorized.
    DATA authorized_values TYPE STANDARD TABLE OF usvalues WITH DEFAULT KEY.

    CALL FUNCTION 'SUSR_USER_AUTH_FOR_OBJ_GET'
      EXPORTING
        user_name           = sy-uname
        sel_object          = 'Z<xx>_U_AU'
      TABLES
        values              = authorized_values
      EXCEPTIONS
        user_name_not_exist = 1
        not_authorized      = 2
        internal_error      = 3
        OTHERS              = 4.
    IF sy-subrc <> 0.
      RETURN.
    ENDIF.

    DATA current_auth TYPE xuauth.
    DATA has_activity  TYPE abap_bool.
    DATA fee_matched   TYPE abap_bool.

    LOOP AT authorized_values INTO DATA(auth_row).
      IF auth_row-auth <> current_auth.
        IF has_activity = abap_true AND fee_matched = abap_true.
          is_allowed = abap_true.
          RETURN.
        ENDIF.
        current_auth = auth_row-auth.
        CLEAR: has_activity, fee_matched.
      ENDIF.

      CASE auth_row-field.
        WHEN 'ACTVT'.
          IF auth_row-von = '02' OR auth_row-von = '*'.
            has_activity = abap_true.
          ENDIF.
        WHEN 'Z<xx>_BFEE'.
          IF auth_row-von = '*'.
            fee_matched = abap_true.
          ELSE.
            TRY.
                DATA(low)  = CONV /dmo/booking_fee( auth_row-von ).
                DATA(high) = COND /dmo/booking_fee( WHEN auth_row-bis IS INITIAL THEN low
                                                     ELSE CONV #( auth_row-bis ) ).
                IF fee >= low AND fee <= high.
                  fee_matched = abap_true.
                ENDIF.
              CATCH cx_sy_conversion_no_number.
            ENDTRY.
        ENDCASE.
    ENDLOOP.

    IF has_activity = abap_true AND fee_matched = abap_true.
      is_allowed = abap_true.
    ENDIF.
  ENDMETHOD.
  " ... other method implementations ...
ENDCLASS.
```

One PFCG authorization can have several `auth` groups (e.g. one row per role assignment); the loop resets `has_activity`/`fee_matched` at each group boundary so a match requires *both* conditions from the *same* group — a user with `ACTVT = 02` in one group and a wide `Z<xx>_BFEE` range in an unrelated group should not pass.

> [!TIP]
> Keep the numeric limit (e.g. 10,000) out of ABAP entirely — set it as the `bis` value of `Z<xx>_BFEE` in the PFCG role. That's what actually makes Agent and Intern behave differently here without any `IF`/`ELSE` on role name in code.

---

### 3a. Implement ValueHelp restriction for Agency (no DE)

Don't hardcode the excluded country. Reuse an **existing** authorization object that already has a country field, and let PFCG decide which countries a role can see — the reference implementation reuses the reference-scenario's own `/DMO/TRVL` object and its `/DMO/CNTRY` field, rather than creating a new custom object just for this. The same `is_country_authorized` check backs the value help, the precheck, the feature control, and draft resume — one PFCG-driven decision point, used everywhere the country needs checking.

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
    " ... other method declarations ...

    METHODS is_country_authorized
      IMPORTING country           TYPE land1
      RETURNING VALUE(is_allowed) TYPE abap_bool.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  " ... other method implementations ...

  METHOD is_country_authorized.
    AUTHORITY-CHECK OBJECT '/DMO/TRVL'
      ID '/DMO/CNTRY' FIELD country
      ID 'ACTVT'      FIELD '03'.
    is_allowed = xsdbool( sy-subrc = 0 ).
  ENDMETHOD.
  " ... other method implementations ...
ENDCLASS.
```

Bind the F4 help to `Z<xx>_I_AGENCYVH_AU` on the Travel projection's `AgencyUUID`. To resolve an agency's country regardless of the value-help restriction, the behavior pool doesn't go through any CDS view at all — `read_agencies` already exists in your starting class and does a plain `SELECT` directly on the base table entity `Z<xx>_R_AGENCY_AU`. Add `WITH PRIVILEGED ACCESS` to it, so it keeps resolving every agency's country even once `Z<xx>_R_AGENCY_AU` or anything upstream of it gets its own restriction later, then pass the result to `is_country_authorized`:

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    " ... other method declarations ...

    METHODS read_agencies
      IMPORTING agency_uuids      TYPE ty_agency_lookups
      RETURNING VALUE(agencies)   TYPE ty_agencies.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  " ... other method implementations ...
```

The declaration and the dedup logic already exist exactly as above — only the `SELECT` itself needs `WITH PRIVILEGED ACCESS` added:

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

`ty_agency_lookups` is a plain `STANDARD TABLE WITH EMPTY KEY` (input, duplicates allowed); `ty_agencies` is `SORTED TABLE WITH UNIQUE KEY agencyuuid` (output). See [Pitfall 7](#7-deduplicate-lookup-tables-built-from-parent-side-loops) for why those need to be two different types. Four call sites in the reference implementation use `read_agencies` and `is_country_authorized` together:

- `get_instance_authorizations` — the main gate: `%update` *and* `%delete` on a Travel both require the assigned agency's country to be authorized
- `precheck_create` / `precheck_update` — rejects assigning an unauthorized-country agency outright, belt-and-braces on top of hiding it in the F4 dialog
- `get_instance_features` — makes `AgencyUUID` read-only once an unauthorized-country agency is already assigned
- the draft `resume` handler — re-runs the same check when an edit-draft is resumed, so the rule still holds if the user's authorization changed in between

`get_instance_authorizations` is the one worth seeing in full — it's also where message `001` (the same one `precheck` uses) gets reported back to the user when the country check fails:

```abap
CLASS lhc_Travel DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.
    " ... other method declarations ...

    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR Travel RESULT result.
ENDCLASS.

CLASS lhc_Travel IMPLEMENTATION.
  " ... other method implementations ...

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
                                                id       = 'Z<xx>_CM_FLIGHT_AU'
                                                number   = '001'
                                                severity = if_abap_behv_message=>severity-error )
                      ) TO reported-travel.
      ENDIF.
    ENDLOOP.
  ENDMETHOD.
  " ... other method implementations ...
ENDCLASS.
```

Note `delete_authorization` layers a *second* check (`has_change_authorization( '06' )`, activity `06` = delete) on top of the country check — delete needs both.

> [!TIP]
> <a id="ref-pitfall-7"></a>All four call sites resolve the agency country for a whole list of Travels at once. `read_agencies` already handles the dedup gotcha this creates — see [Pitfall 7](#7-deduplicate-lookup-tables-built-from-parent-side-loops) for why the pre-built version is shaped the way it is, in case you extend it.

> [!TIP]
> `@ObjectModel.text.element` plus `@UI.textArrangement: #TEXT_LAST` on the semantic-ID field (`AgencyID`) makes the F4 dialog and the selected-value display show "AgencyID (CountryCode)" instead of the technical `AgencyUUID` — worth adding purely for usability, independent of the authorization restriction.

---

### 3b. Implement Action "Assign to Travel"

`Agency` is its own root entity, not a Travel child. Assigning one to a Travel is therefore a **cross-BO action**: an action on `Agency` that writes a field on `Travel`.

<a id="ref-pitfall-5"></a>The reference implementation deliberately runs this cross-BO write in **`PRIVILEGED` mode** — the opposite of "reuse Travel's own checks." Assigning an agency is treated as an administrative operation: it bypasses Travel's read-DCL (`Z<xx>_R_AU`), fee authorization (`Z<xx>_U_AU`), and country check (`/DMO/TRVL`) for this one action, rather than requiring the acting user to separately hold update rights on the target Travel. `IN LOCAL MODE` still can't be used here — that operand is for a BO's own behavior pool acting on itself, not for cross-BO EML. `PRIVILEGED` is the mechanism that's actually valid across BO borders, and only when the target entity opts in. See [Pitfall 5](#5-cross-bo-actions-must-not-run-in-local-mode) for the distinction.

**3b.1 Opt Travel into privileged access**

`Z<xx>_R_TRAVEL_AU`'s own BDEF has to declare an authorization context that names every authorization object `PRIVILEGED` is allowed to bypass, then enable it via `with privileged mode`:

```
managed implementation in class z<xx>_bp_r_travel_au unique;
strict ( 2 );
with draft;

with privileged mode disabling TravelPrivileged;
define authorization context TravelPrivileged
  { 'Z<xx>_R_AU'; 'Z<xx>_U_AU'; '/DMO/TRVL'; }
define own authorization context by privileged mode;

define behavior for Z<xx>_R_TRAVEL_AU alias Travel
draft table Z<xx>_R_TRAVEL_D_AU
...
authorization master ( global, instance )
{
  ...
}
```

Without this declaration, `PRIVILEGED` access to Travel from another BO's behavior pool is rejected outright — it isn't something the consumer can just decide to use.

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

The projection BDEF just exposes what the base already declares — `projection;`, no implementation class needed for a plain pass-through:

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

      " PRIVILEGED, not IN LOCAL MODE: this bypasses Travel's own read/fee/country
      " checks for this cross-BO write, per the authorization context Travel opted into.
      MODIFY ENTITIES OF z<xx>_r_travel_au PRIVILEGED
        ENTITY Travel
          UPDATE FIELDS ( AgencyUUID )
          WITH VALUE #( ( %tky-UUID = target_uuid AgencyUUID = agency_uuid ) )
        FAILED   DATA(travel_failed)
        REPORTED DATA(travel_reported).

      LOOP AT travel_reported-travel INTO DATA(travel_report) WHERE %msg IS BOUND.
        APPEND VALUE #( %tky = action_key-%tky %msg = travel_report-%msg ) TO reported-agency.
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

    result = VALUE #( FOR agency IN agencies_after ( %tky = agency-%tky %param = agency ) ).
  ENDMETHOD.
ENDCLASS.
```

Because the write uses `WITH PRIVILEGED ACCESS` / `PRIVILEGED`, an Intern *can* still successfully assign an agency to a high-value or otherwise-restricted Travel through this action — read and fee restrictions on Travel don't apply here by design. If that's not the behavior you want for a given role, gate it earlier: on `assignToTravel`'s own `authorization : update` on the *Agency* side (already in place above), or by not opting Travel into the `TravelPrivileged` context at all.

> [!IMPORTANT]
> `Agency` needs its own `GET GLOBAL AUTHORIZATION` handler the moment its BDEF declares `authorization master ( global )` — see the callout at the end of section 1.3. In the reference build, the action itself worked fine, but the very first Agency list request crashed before it, because that handler was missing.

---

## Pitfalls & Lessons Learned

These cost real debugging time while building the reference scenario. Check them first if something doesn't behave as documented.

#### 1. Create authorization objects in SU21 (SAP GUI), not ADT

*(referenced from [Prerequisites](#ref-pitfall-1) and section 1.1)*

ADT's "create SUSO object" action calls `CL_SU21_ADT_OBJECT` internally. Under some conditions this tries to render a classic dynpro popup (`POPUP_TO_CONFIRM`). ADT's RFC connection has no screen to render it on, so it dumps with `DYNPRO_SEND_IN_BACKGROUND`. Create and maintain authorization objects in classic SAP GUI transaction `SU21` instead.

#### 2. Authorization objects must live in your own namespace

*(referenced from [section 1.1](#ref-pitfall-2))*

Authorization objects and fields are written into SAP-owned tables (`TOBJ`, `AUTHX`), regardless of which development package you put your CDS/BDEF objects in. SU21 rejects `SUSO` creation — for the object itself, or for any newly referenced field — outside your own namespace. This applies even inside a package like `/DMO/...` that otherwise happily accepts new CDS views, tables, and classes.

Use `Z<xx>_...` names for the object and every custom field it introduces. Standard fields like `ACTVT` can still be reused freely.

#### 3. Not every codeline supports `aspect pfcg_auth` in DCL

*(referenced from [section 1.2](#ref-pitfall-3))*

Some systems' DCL parsers only accept `aspect user` and literal conditions. On those systems `aspect pfcg_auth` fails to parse at all ("Unexpected token 'pfcg_auth'"). Confirm with a quick syntax check before designing a whole scenario around it. If it's unsupported, differentiate roles on the modify side only (global/instance authorization), and use literal conditions for read filtering.

#### 4. `pfcg_auth` DCL syntax: the field list is positional

*(referenced from [section 1.2](#ref-pitfall-4))*

```
where (<cds_element_1>, <cds_element_2>)
  = aspect pfcg_auth( <object>, <auth_field_1>, <auth_field_2>, ACTVT = '<activity>' );
```

The CDS elements on the left map **positionally** to the mapped auth fields inside the call. Only literal-valued auth fields (`ACTVT = '03'`) skip a slot on the left.

Mixing up which auth field belongs to which object — for example, using a field that's only defined on the *other* authorization object — fails activation with a clear "field not part of object" error. Read that error exactly; it names the real cause.

#### 5. Cross-BO actions must not run `IN LOCAL MODE` — but `PRIVILEGED` is a valid, different thing

*(referenced from [section 3b](#ref-pitfall-5))*

`IN LOCAL MODE` restricts EML to the current BO's own behavior pool acting on itself, and bypasses that BO's access control, authorization, feature control, and precheck. The framework rejects it outright for a cross-BO write — it's simply not a valid operand there.

`PRIVILEGED` is the actual cross-BO equivalent, and it's opt-in on the *target* side: the target BDEF must declare `with privileged mode disabling <context>` plus `define authorization context <context> { '<object_1>'; '<object_2>'; ... }` naming exactly which authorization objects a privileged caller bypasses. Without that declaration, a consumer's `PRIVILEGED` EML call against that BO fails — it isn't something the caller can decide unilaterally. Once declared, `PRIVILEGED` genuinely *does* bypass those checks — the opposite intent of "reuse the target's own authorization," so use it only where bypassing is the actual business requirement (see section 3b).

#### 6. `GET GLOBAL AUTHORIZATION` is mandatory the moment it's declared

*(referenced from [section 1.3](#ref-pitfall-6) and section 3b)*

Declaring `authorization master ( global )` (or `( global, instance )`) in the BDEF, without implementing the corresponding handler method, compiles and activates without error. It only dumps at runtime, on the first request that needs it (`CX_SADL_DUMP_APPL_MODEL_ERROR: Handler not implemented`). Add the handler — even a permissive stub — the moment you add the BDEF clause, not after the first Fiori Elements dump.

#### 7. Deduplicate lookup tables built from parent-side loops

*(referenced from [section 3a](#ref-pitfall-7))*

Say a helper method resolves related data (e.g. an agency's country) for a list of instances, and returns it in a `SORTED TABLE ... WITH UNIQUE KEY`. Make sure the *input* type is a plain `STANDARD TABLE`, not the same unique-keyed type.

Building the input from `VALUE #( FOR row IN rows ( key = row-key ) )` produces duplicates the moment two rows share the same related key — for example, two Travels using the same Agency. Inserting those into a unique-keyed table dumps with `ITAB_DUPLICATE_KEY`. This is easy to miss in ABAP Unit tests that only ever create one instance per related key.

#### 8. Authorize a value range, not a hardcoded limit

*(referenced from [section 2](#ref-pitfall-8))*

`AUTHORITY-CHECK OBJECT ... ID 'FIELD' FIELD value` answers "is this exact value authorized" — it can't tell you whether an arbitrary amount falls inside an authorized *range*. For a business rule like "cap the booking fee," don't hardcode the cap as an ABAP constant; instead let PFCG grant an interval (`von`/`bis`) on the authorization field, and read the user's actual authorized intervals at runtime with `SUSR_USER_AUTH_FOR_OBJ_GET`, matching the candidate value against each interval for the required activity. This is what actually makes two roles behave differently against the same code — the number never appears in ABAP, only in the PFCG role.

Watch the grouping: a single `AUTHORITY-CHECK` object can carry several independent authorization instances (e.g. one per role assignment), returned as consecutive rows sharing an `auth` group key. A match requires both the activity *and* the value-range condition to hold within the *same* group — don't let a wide range in one unrelated group combine with an activity match from another.
