## Feature Overview

In the RAP world, the requirement to create a ABAP RAP Business Object is the very first step to start with. Among various existing helpers, now it is also possible to use a Custom Agent as your assistant for this step. The idea of this guide is to help you configure such an Agent through an iterative process by: prompting the agent to perform a task, observing the result, and letting the agent persist learned best practices in MD files. 
Get your own experience and enjoy the development journey!

>#### 💡 Development Effort: **M**  💡


---
##  Development Guide 

###  Prerequisites
 * Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT): [Installation Tutorial](https://developers.sap.com/tutorials/abap-install-adt.html)
 * Make sure that you correctly followed the section _Technical Setup for the Event_, i.e know your participant number so that you can identify your development package in the ABAP System. 
 * GitHub Copilot License (already mentioned as a prerequisite for CodeJam registration) 
> [!IMPORTANT]  
> You should have the Copilot installed in your Visual Studio Code to be able to continue with the exercises.  

The goal is to: 

* Get familiar with the concept of configuring a Custom Agent in Copilot 
* Use it continuously as your helping assistant when you need to build an ABAP RAP Business Object  

## 1. Get familiar with Custom Agent in Copilot 
A Custom Agent is a named Copilot Chat persona/workflow that you define in a markdown file, usually an .agent.md file.
It tells Copilot things like:

* what role to play, for example “ABAP RAP developer”
* when the agent should be used
* which tools it may use
* what rules it must follow
* what naming/package/system conventions apply
* what kind of task input it expects

> [!IMPORTANT] 
> Please first ensure that your ADT MCP Server is running as below by enabling it via Visual Studio Code Settings. 

<img width="1111" height="358" alt="whiteadtmcpenabled" src="https://github.tools.sap/user-attachments/assets/28a14997-9ffb-4e0c-a4fa-9f0a27b88290" />

## 2. Connect to the system via Visual Studio Code and add your ABAP Destination as Folder to your Workspace  
>[!TIP]
>If the system connection has been established already, then continue with step 7

 1. In View Tab, open the Command Palette (Ctrl + Shift + P| Cmd + Shift + P).
 2. Type ``` ABAP: New Destination ``` and select **"ABAP:New Destination..."**.
 3. Select HTTP as the connection type.
 4. Enter the **system URL** of your ABAP Cloud system: ``` https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap.eu10.hana.ondemand.com ```
 5. Press **Enter**, then enter a short ID for this destination: ``` AI6 ```
 6. Press **Enter**. The connection is established.
 7. Open the Command Palette (Ctrl + Shift + P| Cmd + Shift + P).
 8. Type ```ABAP: Add Package as Package as Folder to Workspace...``` and select it. 
 9. Type your package name `ZWORKSHOP_###_AGENT`. Press Enter.
10. Press Enter to confirm.
11. If there is a warning next to your added package, then right-click on it and select **"Log On to Destination..."**.

## 3. Learn how to configure a Custom Copilot Agent 
The steps below show you how to configure a Custom Agent in Visual Studio Code. 

 1. Open GitHub Copilot Chat (Ctrl+Shift+I / Cmd+Shift+I).
 2. In the chat input bar, click the agent selector icon (</>) to open the agent dropdown.
 3. Select "Configure Custom Agents..." at the bottom of the list. Then click on "+ Create new custom agent..."
 4. Select the option _~/.copilot/agents Global (only used by Copilot Agents)_ and give the name for your agent, e.g. MyRAPAgent###. (### corresponds to your participant number). Click Enter. 

  Visual Studio Code opens automatically a new MD file (with the name you gave) for editing (stored in .github/ in your workspace): 
   
<img width="1234" height="320" alt="mdfile" src="https://github.tools.sap/user-attachments/assets/9d91a0fd-6399-4418-99de-1fd9efc3b34e" />

Click the agent selector icon (</>) in the Copilot Chat again — your MyRAPAgent### now appears in the list. Select it to activate it. 

>[!Note]
>Once selected, Copilot will apply your MyRAPAgent### instructions automatically to every prompt you give and the rules you gave in your MD file. 

## 4. Initial adjustment of your Agent MD file
 1. Enable the button Configure Tools by removing the '#' in front of tools. This allows you to always synchronize with Tools similarly as in the Copilot Chat. 
 
<img width="1200" height="800" alt="ConfigureTools" src="https://github.tools.sap/user-attachments/assets/edd6358c-2235-45db-aeed-23064afc2976" />


 2. Replace the default content with some initial instructions tailored for this CodeJam. For example:
```
   # ABAP CodeJam Custom Agent

    You are an RAP ABAP developer building a transactional SAP Fiori elements app using the RAP framework and the ADT MCP Server in Visual Studio Code.

    ## Rules
    - Always use the ADT MCP tools (`abap_generators-*`, `abap_creation-create_object`, `abap_activate-objects`, etc.) for all ABAP backend operations —     never generate ABAP code manually when an MCP tool can do it.
    My group ID suffix is `###`. Use this suffix in all artifact names (e.g., `ZWORKSHOP_###_AGENT`, `ZAG_TRAVEL###`, `ZAG_R_TRAVEL###`).`
    `- Package for all objects: `ZWORKSHOP_###_AGENT`.
```

 3. Replace `###` with your participant number for your RAP Agent instructions. You can do this via the Copilot chat, by giving the prompt: `Change my suffix from '###' to 'insert_your_participant_number'`. MyRAPAgent### knows exactly the file to change and asks for your permission to do these changes. After clicking "Allow Once", the change will take place and can be seen as below (in this example the suffix is '046'). 

<img width="930" height="599" alt="suffixchanged" src="https://github.tools.sap/user-attachments/assets/4098b5e1-2d1e-4eb6-ad5f-44c275e7afdb" />


You can certainly change your suffix also directly to the MD file. Save the MD file (Ctrl+S / Cmd+S).

## 5. Create your RAP Business Object based on your initial instructions 
Now that you have some initial instructions to your RAP Agent, let us create our RAP Business Object. Here is a list of some prompts/rules you can start with: 
 1. Give the following prompt in your Copilot Chat: `Create a RAP managed Travel Business Object with Table Entities.`
 Your RAP Agent will read your MD file and follow the current rules given. Namely, it should create the artifacts at the package you specified and use   the naming convention you defined. Before doing any change, it will show the steps and always inform and ask you for your allowance, like below:

>[!Note]
> Please do not expect an identical sequence of running MCP servers. Important is that you are informed and able to allow all changes. 

 * Run abap Generators-list generators 

<img width="1049" height="486" alt="1listgenerators" src="https://github.tools.sap/user-attachments/assets/5f4d8d0c-9435-446c-a9ca-c622b2651de7" />

 
 * Run abap_generators-get schema

<img width="967" height="337" alt="2getschema" src="https://github.tools.sap/user-attachments/assets/72903545-20b4-4cff-ae26-86c33c6ff712" />


 * Run abap_transport-get

<img width="987" height="328" alt="3abaptransportget" src="https://github.tools.sap/user-attachments/assets/77f32b03-cbe7-4b39-b570-ac746c7f28a0" />


 * Run abap_generators-generate objects 

<img width="970" height="299" alt="4generateobjects" src="https://github.tools.sap/user-attachments/assets/1cf9e9cb-632b-42cf-862f-1465abf5b41b" />


 * Activation of objects: The generation of the RAP Business Object will take some seconds. After you allow the changes, as a result you should see a RAP managed Business Object created for you in your package in AI6. All your RAP Business Objects artifacts should be active. 

<img width="675" height="323" alt="ActivationSuccessful" src="https://github.tools.sap/user-attachments/assets/4d4c5781-f016-4579-9f16-32c431376e5b" />

 * For publishing the Service Binding, look for the button **"Publish"** inside the file and press it. Save and Activate the file.

<img width="767" height="507" alt="PublishButton" src="https://github.tools.sap/user-attachments/assets/10157245-d4da-4782-a822-1667bc832ff3" />


## 6. Add a new field to your RAP Business Object

 1. In case you need to add a new field to your BO, this is easily achievable with your RAP Agent. Give the following prompt to the chat: `Add a new field named MyRAPField### of type char to my BO`. Keep in mind that ### corresponds to your participant number.
Your RAP Agent will ask you for the allowance to add the field in the corresponding artifacts like below: 

<img width="988" height="150" alt="allowaddfields" src="https://github.tools.sap/user-attachments/assets/394d09a4-9c06-484c-ae8e-08d59102cf7f" />


 Once allowed, you can check that the field is added to all corresponding layers to your BO like below: 


<img width="863" height="680" alt="root" src="https://github.tools.sap/user-attachments/assets/5b3c6549-41ab-4a2c-bed8-4ff1a6e6a0fd" />

<img width="613" height="484" alt="drafroot" src="https://github.tools.sap/user-attachments/assets/04303161-0417-4c7f-860b-9534e46339db" />

<img width="983" height="693" alt="projection" src="https://github.tools.sap/user-attachments/assets/957d799c-164b-4fc6-b7fa-4a492c5b2802" />

> [!IMPORTANT] 
> The Agent sometimes might not add the field to your Metadata Extension. In case it does not, please add it via the prompt: `Add the field MyRAPField### to my MetaDataExtension.`  

 2. Persist the rule to your MD file by prompting in the chat: `Persist the "Add a field named MyRAPField### of type char" as a rule `. This will adjust your MD file accordingly. 

<img width="990" height="674" alt="persistruleAddField" src="https://github.tools.sap/user-attachments/assets/ae6748e4-1122-4802-ac50-027cedc76336" />


## 7. Add a determination to your Business Object. 

 1. Continue to customize your RAP Agent by adding a determination for your Business Object. For instance, give the following prompt in the chat: 
`Add a determination that sets the value of field MyRAPField### to 'SetByAgent' on create and modify.` Your RAP Agent will ask for your allowance and apply the change at your BDEF and Behavior Implementation Class as below: 

<img width="976" height="258" alt="determination_allow_changes" src="https://github.tools.sap/user-attachments/assets/4c9862e0-6204-453a-8e4a-da75e1daf80c" />


 The added syntax for the determination can be seen at the BDEF:

<img width="1217" height="607" alt="bdef_det" src="https://github.tools.sap/user-attachments/assets/157f72e9-a542-4053-9575-85f7a16245ad" />
 
 The implementation of the determination will be added to the Behavior Implementation: 

<img width="1000" height="500" alt="bil_det" src="https://github.tools.sap/user-attachments/assets/db8667bd-fb1e-4f18-923e-4d369648c2ba" />


 2. Persist the rule to your MD file. Similarly, as at the example above, you can persist this rule to your MD file, so that when generating the next RAP Business Object, this determination will be included. If you are at the same session, just add the prompt `Persist this determination to my MD file` and the RAP Agent will add this to your MD file like below: 

<img width="1180" height="623" alt="persist_det_keep" src="https://github.tools.sap/user-attachments/assets/6e605c1e-ff89-4b8e-b574-e473992c63ca" />

 You should see the added determination in your BO. Test it in UI and you will see that it works as expected.

<img width="1318" height="400" alt="UI_DET" src="https://github.tools.sap/user-attachments/assets/59c3dad5-cadf-4314-81bb-25be403752bf" />


## 8. Create another ABAP RAP Business BO with your customized RAP Agent 

As you may have noticed, for simplicity reasons we added the rules for your RAP Agent step by step above. Now that we have these rules persisted in our MD file, let us use the RAP Agent again to create another Busines Object and see its core advantage. With the rules set, your RAP Agent will always generate a RAP Business Object that: 
*  is located at the defined package
*  includes the determination for the Business Object
*  includes the field MyRAPField### 

Thus, you will be able to customize your Agent according to your needs and be able to let it do the recursive tasks for you. 

For this task, inside your `ZWORKSHOP_###_AGENT` package, please create a subpackage named `ZWORKSHOP_###_AGENT_TripBO` and adjust your MD file, accordingly: 
<img width="974" height="671" alt="packagechanged" src="https://github.tools.sap/user-attachments/assets/49bbffef-f2a6-42d4-ac9d-0a01fde40c0d" />

Give the prompt `Create a RAP managed Trip Business Object with Table Entities.` Please choose "Trip" or another name for your artifacts to avoid the existing global names. Your RAP Agent will now create your second RAP Business Object at your package `ZWORKSHOP_###_AGENT_TripBO` subpackage with all the rules defined at the MD file as it below: 

<img width="948" height="482" alt="newBOactivated" src="https://github.tools.sap/user-attachments/assets/96caac35-4d4b-4967-ba2e-2607f39eef1e" />

## 9. Be creative! 

Your Agent should be your helping hand, so feel free to test exploratively, give various prompts and change the rules accordingly. 
Some other prompts/rules you can try: 

 * Add a new entity to my BO.
 
 * Rename the field X to field Y in my BO. 
  
 * Add side effects on field X. 

 * For each field add a validation that ensures that no field is initial. 

## 10. OPTIONAL: Configure Custom Agent in ADT Eclipse 

The Custom Agent option is not enabled in SAP yet and therefore you cannot see Custom Agent in Copilot Chat in Eclipse. But, you can still create a Custom Agent via the Copilot in ADT. In order to ensure that Copilot follows the instruction that you want for your Agent, you need to click on Copilot Settings -> Custom Instructions and add your Instructions there. With this limitation you can have only one Agent for a project. Here are some helpful links for this: Copilot Instructions: [Copilot Instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions?tool=eclipse) and [Eclipse Instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions-in-your-ide/add-repository-instructions-in-your-ide?tool=eclipse). 

In principle, the steps of giving prompts and persisting the rules should work. Sometimes however you might get an error that states: "Session not found". For example, in the case when you want to rename a field. The field will be renamed, but the artifacts might remain inactive due to this error. This is a known limitation. In this case, try to restart the ADT or manually activate the artifacts. 

In general however, be aware that the performance with the Copilot in ADT Eclipe is slower. Hence we highly recommend the Visual Studio Code Studio for Configuring a Custom Agent. 

---

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).

***