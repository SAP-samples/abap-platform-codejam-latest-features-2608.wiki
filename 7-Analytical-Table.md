## Feature Overview

The _RAP Analytical Table_ is a kind of data visualization on an SAP Fiori UI that contains a set of structured data and provides several possibilities for aggregating the data.

![image](images/ana_001_overview.png)

The purpose of this guide is to provide you with basic instructions on how to use read-only RAP Analytical Tables in OData V4. The HelpPortal documentation guides you through every step by adjusting your artifacts with the required aggregation annotations. Finally, you will be able to see the results via the ADT Preview. 

For this task, you are provided with an already existing database table, since you will create a read-only business object and therefore can't create data on your own on the Fiori UI. Generally, the database table you want to use for your application is entirely up to you, but in order to experience the Analytical Table feature, it is necessary to have analytical data on which you can perform the analytical aggregations.

>#### 💡  Development Effort: **M**  💡

### Further Reading

- [Concept documentation for RAP Analytical Table](https://help.sap.com/docs/abap-cloud/abap-rap/using-aggregate-data-in-sap-fiori-apps) on the SAP Help Portal in the _Learn_ section


### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2511**
- SAP S/4HANA Cloud as of **2511**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition as of **2027**



### Reference Scenario

If you get stuck or need a reference point, you may always refer to this [simple Reference Scenario](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/packages/%2fdmo%2fflight_ana?version=active&sap-client=100) in the package `/DMO/FLIGHT_ANA`, showcasing the RAP Analytical Table feature.

---
## Development Guide

This guide explains the steps required to...
1. Create a read-only RAP BO based on a provided Database Table.
2. Enable Analytical Table capabilities for the exposed BO (see link to the official documentation on the SAP Help Portal).

### Prerequisites

- Access to the [AI6 ABAP System](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment (see **Technical Setup** in the sidebar)
- Know your participant number, so you can identify your development package in the ABAP System
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### 1. Create a Read-only Business Object Based on an Existing Database Table

> [!IMPORTANT]  
> For organization purposes, please use the pre-generated feature-specific package for Analytical Table in AI6: `ZWORKSHOP_###_ANA`

1. In your development package ZWORKSHOP_### in the ABAP system, find the already existing subpackage ZWORKSHOP_###_ANA with the database table ZATRVL_ANA### that was provided for you (### corresponds to your participant number).

> [!IMPORTANT]  
> In case you are working in Visual Studio Code, then follow the steps defined in the  [VSCGuide](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2608/wiki/3-VS-Code---ADT-Basics-%E2%80%94-Creating,-Activating,-and-Running-ABAP-Objects)in the for creating your artifacts. 

2. Based on this database table, create the following development objects for a read-only business object:

   2.1. An interface view

      Based on your database table, create a CDS view that publishes all fields (interface view) from the database table. You can adhere to the following naming convention
      for this artifact: `ZAN_I_TRAVEL###`. Adapt your code similar to the following:
      <details>
      <summary>Click to expand code</summary>

      ```
      @AbapCatalog.viewEnhancementCategory: [#NONE]
      @AccessControl.authorizationCheck: #NOT_REQUIRED
      @EndUserText.label: 'Interface View Travel Analytical Table'
      @Metadata.ignorePropagatedAnnotations: true
      define root view entity <your entity>
        as select from <database>
      {
        key travel_uuid    as TravelUuid,
             travel_id      as TravelId,
             agency_id      as AgencyId,
             customer_id    as CustomerId,
             begin_date     as BeginDate,
             end_date       as EndDate,
             @Semantics.amount.currencyCode: 'CurrencyCode'
             booking_fee    as BookingFee,
             @Semantics.amount.currencyCode: 'CurrencyCode'
             total_price    as TotalPrice,
             currency_code  as CurrencyCode,
             description    as Description,
             overall_status as OverallStatus
      }
      ```
      </details>

   2.2. A projection view

      Based on your interface view, create a projection view. You can adhere to the following naming convention
      for this artifact: `ZAN_C_TRAVEL###`. Adapt your code similar to the following:
      <details>
      <summary>Click to expand code</summary>

      ```
      @Metadata.allowExtensions: true
      @AccessControl.authorizationCheck:#NOT_REQUIRED
      @EndUserText.label: 'Projection View Travel Analytical Table'
      define root view entity <your projection view>
        provider contract transactional_query
        as projection on <your interface view>
      {
        key TravelUuid,
             TravelId,
             AgencyId,
             CustomerId,
             BeginDate,
             EndDate,
             @Semantics.amount.currencyCode: 'CurrencyCode'
             BookingFee,
             @Semantics.amount.currencyCode: 'CurrencyCode'
             TotalPrice,
             @Consumption: {
                 valueHelpDefinition: [ {
                 entity.element: 'Currency',
                 entity.name: 'I_CurrencyStdVH',
                 useForValidation: true
                 } ]
                 }
             CurrencyCode,
             Description,
             OverallStatus
      }
      ```
      </details>

   2.3. A metadata extension

      Based on your projection view, create a metadata extension. You can adhere to the following naming convention for this artifact: `ZAN_C_TRAVEL###`.
      Adapt your code similar to the following:
      <details>
      <summary>Click to expand code</summary>

      ```
      @Metadata.layer: #CORE
      @UI.headerInfo.title.type: #STANDARD
      @UI.headerInfo.title.value: 'TravelId'
      @UI.headerInfo.description.type: #STANDARD
      @UI.headerInfo.description.value: 'TravelId'
      annotate entity <your projection view> with
      {
        @UI.hidden: true
        @EndUserText.label: 'Travel UUID'
        @UI.identification: [ {
          position: 10 ,
          label: 'UUID'
        } ]
        @UI.lineItem: [ {
          position: 10 ,
          label: 'UUID'
        } ]
        @UI.selectionField: [ {
          position: 10
        } ]
        TravelUuid;

        @EndUserText.label: 'TravelID'
        @UI.facet: [ {
          label: 'General Information',
          id: 'GeneralInfo',
          purpose: #STANDARD,
          position: 20 ,
          type: #IDENTIFICATION_REFERENCE
        } ]
        @UI.identification: [ {
          position: 20 ,
          label: 'TravelID'
        } ]
        @UI.lineItem: [ {
          position: 20 ,
          label: 'TravelID'
        } ]
        @UI.selectionField: [ {
          position: 20
        } ]
        TravelId;

        @EndUserText.label: 'Total Price'
        @UI.identification: [ {
          position: 30 ,
          label: 'Total Price'
        } ]
        @UI.lineItem: [ {
          position: 30 ,
          label: 'Total Price'
        } ]
        @UI.selectionField: [ {
          position: 30
        } ]
        TotalPrice;

        @EndUserText.label: 'Booking Fee'
        @UI.identification: [ {
          position: 40 ,
          label: 'Booking Fee'
        } ]
        @UI.lineItem: [ {
          position: 40 ,
          label: 'Booking Fee'
        } ]
        @UI.selectionField: [ {
          position: 40
        } ]
        BookingFee;

        @EndUserText.label: 'BeginDate'
        @UI.identification: [ {
          position: 50 ,
          label: 'BeginDate'
        } ]
        @UI.lineItem: [ {
          position: 50 ,
          label: 'BeginDate'
        } ]
        @UI.selectionField: [ {
          position: 50
        } ]
        BeginDate;

        @EndUserText.label: 'EndDate'
        @UI.identification: [ {
          position: 60 ,
          label: 'EndDate'
        } ]
        @UI.lineItem: [ {
          position: 60 ,
          label: 'EndDate'
        } ]
        @UI.selectionField: [ {
          position: 60
        } ]
        EndDate;

        @EndUserText.label: 'OverallStatus'
        @UI.identification: [ {
          position: 70 ,
          label: 'OverallStatus'
        } ]
        @UI.lineItem: [ {
          position: 70 ,
          label: 'OverallStatus'
        } ]
        @UI.selectionField: [ {
          position: 70
        } ]
        OverallStatus;

        @EndUserText.label: 'Description'
        @UI.identification: [ {
          position: 80 ,
          label: 'Description'
        } ]
        @UI.lineItem: [ {
          position: 80 ,
          label: 'Description'
        } ]
        @UI.selectionField: [ {
          position: 80
        } ]
        Description;

        @EndUserText.label: 'CurrencyCode'
        @UI.selectionField: [ {
         position: 90
        } ]
        CurrencyCode;
      }
      ```
      </details>

   2.4. A service definition

   Based on your projection view, create a service definition with an OData V4 UI Service. You can adhere to the following naming convention for this artifact: `ZAN_UI_O4_TRAVEL###`.

   2.5. A service binding
   
   Based on your service definition, create a service binding with an OData V4 UI Service. You can adhere to the following naming convention for this artifact: `ZAN_UI_O4_TRAVEL###`.

### 2. Add Analytical Table Capabilities

As soon as you have created all your development objects, follow the steps in the following documentation in order to implement the RAP Analytical Table: [Developing Read-Only RAP Analytical Tables](https://help.sap.com/docs/abap-cloud/abap-rap/developing-read-only-rap-analytical-tables).

> [!IMPORTANT]  
> Please note that you can use the available generator ZAN_CL_DATA_GEN### located in the corresponding package ZWORKSHOP_###_ANA for generating data to your Business Object. Run the generator (F9) and the console will show:
_Generated 100 rows in zan_a_trvl###._

---

## Feature Enhancement Ideas


Based on your database table, you can also create a transactional draft-enabled business object with the aid of the [OData UI Service](https://help.sap.com/docs/abap-cloud/abap-rap/wizards-based-on-development-object-c8c925318d1448d7bd66dc483fc7b03a). This allows you to modify the data on the database table.


## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).