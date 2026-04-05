# Screen Flows

> **When to read this:** When building a screen flow that collects user input, guides users through a multi-step process, or embeds an interactive form on a Lightning page, quick action, or Experience Cloud site.

## Rules

- When building a screen flow, always set the run context explicitly (User, System with Sharing, or System without Sharing) because the default is User context, which means the flow respects the running user's object permissions, field-level security, and record sharing -- and that will silently hide fields or block DML if the user lacks access.
- Never put DML elements (Create Records, Update Records, Delete Records) inside a Loop element because each iteration counts against the 150 DML statement governor limit. Collect records into a collection variable inside the loop, then perform a single DML outside the loop.
- When using system context (with or without sharing), remember that certain screen components -- Lookup, Address, Dependent Picklist, File Upload, and Dynamic Forms for Flows -- still execute their own queries in the running user's context. System mode does not override their internal data access.
- Always add fault paths to every DML element in a screen flow because unhandled DML failures kill the flow with an ugly unhandled-fault error page. Route faults to a dedicated error screen that explains the problem in plain language.
- When embedding a screen flow in Experience Cloud, always test as a guest user and as a community user separately because the guest user profile has its own object and field-level permissions that are more restrictive than internal profiles.
- Never assume the Previous button is safe to enable without testing because going back can re-execute elements between screens, causing duplicate DML operations. Disable Previous on screens that follow DML elements unless you have explicitly handled idempotency.
- Always name screen flow elements with descriptive, action-oriented labels (e.g., `Collect_Contact_Info`, `Display_Confirmation`) because generic names like `Screen_1` make debugging and maintenance painful.
- When collecting user input on a screen, always set required fields and use validation formulas on input components because screen flows do not enforce field-level required settings from the object -- you must configure validation at the flow screen level.

## How It Works

Screen flows are interactive flows that present one or more screens to users, collecting input, displaying information, or guiding users through a business process. They pause at each Screen element and wait for user interaction before continuing. Between screens, the flow can execute logic elements (Decisions, Assignments, Loops), data elements (Get/Create/Update/Delete Records), and action elements (Apex, Subflows, Send Email).

Screen flows run in the context of a transaction that starts when the flow launches and commits when the flow finishes (or when an intermediate screen is reached, depending on the element configuration). Each screen acts as a transaction boundary -- DML performed before a screen is committed before the screen renders. This means that if a user abandons the flow mid-way, any records created before the last screen are already committed to the database.

The flow runtime provides built-in navigation: Next (advance to the next screen), Previous (go back to the prior screen), Pause (save the interview for later), and Finish (complete the flow). You control which buttons appear via the footer configuration on each Screen element. The Finish button appears automatically on the last screen.

