# Approval Processes

> **When to read this:** When building, configuring, or troubleshooting a Salesforce Approval Process — including entry criteria, multi-step approvals, automated actions, delegated approvers, or triggering approvals from Flow.

## Rules

- When creating an approval process, always use the **Standard Setup Wizard** (not Jump Start) because Jump Start hides critical options like record editability, email templates, and multi-step configuration.
- Never modify an active approval process structure — you cannot add, delete, or reorder steps on an activated process, even after deactivating it. Always clone the process, make changes on the clone, activate the clone, then deactivate the original.
- When multiple approval processes exist on the same object, always use mutually exclusive entry criteria because Salesforce evaluates them in list order and runs only the first match — overlapping criteria causes unpredictable behavior.
- Always create the email template before referencing it in an approval process — the approval process configuration requires the template to exist at setup time.
- When using delegated approvers, always verify three things: (1) the approval process step has "Allow delegated approver" checked, (2) the delegating user has set a delegated approver in their user record, and (3) the delegate has configured their approval notification preferences. Missing any one of these silently breaks delegation.
- Never assume `without sharing` Apex bypasses approval process visibility — the approval process evaluates permissions independently of the calling context.
- When submitting records for approval from Flow, always specify the approval process API name explicitly because letting Salesforce auto-match on entry criteria is fragile and order-dependent.
- Always set the record editability to "Administrators OR the currently assigned approver" when approvers need to modify the record during review. The default "Administrators ONLY" locks out approvers from making changes.

## How It Works

An approval process defines a structured, multi-step review cycle for a Salesforce record. When a record is submitted (manually by a user, automatically via Flow, or programmatically via Apex), Salesforce evaluates the process's entry criteria. If the record qualifies, it enters the first approval step, locks the record, and routes an approval request to the designated approver(s).

Each step in an approval process has its own entry criteria, approver assignment, and actions. Steps execute sequentially — step 2 only runs if step 1 approves. Each step can route to different approvers. If a step's criteria are not met, the step is skipped and the record advances to the next step (or is auto-approved/rejected based on the "reject behavior" setting).

