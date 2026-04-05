# Governor Limits & Bulkification in Flow

> **When to read this:** When designing any Flow that performs DML operations, queries records, runs in loops, or will process records in bulk (data loads, batch updates, integrations).

## Rules

- Never place a Get Records, Create Records, Update Records, or Delete Records element inside a loop — each execution counts as a separate SOQL query or DML statement against per-transaction limits, and a 200-record batch will blow past the 100 SOQL / 150 DML limits immediately.
- Always use the collection pattern: Get Records before the loop, use Assignment to modify individual records and add them to a collection variable inside the loop, then perform a single Create/Update/Delete after the loop.
- When updating only the triggering record, always use a Before-Save flow instead of an After-Save flow because Before-Save flows modify the record in memory without consuming a DML operation.
- Never assume a flow that works with 1 record will work in bulk — record-triggered flows process up to 200 records per batch. A single DML element inside a loop becomes 200 DML operations in a data load.
- Always add fault paths to every DML element (Create, Update, Delete) and every Action element because without a fault path, an error rolls back the entire transaction and the user sees a system error. With a fault path, you control the response.
- When a flow approaches governor limits, use a Screen element (screen flows) or an Asynchronous Path (record-triggered flows) to break the transaction boundary.
- Never mix DML on setup objects (User, Group, GroupMember, QueueSobject, UserRole, PermissionSet) with DML on non-setup objects (Account, Contact, Opportunity, custom objects) in the same transaction — this throws a `MIXED_DML_OPERATION` error.
- Always specify "Only the first record" on Get Records elements when you need exactly one record, because retrieving excess records wastes the 50,000 record retrieval limit.

## How It Works

### Governor Limits and Flows

Salesforce Flows execute within the same transaction context as Apex. Every SOQL query, DML statement, callout, and CPU cycle in a flow counts against the same per-transaction governor limits that Apex triggers and classes consume. When multiple automations fire on the same transaction (validation rules, before-save flows, after-save flows, Apex triggers, workflow rules, process builders), they all share the same pool of limits.

### How Flow Elements Consume Limits

Each **Get Records** element executes one SOQL query (counts against the 100 SOQL limit). Each **Create Records**, **Update Records**, and **Delete Records** element executes one DML statement (counts against the 150 DML limit). When these elements are inside a loop, they execute once per iteration — so a loop over 50 records with a Get Records inside it uses 50 of your 100 SOQL queries.

Salesforce does provide automatic bulkification for record-triggered flows: when 200 records fire the same flow, Salesforce attempts to batch the DML and SOQL operations. However, this automatic bulkification breaks down when DML or SOQL elements are placed inside loops, inside decision branches that diverge per record, or in subflows called from loops.

### Transaction Boundaries

A transaction is a set of operations that execute as a single unit — either all succeed or all roll back. Transaction boundaries in flows are created by:

- **Screen elements** — each screen commits the current transaction and starts a new one
- **Pause elements** — similar to screens, they end the transaction
- **Asynchronous Paths** (record-triggered flows) — the async path runs in a separate transaction
- **Scheduled Paths** (record-triggered flows) — scheduled paths run in their own transaction
- **Platform Event publish** — consuming a platform event starts a new transaction

Understanding transaction boundaries is critical because: (1) governor limits reset at each boundary, (2) rollback only affects the current transaction, and (3) data committed in a prior transaction cannot be rolled back.

### Before-Save vs After-Save Limit Impact

Before-save flows modify the triggering record in memory before it is written to the database. This means:
- No DML statement is consumed to update the triggering record
- The flow runs approximately 10x faster than an equivalent after-save flow
- You cannot create, update, or delete other records in a before-save flow

After-save flows run after the triggering record is written. They can perform cross-object operations but every DML element counts against limits.

**Use before-save flows whenever you only need to set field values on the triggering record.** Reserve after-save flows for creating child records, updating related records, or calling external services.

## Per-Transaction Governor Limits Reference