Reactive screens (API version 59.0+, generally available since Spring '23) allow components on the same screen to react to each other in real time. When a user changes a value in one component, other components on the same screen can update their visibility, values, or options without requiring navigation to a new screen. This is powered by conditional visibility and reactive screen components.

## Flow Builder Navigation

### Creating a New Screen Flow
Setup → Flows → New Flow → Screen Flow → Create
→ (Optionally) set "Run flow as" in the Start element: User, System Context - With Sharing, or System Context - Without Sharing

### Adding a Screen Element
Click **+** on the canvas → Screen
→ Drag components from the left panel onto the screen canvas
→ Configure each component's properties in the right panel

### Configuring Screen Header and Footer
Select the Screen element → click the screen header area
→ Toggle **Show Header** on/off (displays the screen label at top)
→ Toggle **Show Footer** on/off (controls Previous/Next/Finish/Pause buttons)
→ Expand **Configure Footer** to customize button labels or hide individual buttons

### Setting Conditional Visibility
Select any component on a screen → look for **Set Component Visibility** in the right panel
→ Choose "All Conditions Are Met" / "Any Condition Is Met" / "Custom Condition Logic Is Met"
→ Add conditions referencing other components on the same screen, flow variables, or formulas
→ The component appears only when conditions evaluate to true

### Setting Run Context
Click the **Start** element on the canvas → in the right panel, find **How to Run the Flow**
→ Select one of:
  - **User** (default): respects running user's permissions and sharing
  - **System Context - With Sharing**: bypasses object/field permissions but respects record sharing
  - **System Context - Without Sharing**: bypasses all permissions and sharing

### Enabling Pause
Setup → Process Automation Settings → check **Let Users Pause Flows**
→ Then in each Screen element's footer, the Pause button can be shown or hidden

## Configuration Examples

### Basic Data Collection Screen

**Element Type:** Screen
**Components:**
| Component | Type | Configuration |
|-----------|------|---------------|
| First Name | Text | Required = true, Max Length = 80 |
| Last Name | Text | Required = true, Max Length = 80 |
| Email | Email | Required = true |
| Phone | Phone | Required = false |
| Preferred Contact Method | Radio Buttons | Choices: Email, Phone, Text |
| Additional Notes | Long Text Area | Required = false, visible only when Preferred Contact Method = "Text" (conditional visibility) |

**After Screen:** Assignment element maps input values → Create Records element inserts a Lead.

### Reactive Screen with Conditional Visibility

**Scenario:** Show different fields based on a picklist selection on the same screen.

**Screen Components:**
1. **Issue Type** (Picklist): choices = "Billing", "Technical", "General"
2. **Invoice Number** (Text): conditional visibility = `{!Issue_Type} Equals Billing`
3. **Error Message** (Long Text Area): conditional visibility = `{!Issue_Type} Equals Technical`
4. **Product Line** (Picklist): conditional visibility = `{!Issue_Type} Equals Technical`
5. **General Description** (Long Text Area): conditional visibility = `{!Issue_Type} Equals General`

The user selects an Issue Type and the relevant fields appear instantly on the same screen without navigating away. This requires API version 59.0+.

### Custom LWC in a Screen Flow

**Meta XML Configuration (`myFlowComponent.js-meta.xml`):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>62.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__FlowScreen</target>
    </targets>
    <targetConfigs>
        <targetConfig targets="lightning__FlowScreen">
            <!-- inputOnly: flow passes data TO the component -->
            <property name="recordId" type="String" label="Record ID" role="inputOnly" />
            <!-- outputOnly: component passes data BACK to the flow -->
            <property name="selectedValue" type="String" label="Selected Value" role="outputOnly" />
            <!-- no role: bidirectional (input and output) -->
            <property name="quantity" type="Integer" label="Quantity" default="1" />
        </targetConfig>
    </targetConfigs>
</LightningComponentBundle>
```

**Supported Property Types for Flow Screen LWCs:**
- `String`, `Integer`, `Boolean`, `Date`, `DateTime`
- `@salesforce/schema/ObjectApiName.FieldApiName` (sobject field references)
- `apex://ClassName.InnerClassName` (Apex-defined types)

**JavaScript Events for Flow Integration:**
```javascript
import { LightningElement, api } from 'lwc';
import { FlowAttributeChangeEvent, FlowNavigationNextEvent } from 'lightning/flowSupport';

export default class MyFlowComponent extends LightningElement {
    @api recordId;       // input from flow
    @api selectedValue;  // output to flow
    @api quantity;       // bidirectional

    // notify the flow that an output value changed
    handleSelection(event) {
        this.selectedValue = event.detail.value;
        // FlowAttributeChangeEvent tells the flow runtime the value changed
        const attributeChangeEvent = new FlowAttributeChangeEvent(
            'selectedValue',       // must match the @api property name
            this.selectedValue     // the new value
        );
        this.dispatchEvent(attributeChangeEvent);
    }

    // programmatically navigate to the next screen
    handleNext() {
        const navigateNextEvent = new FlowNavigationNextEvent();
        this.dispatchEvent(navigateNextEvent);
    }

    // optional: validate before allowing navigation
    // the flow runtime calls this automatically when the user clicks Next/Finish
    @api
    validate() {
        if (!this.selectedValue) {
            return {
                isValid: false,
                errorMessage: 'Please select a value before continuing.'
            };
        }
        return { isValid: true };
    }
}
```

**Available Navigation Events:**
| Event | Purpose |
|-------|---------|
| `FlowNavigationNextEvent` | Navigate to the next screen |
| `FlowNavigationBackEvent` | Navigate to the previous screen |
| `FlowNavigationFinishEvent` | Finish the flow |
| `FlowNavigationPauseEvent` | Pause the flow interview |

### Screen Flow Distribution Methods

| Method | How to Set Up | Input Variables | Finish Behavior | Best For |
|--------|---------------|-----------------|-----------------|----------|
| **Lightning Record Page** | App Builder → drag Flow component → select flow → map `recordId` | Automatic `recordId` from page context | Restarts or stays on page | Record-context actions (edit, enrich, validate) |
| **Quick Action** | Setup → Object → Buttons, Links, Actions → New Action → Action Type: Flow → select flow | Automatic `recordId` from record | Modal closes | On-demand record operations |
| **Utility Bar** | App Builder → Utility Items → add Flow → select flow | No automatic record context | Stays in utility bar | App-wide tools (log a call, quick create) |
| **Experience Cloud Page** | Experience Builder → drag Flow component onto page → select flow | Map variables in component properties | Configurable via flow finish behavior | Customer/partner-facing processes |
| **Visualforce Page** | Add `<lightning:flow>` Aura component to VF page using Lightning Out | Pass via `$CurrentPage.parameters` or Apex | Custom via `onstatuschange` handler | Legacy UI integration, custom portals |
| **Custom LWC** | Use `<lightning-flow>` base component in your LWC | Pass via `inputVariables` property | Handle `onstatuschange` event | Full control over flow lifecycle |
| **Direct URL** | `/flow/Flow_API_Name?var1=value1&retURL=/path` | Query string parameters matching input variable API names | Redirects to `retURL` value | Email links, external buttons |

### Passing Input Variables to an Embedded Flow (LWC)

```html
<!-- parentComponent.html -->
<template>
    <lightning-flow
        flow-api-name="My_Screen_Flow"
        flow-input-variables={inputVariables}
        onstatuschange={handleStatusChange}>
    </lightning-flow>
</template>
```

```javascript
// parentComponent.js
import { LightningElement, api } from 'lwc';

export default class ParentComponent extends LightningElement {
    @api recordId;

    // input variables must be an array of { name, type, value } objects
    get inputVariables() {
        return [
            { name: 'recordId', type: 'String', value: this.recordId },
            { name: 'source', type: 'String', value: 'Lightning Page' }
        ];
    }

    handleStatusChange(event) {
        // event.detail.status can be: 'STARTED', 'PAUSED', 'FINISHED', 'ERROR'
        if (event.detail.status === 'FINISHED') {
            // access output variables from event.detail.outputVariables
            const outputVariables = event.detail.outputVariables;
            // each outputVariable has: { name, dataType, value }
        }
    }
}
```

## Common Mistakes

1. **Running screen flows in User context when guest users need access** -- Guest user profiles have minimal permissions by default. The flow fails silently or returns no data because the guest profile lacks Read on the object. Fix: Either grant object/field permissions to the guest user profile, or run the flow in System Context - Without Sharing (and validate input carefully to prevent data exposure).

2. **Enabling the Previous button after DML elements** -- When a user clicks Previous, the flow re-renders the prior screen, but any DML executed between those screens already committed. Going back and then forward again re-executes the DML, creating duplicate records. Fix: Disable the Previous button on any screen that follows a DML element, or add a Decision element that checks whether the record already exists before creating it.

3. **Forgetting that screen flow transactions commit at each screen boundary** -- Developers assume the entire flow is one transaction that rolls back on failure. In reality, DML before a screen is committed before the screen renders. If a user abandons the flow after Screen 2 of 4, records created before Screen 2 persist. Fix: Design screen flows so that all DML occurs after the last data-collection screen, or use a confirmation screen before committing.

4. **Not adding fault paths to DML elements** -- An unhandled DML failure (duplicate rule, validation rule, required field missing) shows the raw Salesforce error page. Fix: Add a fault path to every Create/Update/Delete Records element and route to an error screen that displays `{!$Flow.FaultMessage}` in a Display Text component.

5. **Using SOQL in a loop via Get Records inside a Loop element** -- Each Get Records inside a loop counts against the 100 SOQL query governor limit. A loop of 101 records causes a limit exception. Fix: Move the Get Records element before the loop and filter/sort the collection to get the data you need.

6. **Hardcoding picklist values in Choice resources** -- When the picklist values change on the object, the flow choices become stale. Fix: Use Dynamic Record Choice Sets or the Get Picklist Values invocable action to pull current picklist values at runtime.

7. **Not testing reactive screens in the correct API version** -- Conditional visibility reactivity requires API version 59.0+. Flows created in older API versions do not support same-screen reactivity. Fix: Check the flow's API version in flow properties and update to 59.0 or later.

8. **Assuming system context bypasses everything in screen flows** -- Lookup components, Address components, Dependent Picklists, File Upload, and Dynamic Forms for Flows still query data using the running user's permissions, even when the flow is set to System Context. Fix: Test these components as the actual end user. If the user lacks Read access to the lookup object, the lookup component returns no results regardless of the flow's run context.

9. **Not handling the Pause resume experience** -- When users pause a flow, they need the Paused Flow Interviews component on their Lightning page to resume. Without it, paused interviews are invisible. Fix: Add the Paused Flow Interviews component to relevant Lightning pages and record pages. Also enable "Let Users Pause Flows" in Setup → Process Automation Settings.

10. **Deploying screen flows without testing as different user profiles** -- A flow that works perfectly for a System Administrator may fail for a Standard User or Community User due to permission differences. Fix: Use the "Debug" button in Flow Builder and select "Run flow as another user" to test with different profiles before deployment.

## See Also

- [Elements and Resources Reference](./elements-and-resources.md)
- [Common Patterns: Bulkification](../common-patterns/) (when available)
- [Common Patterns: Error Handling](../common-patterns/) (when available)
- [Record-Triggered Flows](../record-triggered/) (when available)
