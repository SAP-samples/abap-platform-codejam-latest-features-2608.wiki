## Feature Overview

The _Collaborative Draft_ feature enables multiple users of a Fiori Application to work simultaneously and collaboratively on the same draft instance of an entity, similar to co-working experiences one might be already used to from working with other state of the art web applications. The creator of a draft instance and all other authorized users are allowed to modify, activate, resume or discard the draft instance. To accomplish this, a permanent WebSocket-connection is established between the client and the ABAP Application Server to transfer data in real-time. It is also possible to invite other users to collaborate with you on a draft instance. However, an explicit invitation is not required to join a collaborative draft.

![image](images/cd_001_collaboration.gif)
<!-->
Hugo
<-->
The purpose of the guide is provide you with basic information on how to include the Collaborative Draft feature in a _RAP_ _Business Object_ (BO) that you generate with the _OData UI Service from Scratch_ generator.

You will also be provided with some pointers and ideas on how to expand your BO and enhance it with additional functionality, while having the opportunity to raise questions and address feedback directly. 

>#### 💡  Development Effort: **S**  💡

### Further Reading

- [Concept documentation for Collaborative Draft Handling](https://help.sap.com/docs/abap-cloud/abap-rap/collaborative-draft?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal in the _Learn_ section
- Blog Post on "[How to collaborate on an entity of a draft enabled RAP Business Object?"](https://community.sap.com/t5/technology-blog-posts-by-sap/how-to-collaborate-on-an-entity-of-a-draft-enabled-rap-business-object/ba-p/14216444), which also provides a step-by-step guide on how to enable an existing draft-enabled RAP BO for collaborative draft

### Availability

This feature is available for the following products:

- SAP BTP, ABAP environment as of **2508**
- SAP S/4HANA Cloud as of **2508**
- SAP S/4HANA and SAP S/4HANA Cloud, private edition as of **2025**

### Reference Scenario
If you get stuck or need a reference point, you may always refer to this [simple Reference Scenario](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com:443/sap/bc/adt/businessservices/bindings/%2fdmo%2fui_travel_o4_cd?version=active&sap-client=100) in the package `/DMO/FLIGHT_COLLDRAFT`, showcasing the Collaborative Draft feature.

---
## Development Guide

This guide provides links to official documentation on the SAP Help Portal, that contains the steps required to...
1. Create a RAP BO that is exposed as a OData V4 UI Service with a generator
2. Enable Collaborative Draft capabilities for the exposed BO

### Prerequisites

- Access to the AI6 ABAP System in a SAP BTP ABAP environment (see **Technical Setup** in the sidebar)
- Know your participant number, so you can identify your development package in the ABAP System
- Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT)

### 1. Generate a Draft-Enabled OData V4 UI Service

> [!IMPORTANT]  
> For organization purposes, please use the pre-generated feature-specific package for Collaborative Draft in AI6: `ZWORKSHOP_###_COLLDRAFT`

The goal is to...
- generate a draft-enabled RAP BO,
- and expose it as an OData V4 UI Service.

The entities and data fields you want to use for your application are entirely up to you, but to experience the Collaborative Draft feature, you need some editable data fields.

Your prompt could look like this, where `###` is your assigned participant number:
> Create a transactional application for a travel agency. Create a root entity for travels and a child entity for bookings. Add some fields like end_date, start_date, total_price and description with meaningful names. Create all repository objects with the prefix 'CD_' and the suffix '###'.

>[!Note]
>After sending the prompt, Joule responds with a suggestion which needs your confirmation by pressing "Accept". As soon as you accept, the prefix and suffix are transferred to the wizard. Check if the values are as expected, otherwise correct them manually.

Generate your UI Service using the [OData UI Service from Scratch Wizard](https://help.sap.com/docs/abap-cloud/abap-rap/odata-ui-service-from-scratch?ai=true&locale=en-US&version=LATEST). Step-by-step instructions on how to use the wizard can be found on the SAP Help Portal [here](https://help.sap.com/docs/abap-cloud/abap-rap/using-odata-ui-service-from-scratch-wizard?ai=true&locale=en-US&version=LATEST).

After generating your BO, you should try to launch the Fiori Elements App Preview from the Service Binding artifact to verify, that the UI Service works as expected end-to-end.

> [!TIP]
> If you are not very familiar with draft altogether, this would be a good opportunity to check the behavior of your application before adding Collaborative Draft capabilities.

### 2. Add Collaborative Draft Capabilities to your BO

> [!IMPORTANT]
> You don't have to concern yourself with role authorizations in this CodeJam. Your user is already equipped with all required business roles and catalogs to fully experience the Collaborative Draft.

Follow the guide for [_Developing Transactional Apps with Collaborative Draft Capabilities_](https://help.sap.com/docs/abap-cloud/abap-rap/adding-collaboration-capability-to-draft-enabled-managed-business-object?ai=true&locale=en-US&version=LATEST) provided in the _Develop_ section of the [RAP documentation](https://help.sap.com/docs/abap-cloud/abap-rap/abap-restful-application-programming-model?ai=true&locale=en-US&version=LATEST) on the SAP Help Portal to add Collaborative Draft capabilities to your BO.

Once again, launch the Fiori Elements App Preview from the Service Binding artifact of your now modified BO to verify that the UI service works end-to-end as expected and experience the Collaborative Draft in action.

> [!TIP]
> What about inviting other participants, or the experts present in the session, to collaborate with you on a draft?

---

## Feature Enhancement Ideas

- Combine Collaborative Draft with other features showcased in this CodeJam, for example, add Recommendations to your BO
- Add Event-driven Side Effects to your BO, another feature that makes use of a WebSocket-connection
- Add authorizations to your BO: the [Implementing Authorizations](././2-Implementing-Authorizations) guide walks through a complete end-to-end example, such as restricting READ and EDIT based on an authorization-relevant field, or allowing EDIT only for users with a specific business role

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).