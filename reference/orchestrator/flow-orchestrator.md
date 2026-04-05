# Flow Orchestrator

> **When to read this:** When building a multi-step, multi-user business process that spans days or weeks, when choosing between Orchestrator and approval processes, or when you need to assign sequential or parallel work items to different users with automated steps in between.

## Rules

- When a business process requires multiple users to complete different tasks in sequence or parallel (e.g., onboarding, multi-department approval, deal desk review), always use Flow Orchestrator because it manages stages, step assignment, notifications, and handoffs declaratively.
- Never use Flow Orchestrator for simple single-step automation that a record-triggered flow or screen flow can handle, because Orchestrator adds architectural overhead (stages, steps, evaluation flows) that is unnecessary for simple scenarios.
- When configuring interactive steps, always assign them to a specific user, public group, or queue -- never leave the assignee blank because the step will have no one to execute it and the orchestration stalls.
- When an orchestration needs to run automated logic between user steps, always use a background step with an autolaunched flow because background steps run without user interaction and do not create work items.
- Never put screen elements in a flow assigned to a background step because background steps run autolaunched flows only -- screen flows are reserved for interactive steps.
- When you need conditional stage transitions (e.g., skip Stage 3 if the deal amount is under $10,000), always use an evaluation flow that returns a Boolean because the evaluation flow controls whether a stage or step should execute.
- When adding the Orchestration Work Guide to a record page, always place it on the page layout of the object the orchestration is associated with because the Work Guide component only displays steps relevant to the current record.
- Always test orchestrations in a sandbox before deploying to production because orchestration runs consume resources and cannot be easily rolled back once work items are created.

## How It Works

### Architecture

Flow Orchestrator coordinates long-running business processes by breaking them into **stages** and **steps**. An orchestration is itself a flow (of type "Orchestration") that defines the sequence of stages. Each stage contains one or more steps. Steps come in three types:

1. **Interactive Steps**: Assign a screen flow to a specific user, public group, or queue. When the step activates, it creates a **work item** and sends an email notification to the assignee(s). The assignee completes the work by running the screen flow in the **Orchestration Work Guide** component on the associated record page. The orchestration pauses until the step is completed.

2. **Background Steps**: Run an autolaunched flow without user interaction. Background steps execute immediately when their stage activates (or when their entry conditions are met). They do not create work items. Use them for automated data updates, callouts, record creation, or any logic that does not require human input.

3. **MuleSoft Steps**: Run a MuleSoft integration flow asynchronously. These are used for cross-system orchestrations that involve external applications via MuleSoft Anypoint.

### Stages and Sequencing

Stages execute in the order they appear in the orchestration. Within a stage, steps can be configured to run:

- **At the start of the stage**: All steps with this setting begin simultaneously when the stage activates. Use this for parallel work (e.g., IT setup and HR paperwork happening at the same time).
- **After the previous step completes**: Steps run in sequence. Step 2 does not start until Step 1 is done.
- **When an evaluation flow returns True**: A step waits for a specified autolaunched flow to return `True` before starting. This enables conditional or event-driven step activation.

A stage completes when:
- **All steps are completed** (default), OR
- **An evaluation flow returns True**: Use this when not all steps need to finish for the stage to advance (e.g., any one of three parallel approvers is sufficient).

### Evaluation Flows

Evaluation flows are autolaunched flows that return a Boolean output variable. The orchestration calls them to decide:
- Whether a step should start (step-level entry condition)
- Whether a stage is complete (stage-level exit condition)
- Whether to skip a stage entirely

An evaluation flow receives the orchestration's context (e.g., the record ID) as input, performs queries or calculations, and sets an output variable (typically named `isReady` or `isComplete`) to `True` or `False`.

### Work Items and the Work Guide

When an interactive step activates, Salesforce creates a **work item** record assigned to the designated user, group, or queue. The system sends an email notification with a link to the associated record page. On that page, the **Orchestration Work Guide** Lightning component displays the screen flow that the assignee needs to complete.

