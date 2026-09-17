## Feature Overview

*ABAP Development Tools for Visual Studio Code* (ADT for VS Code) is the IDE you will use throughout [RAP 130](https://github.com/SAP-samples/abap-platform-rap130) to create, edit, activate, and test ABAP objects directly from VS Code.

The purpose of this exercise is to familiarize you with the core VS Code / ADT mechanics before diving into **Exercise 2**. The four sub-exercises below cover everything you will use repeatedly throughout the rest of [RAP 130](https://github.com/SAP-samples/abap-platform-rap130).

> #### 💡 Development Effort: **S** 💡

### Further Reading

- [ADT for VS Code Documentation](https://help.sap.com/docs/abap-cloud/abap-development-tools-for-visual-studio-code/abap-development-tools-for-visual-studio-code?locale=en-US) on the SAP Help Portal
- [RAP 130 Repository](https://github.com/SAP-samples/abap-platform-rap130)

### Availability

ADT for VS Code is available for:

- SAP BTP, ABAP environment
- SAP S/4HANA Cloud
- SAP S/4HANA and SAP S/4HANA Cloud, private edition

---

## Development Guide

This guide walks you through the four core ADT for VS Code mechanics you will use throughout RAP 130:

1. Create a new ABAP object
2. Activate ABAP objects
3. Create and test a business service
4. Navigate the Project Explorer

### Prerequisites

- Access to the [AI6 ABAP System](https://95dd9c04-b618-4e5c-beb1-be3d70277ded.abap-web.eu10.hana.ondemand.com/ui#Shell-home) in a SAP BTP ABAP environment (see **Technical Setup** in the sidebar)
- Completed Exercise 1 (ADT MCP Server enabled)

### 1. How to create a New ABAP Object in VS Code

Every ABAP object type (CDS data definition, service definition, service binding, class, etc.) is created through the same VS Code dialog.

>[!TIP]
>If you return after a break and find yourself logged out of the Steampunk instance, your session may have expired. Right-click the destination (if it was added as a folder) and select _Log On to Destination..._ to restore the connection.

> [!IMPORTANT]  
> All objects must be assigned to your development package (e.g. `ZWORKSHOP_###_VSC` — replace `###` with your participant number).

1. Open the **Command Palette**:
   - Windows/Linux: `Ctrl+Shift+P` | macOS: `Cmd+Shift+P`
2. Type or select **ABAP: Create New ABAP Object**
   - Direct shortcut — Windows/Linux: `Ctrl+Shift+Alt+N` | macOS: `Cmd+Shift+Option+N`
3. Pick the object type from the list (e.g. **Data Definition (Type: DDLS/DF)**)
4. Fill in the dialog:
   - **Package**: your development package
   - **Name**: object name (e.g. `ZVS_C_TRAVEL###`)
   - **Description**: short description
   - **Referenced Object** *(optional)*: CDS entity or database table to pre-populate fields
5. Assign a **transport request**
6. Click **Finish**

The object is created as **inactive** in the ABAP Repository, appears under the package in the **Explorer** sidebar, and opens in the editor.

>[!Note]
>You'll use this exact same dialog to create every object in the rest of RAP 130 — CDS views, service definitions, service bindings, and more.

### 2. How to activate ABAP Objects in VS Code

Objects must be **activated** before they are usable (visible in the ABAP Dictionary, callable at runtime).

**Single object:**

| Method | Windows/Linux | macOS |
|---|---|---|
| Keyboard shortcut | `Ctrl+F3` | `Cmd+F3` |
| Command Palette | `Ctrl+Shift+P` → **ABAP: Activate** | `Cmd+Shift+P` → **ABAP: Activate** |

**Multiple objects:**

| Method | Windows/Linux | macOS |
|---|---|---|
| Keyboard shortcut | `Ctrl+Shift+F3` | `Cmd+Shift+F3` |
| Command Palette | `Ctrl+Shift+P` → **ABAP: Activate All...** | `Cmd+Shift+P` → **ABAP: Activate All...** |
| Toolbar | **Activate All** button at the bottom toolbar | same |

>[!Note]
>ADT performs a **syntax check** before activation. Activation may succeed even with syntax errors — check the **Problems** panel afterward. Warnings don't block activation.

### 3. How to create and test a Business Service in VS Code

A **business service** = a **service definition** (what data to expose) + a **service binding** (which protocol: OData V2, V4, SQL, InA).

**Step 1 — Creating a Service Definition**

1. Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) → **ABAP: Create New ABAP Object**
2. Select **Service Definition**
3. Enter Package, Name, Description → **Finish**
4. In the editor, add the entities to expose (typically CDS projection views):

```
@EndUserText.label: 'Travel Service'
define service ZVS_UI_TRAVEL_O4### {
  expose ZVS_C_TRAVEL###;
  expose ZVS_C_BOOKING###;
}
```

5. Save and activate (→ Exercise 1.4.2)

**Step 2 — Creating a Service Binding**

1. Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) → **ABAP: Create New ABAP Object**
2. Select **Service Binding**
3. Enter:
   - **Package**: your dev package
   - **Name**: binding name (⚠️ **max 26 characters**)
   - **Description**: e.g., "Travel OData V4 Service"
4. Select **Binding Type**: typically **OData V4** for Fiori Elements
5. Search for and select the **Service Definition** from Step 1
6. Assign transport request → **Finish**
7. Activate the binding (→ Exercise 1.4.2)

**Step 3 — Publishing and Previewing a Service**

1. Open the service binding in the editor
2. Click **Publish** to register the service
3. Click **Preview** to open the Fiori Elements app in your browser
4. Test the app (list report, object page, create/update/delete if enabled)

<img width="602" height="438" alt="image" src="https://github.tools.sap/user-attachments/assets/2d572358-9f41-45a7-b9c2-4de3afbf19a5" />


>[!Note]
>You'll create and test business services multiple times in RAP 130. This is how you verify the generated app works before moving to the next exercise.

### 4. Navigate the Project Explorer

The **Explorer** sidebar (left side of VS Code) shows your ABAP project structure, grouped by object type:

<img width="200" height="308" alt="image" src="https://github.tools.sap/user-attachments/assets/2f487c93-e0b3-4c0d-a4f6-73fea856c8f2" />





| Task | How |
|---|---|
| Find an object | Expand the package → expand the category → click the object |
| Edit an object | Double-click in Explorer → opens in the editor |
| Activate an object | Right-click → **Activate**, or `Ctrl+F3` / `Cmd+F3` while editing |
| View object details | Hover over the object name to see type and status |
| Refresh after creation | Right-click the package → **Refresh** |

---

## Keyboard Shortcuts Quick Reference

| Action | Windows/Linux | macOS |
|---|---|---|
| Command Palette | `Ctrl+Shift+P` | `Cmd+Shift+P` |
| Open ABAP Object | `Ctrl+Shift+A` | `Cmd+Shift+A` |
| Create ABAP Object | `Ctrl+Shift+Alt+N` | `Cmd+Shift+Option+N` |
| Activate object | `Ctrl+F3` | `Cmd+F3` |
| Activate all inactive | `Ctrl+Shift+F3` | `Cmd+Shift+F3` |
| Save | `Ctrl+S` | `Cmd+S` |
| Find/Replace | `Ctrl+H` | `Cmd+H` |
| Run ABAP Unit Tests | `Ctrl+Shift+F10` | `Cmd+Shift+F10` |

---

## Practice Ideas

- Explore the package structure of the pre-built reference scenario `/DMO/FLIGHT` in the Explorer to get comfortable with object categories
- Create a simple CDS view and activate it to memorize the workflow before **Exercise 2** begins
- Use batch activation (`Ctrl+Shift+F3` / `Cmd+Shift+F3`) to activate multiple objects at once and observe the **Problems** panel

Ready to let GitHub Copilot generate a full RAP app for you? Continue with **[Exercise 2: Generate the SAP Fiori App via MCP Tools](https://github.com/SAP-samples/abap-platform-rap130/blob/main/exercises/ex02/README.md)**.

>[!note]
>In Exercise 2 you will be generating a Service using a prompt. Please use the following prompt instead:
>```
>Generate a transactional SAP Fiori app for travel management using the ABAP RAP generator.
>Use the following specification:
>
>Package: ZWORKSHOP_###_VSC
>Entity 1: Travel, based on the structure /DMO/TRAVEL_DATA
>Entity 2: Booking, based on the structure /DMO/BOOKING_DATA (child of Travel)
>Create Travel and Booking with Table Entities
>All generated object names should end with the prefix "VS_" and suffix "###"
>```

## Troubleshooting

| Issue | Solution |
|---|---|
| Object doesn't appear in Explorer after creation | Refresh the Explorer (right-click package → **Refresh**) or check the correct category |
| Activation fails with "syntax error" | Check the **Problems** panel for details; fix the error and re-activate |
| Service binding preview shows blank | Ensure the service binding is activated and the underlying CDS views have data |
| Command Palette command not found | Ensure the ADT for VS Code extension is installed and active |
| Package creation fails | Known limitation — create packages in Eclipse or use pre-created packages |
| Service binding right-click context menu missing | Use the Command Palette dialog instead |

## Feedback

- We appreciate your feedback. See [Tell Us what You Think](https://github.tools.sap/ABAP-for-HANA-Programming-Model/CodeJam-2608/blob/main/README.md#tell-us-what-you-think).