At each stage of the lifecycle — initial submission, step approval, step rejection, final approval, final rejection, and recall — Salesforce can execute automated actions: field updates, email alerts, tasks, outbound messages, and (since Spring '25) Flow invocations. The record remains locked throughout the process unless explicitly unlocked by an action.

Salesforce stores approval data across five related objects: `ProcessInstance` (the overall approval request tied to the record), `ProcessInstanceStep` (completed steps), `ProcessInstanceWorkitem` (pending steps awaiting action), `ProcessInstanceNode` (each step definition in context), and `ProcessInstanceHistory` (a read-only union of steps and workitems for display in the Approval History related list).

## Setup Navigation

### Creating a New Approval Process

Setup → (Quick Find) "Approval Processes" → Select the object → Create New Approval Process → Use Standard Setup Wizard

**Step 1 — Process Name and Description:**
- Process Name (label and API name)
- Description
- Active checkbox (leave unchecked until fully configured)

**Step 2 — Entry Criteria:**
Choose one of:
- "Use this approval process if the following criteria are met" — filter-based criteria using field/operator/value rows (AND logic by default, or use formula)
- "Use this approval process if the following formula evaluates to true" — formula syntax
- No criteria (all submitted records enter)

**Step 3 — Specify Approver Field and Record Editability:**
- Automated Approver: choose a user lookup field on the record (e.g., `Manager__c`, `OwnerId`) that auto-routes to that user. Leave blank if manually assigning per step.
- Record Editability: "Administrators ONLY" or "Administrators OR the currently assigned approver"

**Step 4 — Notification Settings:**
- Select the email template for approval request notifications
- Select the email template for approval confirmation (optional)
- Choose whether the approval request notification goes to the approver's email, shows in-app, or both

**Step 5 — Allowed Submitters:**
- Specify which users/roles/groups can submit records into this process
- Check "Allow submitters to recall approval requests" (recommended — without this, only admins can recall)

### Adding Approval Steps

From the approval process detail page → Approval Steps section → New Approval Step

**Step criteria options:**
- "All records should enter this step" (no filter)
- "Enter this step if the following criteria are met" (field/operator/value)
- "Enter this step if the following formula evaluates to true" (formula)

**If criteria not met:**
- Approve the record (skip this step, continue to next)
- Reject the record
- Go back to the previous step

**Approver assignment options per step:**
1. **Let the submitter choose the approver manually** — user picks at submission time
2. **Automatically assign using the Approver Field** selected in the process definition (e.g., `Owner.Manager`)
3. **Automatically assign to a queue** — select a specific queue
4. **Automatically assign to specific user(s)** — pick one or more users or related user fields
5. **Related user field** — a user lookup on the record (e.g., `Approver__c`)

**Approval routing when multiple approvers are assigned to one step:**
- **First response** — the first approver to respond (approve or reject) determines the outcome
- **Unanimous** — all assigned approvers must approve; any single rejection rejects the step

**Delegated approver checkbox per step:**
- "The approver's delegate may also approve this request" — enables delegates configured in user records

### Configuring Actions at Each Stage

Navigate to the approval process detail page. Each stage has its own "Add New" action section:

| Stage | When It Fires | Available Action Types |
|---|---|---|
| **Initial Submission Actions** | When user clicks "Submit for Approval" | Field Update, Email Alert, Task, Outbound Message, Flow (autolaunched) |
| **Step Approval Actions** | When a specific step is approved | Field Update, Email Alert, Task, Outbound Message, Flow |
| **Step Rejection Actions** | When a specific step is rejected | Field Update, Email Alert, Task, Outbound Message, Flow |
| **Final Approval Actions** | After the last step is approved | Field Update, Email Alert, Task, Outbound Message, Flow, Record Lock |
| **Final Rejection Actions** | When the process ends in rejection | Field Update, Email Alert, Task, Outbound Message, Flow, Record Lock |
| **Recall Actions** | When submitter or admin recalls | Field Update, Email Alert, Task, Outbound Message, Flow, Record Lock |

**Default actions present on a new process:**
- Initial Submission: Record Lock (locks the record)
- Final Approval: Record Lock (keeps it locked)
- Final Rejection: Record Unlock (allows resubmission)
- Recall: Record Unlock

## Configuration Examples

### Entry Criteria — Filter-Based

```
Field: Opportunity.Amount
Operator: greater than
Value: 100000

AND

Field: Opportunity.StageName
Operator: equals
Value: Negotiation/Review
```

### Entry Criteria — Formula-Based

```
AND(
  Opportunity.Amount > 100000,
  ISPICKVAL(Opportunity.StageName, "Negotiation/Review"),
  Opportunity.Owner.Profile.Name <> "System Administrator"
)
```

Cross-object references work using standard relationship syntax:
- `Owner.Manager.Id` — the record owner's manager
- `Account.BillingCountry` — a field on the parent account
- `CreatedBy.UserRole.Name` — the role of the user who created the record

### Triggering Approval from Flow (Submit for Approval Action)

**Element Type:** Action
**Action:** Submit for Approval (Core Action)

**Input Parameters:**

| Parameter | Required | Description |
|---|---|---|
| **Record ID** | Yes | The Id of the record to submit. Use `{!$Record.Id}` in record-triggered flows or a variable in screen flows. |
| **Approval Process Name or ID** | No (but recommended) | The API name of the approval process. If omitted, Salesforce uses the first process whose entry criteria match. Always set this explicitly. |
| **Submitter ID** | No | The Id of the user submitting. Defaults to running user (`$User.Id`). |
| **Comments** | No | Submission comments that appear in approval history. |
| **Skip Entry Criteria** | No | Boolean. If `true`, bypasses entry criteria evaluation. Requires Process Name to be set. Useful for re-submissions. |
| **Next Approver IDs** | No | Collection variable (Text) with exactly one item — the Id of a user or queue. Only works if the step allows manual approver selection. |

**Output Parameters:**

| Parameter | Description |
|---|---|
| **Instance ID** | The Id of the ProcessInstance record created |
| **Instance Status** | Status of the submitted approval (e.g., "Pending") |

### Triggering Approval from Apex

```java
// create the approval request
Approval.ProcessSubmitRequest req = new Approval.ProcessSubmitRequest();
req.setComments('Auto-submitted by trigger');
req.setObjectId(opportunityId);

// optional: specify the approval process by API name
req.setProcessDefinitionNameOrId('Discount_Approval');

// optional: skip entry criteria (requires process name to be set)
req.setSkipEntryCriteria(true);

// optional: set the submitter (defaults to running user)
req.setSubmitterId(UserInfo.getUserId());

// optional: specify the next approver (if step allows manual selection)
req.setNextApproverIds(new List<Id>{ managerId });

// submit and capture the result
Approval.ProcessResult result = Approval.process(req);

System.debug('Approval submitted. Instance ID: ' + result.getInstanceId());
System.debug('Status: ' + result.getInstanceStatus());
// Status will be 'Pending' if successfully submitted
```

### Querying Approval History (SOQL)

```sql
-- get all pending work items for a specific record
SELECT Id, ActorId, Actor.Name, ProcessInstance.Status,
       ProcessInstance.TargetObjectId, CreatedDate
FROM ProcessInstanceWorkitem
WHERE ProcessInstance.TargetObjectId = :recordId

-- get full approval history for a record (steps + pending items)
SELECT Id, Status, CreatedDate,
  (SELECT Id, StepStatus, Actor.Name, Comments, CreatedDate
   FROM StepsAndWorkitems
   ORDER BY CreatedDate ASC)
FROM ProcessInstance
WHERE TargetObjectId = :recordId
ORDER BY CreatedDate DESC

-- find all records pending a specific user's approval
SELECT ProcessInstance.TargetObjectId, ProcessInstance.TargetObject.Name,
       CreatedDate
FROM ProcessInstanceWorkitem
WHERE ActorId = :userId
ORDER BY CreatedDate DESC
```

### Programmatic Lock/Unlock via Apex

```java
// lock a record
Approval.lock(recordId);

// unlock a record
Approval.unlock(recordId);

// lock/unlock with a list of record Ids
Approval.lock(recordIds);
Approval.unlock(recordIds);

// check lock status
List<Approval.LockResult> lockResults = Approval.lock(recordIds, false);
for (Approval.LockResult lr : lockResults) {
    if (!lr.isSuccess()) {
        System.debug('Failed to lock: ' + lr.getErrors());
    }
}
```

## Common Mistakes

1. **Editing an active approval process and expecting structural changes** — Once activated, you cannot add, remove, or reorder steps. You cannot change the reject/skip behavior. You can only add or remove actions within existing steps. Fix: Clone the process, modify the clone, activate the clone, deactivate the original.

2. **Not specifying the approval process name when submitting from Flow** — If you leave the Process Name blank, Salesforce picks the first process (in list order) whose entry criteria the record matches. If someone reorders the processes or adds a new one, your flow silently submits to the wrong process. Fix: Always set the Approval Process Name or ID input parameter.

3. **Delegated approvers not receiving notifications** — Three things must align: the step must allow delegation, the user must have a delegate configured in their user detail, and the delegate must have approval notification preferences enabled. Missing any one silently fails. Fix: Verify all three settings.

4. **Expecting fault paths in Flow to catch approval submission failures** — The Submit for Approval action can fail (e.g., record doesn't meet entry criteria, no matching process found, record already in approval). The Flow does not automatically show an error. Fix: Check the output `Instance Status` after the action and use a Decision element to handle empty/null results.

5. **Assuming you can run multiple approval processes on one record simultaneously** — A record can only be in one approval process at a time. Submitting a record that is already in an approval process throws an error. Fix: Query `ProcessInstance` to check if the record has a Pending instance before submitting.

6. **Forgetting that deactivated processes still run for in-flight records** — Records already submitted into an approval process continue to follow that process even after it is deactivated. Deactivation only prevents new submissions. Fix: Wait for all in-flight records to complete before deleting the process.

7. **Placing approval-related field updates that re-trigger record-triggered flows** — A field update action on an approval step can re-fire after-save record-triggered flows, leading to unexpected automation. Fix: Add entry conditions to record-triggered flows that exclude records in approval (check for a status field like `Approval_Status__c`).

8. **Not handling the recall scenario** — Many implementations configure Initial Submission, Approval, and Rejection actions but forget Recall Actions. When a user recalls a record, it stays locked with stale field values unless Recall Actions explicitly unlock the record and reset status fields. Fix: Always configure Recall Actions that mirror your Initial Submission setup (unlock + reset status).

9. **Using "Let the submitter choose" in automated flows** — If the approval step is set to manual approver selection and the flow doesn't provide a Next Approver ID, the submission fails silently. Fix: Either set the step to auto-assign, or always pass `Next Approver IDs` from the Flow action.

10. **Cannot delete an approval process with history** — You cannot delete an approval process if records have ever been submitted to it (even if all are complete). You must delete the ProcessInstance records first, then empty the recycle bin, then delete the process. Fix: Plan approval processes carefully; use sandboxes for experimentation.

## Approval Process Limits

| Limit | Value |
|---|---|
| Maximum approval steps per process | 30 |
| Maximum approvers per step | 25 |
| Active approval processes per object | Multiple allowed, evaluated in list order, first match wins |
| Records in approval simultaneously | 1 process per record at a time |
| Approval process entry criteria | Standard filter (AND logic) or formula |
| Approval actions per stage | No hard limit, but subject to governor limits per transaction |

## Classic Approval Processes vs Flow Approval Processes

Starting with Spring '25 (Winter '26 updates), Salesforce introduced **Flow Approval Processes** — approvals defined entirely within Flow Builder using orchestration patterns. Key differences:

| Aspect | Classic Approval Process | Flow Approval Process |
|---|---|---|
| Configuration | Dedicated Setup wizard | Flow Builder canvas |
| Parallel steps | Not natively supported (single sequential chain) | Supported via parallel branches |
| Dynamic routing | Limited (field-based or manual) | Full Flow logic (Decision elements, Apex, etc.) |
| Entry criteria | Filter or formula | Any Flow condition logic |
| Recall handling | Built-in recall actions | Must be explicitly built |
| Maturity | GA, battle-tested | Newer, still evolving |

When building new approval workflows, evaluate whether classic approval processes or Flow-based approvals better fit the complexity. Classic processes are simpler for straightforward sequential approvals. Flow-based approvals offer more flexibility for parallel steps, dynamic routing, and complex business logic.

## See Also

- [Governor Limits & Bulkification](../common-patterns/governor-limits-and-bulkification.md)
- [Record-Triggered Flows](../record-triggered/) (for auto-submitting records to approval)
- [Platform Events](../platform-events/) (for async approval notification patterns)
