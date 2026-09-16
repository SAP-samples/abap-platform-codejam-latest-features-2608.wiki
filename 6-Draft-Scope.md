## Feature Overview

Cross-BO draft enablement allows to edit multiple related business objects and the use of _Draft Scope_ ensures consistency across related draft instances at the same time. The dependent draft BO does not orchestrate its own draft actions, instead all draft operations are delegated to the principal draft BO. When an instance of the principal (independent) draft BO is set to edit mode and thus set to draft, all related instances of the dependent draft BO are set to draft as well. The activation of the draft instances from the principal is also effective for all related dependent instances.

![image](images/dc_001_overview.png)

This guide gives you instructions on how to create a Cross-BO Scenario with _Draft Scope_ enablement.

>#### 💡  Development Effort: **M**  💡

### Further Reading
[Concept documentation for Cross-BO scenarios](https://help.sap.com/docs/abap-cloud/abap-rap/cross-bo-scenarios?locale=en-US) and [Draft Scope Definition in Cross-BO Scenarios](https://help.sap.com/docs/abap-cloud/abap-rap/cross-bo-draft-enablement?locale=en-US) on the SAP Help Portal in the _Learn_ section. 


### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2508**
- SAP S/4HANA Cloud as of **2508**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition as of **2025**


## Development Guide

This guide provides links to official documentation on the SAP Help Portal, that contains the steps required to...
1. Use a generator to create two separate RAP BOs that are exposed as a OData V4 UI Services
2. Implementing a _draft scope_ by Defining one of the BOs as principal, and the other as dependent draft BO

### Prerequisites

- Access to the [AI6 ABAP System](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment (see **Technical Setup** in the sidebar)
- Know your participant number, so you can identify your development package in the ABAP System
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### Reference Scenario

If you get stuck or need a reference point, you may always refer to this [simple Reference Scenario](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/packages/%2fdmo%2fflight_xbo?version=active&sap-client=100) in the package `/DMO/FLIGHT_XBO`, showcasing the Draft Scope feature. Please do not modify these examples!

### 1. Generate two separate Business Objects

> [!IMPORTANT]  
> For organization purposes, please use the pre-generated feature-specific package for Draft Scope in AI6: `ZWORKSHOP_###_DRAFTSCOPE`

In this example, we will create the two separate, draft-enabled BOS _Agency_ and _Travel_.

You can generate your BOs using the [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST). Detailed information on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

The entities and data fields you want to use for your application are entirely up to you, but to experience the _Draft Scope_ feature, it would make sense to have some editable data fields. 

>[!Note]
>After sending the prompt, Joule responds with a suggestion which needs your confirmation by pressing "Accept". As soon as you accept, the prefix and suffix are transferred to the wizard. Check if the values are as expected, otherwise correct them manually.

1. For the **first** BO, your prompt could look like this, where `###` is your assigned participant number:
```
Create a transactional application for travel agencies.
Create a root entity for agencies.
Add some fields like agency_id, name, city, country_code an web_adress.
Create all repository objects with the prefix 'DS_' and the suffix '###'.
```

2. For the **second** BO, you need to **include a dedicated field to hold the foreign keys** from BO one.
Your prompt could look like this:
```
Create a transactional application for travels.
Create a root entity for travel.
As the first field after the key fields, add the field agency_uuid to hold foreign keys.
Add some fields like travel_id, begin_date, end_date, total_price, currency_code and description with meaningful names.
Create all repository objects with the prefix 'DS_' and the suffix '###'.
```

After generating your BOs, you can try to launch the Fiori Elements App Preview from the Service Binding artifact to verify that the UI Service works as expected.

### 2. Add Draft Scope to your BOs

Follow the guide for [Developing Cross-BO Scenarios with Draft Scope](https://help.sap.com/docs/abap-cloud/abap-rap/developing-transactional-apps-with-draft-enabled-cross-bo-capabilities) provided in the _Develop_ section of the [RAP documentation](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal.

>[!Important]
>The terms "/DMO/R_AgencyTP_XBO" and "/DMO/R_TravelTP_XBO" used throughout this guide are placeholders. Replace them with your generated object names containing your participant number, e.g. "ZDS_R_AGENCY###".

Launch the Fiori Elements App Preview from the Service Binding artifact of your **principal draft BO** to verify that the UI service works end-to-end as expected and experience the Draft Scope in action.

>[!Note]
>Ignore the warning that appears when adding the syntax "use draft as dependent": "_Entity "ZDS_R_TRAVEL###" in BDEF "ZDS_R_TRAVEL###" should define a query view for the draft table._"


## Feedback

We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).