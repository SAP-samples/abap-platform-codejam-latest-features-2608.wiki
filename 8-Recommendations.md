## Feature Overview

This feature introduces **AI-driven enhancements to the RAP framework**, enabling users of a Fiori application **to benefit from intelligent recommendations when interacting with draft instances** of business objects, much like the seamless AI assistance experienced in modern digital platforms. Through the integration of the ABAP AI SDK, **AI capabilities** are **embedded directly into the application**, **enriching the traditional value help functionality with context-aware suggestions.**

![image](images/rec_001_overview.gif)

>#### 💡  Development Effort: **L**  💡

### Further Reading

- [RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/recommendations?locale=en-US) on the SAP Help Portal in the _Learn_ section.
- [Adding RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/defining-and-implementing-rap-recommendations?locale=en-US) on the SAP Help Portal in the _Developing_ section.

### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2602**
- SAP S/4HANA Cloud as of **2602**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition expected with **2027**

---
## Development Guide

This guide provides the steps required to:
1. Create a RAP BO that is exposed as an OData V4 UI Service with a generator.
2. Add Recommendations for the exposed BO.

### Prerequisites

- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT).
- Know your participant number, so you can identify your development package in the ABAP System.
- Access to the AI6 ABAP System in a SAP BTP ABAP environment: [AI6 ABAP System](https://adt.only.sap/bridge.html#adt://AI6?sap-adt-project-type=abap-http&sap-adt-project-instance-url=https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com/&sap-adt-project-system-id=AI6)

### Reference Scenario

If you get stuck or need a reference point, you may refer to this simple Reference Scenario showcasing the Recommendations feature: [simple Reference Scenario](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/packages/%2fdmo%2fflight_rec?version=active&sap-client=100) in the package `/DMO/FLIGHT_REC`.

### 1. Generate a Draft-Enabled OData V4 UI Service

> [!IMPORTANT]  
> For organization purposes, please use the pre-generated feature-specific package for Recommendations in AI6: `ZDEVELOPER_###_RECOMM`

Generate your UI Service using the OData UI Service wizard. The goal is to:
- generate a draft-enabled RAP BO,
- and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you, but to experience the Recommendation feature, it would make sense to have one field as an input field (e.g. `Description`) for the AI to process and an output field (e.g. `Destination`) where you can add a value help to.

Your prompt could look like this, where `###` is your assigned participant number:
> Create a transactional application for a travel agency. Create a root entity for travels. Add some fields like description, destination and accommodation with meaningful names. Create all repository objects with the prefix 'RE_' and the suffix '###'.

After generating your BO, you should try to launch the Fiori Elements App Preview from the Service Binding artifact to verify that the UI Service works as expected end-to-end.

>[!Note]
> If you are not very familiar with draft altogether, this would be a good opportunity to check the behavior of your application before adding Recommendations.

For detailed information, follow the documentation for generating a UI Service: [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST).

### 2. Add Value Help to your BO

To add a value help definition for the "Destination" and "Accommodation" fields, the annotation for both fields can be defined as follows:

**Field `Destination`**

```
@Consumption.valueHelpDefinition: [{ entity: { name: '/dmo/c_dest_rec_h_13',
                                               element: 'CountryName'
                                             }
                                  }]
```


**Field `Accommodation`**

```
@Consumption.valueHelpDefinition: [{ entity: { name: '/dmo/c_acc_rec_h_13',
                                               element: 'AccName'
                                             }
                                  }]
```


Check the detailed guide for Adding Value Help: [Adding Value Help](https://help.sap.com/docs/abap-cloud/abap-rap/providing-value-help?locale=en-US).

### 3. Add Recommendations to your BO

Modify your BO to include recommendations.

#### 3.1 Addition to Chapter - Example: Implementing Generative AI Features for RAP Recommendations

We have provided an intelligent scenario for your use. Replace the placeholder meantioned in the guide `MyIntelligentScen` with the scenario identifier `ZDMO_CODE_JAM`. (Model gpt-4o)

#### 3.2 Now Follow the Guide

To add Recommendations to your BO, use the guidelines provided in the following document: [Adding RAP Recommendations](https://help.sap.com/docs/abap-cloud/abap-rap/defining-and-implementing-rap-recommendations?locale=en-US).

#### 3.3 Take a Look at the Results

Once again, launch the Fiori Elements App Preview from the Service Binding artifact of your now modified BO to verify that the UI service works end-to-end as expected and experience the Recommendations feature in action.

---

## Feature Enhancement Ideas

- Combine Recommendations with other features showcased in this CodeJam, for example, add Collaborative Draft to your BO.
- Enhance your Business Object by incorporating additional nodes, and add recommendations to each of these nodes.
- ...

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).