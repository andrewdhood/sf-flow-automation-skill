# Salesforce Order of Execution

> **When to read this:** When designing any record-triggered automation (Flow, Apex trigger, validation rule, workflow rule) and you need to understand what runs when during a record save, or when debugging unexpected behavior caused by automation sequencing.

## Rules

- When you need to set field values on the triggering record without consuming DML, always use a before-save flow because it runs before Apex before triggers and before validation rules, and modifies the record in memory at zero DML cost.
- Never assume validation rules run before your before-save flow -- before-save flows execute BEFORE custom validation rules. If your flow populates a required field, that field will be present when validation evaluates.
- When a before-save flow and a before Apex trigger both modify the same field, the before trigger wins because it runs after the before-save flow and overwrites the value.
- Never update the triggering record in an after-save flow if a before-save flow can do the job, because after-save record updates trigger a re-save cycle that re-runs steps 3-20 of the order of execution.
- When debugging unexpected field values, always trace through the full order of execution because workflow field updates (step 12) re-invoke before and after triggers (step 13), which can overwrite values set earlier.
- When workflow field updates exist on the same object as record-triggered flows, always account for the extra trigger cycle that workflow field updates cause -- the before and after triggers fire a second time after workflow field updates.
- After-save flows run AFTER Apex after triggers. When an after trigger modifies related records, those changes are visible to the after-save flow's Get Records elements.
- All synchronous automation in steps 1-19 shares a single transaction and a single set of governor limits: 100 SOQL queries, 150 DML statements, 10,000 modified records, 10 seconds CPU time.

## How It Works

When a record is saved (insert, update, upsert, or delete), Salesforce executes a deterministic sequence of operations called the order of execution. Every piece of automation -- declarative or programmatic -- runs at a specific step in this sequence. Understanding the sequence is critical because:

1. **It determines which automation can see which data.** A before-save flow sees the submitted values but cannot see the record Id on insert. An after-save flow sees the committed record with its Id. Workflow field updates can change values after triggers have already run.

2. **It determines whether your automation causes re-execution.** Workflow field updates and after-save flow updates to the triggering record both cause portions of the order to repeat. This is the primary source of "unexpected" double-execution and recursion.

3. **It determines governor limit consumption.** All synchronous steps share one transaction. A before-save flow that queries 50 records uses 1 of the 100 SOQL queries available to the entire transaction, including any Apex triggers, workflow rules, and after-save flows on the same record.

4. **It determines which automation can override which.** Later steps overwrite earlier steps. A workflow field update (step 12) can overwrite a value set by a before trigger (step 5). An after-save flow (step 15) can create records that reference the final committed state.

## The Complete Order of Execution

When a record is saved with an insert, update, or upsert statement, Salesforce executes the following steps in order:

### Phase 1: Load and Initial Validation

| Step | What Happens | Notes |
|------|-------------|-------|
| 1 | **Load the original record** from the database (for updates) or initialize a new record (for inserts). | On update, the original values become the "old" record available as `Trigger.old` in Apex and `$Record__Prior` in Flow. |
| 2 | **Load the new field values** from the request and overwrite the old values in memory. | For UI saves, system validation for layout-required fields happens here. For API saves, only schema-level required fields are checked. |
| 3 | **System validation (first pass)** -- Salesforce validates field types, string lengths, required fields (schema-level), and restricted picklist values. | This catches fundamentally malformed data before any custom logic runs. |

### Phase 2: Before-Save Logic

| Step | What Happens | Notes |
|------|-------------|-------|
| 4 | **Before-save record-triggered flows** execute. | Flows configured as "Fast Field Updates." Can modify the triggering record in memory. Cannot perform DML on other objects. Runs BEFORE Apex triggers and BEFORE custom validation rules. |
| 5 | **Before Apex triggers** execute. | `before insert`, `before update`, or `before delete` triggers. Can read and modify the triggering record in memory. Can perform DML on other objects (though this is uncommon in before context). |

### Phase 3: Validation