The Work Guide component:
- Shows only the current user's pending steps
- Displays the screen flow inline on the record page
- Automatically marks the step as complete when the screen flow finishes
- Shows a summary of all stages and their status for visibility

To use the Work Guide, add the **Flow Orchestration Work Guide** component to the record page layout in Lightning App Builder.

### Orchestration Triggers

An orchestration can be started by:
- A **record-triggered flow** that uses a "Run Orchestration" action element
- An **Apex class** that invokes the orchestration programmatically
- A **button or quick action** that launches the orchestration

The most common pattern is a record-triggered flow that starts the orchestration when a record meets certain conditions (e.g., an Employee record's Status changes to "Pending Onboarding").

### Cost and Entitlements

As of Spring 2026, Flow Orchestration is a **standard flow type** available to all Salesforce editions that support Flow at no additional cost. Previously, orchestration runs were metered at 600 free runs per org per year with additional runs requiring a paid add-on. This restriction has been removed -- orchestrations now consume standard flow automation credits like any other flow type.

## Flow Builder Navigation

### Creating an Orchestration

Setup > Flows > New Flow > Flow Orchestration > Create
- The canvas shows a stage-based layout
- Click "Add Stage" to create stages
- Within each stage, click "Add Step" to add interactive or background steps

### Configuring a Stage

Click on a stage to configure:
- **Stage Label**: Descriptive name (e.g., "HR Review", "IT Setup", "Manager Approval")
- **Exit Condition**: "When all steps are completed" (default) or "When this flow returns True" (select an evaluation flow)

### Configuring an Interactive Step

Click "Add Step" > Interactive Step:
- **Step Label**: e.g., "Complete Benefits Enrollment"
- **Flow**: Select a screen flow
- **Assignee Type**: User, Public Group, or Queue
- **Assignee**: Select the specific user/group/queue, or use a resource (variable, formula) for dynamic assignment
- **When to Start**: "At start of stage," "After previous step," or "When a flow returns True"
- **Notification**: Automatic email sent to assignee with link to record page
- **Record Page**: Specify which record page the Work Guide appears on

### Configuring a Background Step

Click "Add Step" > Background Step:
- **Step Label**: e.g., "Provision User Accounts"
- **Flow**: Select an autolaunched flow (no trigger)
- **Input Variables**: Map values from the orchestration context to the flow's input variables
- **When to Start**: Same options as interactive steps

### Adding the Work Guide to a Record Page

Setup > Object Manager > [Object] > Lightning Record Pages > Edit Page
- In Lightning App Builder, drag the **Flow Orchestration Work Guide** component onto the page layout
- Recommended placement: main content area or a dedicated tab
- Save and activate the page

## Configuration Examples

### Example: Employee Onboarding Orchestration

**Trigger:** Record-triggered flow on Employee__c object fires when `Status__c` changes to "Pending Onboarding." The flow uses a "Run Orchestration" action to start the orchestration, passing the Employee__c record ID.

**Orchestration: Employee_Onboarding**

#### Stage 1: HR Review
| Step | Type | Flow | Assignee | When to Start |
|---|---|---|---|---|
| Verify Personal Info | Interactive | `Verify_Employee_Info` (Screen Flow) | HR Manager (User) | At start of stage |
| Run Background Check | Background | `Initiate_Background_Check` (Autolaunched) | N/A | At start of stage |

**Exit Condition:** When all steps are completed (both must finish before Stage 2 begins).

#### Stage 2: Department Setup (Parallel)
| Step | Type | Flow | Assignee | When to Start |
|---|---|---|---|---|
| Provision Laptop | Interactive | `IT_Equipment_Request` (Screen Flow) | IT Support (Queue) | At start of stage |
| Create User Accounts | Background | `Create_AD_and_Salesforce_Users` (Autolaunched) | N/A | At start of stage |
| Assign Desk/Office | Interactive | `Facilities_Assignment` (Screen Flow) | Facilities Team (Public Group) | At start of stage |

**Exit Condition:** When all steps are completed.

#### Stage 3: Manager Welcome
| Step | Type | Flow | Assignee | When to Start |
|---|---|---|---|---|
| Schedule Welcome Meeting | Interactive | `Manager_Welcome_Setup` (Screen Flow) | `{!$Record.Manager__r.Username}` (dynamic) | At start of stage |
| Send Welcome Email | Background | `Send_Onboarding_Welcome_Email` (Autolaunched) | N/A | After previous step |
| Update Status to Active | Background | `Set_Employee_Active` (Autolaunched) | N/A | After previous step |

**Exit Condition:** When all steps are completed. Orchestration ends.

#### Evaluation Flow Example: Skip Stage 3 for Contractors

If contractors do not need the manager welcome stage, create an evaluation flow:

**Flow:** `Should_Run_Manager_Welcome` (Autolaunched, No Trigger)
**Input:** `recordId` (Text)
**Logic:**
1. Get Records: Query Employee__c where Id = `{!recordId}`
2. Decision: Is `{!employee.Employment_Type__c}` = "Full-Time"?
   - True: Set `isReady` = True
   - False: Set `isReady` = False
**Output:** `isReady` (Boolean, Available for Output)

On Stage 3, set entry condition to "When this flow returns True" and select `Should_Run_Manager_Welcome`.

### Example: Deal Desk Review Orchestration

**Trigger:** Record-triggered flow on Opportunity fires when `Amount` > $100,000 and `StageName` changes to "Negotiation."

#### Stage 1: Financial Review
| Step | Type | Flow | Assignee |
|---|---|---|---|
| Review Pricing | Interactive | `Deal_Pricing_Review` | Finance Team (Queue) |
| Credit Check | Background | `Run_Customer_Credit_Check` | N/A |

#### Stage 2: Legal Review (conditional)
**Entry Condition:** Evaluation flow checks if `{!$Record.Contract_Required__c}` = True

| Step | Type | Flow | Assignee |
|---|---|---|---|
| Review Contract Terms | Interactive | `Legal_Contract_Review` | Legal Team (Queue) |

#### Stage 3: VP Approval
| Step | Type | Flow | Assignee |
|---|---|---|---|
| Final Approval | Interactive | `VP_Deal_Approval` | `{!$Record.Owner.Manager.Username}` |
| Update Stage to Closed Won | Background | `Close_Opportunity` | N/A |

## Orchestrator vs Approval Processes vs Screen Flows

| Aspect | Flow Orchestrator | Classic Approval Process | Flow Approval Process | Screen Flow |
|---|---|---|---|---|
| **Multi-user, multi-step** | Yes -- designed for this | Limited -- linear approvers only | Yes -- stages with parallel approvers | No -- single user session |
| **Parallel steps** | Yes -- multiple steps in a stage run simultaneously | No | Yes | No |
| **Background automation between steps** | Yes -- background steps | No | Limited | No |
| **User assignment and notification** | Built-in work items, email, Work Guide | Built-in approve/reject email | Built-in approve/reject | Must build custom notification logic |
| **Long-running (days/weeks)** | Yes -- designed for this | Yes | Yes | No -- tied to a user session |
| **Complexity** | High -- stages, steps, evaluation flows | Low -- simple approve/reject chains | Medium -- flow-based approval logic | Low -- single flow |
| **Cost (as of Spring 2026)** | Included (standard flow type) | Included | Included (does not consume orchestration credits) | Included |
| **Best for** | Complex multi-team handoffs, onboarding, deal desk | Simple approve/reject (legacy) | Modern approvals with conditional logic | Single-user data collection or wizards |

**Decision guide:**
- If you need approve/reject on a single record: Use Flow Approval Process (modern) or Classic Approval Process (legacy).
- If you need multiple users to do different tasks in sequence: Use Flow Orchestrator.
- If you need a user to fill out a form or wizard: Use a Screen Flow.
- If you need all three (form collection, approval, automated processing, handoffs): Use Flow Orchestrator with screen flows as interactive steps and autolaunched flows as background steps.

## Governor Limits and Considerations

| Limit | Value | Notes |
|---|---|---|
| Maximum active orchestration runs per org | No hard per-org limit (post-Spring 2026) | Subject to standard flow automation credit consumption |
| Steps per stage | 50 | Maximum steps within a single stage |
| Stages per orchestration | 50 | Maximum stages within a single orchestration |
| Evaluation flow timeout | Standard flow transaction limits apply | 10s CPU, 100 SOQL, 150 DML per evaluation |
| Work item email notifications | Standard email limits | 5,000 single emails per day (org-wide) |
| Background step transaction limits | Standard flow limits | Each background step runs in its own transaction |
| Interactive step screen flow limits | Standard screen flow limits | 50,000 records retrieved, 2,000 elements per interview |

## Common Mistakes

1. **Using Orchestrator for a simple approval that only needs one approver** -- Orchestrator is overkill for "manager approves a time-off request." Fix: Use a Flow Approval Process for straightforward approve/reject workflows. Reserve Orchestrator for multi-user, multi-step processes.

2. **Assigning a screen flow to a background step** -- Background steps require autolaunched flows. A screen flow assigned to a background step fails because there is no user session to render screens. Fix: Use an autolaunched flow (no trigger) for background steps. Use screen flows only for interactive steps.

3. **Not adding the Orchestration Work Guide to the record page** -- Without the Work Guide component, assigned users receive the email notification but have no way to complete the interactive step on the record page. They have to navigate to the Orchestration Work Items list view. Fix: Add the Flow Orchestration Work Guide component to the Lightning record page of the associated object via Lightning App Builder.

4. **Leaving the assignee blank or misconfigured on an interactive step** -- The step creates a work item with no owner, and the orchestration stalls indefinitely. Fix: Always set the assignee to a specific user, public group, or queue. For dynamic assignment, use a flow variable or formula that is guaranteed to resolve to a valid assignee.

5. **Not creating evaluation flows for conditional stages** -- Without evaluation flows, every stage runs unconditionally. A legal review stage runs even when no contract is needed. Fix: Create an evaluation flow that checks the relevant conditions and returns a Boolean. Assign it as the stage's entry condition or step's start condition.

6. **Expecting orchestrations to run in seconds** -- Orchestrations are designed for processes that span hours, days, or weeks. Interactive steps wait for human action. Developers who test by expecting instant completion are confused. Fix: Understand that the orchestration pauses at every interactive step until a user completes the assigned screen flow. Test by actually completing the work items as the assigned user.

7. **Not testing with the correct user profiles** -- The Work Guide component only shows steps assigned to the current user. Testing as a system admin who is not the step assignee shows an empty Work Guide. Fix: Test each step by logging in as the user (or a member of the group/queue) assigned to that step.

8. **Building one massive screen flow for all steps instead of separate focused flows** -- A single screen flow with branching logic for every step is hard to maintain and debug. Fix: Build a separate, focused screen flow for each interactive step. Each flow does one thing well. The orchestration handles the sequencing.

9. **Forgetting to handle the case where a background step fails** -- If a background step's autolaunched flow encounters an error, the orchestration may stall or proceed to the next stage with incomplete data. Fix: Add fault paths (Fault connectors) in the autolaunched flow used by background steps. Log errors to a custom object and send a notification so an admin can intervene.

10. **Not setting up the orchestration trigger correctly** -- An orchestration does not start on its own. It needs a record-triggered flow with a "Run Orchestration" action, or an Apex invocation. Fix: Create a record-triggered flow on the relevant object (e.g., Employee__c) with entry conditions that match the business trigger (e.g., Status changes to "Pending Onboarding"). Add a "Run Orchestration" core action that passes the record ID.

## See Also

- [Approval Processes](../approval-processes/) -- for simple approve/reject workflows
- [Record-Triggered Flows](../record-triggered/record-triggered-flows.md) -- for triggering orchestrations from record changes
- [Scheduled & Autolaunched Flows](../scheduled-autolaunched/scheduled-and-autolaunched-flows.md) -- for autolaunched flows used as background steps and evaluation flows
- [Flow Builder Fundamentals](../flow-builder/flow-builder-fundamentals.md) -- for element usage in individual steps
