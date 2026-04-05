# Record-Triggered Flows

> **When to read this:** When building any flow that fires automatically when a record is created, updated, or deleted -- including choosing between before-save, after-save, and asynchronous execution paths.

## Rules

- When you only need to update fields on the triggering record, always use a before-save flow because it consumes zero DML operations and runs up to 10x faster than an after-save flow.
- Never use a before-save flow to create, update, or delete related records because before-save flows only support Assignment, Decision, Loop, Get Records, and Formula elements -- no DML elements are available.
- When you need to create child records, send emails, post to Chatter, invoke Apex, or launch subflows, always use an after-save flow (Actions and Related Records) because only after-save flows have the full element library.
- Never put Get Records, Create Records, Update Records, or Delete Records elements inside a loop because each execution counts against the 100 SOQL or 150 DML per-transaction limit. Move DML outside loops using collection variables.
- When configuring entry conditions on an update-triggered flow, always use "Only when a record is updated to meet the condition requirements" when you want the flow to fire only on the transition (not every subsequent save where the condition is already true) because this prevents redundant re-execution.
- When you have multiple record-triggered flows on the same object, always set explicit Trigger Order values in flow properties because Salesforce chooses an arbitrary order when no order is specified.
- Never assume a before-save flow has access to the record Id on insert because the Id has not been assigned yet at that point in the save cycle.
- When using scheduled paths, always configure the org's Default Workflow User (Setup > Process Automation Settings) before activating the flow because scheduled paths run as this user and fail silently without it.
- Record-triggered flows always run in system context without sharing. Never rely on them to enforce record-level security -- they bypass sharing rules, org-wide defaults, and role hierarchy.

## How It Works

A record-triggered flow fires automatically when a DML event (insert, update, delete, or undelete in some cases) occurs on the configured object. The flow does not require user interaction -- it runs behind the scenes as part of the record save transaction. You configure the trigger in the Start element by choosing the object, the trigger event (create, update, create or update, delete), and the optimization (Fast Field Updates for before-save, or Actions and Related Records for after-save).

**Before-save flows** execute early in the order of execution, before Apex before triggers and before custom validation rules. They modify the triggering record's field values in memory. Because these changes are written to the record before the database save, no additional DML statement is consumed. This makes before-save flows extremely efficient -- Salesforce benchmarks them at roughly 10x faster than after-save flows for the same field-update work. The tradeoff is a restricted element palette: only Assignment, Decision, Loop, Get Records, and Formula resources are available. You cannot create related records, send notifications, or call external services.

**After-save flows** execute later in the order of execution, after the record has been written to the database (but before the transaction is committed). They have access to the full element library: Create Records, Update Records, Delete Records, Get Records, Decision, Assignment, Loop, Send Email, Post to Chatter, Custom Notification, Invoke Apex, Launch Subflow, and all action elements. Because the record already exists in the database at this point, the record Id is available and you can create child records that reference it. However, any update to the triggering record in an after-save flow requires a separate DML statement that counts against the 150 DML limit.

**Bulkification**: When a batch of records triggers the flow (e.g., a Data Loader insert of 200 records), Salesforce creates one flow interview per record. All interviews run in the same transaction. The runtime batches interviews together at bulkifiable elements (DML and SOQL elements), executing those operations as a single bulk call. This means a Get Records inside a loop does not issue 200 separate SOQL queries -- the runtime batches them. However, you should still design as if bulkification might not fully optimize every scenario. The maximum batch size is 200 records per transaction.

## Before-Save vs After-Save vs Asynchronous: Comparison

| Aspect | Before-Save (Fast Field Updates) | After-Save (Actions & Related Records) | Run Asynchronously |
|---|---|---|---|
| **When it runs** | Before Apex before triggers, before validation rules | After DML, after Apex after triggers, before commit | After commit, in a separate transaction |
| **DML cost to update triggering record** | Zero (modifies in memory) | 1 DML statement per Update Records call | 1 DML statement per Update Records call |
| **Available elements** | Assignment, Decision, Loop, Get Records, Formula | Full element library (Create, Update, Delete, Email, Apex, Subflow, etc.) | Full element library |
| **Record Id available on insert?** | No | Yes | Yes |
| **Can create/update related records?** | No | Yes | Yes |
| **Can send email / notifications?** | No | Yes | Yes |
| **Governor limits context** | Same transaction as the triggering save | Same transaction as the triggering save | Separate transaction (fresh limits) |
| **Scheduled paths available?** | No | Yes | No |
| **Performance** | ~10x faster than after-save | Standard | Deferred; no user-perceived latency |
| **Use case** | Field defaulting, field stamping, simple validation-like logic | Cross-object updates, child record creation, notifications | External callouts, heavy processing, non-blocking work |