| Step | What Happens | Notes |
|------|-------------|-------|
| 6 | **System validation (second pass)** -- Salesforce re-checks required fields, verifying that triggers and flows have not nullified required values. | This ensures data integrity after custom before-save logic. |
| 7 | **Custom validation rules** execute. | All active validation rules on the object are evaluated. If any fail, the save is aborted and an error is returned. No further steps execute. |
| 8 | **Duplicate rules** execute. | If a duplicate rule with the "Block" action identifies a match, the save is aborted. No further steps execute. |

### Phase 4: Save to Database

| Step | What Happens | Notes |
|------|-------------|-------|
| 9 | **Record is saved to the database** but the transaction is NOT committed. | The record now has an Id (on insert). Auto-number fields are assigned. System fields (CreatedDate, LastModifiedDate) are stamped. |

### Phase 5: After-Save Logic

| Step | What Happens | Notes |
|------|-------------|-------|
| 10 | **After Apex triggers** execute. | `after insert`, `after update`, or `after delete` triggers. The record is read-only in after context. DML on related objects is standard here. |
| 11 | **Assignment rules** execute. | Lead and Case assignment rules (if configured). |
| 12 | **Auto-response rules** execute. | Email auto-response rules for Leads and Cases. |
| 13 | **Workflow rules** execute. | Evaluates all active workflow rules. If any workflow rule has **field updates**, those updates modify the record and cause a partial re-execution: system validation (step 6) and both before and after triggers (steps 5 and 10) fire ONE additional time. Custom validation rules do NOT re-fire during this re-execution. |
| 14 | **Escalation rules** execute. | Case escalation rules. |
| 15 | **After-save record-triggered flows** execute. | Flows configured as "Actions and Related Records." Full element library available. If these flows update the triggering record, the update goes through the order of execution again (steps 1-20), but with recursion guards limiting re-entry to two executions per record per transaction. |
| 16 | **Entitlement rules** execute. | Service entitlement processing. |

### Phase 6: Cross-Object and Commit

| Step | What Happens | Notes |
|------|-------------|-------|
| 17 | **Roll-up summary fields** are calculated. | If the record is a child in a master-detail relationship, the parent's roll-up summary fields are recalculated. The parent record goes through its own save cycle (steps 1-20). |
| 18 | **Cross-object workflow rules** are evaluated. | Workflow rules on parent records that reference child fields. |
| 19 | **Criteria-based sharing rules** are evaluated. | Sharing recalculation based on record field values. |
| 20 | **Transaction is committed** to the database. | All changes from all steps are committed atomically. If any step threw an unhandled exception, the entire transaction rolls back. |

### Phase 7: Post-Commit (Asynchronous)

| Step | What Happens | Notes |
|------|-------------|-------|
| 21 | **Post-commit logic** executes. | Sending email (from workflow, flow, or Apex), executing `@future` methods, firing queueable Apex jobs, running the **Run Asynchronously** path of record-triggered flows, and processing platform events. These run in separate transactions with fresh governor limits. |

## How This Affects Flow Design

### Before-save flows (step 4) run before validation rules (step 7)

This means a before-save flow can populate a required field, and validation will pass. It also means you cannot rely on validation rules to reject bad data before your before-save flow runs. Design your before-save flow to handle potentially invalid data gracefully.

```
Order: Before-save flow (4) → Before triggers (5) → Validation rules (7)
```

### Before triggers (step 5) run after before-save flows (step 4)

If both a before-save flow and a before trigger modify the same field, the trigger's value wins because it executes second. When migrating from Process Builder (which ran at step 15, after-save) to a before-save flow, verify there are no before triggers that will overwrite your flow's changes.

### After-save flows (step 15) run after workflow rules (step 13)

Workflow field updates at step 13 can change field values that your after-save flow reads. If your flow reads `{!$Record.Status__c}` and a workflow rule changed Status after the initial save, the flow sees the workflow-modified value.

### Workflow field updates cause triggers to re-fire (step 13)