| Limit | Synchronous | Asynchronous | Notes |
|---|---|---|---|
| SOQL queries | 100 | 200 | Each Get Records = 1 query. Queries in loops multiply by iteration count. |
| DML statements | 150 | 150 | Each Create/Update/Delete = 1 DML. DML in loops multiply by iteration count. |
| Records retrieved (SOQL) | 50,000 | 50,000 | Total across all Get Records elements in the transaction. |
| Records processed (DML) | 10,000 | 10,000 | Total across all Create/Update/Delete in the transaction. |
| CPU time | 10,000 ms | 60,000 ms | Complex formulas, loops with many iterations, and Decision elements all consume CPU. |
| Heap size | 6 MB | 12 MB | Large collection variables and text manipulation can hit this. |
| Callouts (HTTP/web service) | 100 | 100 | Each external service Action element = 1 callout. |
| Email invocations | 10 | 10 | Per `Messaging.sendEmail()` call; 5,000 external recipients per org per day. |
| Flow interviews per 24 hours | 250,000 or (user licenses x 200), whichever is greater | | Across all flow types in the org. |
| Executed elements per interview | No limit (API 57.0+) | No limit (API 57.0+) | Removed in Spring '23. Flows on API 56.0 and earlier still enforce 2,000 elements. Upgrade your flow's API version. |

## Configuration Examples

### Anti-Pattern: DML Inside a Loop

This pattern fails at scale. With 200 records in a data load, this flow executes 200 Get Records (hits the 100 SOQL limit at record 101) and 200 Update Records (hits the 150 DML limit at record 151).

```
[Record-Triggered Flow: After Save on Opportunity]

Start
  ↓
Loop (over $Record collection — each Opportunity)
  ↓
  Get Records → Account where Id = {!Loop_Variable.AccountId}     ← 1 SOQL PER ITERATION
  ↓
  Assignment → set Account.Description = "Updated"
  ↓
  Update Records → {!Account_Record}                               ← 1 DML PER ITERATION
  ↓
  (back to Loop)
```

**Why it fails:** Each Get Records and Update Records executes per loop iteration. 200 records = 200 SOQL queries + 200 DML statements. Both exceed transaction limits.

### Correct Pattern: Collection Variables with DML Outside the Loop

This pattern uses 1 SOQL query and 1 DML statement regardless of how many records are processed.

```
[Record-Triggered Flow: After Save on Opportunity]

Start
  ↓
Get Records → All Accounts related to the triggering Opportunities  ← 1 SOQL TOTAL
  (Filter: Id IN {!collection of AccountIds from triggering records})
  ↓
Loop (over Account collection)
  ↓
  Assignment → set {!Loop_Variable.Description} = "Updated"
  ↓
  Assignment → Add {!Loop_Variable} to {!Accounts_To_Update} collection variable
  ↓
  (back to Loop)
  ↓
Update Records → {!Accounts_To_Update}                              ← 1 DML TOTAL
```

**Step-by-step setup in Flow Builder:**

1. **Create a Record Collection Variable:**
   - Resources panel → New Resource → Variable
   - Data Type: Record
   - Object: Account
   - Check "Allow multiple values (collection)"
   - API Name: `Accounts_To_Update`

2. **Get Records (before the loop):**
   - Element: Get Records
   - Object: Account
   - Filter: `Id` In `{!collection_of_AccountIds}`
   - Store: "All records"
   - Store in: `{!Get_Accounts}` (auto-created collection)

3. **Loop element:**
   - Collection Variable: `{!Get_Accounts}`
   - Loop Variable: `{!Loop_Account}` (auto-created)

4. **Assignment (inside loop — modify fields):**
   - Variable: `{!Loop_Account.Description}`
   - Operator: Equals
   - Value: "Updated by automation"

5. **Assignment (inside loop — add to collection):**
   - Variable: `{!Accounts_To_Update}`
   - Operator: Add
   - Value: `{!Loop_Account}`

6. **Update Records (after loop exits):**
   - How to Find Records: "Use the IDs and all field values from a record or record collection"
   - Record or Record Collection: `{!Accounts_To_Update}`

### Before-Save Flow for Field Updates (Zero DML Cost)

When you only need to update fields on the triggering record, use a Before-Save flow:

```
[Record-Triggered Flow: Before Save on Case]

Start (Entry Conditions: Status equals "Escalated")
  ↓
Assignment → {!$Record.Priority} = "High"
  ↓
Assignment → {!$Record.Escalation_Date__c} = {!$Flow.CurrentDateTime}
  ↓
End
```

**No Update Records element needed.** The `$Record` variable is the in-memory record. Changes to it are automatically saved when the record commits. This consumes zero DML statements.

### Error Handling with Fault Paths

**Without a fault path (default behavior):**
If a Create/Update/Delete element fails with no fault path, Salesforce rolls back the entire transaction and shows a generic system error to the user. For record-triggered flows, this blocks the triggering DML (the save that started the flow fails).