## The $Record and $Record__Prior Variables

Every record-triggered flow automatically provides two global variables:

- **$Record** -- Contains the current field values of the triggering record. In a before-save flow, $Record reflects the values as submitted (before your flow modifies them). In an after-save flow, $Record reflects the values as they exist after the database save. Use `{!$Record.FieldName}` to reference fields.
- **$Record__Prior** -- Contains the field values of the record before the current save. Only available when the trigger event includes "update" (not on insert, since there is no prior state). Use `{!$Record__Prior.FieldName}` to compare old vs new values.

### Formula functions for entry conditions and decision elements

These functions work in flow formulas and entry condition formulas:

- **ISNEW()** -- Returns TRUE if the record is being created (insert). Use this to branch logic between insert and update scenarios.
- **ISCHANGED({!$Record.FieldName})** -- Returns TRUE if the specified field's value differs from its prior value. Only meaningful on update triggers.
- **PRIORVALUE({!$Record.FieldName})** -- Returns the prior value of the field. Equivalent to `{!$Record__Prior.FieldName}` but usable directly in formulas.

**Important**: ISCHANGED() is not available in the entry condition formula when the run condition is set to "Only when a record is updated to meet the condition requirements." Use it in Decision elements or in entry conditions with "Every time a record is updated and meets the condition requirements."

## Entry Conditions

The Start element of a record-triggered flow has three condition-logic options:

1. **All Conditions Are Met (AND)** -- Every condition row must be true. Simplest option for straightforward filters.
2. **Any Condition Is Met (OR)** -- At least one condition row must be true.
3. **Formula Evaluates to True** -- Write a custom formula that returns TRUE/FALSE. Use this for complex logic combining AND/OR, ISCHANGED(), ISNEW(), PRIORVALUE(), and cross-field comparisons.

### When to run for updated records

When the trigger event includes updates, you choose one of:

- **Every time a record is updated and meets the condition requirements** -- The flow runs on every save where the conditions are satisfied, even if the record already met them before.
- **Only when a record is updated to meet the condition requirements** -- The flow runs only when the record transitions from NOT meeting the conditions to meeting them. This is the "isChanged-like" behavior at the entry level. Required for scheduled paths.

## Scheduled Paths

Scheduled paths let you defer part of a record-triggered flow to run at a future time. They are only available on after-save flows configured with "Only when a record is updated to meet the condition requirements."

**Configuration:**
- Time Source: A date or datetime field on the triggering record, or the time the flow triggered
- Offset: Number of minutes, hours, or days before or after the time source
- Batch size: Scheduled paths process up to 200 records per batch

**Key behaviors:**
- The Default Workflow User runs the scheduled path. Set this in Setup > Process Automation Settings.
- If the record no longer meets the entry conditions when the scheduled path fires, the path does not execute.
- If the record is deleted before the scheduled path fires, the path does not execute.
- Scheduled paths run in a separate transaction with fresh governor limits.
- For testing, set the offset to 0 minutes. The path executes within ~1 minute. Reset the offset before deploying to production.

## Run Asynchronously Path

The Run Asynchronously path executes after the transaction commits. Salesforce queues the work and processes it shortly after (usually within seconds, but no SLA is guaranteed).

**Key behaviors:**
- Runs in a separate transaction with fresh governor limits (new 100 SOQL, 150 DML limits).
- Any values or queries in the async path reflect changes committed by the synchronous path.
- The async path does not begin until all immediate-path work completes and the transaction commits.
- Use this for callouts to external systems, heavy processing, or work that should not slow down the user's save experience.
- You cannot guarantee exact execution order among multiple async paths.

## Decision Elements and Branching