When a workflow rule performs a field update, Salesforce re-executes steps 5-6 and step 10 (before triggers, system validation, and after triggers) ONE additional time. This extra cycle does NOT re-execute before-save flows, custom validation rules, or after-save flows. This is a common source of confusion when Apex trigger logic runs twice.

### After-save flow updates to the triggering record restart the cycle

If your after-save flow uses an Update Records element on the triggering record, that DML triggers a new save cycle (steps 1-20) for the same record. Salesforce's recursion guard limits this to two executions per record per transaction for after-save flows. Design entry conditions carefully to avoid the second execution when possible.

## What Happens with Recursive Triggers

When automation at one step causes a DML operation that re-invokes the order of execution:

1. **Workflow field updates**: Trigger ONE controlled re-execution of before/after Apex triggers. Custom validation rules and flows do not re-run in this mini-cycle.

2. **After-save flow updates to the triggering record**: Trigger a full new execution of steps 1-20, but Salesforce caps after-save flows at two executions per record per transaction. Before-save flows and Apex triggers will run again.

3. **After trigger DML on the same object**: If an after trigger updates another record of the same object type, that record goes through its own full order of execution. This is a separate record, not recursion -- but it can exhaust governor limits in bulk scenarios.

4. **Cross-object DML**: If an after trigger or after-save flow creates or updates a record on a different object, that record goes through the full order of execution for its object, within the same transaction and the same governor limits.

5. **Asynchronous paths and scheduled paths**: These run in separate transactions. They do NOT cause recursion in the original transaction. They get fresh governor limits.

## How Batch Operations Affect Order of Execution

When a bulk DML operation affects multiple records (e.g., Data Loader inserting 500 Accounts):

- Salesforce processes records in **chunks of 200**. A 500-record insert produces 3 chunks (200 + 200 + 100).
- Each chunk runs through the full order of execution as a single transaction.
- Governor limits reset between chunks (each chunk gets its own 100 SOQL, 150 DML, etc.).
- Within a chunk, all 200 records pass through each step together. For example, all 200 records' before-save flows run (as individual interviews, batched for efficiency) before any of the 200 records' before triggers run.
- If any record in a chunk fails (validation rule, trigger exception, etc.), the behavior depends on the `allOrNone` setting. With `allOrNone=true` (default for standard UI and triggers), the entire chunk fails. With `allOrNone=false` (available via API), only the failing records are rolled back.

## Governor Limits Shared Across the Transaction

All synchronous steps (1-20) share one set of limits:

| Limit | Per-Transaction Maximum |
|---|---|
| SOQL queries | 100 |
| DML statements | 150 |
| Records retrieved by SOQL queries | 50,000 |
| Records processed by DML statements | 10,000 |
| CPU time on Salesforce servers | 10,000 ms (10 seconds) |
| Heap size | 6 MB |
| Callouts (HTTP requests / Web services) | 100 |
| Future method invocations | 50 |
| Queueable jobs added | 50 |
| Email invocations (single) | 10 |
| Total email recipients (single + mass) | 5,000 per day (org-wide) |

A before-save flow, three Apex triggers, two workflow rules, and an after-save flow all draw from the SAME pool of 100 SOQL queries and 150 DML statements. Design with the full automation stack in mind, not just your flow in isolation.

## Configuration Examples

### Example: Tracing a Field Value Through the Order of Execution

Suppose you have all of the following on the Account object:
- A before-save flow that sets `Region__c` based on `BillingState`
- A before trigger that sets `Region__c` to "Override" if `Type = 'Strategic'`
- A validation rule that requires `Region__c` is not null
- A workflow rule with a field update that sets `Region__c` to "Legacy" if `Source__c = 'Migration'`
- An after-save flow that creates a child Task

**Execution trace for an Account insert:**