**With a fault path:**
If you add a fault connector, the transaction is NOT rolled back. The triggering record's save succeeds. The failed element is skipped and execution continues down the fault path. This means partial commits can occur.

```
[Record-Triggered Flow: After Save on Opportunity]

Start
  ↓
Create Records → Create a Task                      ─── fault path ──→ Assignment
  ↓ (success)                                                           ↓
  End                                                        Set {!Error_Message} = {!$Flow.FaultMessage}
                                                                        ↓
                                                             Create Records → Create Error_Log__c
                                                                        ↓
                                                                       End
```

**Key variables for error handling:**
- `{!$Flow.FaultMessage}` — the full error message text from the failed element
- `{!$Flow.CurrentDateTime}` — useful for timestamping error logs

**Rollback Element (Screen Flows only):**
In a screen flow, use the Roll Back Records element to explicitly undo all DML in the current transaction (since the last screen). This is useful when you need to show a user-friendly error message instead of committing partial data.

```
[Screen Flow]

Screen 1 → Create Account → Create Contact ─── fault path ──→ Roll Back Records
                                                                      ↓
                                                               Screen (error message)
```

The Roll Back Records element undoes everything since the last transaction boundary (the previous screen).

**Custom Error Element (Record-Triggered Flows only):**
In record-triggered flows, use the Custom Error element to display a custom error message AND roll back the transaction. This blocks the triggering record's save.

```
[Record-Triggered Flow: Before Save on Account]

Start
  ↓
Decision → Is Account.AnnualRevenue < 0?
  ↓ (Yes)
  Custom Error → "Annual Revenue cannot be negative. Please correct and try again."
  ↓
  (Transaction rolls back, record save is blocked, user sees the custom message)
```

### Mixed DML Error — Cause and Solutions

**The error:**
```
MIXED_DML_OPERATION: DML operation on setup object is not permitted
after you have updated a non-setup object (or vice versa)
```

**Setup objects include:** User, UserRole, Group, GroupMember, QueueSobject, PermissionSet, PermissionSetAssignment, ObjectPermissions, FieldPermissions

**Non-setup objects include:** Account, Contact, Opportunity, Case, and all custom objects

**Solution 1 — Scheduled Path (0-minute delay):**
Move the setup object DML to a Scheduled Path with a 0-minute delay. This runs in a separate transaction.
```
[Record-Triggered Flow: After Save on Contact]

Immediate Path:
  Create Records → Create an Account (non-setup DML)

Scheduled Path (0 minutes after record is created):
  Update Records → Update User record (setup DML)     ← separate transaction
```

**Solution 2 — Platform Event:**
Publish a platform event after the non-setup DML. A Platform Event-Triggered Flow picks up the event and performs the setup DML in its own transaction.

**Solution 3 — Invocable Apex with @future:**
Call an `@InvocableMethod` that delegates the setup DML to an `@future` method, which runs asynchronously in a separate transaction.

### Breaking Transaction Boundaries to Avoid Limits

**Screen Flows — use screen elements to batch work:**
```
Screen 1 → Get Records (batch 1) → Loop → Update Records
  ↓ (transaction commits)
Screen 2 → Get Records (batch 2) → Loop → Update Records
  ↓ (transaction commits)
Screen 3 → Confirmation
```

Each screen resets governor limits. Use this to process large datasets across multiple screens.

**Record-Triggered Flows — use Asynchronous Paths:**
```
[Record-Triggered Flow: After Save on Opportunity]

Immediate Path:
  Field Update on related Account (lightweight, within limits)

Asynchronous Path (Run Asynchronously):
  Heavy processing — multiple queries, external callouts, large DML operations
  (Runs in its own transaction with its own governor limits)
```

## Common Mistakes

1. **DML inside a loop ("the cardinal sin of Flow")** — This is the single most common governor limit violation. A flow that works perfectly with 1 record fails catastrophically during data loads, imports, or batch updates. Fix: Refactor to use a collection variable. Add records to the collection inside the loop, perform a single DML after the loop.

2. **Get Records inside a loop** — Same principle as DML in a loop but hits the 100 SOQL limit. Fix: Perform a single Get Records before the loop that retrieves all needed records, then filter within the loop using Decision elements.

