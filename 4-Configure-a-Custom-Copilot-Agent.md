## Feature Overview

In the RAP world, the requirement to create a ABAP RAP Business Object is the very first step to start with. Among various existing helpers, now it is also possible to use an actual Custom Agent as your assistant for this step. The idea of this guide is to help you configure such an Agent through an iterative process: prompt the agent to perform a task, observe the result, and let the agent persist learned best practices in MD files. 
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
> Please first ensure that your ADT MCP Server is running as below, by enabling it via Visual Studio Code Settings. 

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
 4. Select the option _~/.copilot/agents Global (only used by Copilot Agents)_ and give the name for your agent, e.g. MyRAPAgent###. Click Enter. 

  Visual Studio Code opens automatically a new MD file (with the name you gave) for editing (stored in .github/ in your workspace): 
    <img width="1000" height="555" alt="mdfile" src="https://github.tools.sap/user-attachments/assets/c0d154b2-98d3-41e5-b3fd-cc6bf01ebfc6" />
    <img width="1234" height="320" alt="image" src="https://github.tools.sap/user-attachments/assets/ea73ab11-3a19-4395-a807-b54f70de04ca" />
    
<img width="1234" height="320" alt="mdfile" src="https://github.tools.sap/user-attachments/assets/9d91a0fd-6399-4418-99de-1fd9efc3b34e" />


