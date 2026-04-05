# Scheduled & Autolaunched Flows

> **When to read this:** When building automation that runs on a schedule (nightly batch updates, weekly cleanup), when invoking a flow from Apex or REST API, or when deciding between a schedule-triggered flow and a scheduled path on a record-triggered flow.

## Rules

- When you need to process a batch of records on a recurring schedule (daily, weekly), always use a schedule-triggered flow because it queries records at runtime and processes them in batches of 200 automatically.
- Never use a schedule-triggered flow when the timing depends on a record field value (e.g., "3 days after CreatedDate") -- use a scheduled path on a record-triggered flow instead, because scheduled paths evaluate per-record relative to a date field while schedule-triggered flows run at a fixed clock time.
- When building a flow that will be called from Apex, REST API, or another flow, always create an autolaunched flow (no trigger) because this is the only flow type designed for programmatic invocation without a UI.
- Never mark flow input variables as "Available for Input" unless they are genuinely needed by callers, because every input variable exposed via REST API becomes part of the contract and cannot be removed without breaking integrations.
- When a schedule-triggered flow must process more than 50,000 records, always split the work into multiple flows with narrower filter conditions because the Start element's Get Records query is subject to the 50,000-record SOQL row limit.
- When using scheduled paths on record-triggered flows, always configure the Default Workflow User in Setup > Process Automation Settings before activation because scheduled paths run as this user and fail silently if it is not set.
- Never build a schedule-triggered flow that relies on record order because Salesforce does not guarantee the order in which batches are processed.
- When you need a flow to run at intervals shorter than daily (e.g., every hour, every 15 minutes), use Scheduled Apex to invoke an autolaunched flow because schedule-triggered flows only support Once, Daily, or Weekly frequencies natively.

## How It Works

### Schedule-Triggered Flows

A schedule-triggered flow runs at a fixed time and frequency. When it fires, the Start element acts as a bulk query: it retrieves all records of the configured object that match the filter conditions, then feeds them through the flow logic in batches of 200. Each batch of 200 records runs as a single flow interview in its own transaction, so governor limits reset between batches.

The frequency options in the Start element are limited to three: **Once** (runs a single time at the specified date/time), **Daily** (runs every day at the specified time), or **Weekly** (runs on selected days of the week at the specified time). There is no native support for hourly, monthly, or custom cron expressions directly in schedule-triggered flows. For monthly or quarterly patterns, set the flow to run daily and add a Decision element that checks a date formula (e.g., `DAY({!$Flow.CurrentDate}) = 1` for first-of-month execution).

The Start element's schedule uses the running user's time zone (the user who activated the flow, or the Default Workflow User for scheduled paths). During DST transitions, a flow scheduled for 2:00 AM may fire at 1:00 AM or 3:00 AM UTC depending on the direction of the clock change. Salesforce does not skip or double-fire -- it adjusts to the new offset.

### Autolaunched Flows (No Trigger)

An autolaunched flow has no trigger -- it does not start on a schedule, record change, or platform event. Instead, it is invoked explicitly by Apex code, the REST API, another flow (via a Subflow element), an Apex Action, or a custom button/link. Autolaunched flows run in system context without sharing and have access to the full element library (Get Records, Create Records, Update Records, Delete Records, Decision, Assignment, Loop, Apex Actions, Subflows, etc.).

Autolaunched flows accept input variables and return output variables, making them function-like building blocks. Any variable marked "Available for Input" can be set by the caller; any variable marked "Available for Output" can be read after the flow completes.

### Scheduled Paths on Record-Triggered Flows

Scheduled paths are a feature of after-save record-triggered flows, not a separate flow type. They defer actions to a future time relative to a record event. The time source can be the flow trigger time itself or any date/datetime field on the record. The offset is measured in Minutes, Hours, or Days before or after the time source.

Scheduled paths are only available when the flow's run condition is set to "Only when a record is updated to meet the condition requirements." When the scheduled path fires, Salesforce re-evaluates the entry conditions. If the record no longer meets them (e.g., it was updated or deleted), the path does not execute. Scheduled paths process records in batches of 200, running in a separate transaction with fresh governor limits.

## Comparison: Schedule-Triggered Flow vs Scheduled Path