| Step | Action | Region__c Value |
|------|--------|----------------|
| 4 | Before-save flow sets Region based on BillingState | "West" |
| 5 | Before trigger checks Type. If Strategic, overwrites. | "Override" (if Strategic) or "West" |
| 7 | Validation rule checks Region__c is not null | Passes (field is populated) |
| 9 | Record saved to database | "Override" or "West" |
| 13 | Workflow rule checks Source. If Migration, field update fires. | "Legacy" (if Migration) |
| 13a | Workflow field update causes trigger re-fire. Before trigger runs again. | Could change back to "Override" |
| 15 | After-save flow creates Task using final Region__c value | (reads whatever value survived) |

This example shows why understanding the order matters: three different automations can set the same field, and the final value depends on which step runs last.

### Example: Mapping Automation Types to Execution Steps

When deciding where to implement logic, use this mapping:

| I need to... | Use this | Runs at step |
|---|---|---|
| Default a field value on the triggering record | Before-save flow | 4 |
| Validate data with custom rules | Validation rule | 7 |
| Validate data with complex Apex logic | Before Apex trigger | 5 |
| Create a related child record | After-save flow | 15 |
| Send an email notification | After-save flow (or Apex after trigger) | 15 (sent at 21) |
| Update a related parent record | After-save flow or after Apex trigger | 10 or 15 |
| Call an external system | Run Asynchronously path or @future | 21 |
| Run logic on a delay (hours/days later) | Scheduled path in record-triggered flow | Separate transaction |

## Common Mistakes

1. **Expecting validation rules to block bad data before a before-save flow runs** -- Before-save flows (step 4) run before validation rules (step 7). Your flow will execute on invalid data. Fix: Add null checks and guard conditions in your before-save flow. Do not assume any other automation has validated the record before your flow runs.

2. **Wondering why an Apex trigger field value is overwritten** -- Workflow field updates (step 13) run after triggers (steps 5 and 10) and can overwrite trigger-set values. Worse, the workflow field update then re-fires triggers, which might overwrite the workflow value. Fix: Audit all automation on the object using Flow Trigger Explorer and the Apex trigger list. Establish a single source of truth for each field.

3. **Hitting governor limits when multiple automations stack on the same object** -- A before-save flow uses 5 SOQL queries, three Apex triggers use 40, and an after-save flow uses 60 -- that is 105, exceeding the 100 SOQL limit. Fix: Profile SOQL and DML usage across all automation. Move queries into shared utility classes for Apex. Minimize Get Records calls in flows by using formulas and $Record fields instead.

4. **After-save flow creates a child record, which triggers automation on the child object, which updates the parent, which re-triggers the parent's flows** -- This cascading chain can exhaust governor limits or hit recursion guards. Fix: Map out the full automation chain across all affected objects. Use entry conditions and ISCHANGED() to prevent unnecessary re-triggers. Consider consolidating logic.

5. **Assuming before-save flows and before triggers run in a predictable interleaved order** -- All before-save flows for the object run first (step 4), then all before triggers run (step 5). They do not interleave. If a before-save flow expects to read a value set by a before trigger, it will not see that value. Fix: Understand that before-save flows always run before before triggers, without exception.

6. **Not accounting for the workflow field update re-trigger cycle** -- When a workflow field update changes a record, before and after Apex triggers fire again. If you are not guarding against this in your trigger code, your trigger logic runs twice. Fix: Use static variables in Apex to track whether the trigger has already executed in this transaction. In Flow, this is handled automatically by Salesforce's built-in recursion guards.

7. **Using after-save flows to update the triggering record's own fields** -- This causes a full re-execution of the order of execution (steps 1-20) and consumes an additional DML statement. Fix: Use a before-save flow to modify the triggering record. Reserve after-save flows for cross-object work.

8. **Ignoring that roll-up summary recalculation (step 17) triggers the parent's order of execution** -- If you have a before-save flow on the parent object, it will fire when a child record changes a roll-up value. Fix: Design parent-object flows to handle both direct edits and roll-up-triggered re-saves.

## See Also

- [Record-Triggered Flows](../record-triggered/record-triggered-flows.md)