3. **Not accounting for other automations in the same transaction** — Your flow might use 80 SOQL queries, which works in isolation. But if an Apex trigger on the same object uses 25 queries, the transaction total is 105 — over the limit. Fix: Design flows with headroom. If your flow uses more than 50% of any limit, investigate what else fires in the same transaction.

4. **Ignoring the 50,000 record retrieval limit** — A Get Records element with no filter (or a very broad filter) can retrieve up to 50,000 records. Two such queries in the same transaction and you hit the ceiling. Fix: Always filter Get Records as narrowly as possible. Use "Only the first record" when you need a single record.

5. **Using After-Save flow to update the triggering record** — This works but wastes a DML statement and can cause recursion. Fix: Use a Before-Save flow to update the triggering record. Save After-Save flows for related record operations.

6. **Forgetting that fault paths prevent rollback** — When you add a fault path, the transaction continues (no rollback). If your flow created records before the failed element, those records persist even though the flow "errored." Fix: If you need atomicity, do not use fault paths — let the unhandled error roll back. If you need graceful error handling, add explicit Roll Back Records (screen flows) or Custom Error (record-triggered) elements after logging the error.

7. **Not upgrading the flow API version** — Flows on API version 56.0 and earlier still enforce the 2,000 executed elements limit. This limit was removed in API 57.0 (Spring '23). Fix: Open the flow in Flow Builder → check the API version in flow properties → update to 66.0+.

8. **Mixed DML in the same transaction** — Creating a User record and an Account record in the same flow path throws `MIXED_DML_OPERATION`. Fix: Separate setup and non-setup DML into different transactions using Scheduled Paths (0-minute delay), Platform Events, or `@future` Apex.

9. **CPU timeout on complex loops** — Flows with large loops containing multiple Decision elements, Assignment elements, and formula evaluations can exceed the 10,000ms CPU limit. Fix: Simplify loop logic, reduce the number of Decision branches inside loops, or break the work across Asynchronous Paths.

10. **Assuming subflows reset governor limits** — Calling a subflow does NOT create a new transaction. All elements in the subflow count against the same transaction limits as the parent flow. Fix: Use Asynchronous Paths, Platform Events, or screen elements to create actual transaction boundaries.

## Flow Performance Optimization Checklist

- [ ] All DML elements are outside loops
- [ ] All Get Records elements are outside loops (or use the pre-fetched collection pattern)
- [ ] Before-Save flow is used for triggering record field updates
- [ ] Get Records elements have tight filters and use "Only the first record" where applicable
- [ ] Flow API version is 66.0+ (removes the 2,000 element limit)
- [ ] Fault paths are added to all DML and Action elements
- [ ] No mixed DML (setup + non-setup) in the same transaction
- [ ] Asynchronous Paths handle heavy/independent processing
- [ ] Collection variables are used to batch DML operations
- [ ] Entry conditions prevent unnecessary flow interviews

## Flow-Specific Structural Limits

These are NOT per-transaction governor limits — they are org-wide or per-flow structural limits:

| Limit | Number | Notes |
|---|---|---|
| Active flows per type per org | 2,000 | Per flow type (AutoLaunchedFlow, Flow, etc.) |
| Flow elements executed per interview | 2,000 | Removed in API v57.0+ but still a performance concern |
| Data elements retrieving records per flow | 100 | Get Records elements per flow definition |
| Data elements modifying records per flow | 150 | Create/Update/Delete elements per flow definition |
| Paused flow interviews per org | 50,000 | Cannot delete a flow with paused interviews |
| Flow Tests per flow | 200 | Declarative tests only |
| Scheduled flow interviews per 24 hours | 250,000 | Or (# of user licenses × 200), whichever is greater |
| Scheduled paths per record-triggered flow | 10 | |
| Flow interview max serialized size | 1 MB | Relevant for Pause elements — large variable data can exceed this |

## See Also

- [Flow Security Model](./flow-security-model.md) (run context and sharing)
- [Null Handling](./null-handling.md) (null vs blank patterns)
- [Flow Testing](./flow-testing.md) (declarative tests and debugging)
- [Flow Deployment](./flow-deployment.md) (versioning and CI/CD)
- [Approval Processes](../approval-processes/approval-processes.md) (approval submissions consume DML)
- [Record-Triggered Flows](../record-triggered/) (before-save vs after-save decision guide)
- [Flow Builder](../flow-builder/) (element types and configuration reference)
- [Platform Events](../platform-events/) (transaction boundary patterns)