Decision elements evaluate conditions and route the flow down different paths (outcomes). Each outcome has its own condition logic (AND, OR, or formula). The flow evaluates outcomes in order from top to bottom; the first matching outcome wins. An unmatched scenario falls to the Default Outcome.

**Best practice:** If you find yourself placing a Decision element immediately after the Start element to branch into completely different business logic paths, split the logic into multiple record-triggered flows instead. Use the Flow Trigger Explorer to manage execution order. Each flow should have focused entry conditions. This improves maintainability and debugging.

## Flow Trigger Explorer

When you have multiple record-triggered flows on the same object, use Flow Trigger Explorer to visualize and control execution order.

**Navigation:** Setup > Flows > (open any flow) > Flow Trigger Explorer (button in toolbar), or Setup > Object Manager > [Object] > Flow Triggers

The explorer groups flows by execution phase:
1. Before-save flows
2. After-save flows
3. Run Asynchronously flows
4. Scheduled paths

Within each group, you can drag flows to set execution order or set the Trigger Order property (numeric value) in flow properties. Lower numbers run first. Flows without an explicit order run in an undefined sequence after those with explicit ordering.

## Governor Limits (Per Transaction)

All elements in the immediate (synchronous) paths of a record-triggered flow share the same transaction as the triggering DML and any Apex triggers on the same object. These limits are cumulative across ALL automation in the transaction:

| Limit | Value |
|---|---|
| SOQL queries | 100 |
| DML statements | 150 |
| Records retrieved by SOQL | 50,000 |
| Records modified by DML | 10,000 |
| CPU time | 10,000 ms (10 seconds) |
| Heap size | 6 MB (synchronous) |
| Callouts | 100 (after-save only; not available in before-save) |

**Before-save flows are free**: Updating fields on $Record in a before-save flow consumes zero DML and zero SOQL (unless you use Get Records). This is why before-save is always preferred when you only need to set field values on the triggering record.

## Recursion Prevention and Re-Entry

Salesforce has built-in recursion prevention for record-triggered flows:

- A record-triggered flow on a given object runs at most **two times** per record per transaction for after-save flows (the initial execution plus one re-entry if the record is updated again within the same transaction). If a third re-entry would occur, the flow does not execute again.
- Before-save flows similarly have recursion guards, but the specifics depend on the trigger event.
- When an after-save flow updates the triggering record, that update re-invokes the full order of execution (including before-save flows and Apex triggers). Design entry conditions to be idempotent to prevent unnecessary re-execution.

**Best practices for preventing unwanted recursion:**
1. Use entry conditions that compare $Record to $Record__Prior so the flow only fires when the relevant field actually changed.
2. Use "Only when a record is updated to meet the condition requirements" to fire only on transition.
3. Avoid updating fields on the triggering record in an after-save flow when a before-save flow would suffice -- after-save updates cause a re-save cycle.
4. If you must update the triggering record in an after-save flow, ensure the update does not change any field that your entry conditions evaluate, or the flow will re-enter.

## Configuration Examples

### Example 1: Before-Save -- Auto-Populate Region Based on State

**Object:** Account
**Trigger:** Create or Update
**Optimization:** Fast Field Updates (before-save)
**Entry Conditions (Formula):**
```
OR(
  ISNEW(),
  ISCHANGED({!$Record.BillingState})
)
```

**Flow logic:**
1. Decision element: Check `{!$Record.BillingState}`
   - Outcome "West": BillingState IN ("CA", "OR", "WA", "NV", "AZ")
   - Outcome "East": BillingState IN ("NY", "NJ", "CT", "MA", "PA")
   - Default Outcome: "Other"
2. Assignment element (per outcome): Set `{!$Record.Region__c}` to "West", "East", or "Other"

No DML consumed. Runs before validation rules.

### Example 2: After-Save -- Create Follow-Up Task When Opportunity Closes

**Object:** Opportunity
**Trigger:** Update
**Optimization:** Actions and Related Records (after-save)
**Entry Conditions:**
- Condition: `{!$Record.StageName}` Equals "Closed Won"
- When to run: Only when a record is updated to meet the condition requirements