| Aspect | Schedule-Triggered Flow | Scheduled Path (on Record-Triggered Flow) |
|---|---|---|
| **When it runs** | Fixed clock time (daily, weekly, once) | Relative to a record event or date field |
| **Query behavior** | Queries all matching records at runtime | Applies only to the specific triggering record |
| **Use case** | Batch operations: nightly cleanup, weekly reports, mass field updates | Per-record follow-up: send reminder 3 days before close date, escalate 24 hours after creation |
| **Re-evaluation** | Queries fresh each run; always gets current matching records | Re-evaluates entry conditions at fire time; skips if conditions no longer met |
| **Batch size** | 200 records per interview | 200 records per batch |
| **Frequency** | Once, Daily, Weekly | One-time per record event (offset from the trigger or date field) |
| **Default Workflow User required?** | No (runs as the activating user) | Yes -- scheduled paths run as this user |

**Decision guide:** If you are asking "process all records that match X every night," use a schedule-triggered flow. If you are asking "do Y three days after this specific record was created/updated," use a scheduled path.

## Flow Builder Navigation

### Creating a Schedule-Triggered Flow

Setup > Flows > New Flow > Schedule-Triggered Flow > Create
- Configure Start element:
  - Object: Select the object to query
  - Conditions: Define filter criteria (field/operator/value rows, or a custom condition formula)
  - Set Schedule: Choose frequency (Once / Daily / Weekly), Start Date, Start Time
  - For Weekly: select specific days (Monday, Tuesday, etc.)

### Creating an Autolaunched Flow (No Trigger)

Setup > Flows > New Flow > Autolaunched Flow (No Trigger) > Create
- No Start element configuration needed (no trigger, no object, no schedule)
- Define input/output variables in the Toolbox > Manager tab > New Resource > Variable
  - Check "Available for Input" and/or "Available for Output" as needed

### Adding a Scheduled Path to a Record-Triggered Flow

Setup > Flows > [Open an after-save record-triggered flow]
- Start element must use "Only when a record is updated to meet the condition requirements"
- Click "Add Scheduled Paths (Optional)" on the Start element
- Configure each path:
  - Time Source: a date/datetime field on the object, or "When the record is created or updated to meet the condition requirements"
  - Offset Number: e.g., 3
  - Offset Unit: Minutes, Hours, or Days

## Configuration Examples

### Example 1: Nightly Batch -- Close Stale Opportunities

**Flow Type:** Schedule-Triggered Flow
**Object:** Opportunity
**Schedule:** Daily at 2:00 AM
**Start Conditions:**
- StageName NOT IN ("Closed Won", "Closed Lost")
- CloseDate < TODAY (i.e., past the close date)

**Flow Logic:**
1. Assignment element: Set `{!$Record.StageName}` = "Closed Lost"
2. Assignment element: Set `{!$Record.Description}` = `{!$Record.Description}` + " [Auto-closed by scheduled flow on " + `{!$Flow.CurrentDateTime}` + "]"

The flow automatically processes all matching records in batches of 200. No loop element is needed because the schedule-triggered flow iterates over the queried records inherently.

### Example 2: Autolaunched Flow Called from Apex

**Flow Type:** Autolaunched Flow (No Trigger)
**API Name:** Calculate_Account_Health_Score
**Input Variables:**
- `accountId` (Text, Available for Input)
**Output Variables:**
- `healthScore` (Number, Available for Output)

**Apex invocation:**
```apex
// build input map -- keys must match flow variable API names
Map<String, Object> inputs = new Map<String, Object>();
inputs.put('accountId', acct.Id);

// create and start the flow interview
Flow.Interview.Calculate_Account_Health_Score flow =
    new Flow.Interview.Calculate_Account_Health_Score(inputs);
flow.start();

// retrieve output
Decimal score = (Decimal) flow.getVariableValue('healthScore');
```

### Example 3: Autolaunched Flow Called from REST API

**Endpoint:** `POST /services/data/v66.0/actions/custom/flow/Calculate_Account_Health_Score`

**Request body:**
```json
{
  "inputs": [
    {
      "accountId": "001xx000003GYSAA2"
    }
  ]
}
```

**Response:**
```json
[
  {
    "actionName": "Calculate_Account_Health_Score",
    "errors": null,
    "isSuccess": true,
    "outputValues": {
      "healthScore": 85,
      "Flow__InterviewStatus": "Finished"
    }
  }
]
```

The REST API supports batch invocation -- the `inputs` array can contain multiple sets of input variables, and the response returns one result per invocation.

### Example 4: Weekly Flow with Monthly Guard

**Flow Type:** Schedule-Triggered Flow
**Schedule:** Daily at 6:00 AM (runs every day, but flow logic restricts to first Monday of month)

**Flow Logic:**
1. Decision element: "Is First Monday?"
   - Formula: `AND(DAY({!$Flow.CurrentDate}) <= 7, WEEKDAY({!$Flow.CurrentDate}) = 2)`
   - True outcome: continue to business logic
   - Default outcome: end flow (do nothing)