(Click the agent selector icon (</>) in the Copilot Chat again — your MyRAPAgent### now appears in the list. Select it to activate it. 

>[!Note]
>Once selected, Copilot will apply your MyRAPAgent### instructions automatically to every prompt you give and the rules you gave in your MD file. 

## 4. Initial adjustment of your Agent MD file
 1. Enable the button Configure Tools by removing the '#' in front of tools. This allows you to always synchronize with Tools similarly as in the Copilot Chat. 

 <img width="1714" height="901" alt="ConfigureTools" src="https://github.tools.sap/user-attachments/assets/8812bd18-37a7-45ed-a5fb-c333fd76f99e" />
 

 2. Replace the default content with some initial instructions tailored for this CodeJam. For example:
```
   # ABAP CodeJam Custom Agent

    You are an RAP ABAP developer building a transactional SAP Fiori elements app using the RAP framework and the ADT MCP Server in Visual Studio Code.

    ## Rules
    - Always use the ADT MCP tools (`abap_generators-*`, `abap_creation-create_object`, `abap_activate-objects`, etc.) for all ABAP backend operations —     never generate ABAP code manually when an MCP tool can do it.
    My group ID suffix is `###`. Use this suffix in all artifact names (e.g., `ZWORKSHOP_###_AGENT`, `ZAG_TRAVEL###`, `ZAG_R_TRAVEL###`).`
    `- Package for all objects: `ZWORKSHOP_###_AGENT`.
```

 3. First Task for the Custom Agent:
Replace `###` with your participant number in the Agent instructions above. You can do this via the Copilot chat, by giving the prompt: "Change my suffix from '###' to 'your_participant_number'". The Custom Agent knows exactly the file to change and asks for your permission to do these changes. After clicking "Allow Once", the change will take place and can be seen as below (in this example the suffix is 'Z00'). 

 <img width="722" height="621" alt="image" src="https://github.tools.sap/user-attachments/assets/af098476-c2b3-4098-9277-99ef5c0a9f14" />

You can certainly change your suffix also directly to the MD file. Save the MD file (Ctrl+S / Cmd+S).

## 5. Create your RAP Business Object based on your initial instructions 
Now that you have some initial instructions to your Custom Agent, let us create our RAP Business Object. Here is a list of some prompts/rules you can start with: 
 1. Give the following prompt in your Copilot Chat: `Create a RAP managed Business Object with Table Entities.`
 The Custom Agent will read your MD file and follow the current rules given. Namely, it should create the artifacts at the package you specified and use   the naming convention you defined. Before doing any change, it will show the steps and always inform and ask you for your allowance, like below:
 
 * Run ABAP Destinations-get list

>[!Note]
>The following exercises screenshots show UIA as destination. Please keep in mind that your destination is AI6. 
> Please do not expect an identical sequence of running MCP servers. Important is that you should be informed and able to allow. 

 <img width="1238" height="920" alt="1_ABAP_lisdestinations_allow" src="https://github.tools.sap/user-attachments/assets/2818e0fa-9bbf-480d-954d-b437b865c505" />
 
 * Run abap_generators-get schema

 <img width="1024" height="846" alt="Allow_abap_generators_getSchema4" src="https://github.tools.sap/user-attachments/assets/4f5a4f1a-4034-4a3e-8685-62217379ed67" />

 * Run abap_transport-get

 <img width="1015" height="873" alt="2_allow_abap_transport_get" src="https://github.tools.sap/user-attachments/assets/3ae5ad45-75e6-497f-8324-663af9c3e8fc" />


 * Run abap_generators-generate objects 


 <img width="997" height="834" alt="4_Allow_abap_generators" src="https://github.tools.sap/user-attachments/assets/2fb351d4-0bb2-492b-a983-a70c1b6b8258" />

 * Activation of objects: The generation of the RAP Business Object will take some seconds. After you allow the changes, as a result you should see a RAP managed Business Object created for you in your package in AI6. All your RAP Business Objects artifacts should be active. You just need to publish your Service Binding and activate it as the Copilot Chat suggests you. 

 <img width="982" height="457" alt="ActivationSuccessful" src="https://github.tools.sap/user-attachments/assets/54a8fa21-ba87-4056-ae01-e45f60e65737" />

 * For publishing the Service Binding, look for a button **"Publish"** inside the file and press it.

<img width="499" height="413" alt="image" src="https://github.tools.sap/user-attachments/assets/6c92e28c-7e5d-448b-853a-ed6de5097157" />


## 6. Add a new field to your RAP Business Object

 1. In case you need to add a new field to your BO, this is easily achievable with the Custom Agent. Give the following prompt to the chat: `Add a new field named CustomAgent_Field of type char to my BO`. The Custom Agent will ask you for the allowance to add the field in the corresponding artifacts like below: 

 <img width="1082" height="814" alt="allo_add_field" src="https://github.tools.sap/user-attachments/assets/41cd89d9-bc6a-4455-af45-1ef2e2103f06" />

 Once allowed, you can check that the field is added to all corresponding layers to your BO like below: 

<img width="1044" height="334" alt="image" src="https://github.tools.sap/user-attachments/assets/55b99126-81a5-4abf-bf6c-2a30d90b9b23" />

<img width="1044" height="875" alt="image" src="https://github.tools.sap/user-attachments/assets/ed327696-e68b-4c0f-a3db-7db37e0f438d" />

<img width="902" height="751" alt="image" src="https://github.tools.sap/user-attachments/assets/5633efef-fd49-4370-89dc-96bfc855e1f8" />

 2. Persist the rule to your MD file by prompting in the chat: `Persist the rule: "Add a field named CustomAgent_Field of type char to my file: "your_filename"`. This will change your MD file accordingly. 

 <img width="1200" height="500" alt="PersistRuleAddedField" src="https://github.tools.sap/user-attachments/assets/e930fe9b-07f1-43d9-aacb-594b53104f56" />


## 7. Add a determination to your Business Object. 

 1. Continue to customize your Custom Agent by adding a determination for your Business Object. For instance, give the following prompt in the chat: 
`Add a determination that sets the value of field CustomAgent_Field to 'SetByAgent' on modify.` Custom Agent will ask for your allowance and apply the change at your BDEF and Behavior Implementation Class as below: 

 <img width="1235" height="700" alt="determination_allow_changes" src="https://github.tools.sap/user-attachments/assets/7a96f23f-cab2-4d8e-908d-466f989fd995" />

 The added determination can be seen at the BDEF:
 
 <img width="724" height="872" alt="det_added_bdef" src="https://github.tools.sap/user-attachments/assets/012fec4a-69ac-4f5f-b592-19b5e99452b6" />

 The implementation of the determination will be added to the Behavior Implementation: 

<img width="1235" height="700" alt="determination_added_in_bil" src="https://github.tools.sap/user-attachments/assets/bf92b055-7028-43b3-b3c1-5ec021780e6e" />



 2. Persist the rule to your MD file. Similarly, as at example above, you can persist this rule to your MD file, so that when generating the RAP Business Object, this determination will be included. If you are at the same session, just add the prompt `Persist this determination to my MD file` and the Custom Agent will add this to your MD file like below: 

 <img width="1325" height="600" alt="persist_det_keep" src="https://github.tools.sap/user-attachments/assets/8a5cbae4-9f63-4b8f-9426-7bbc7805f24d" />

 You should see the added determination in your BO. Test it in UI and you will see that it works as expected.

 <img width="1000" height="600" alt="UI_DET" src="https://github.tools.sap/user-attachments/assets/3036d367-5f9a-41bd-abca-7e4badcd2888" />


## 8. Be creative! 

Your Agent should be your helping hand, so feel free to test exploratively, give various prompts and change the rules accordingly!
Some other prompts/rules you can try: 

 * Add a new entity to my BO.
 
 * Rename the field X to field Y in my BO. 
  
 * Add side effects on field X. 

 * For each field add a validation that ensures that no field is initial

## 9. OPTIONAL: Configure Custom Agent in ADT Eclipse 

The Custom Agent option is not enabled in SAP yet and therefore you cannot see Custom Agent in Copilot Chat in Eclipse. But, you can still create a Custom Agent via the Copilot in ADT. In order to ensure that Copilot follows the instruction that you want for your Agent, you need to click on Copilot Settings -> Custom Instructions and add your Instructions there. With this limitation you can have only one Agent for a project. Here are some helpful links for this: Copilot Instructions: [Copilot Instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions?tool=eclipse) and [Eclipse Instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions-in-your-ide/add-repository-instructions-in-your-ide?tool=eclipse). 

In principle, the steps of giving prompts and persisting the rules should work. Sometimes however you might get an error that states: "Session not found". For example, in the case when you want to rename a field. The field will be renamed, but the artifacts might remain inactive due to this error. This is a known limitation. In this case, try to restart the ADT or manually activate the artifacts. 

In general however, be aware that the performance with the Copilot in ADT Eclipe is slower. Hence we highly recommend the Visual Studio Code Studio for Configuring a Custom Agent. 

---

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).

***