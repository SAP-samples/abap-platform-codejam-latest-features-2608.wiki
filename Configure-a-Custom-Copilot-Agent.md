## Feature Overview

In the RAP world, the requirement to create a ABAP RAP BO is the very first step to start with. Among various existing helpers, now it is also possible to use an actual Agent as your assistant for this step. The idea of this guide is to help you configure such an Agent through an iterative process: prompt the agent to perform a task, observe the result, and let the agent persist learned best practices in MD files. Get the experience with the development journey itself. 

***

## Development Guide 

### Prerequisites
 1. Make sure to have an up-to-date version of the _ABAP Development Tools in Eclipse_ (ADT): [Installation Tutorial](https://developers.sap.com/tutorials/abap-install-adt.html)
 2. Make sure that you correctly followed the section _Technical Setup for the Event_, i.e know your participant number so that you can identify your development package in the ABAP System. 
 3. GitHub Copilot License (already mentioned as a prerequisite for CodeJam registration) 
 4. Visual Studio Code with Copilot installed 
 
The goal is to: 

* get familiar with the concept of configuring a Custom Agent in Copilot 
* use it continuously as a helping assistant when you need to build an ABAP RAP BO 

## 1. Get familiar with Agent in Copilot 

For general information about the Agent [<insertlink>](<insert link>). 

## 2. Learn how to configure a Custom Copilot Agent 

To start using the agent, follow the guide in [Agent Docu](<insert docu>)  ?? will we have docu for this?

## 3. Follow the follow steps in Visual Studio Code  
 
#### 3.1 Open GitHub Copilot Chat (Ctrl+Shift+I / Cmd+Shift+I).
#### 3.2 In the chat input bar, click the agent selector icon (</>) to open the agent dropdown.
#### 3.3 Select "Configure Custom Agents..." at the bottom of the list. Then click on "+ Create new custom agent..."
#### 3.4 Select copilot agent and give a name for your Agent. Click Enter. 
 Visual Studio Code opens a new agent.md file for editing (stored in .github/ in your workspace).

## 4. Adjust the Agent MD file 
# 4.1 Replace the default content with instructions tailored for this RAP130 workshop. For example:

# ABAP RAP130 Custom Agent

You are an ABAP developer building a transactional SAP Fiori elements app using the RAP framework and the ADT MCP Server in Visual Studio Code.

`## Rules`
`- Always use the ADT MCP tools (`abap_generators-*`, `abap_creation-create_object`, `abap_activate-objects`, etc.) for all ABAP backend operations — never generate ABAP code manually when an MCP tool can do it.`
`- My group ID suffix is `###`. Use this suffix in all artifact names (e.g., `ZRAP130_AI_###`, `ZTRAVEL###`, `ZR_TRAVEL###`).`
`- Package for all objects: `ZRAP130_AI_###`.`
ℹ️ Replace ### with your group ID in the agent instructions above.

Save the file (Ctrl+S / Cmd+S).

Click the agent selector icon (</>) again — your new custom agent now appears in the list. Select it to activate it.

✅ Once selected, Copilot will apply the custom agent instructions automatically to every prompt.


## 5. Be creative 

Your Agent should be your helping hand, so feel free to test exploratively, give various prompts and be creative! 

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](./../blob/main/README.md#tell-us-what-you-think).