2. [Business logic for records that match start conditions]

This pattern works around the lack of monthly/custom cron scheduling in schedule-triggered flows.

## Governor Limits

| Limit | Value | Notes |
|---|---|---|
| Max scheduled flow interviews per 24 hours | 250,000 or (number of user licenses x 200), whichever is greater | Applies to all schedule-triggered flows combined |
| Batch size (schedule-triggered) | 200 records per interview | Each batch runs as a separate transaction |
| Batch size (scheduled paths) | 200 records per batch | Separate transaction with fresh limits |
| SOQL queries per transaction | 100 | Per batch of 200 records |
| SOQL rows retrieved per transaction | 50,000 | The Start element query is subject to this limit |
| DML statements per transaction | 150 | Per batch of 200 records |
| DML rows per transaction | 10,000 | Per batch of 200 records |
| CPU time per transaction | 10,000 ms | Per batch of 200 records |
| Element executions per flow interview | 2,000 | Includes all Assignment, Decision, Loop, DML elements |
| Scheduled paths per record-triggered flow | 10 | Maximum scheduled paths on a single flow's Start element |

## Common Mistakes

1. **Using a schedule-triggered flow for per-record time-based actions** -- A schedule-triggered flow runs at a fixed clock time. If you need "send an email 3 days after each Case is created," a schedule-triggered flow would require complex date arithmetic and would process all Cases every run. Fix: Use a scheduled path on a record-triggered flow. The path fires per-record at the right time automatically.

2. **Not accounting for the 50,000-row query limit on the Start element** -- If the Start element's conditions match more than 50,000 records, the flow silently processes only the first 50,000 and ignores the rest. Fix: Add more restrictive filter conditions, or split into multiple schedule-triggered flows with non-overlapping filters (e.g., one per record type or region).

3. **Building a loop inside a schedule-triggered flow to iterate over the queried records** -- Schedule-triggered flows already iterate over queried records automatically. Adding a loop that queries the same records again wastes SOQL and risks hitting limits. Fix: Use the `{!$Record}` variable directly in element configurations -- it refers to the current record in the batch.

4. **Expecting schedule-triggered flows to support hourly or custom cron expressions** -- The UI only offers Once, Daily, or Weekly. Fix: For sub-daily frequency, use Scheduled Apex (`System.schedule()` with a cron expression) to invoke an autolaunched flow. For monthly/quarterly, use Daily frequency with a Decision element guard.

5. **Forgetting that autolaunched flow input variable names are case-sensitive in the REST API** -- Passing `AccountId` when the variable is named `accountId` causes a silent null value. Fix: Match the exact API name (case-sensitive) of the input variable as defined in the flow.

6. **Not setting the Default Workflow User before using scheduled paths** -- Scheduled paths run as this user. If it is not set, paths fail silently. Fix: Setup > Process Automation Settings > set Default Workflow User to an active user with appropriate permissions. Verify the user remains active over time.

7. **Scheduling a flow during DST transition hours** -- A flow scheduled at 2:00 AM may behave unpredictably during the "spring forward" gap. Fix: Schedule flows at times outside the 1:00-3:00 AM window, or schedule at a UTC-safe time. Test behavior during DST transitions in sandbox.

8. **Not handling empty query results in a schedule-triggered flow** -- If no records match the Start conditions, the flow simply does not fire (no interview is created). This is expected behavior, not a failure. But if your flow has a secondary Get Records element that might return null, you must check for null before referencing its fields. Fix: Add a Decision element after every Get Records to handle the null case.

9. **Exposing too many input variables on an autolaunched flow called from REST** -- Every "Available for Input" variable becomes part of the API contract. Removing one later breaks existing callers. Fix: Only expose variables that callers truly need. Use internal (non-input) variables for everything else.

10. **Running a schedule-triggered flow that updates its own queried records without adjusting filter conditions** -- If the flow updates records so they no longer match the Start conditions, that is correct behavior (they will not appear in the next run). But if the update causes them to still match, they get processed again on the next run. Fix: Ensure your update moves records out of the filter criteria, or add a "last processed" date field to prevent reprocessing.

## See Also

- [Record-Triggered Flows](../record-triggered/record-triggered-flows.md) -- for before-save/after-save patterns and scheduled path details
- [Flow Builder Fundamentals](../flow-builder/flow-builder-fundamentals.md) -- for general element usage, variables, and formulas
- [Common Patterns](../common-patterns/) -- for loop optimization, collection handling, and governor limit strategies
