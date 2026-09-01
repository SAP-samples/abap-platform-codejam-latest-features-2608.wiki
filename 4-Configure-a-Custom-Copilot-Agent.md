## Feature Overview

In the RAP world, the requirement to create a ABAP RAP Business Object is the very first step to start with. Among various existing helpers, now it is also possible to use an actual Custom Agent as your assistant for this step. The idea of this guide is to help you configure such an Agent through an iterative process: prompt the agent to perform a task, observe the result, and let the agent persist learned best practices in MD files. 
Get your own experience and enjoy the development journey!

>#### :bulb:  Development Effort: **M**  :bulb:

***

##  Development Guide 

##  Prerequisites
 1. Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT): [Installation Tutorial](https://developers.sap.com/tutorials/abap-install-adt.html)
 2. Make sure that you correctly followed the section _Technical Setup for the Event_, i.e know your participant number so that you can identify your development package in the ABAP System. 
 3. GitHub Copilot License (already mentioned as a prerequisite for CodeJam registration) 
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
> Please first ensure that your ADT MCP Server is running as below: 

<img width="900" height="500" alt="image" src="https://github.tools.sap/user-attachments/assets/40c0c9e2-f167-408b-b18a-04f8c19627de" />

## 2. Connect to the system via Visual Studio Code and add your ABAP Destination as Folder to your Workspace  
 1. In View Tab, open the Command Palette (Ctrl + Shift + P) 
 2. Type ">" and choose the option: ABAP: Logon to the Destination ..
 3. Give the corresponding [AI3 URL](https://b8443c56-ceb0-4a12-8f4b-d0a004bb2f72.abap.eu10.hana.ondemand.com) for the System and the System ID: AI3. You should be logged on successfully. 
 4. Type ">" in the Command Palette and select the option: "ABAP: Add Destiantion as Folder to Workspace". Select AI3 and click Enter. You should see the System AI3 in your Explorer Workspace. 
 5. Type ">" in the Command Palette and select the option: "ABAP: Add Package as Folder to Workspace". Enter your package name and click Enter. You should see your package in your Explorer Workspace.

## 3. Learn how to configure a Custom Copilot Agent 
The steps below show you how to configure a Custom Agent in Visual Studio Code. 

 1. Open GitHub Copilot Chat (Ctrl+Shift+I / Cmd+Shift+I).
 2. In the chat input bar, click the agent selector icon (</>) to open the agent dropdown.
 3. Select "Configure Custom Agents..." at the bottom of the list. Then click on "+ Create new custom agent..."
 4. Select the option _~/.copilot/agents Global (only used by Copilot Agents)_ and give a name to your Custom Agent. Click Enter. 

Visual Studio Code opens automatically a new MD file (with the name you gave) for editing (stored in .github/ in your workspace).
<img width="900" height="500" alt="MDfile_Agent" src="https://github.tools.sap/user-attachments/assets/d6d1e80d-f086-458c-94c6-febb8f6fb633" />

(Click the agent selector icon (</>) in the Copilot Chat again — your new Custom Agent now appears in the list. Select it to activate it.

ℹ️ Once selected, Copilot will apply the Custom Agent instructions automatically to every prompt you give and the rules you gave in your MD file. 

## 4. Initial adjustment of your Agent MD file
 4.1 Enable the button Configure Tools by removing the '#' in front of tools. This allows you to always synchronize with Tools similarly as in the Copilot Chat. 

<img width="800" height="400" alt="ConfigureTools" src="https://github.tools.sap/user-attachments/assets/c717cc10-74c9-4e27-82bb-1c2df8b150bf" />


 4.2 Replace the default content with some initial instructions tailored for this CodeJam. For example:

    # ABAP CodeJam Custom Agent

    You are an RAP ABAP developer building a transactional SAP Fiori elements app using the RAP framework and the ADT MCP Server in Visual Studio Code.

    ## Rules
    - Always use the ADT MCP tools (`abap_generators-*`, `abap_creation-create_object`, `abap_activate-objects`, etc.) for all ABAP backend operations —     never generate ABAP code manually when an MCP tool can do it.
    My group ID suffix is `###`. Use this suffix in all artifact names (e.g., `ZRAP_AI_###`, `ZTRAVEL###`, `ZR_TRAVEL###`).
    - Package for all objects: `ZRAP_AI_###`.


 4.3 First Task for the Custom Agent: Replace ### with your group ID in the Agent instructions above. You can do this via the Copilot chat, by giving the prompt: "Change my suffix from '###' to 'insert_your_suffix'". The Custom Agent knows exactly the file to change and asks for your permission to do that change like below: 
<img width="900" height="500" alt="changeSuffixViaChat" src="https://github.tools.sap/user-attachments/assets/66742959-9285-4453-b9e5-a244b3495a0e" />

 After clicking Allow Once, the change will take place. Ensure to click the Keep button. The first change should be seen as below (in this example the suffix is 'Z00'). 

<img width="900" height="500" alt="ChangeSuffixSuccessfully" src="https://github.tools.sap/user-attachments/assets/f93b1073-2cbd-4b7f-ba9a-0e2b35767c59" />

 You can certainly change your suffix also directly to the MD file. Save the MD file (Ctrl+S / Cmd+S).

## 5. Create your RAP Business Object based on your initial instructions 
 Now that you have some initial instructions to your Custom Agent, let us create our RAP Business Object. Here is a list of some prompts/rules you can start with: 
 
 5.1. Give the following prompt in your Copilot Chat: _Create a RAP managed Business Object_

The Custom Agent will read your MD file and follow the current rules given. Namely, it should create the artifacts at the package you specified and use the naming convention you defined. Before doing any change, it will show the steps and always inform and ask you for your allowance, like below:

 5.2. Run ABAP Destinations-get list

ℹ️ The following exercices screenshots show UIA as destination. Please keep in mind that your destination is AI3. 

<img width="800" height="400" alt="1_ABAP_lisdestinations_allow" src="https://github.tools.sap/user-attachments/assets/2818e0fa-9bbf-480d-954d-b437b865c505" />
 
 5.3. Run abap_generators-get schema

<img width="800" height="400" alt="Allow_json_Schema" src="https://github.tools.sap/user-attachments/assets/d8b8a7c6-3085-4ce5-9edf-ebedb4b4d83c" />
 
 5.4. Run abap_transport-get

<img width="1015" height="873" alt="2_allow_abap_transport_get" src="https://github.tools.sap/user-attachments/assets/ae7673c5-dd3c-49fa-82d7-d5aa7e0453ed" />

 5.5. Run abap_generators-generate objects 

<img width="900" height="500" alt="4_Allow_abap_generators" src="https://github.tools.sap/user-attachments/assets/6a272d46-0a46-4c6e-94d1-79c0e7fcbb0c" />

 5.6. Run abap_generators-generate objects 

<img width="900" height="500" alt="5_Allow_abap_generators_generate_objects_5" src="https://github.tools.sap/user-attachments/assets/1fcf5e56-e741-401f-a8b0-02ae5d8c0397" />

 5.7. Activation of objects 

<img width="900" height="500" alt="6_Allow_activate_objects" src="https://github.tools.sap/user-attachments/assets/e149b3e4-af7c-4452-8160-0e91a260fb77" />

 The generation of the RAP Business Object will take some seconds. After you allow the changes, as a result you should see a RAP managed Business Object created for you in your package in AI3. All your RAP Business Objects artifacts should be active. You just need to publish your Service Binding and activate it as the Copilot Chat suggests you. 

<img width="900" height="500" alt="ActivationSuccessful" src="https://github.tools.sap/user-attachments/assets/5c032011-7225-49da-8691-05aed7310402" />

## 6. Add a new field to your RAP Business Object

 6.1. In case you need to add a new field to your BO, this is easily achievable with the Custom Agent. Give the following prompt to the chat: "Add a new field named CustomAgent_Field of type char to my BO". The Custom Agent will ask you for the allowance to add the field in the corresponding artifacts like below: 

<img width="1082" height="814" alt="allo_add_field" src="https://github.tools.sap/user-attachments/assets/0f332376-3ab0-4ac0-9292-c4bb6dfbaa73" />


Once allowed, you can check that the field is added to all corresponding layers to your BO like below: 

<img width="1238" height="920" alt="CustomAgentFieldinBO" src="https://github.tools.sap/user-attachments/assets/825aaff6-645c-41f7-b3b1-c4a4e66f48b8" />

 6.2. Persist the rule to your MD file. 

Optionally, persist the rule to your MD file by prompting in the chat: "Persist the rule: "Add a field named CustomAgent_Field of type char to my file: "insert_your_filename". This will change your MD file accordingly. 

<img width="2014" height="829" alt="PersistRuleAddedField" src="https://github.tools.sap/user-attachments/assets/e930fe9b-07f1-43d9-aacb-594b53104f56" />


## 7. Add a determination to your Business Object. 

 7.1. Continue to customize your Custom Agent by adding a determination for your Business Object. For instance, give the following prompt in the chat: 
"Add a determination that sets the value of field CustomAgent_Field to 'SetByAgent' on modify." 

 Custom Agent will ask for your allowance and apply the change at your BDEF and Behvaior Implementation Class as below: 
<img width="1235" height="851" alt="determination_allow_changes" src="https://github.tools.sap/user-attachments/assets/7a96f23f-cab2-4d8e-908d-466f989fd995" />

 The added determination can be seen at the BDEF:
 
<img width="770" height="904" alt="det_added_bdef" src="https://github.tools.sap/user-attachments/assets/8836a8e8-23bf-4736-91ff-70ef03b72bf4" />

  The implementation of the determination will be added to the Behavivor Implementation: 

<img width="1902" height="773" alt="determination_added_in_bil" src="https://github.tools.sap/user-attachments/assets/324a9d6c-7b3f-42ea-8a92-7f6423fa9cbf" />

 7.2. Persist the rule to your MD file. 

  Similarly, as at example 6.2, you can persist this rule to your MD file, so that when generating the RAP Business Object, this determination will be included. If you are at the same session, just add the prompt "Persist this determination to my MD file" and the Custom Agent will add this to your MD file like below: 

<img width="2172" height="898" alt="persist_det_keep" src="https://github.tools.sap/user-attachments/assets/8a5cbae4-9f63-4b8f-9426-7bbc7805f24d" />


 You should see the added determination in your BO. Test it in UI and you will see that it works as expected.

<img width="1325" height="797" alt="UI_DET" src="https://github.tools.sap/user-attachments/assets/3036d367-5f9a-41bd-abca-7e4badcd2888" />

## 8. Be creative! 

Your Agent should be your helping hand, so feel free to test exploratively, give various prompts and change the rules accordingly!
Some other prompts/rules you can try: 

 8.1. Add a new entity to my BO.  
 8.2. Add side effects on field X. 
 8.3. For each field add a validation that ensures that no field is initial

## 9. OPTIONAL: Configure Custom Agent in ADT Eclipse 

The Custom Agent option is not enabled in SAP yet and therefore you cannot see Custom Agent in Copilot Chat in Eclipse. But, you can still create a Custom Agent via the Copilot in ADT. In order to ensure that Copilot follows the instruction that you want for your Agent, you need to click on Copilot Settings -> Custom Instructions and add your Instructions there. With this limitation you can have only one Agent for a project. Here are some helpful links for this: Copilot Instructions: [Copilot Instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions?tool=eclipse) and [Eclipse Instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions-in-your-ide/add-repository-instructions-in-your-ide?tool=eclipse). 

In principle, the steps of giving prompts and persisting the rules should work. Sometimes however you might get an error that states: "Session not found". For example, in the case when you want to rename a field. The field will be renamed, but the artifacts might remain inactive due to this error. This is a known limitation. In this case, try to restart the ADT or manually activate the artifacts. 

In general however, be aware that the performance with the Copilot in ADT Eclipe is slower. Hence we highly recommend the Visual Studio Code Studio for Configuring a Custom Agent. 


## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).

***