**Flow logic:**
1. Create Records element: Create a Task
   - Subject: "Follow up on closed opportunity: {!$Record.Name}"
   - WhoId: `{!$Record.ContactId}` (primary contact)
   - OwnerId: `{!$Record.OwnerId}`
   - ActivityDate: `{!$Flow.CurrentDate}` + 7 (formula for 7 days from now)
   - Status: "Not Started"

Consumes 1 DML statement. Record Id is available for the WhoId lookup.

### Example 3: Scheduled Path -- Send Reminder 3 Days Before Close Date

**Object:** Opportunity
**Trigger:** Create or Update
**Optimization:** Actions and Related Records (after-save)
**Entry Conditions:**
- Condition: `{!$Record.StageName}` NOT Equals "Closed Won" AND NOT Equals "Closed Lost"
- When to run: Only when a record is updated to meet the condition requirements

**Scheduled Path:**
- Time Source: `{!$Record.CloseDate}`
- Offset: 3 Days Before
- Actions: Send Email to Opportunity Owner with reminder

If the Opportunity closes before the scheduled path fires, the record no longer meets entry conditions and the path is skipped.

### Example 4: Entry Condition Formula -- Complex Multi-Field Logic

```
AND(
  NOT(ISNEW()),
  ISCHANGED({!$Record.Status__c}),
  TEXT({!$Record.Status__c}) = "Escalated",
  TEXT(PRIORVALUE({!$Record.Status__c})) <> "Escalated",
  {!$Record.Priority__c} = "High"
)
```

This fires only when: the record is updated (not new), the Status field changed, the new status is "Escalated", the prior status was not already "Escalated" (prevents re-entry), and the priority is High.

## Common Mistakes

1. **Using after-save to update the triggering record's own fields** -- This wastes a DML statement and triggers a re-save cycle that re-invokes the entire order of execution. Fix: Use a before-save flow instead. If you need both before-save field updates and after-save related-record work, create two separate flows.

2. **Putting DML or SOQL elements inside a loop** -- A Data Loader operation of 200 records fires 200 flow interviews in one transaction. A Get Records inside a loop can hit the 100 SOQL limit instantly. Fix: Collect records into a collection variable inside the loop, then use a single Create/Update/Delete Records element after the loop.

3. **Not checking for null before operating on Get Records results** -- If Get Records returns no results and you reference a field from the result, the flow faults. Fix: Add a Decision element after Get Records to check whether the result variable Is Null.

4. **Using "Every time a record is updated" when "Only when updated to meet the condition" is appropriate** -- This causes the flow to fire on every save, wasting governor limits and potentially causing side effects (duplicate emails, duplicate child records). Fix: Use the transition-based option and design entry conditions around the specific field change.

5. **Forgetting to set Default Workflow User before using scheduled paths** -- Scheduled paths fail silently if no Default Workflow User is configured. Fix: Setup > Process Automation Settings > Default Workflow User. Set it to an active user with appropriate permissions.

6. **Assuming record-triggered flows enforce sharing** -- Record-triggered flows run in system context without sharing. They can read and modify any record regardless of the running user's permissions. Fix: Do not rely on flow execution context for data security. Use validation rules, sharing rules, or Apex with sharing for security enforcement.

7. **Creating a single flow with a Decision element right after Start to handle multiple unrelated scenarios** -- This creates a monolithic flow that is hard to debug and maintain. Fix: Split into multiple focused flows, one per business scenario. Use Flow Trigger Explorer to control execution order.

8. **Not accounting for recursion when an after-save flow updates the triggering record** -- The update re-invokes the order of execution. If entry conditions are not tight enough, the flow fires again, potentially looping. Fix: Ensure entry conditions use ISCHANGED() or "Only when updated to meet the condition" so the re-save does not re-trigger the flow.

9. **Testing scheduled paths with long delays** -- Waiting days for a scheduled path to fire during testing is impractical. Fix: Set the offset to 0 minutes during testing (fires within ~60 seconds). Reset to the real offset before deploying to production.

10. **Ignoring the order of execution for before-save flows** -- Before-save flows run before custom validation rules. If your before-save flow populates a required field, validation passes. But if you expect validation to reject the record before your flow runs, it will not -- the flow runs first. Fix: Understand the full order of execution and design accordingly. See [Order of Execution](../common-patterns/order-of-execution.md).

## See Also

- [Order of Execution](../common-patterns/order-of-execution.md)
