# Flow Testing Framework

> **When to read this:** When you need to test a flow before activation, debug a flow that is producing unexpected results, interpret flow error messages, or set up debug logging for flow execution in any Salesforce org.

## Rules

- When writing declarative Flow Tests, always remember they only support record-triggered flows and Data Cloud-triggered flows -- screen flows, autolaunched flows, scheduled-triggered flows, and platform event-triggered flows are NOT supported by the declarative test framework.
- Never attempt to write a Flow Test for a record-triggered flow that fires on record deletion -- delete triggers are not supported by Flow Tests.
- Never include formulas, variables, or flow resources in Flow Test initial values or assertions -- the framework does not support them. Use only literal values.
- When testing asynchronous paths (scheduled paths, async after-save), always use Apex unit tests instead of declarative Flow Tests because Flow Tests do not support async path execution.
- Always use the Flow Builder Debug tool for iterative development and the declarative Flow Tests for regression/deployment validation -- they serve different purposes.
- When debugging a flow via debug logs, always set the Workflow log category to FINER (not just FINE) to capture variable assignments in addition to element execution -- FINE shows element entry/exit but FINER shows the actual values flowing through each assignment.
- Never debug a platform event-triggered flow with Flow Builder's Debug button -- platform event-triggered flows cannot run in Debug mode. Use debug logs instead.
- When you see "element tried to access a null record," always check Get Records elements for zero-result scenarios and add null checks via Decision elements immediately after every Get Records that could return nothing.
- When a flow error includes "null" as the record identifier (e.g., "The flow tried to update these records: null"), always read the FULL error message after the colon -- the "null" means the record variable itself was never populated, and the trailing error code (REQUIRED_FIELD_MISSING, UNABLE_TO_LOCK_ROW, etc.) tells you the actual root cause.
- Always create Flow Tests for every record-triggered flow before deploying to production because Flow Tests run automatically during deployment validation and catch regressions that manual testing misses.

## How It Works

### Declarative Flow Tests

Flow Tests are Salesforce's built-in declarative testing framework for record-triggered flows. They were beta in Summer '22 and GA from Winter '23. Each test defines:

1. **Initial record values** -- the field values on the record that triggers the flow (simulating a record insert or update).
2. **Updated record values** (optional) -- for update-triggered flows, the "after" field values that cause the flow to fire.
3. **Assertions** -- conditions that must be true after the flow executes, checked against field values on the triggering record or related records.

Flow Tests do NOT create real records. They simulate the trigger event and validate the flow's logic in an isolated context.

**Where to create them:**
- Setup > Flow Tests (lists all tests across all flows)
- Flow Builder > open a specific flow > click the dropdown arrow next to "Debug" > select "View Tests"
- From the flow's detail page in Setup > Flows

**How they run:**
- Manually: click "Run" on individual tests or "Run All" from the Flow Tests list
- Automatically: Flow Tests run as part of change set and Metadata API deployment validation to the target org
- They do NOT run on `sf project deploy start` unless the target org has the "Deploy processes and flows as active" setting enabled with a test coverage threshold configured

**Test coverage:**
- Setup > Process Automation Settings > "Flow Test Coverage Percentage" controls the minimum required coverage for deploying active flows
- Coverage is calculated as: (number of active record-triggered flows with at least one passing test) / (total number of active record-triggered flows)
- The default threshold is 0% -- you must manually set it if you want enforcement

### Flow Builder Debug Tool

The Debug tool runs your flow interactively inside Flow Builder and shows the execution path, variable values at each step, and any errors encountered.

**To use it:**
1. Open the flow in Flow Builder
2. Click the **Debug** button in the toolbar
3. Configure debug options in the panel:
   - **Record ID** (record-triggered flows) -- specify which record to simulate
   - **Run as another user** -- test with a different user's permissions
   - **Skip start conditions** -- bypass entry criteria to test downstream logic
   - **Rollback mode** -- execute the flow but roll back all DML so no data is actually changed
4. Click **Run** and review results in the debug panel

**Winter '26 debug panel improvements:**
- The debug panel now appears as a resizable left-hand side panel instead of opening a new browser tab
- Screen flows now use the new panel experience (previously only record-triggered and autolaunched flows had it)
- A **search bar** lets you find keywords within debug results -- matching cards auto-expand
- Each element card shows a summary at the top with execution time, plus expandable details
- A **"View on Canvas"** action on each card highlights the corresponding element on the flow canvas
- A **"Toggle Debug"** button hides/shows the panel while navigating the canvas
- All debug details can be **copied to clipboard** with one click
- The panel can expand to up to 80% of the screen width

### Debug Logs for Flow Execution

When you cannot use Flow Builder's Debug tool (e.g., debugging flows triggered by integrations, batch jobs, or platform events), use Salesforce debug logs.

**Setup:** Setup > Debug Logs > New Trace Flag
- **Traced Entity:** the user whose actions trigger the flow
- **Debug Level:** create a custom level with these settings:

| Category | Level | Why |
|----------|-------|-----|
| Workflow | FINER | Captures FLOW_START_INTERVIEW, FLOW_ELEMENT_BEGIN, FLOW_ELEMENT_END, FLOW_VALUE_ASSIGNMENT with full variable values |
| Apex Code | DEBUG | Captures Apex invocable action execution if the flow calls Apex |
| Database | INFO | Shows DML and SOQL from flow elements |
| Validation | INFO | Shows validation rule results that may block flow DML |
| All others | ERROR or NONE | Reduces noise so the log doesn't hit the 20 MB size limit |

**Key debug log events to search for:**

| Event | What It Shows |
|-------|--------------|
| `FLOW_START_INTERVIEW` | A flow interview has started. Shows the flow API name and version number. |
| `FLOW_ELEMENT_BEGIN` | The flow is entering an element. Shows the element type (e.g., FlowRecordLookup, FlowAssignment, FlowDecision) and its API name. |
| `FLOW_ELEMENT_END` | The flow has finished executing an element. |
| `FLOW_VALUE_ASSIGNMENT` | A variable was assigned a value. Shows the variable name and its new value (at FINER level). Example: `$Record.Status` = `Closed`. |
| `FLOW_ELEMENT_DEFERRED` | An element's execution was deferred (common with async paths). |
| `FLOW_ELEMENT_LIMIT_USAGE` | Shows CPU time and governor limit consumption for that element. |
| `FLOW_ELEMENT_ERROR` | An element threw an error. Shows the error message and fault connector path (if one exists). |
| `FLOW_ELEMENT_FAULT` | The flow entered a fault path. |

**Pro tip:** Search the raw log for `FLOW_ELEMENT_ERROR` first. If present, it pinpoints exactly which element failed and why. Then trace backward through `FLOW_VALUE_ASSIGNMENT` events to see what data the flow was working with when it failed.

## Common Error Messages and What They Mean

### "An error occurred at element [ElementName]. element tried to access a null record"

**Cause:** The flow reached an element that references a record variable (typically from a Get Records element) that contains no data. The Get Records found zero matching records and returned null, but the flow continued to reference fields on that null variable.

**Fix:** Add a Decision element immediately after every Get Records element. Check whether the record variable is null before using it. Route the "null" path to a fault handler or graceful exit.

### "REQUIRED_FIELD_MISSING"

**Cause:** A Create Records or Update Records element is trying to save a record without populating a required field. This includes fields required by:
- Page layouts (if the save context respects layout requirements)
- Validation rules
- Schema-level required fields
- Record type-specific required fields

**Fix:** Check which fields are required on the target object (including by record type). Ensure the flow populates every required field before the DML element. Pay special attention to fields that are conditionally required by validation rules -- these are easy to miss.

### "INVALID_CROSS_REFERENCE_KEY"

**Cause:** The flow is setting a lookup/relationship field to an ID that Salesforce cannot resolve. Common scenarios:
- The referenced record has been deleted
- The ID is from a different org (e.g., hardcoded sandbox ID deployed to production)
- The ID prefix doesn't match the expected object type (e.g., passing an Account ID into a Contact lookup)
- The OwnerId is being set to an inactive user or a queue that doesn't exist for that object

**Fix:** Never hardcode record IDs in flows. Use Get Records to dynamically look up the target record and verify it exists before assigning its ID to a relationship field. When setting OwnerId, verify the target user is active and the queue is valid for the object.

### "The flow tried to update these records: null"

**Cause:** An Update Records element received a null record variable -- the variable was never populated or was set to null upstream. The word "null" replaces where the record ID would normally appear.

**Fix:** Trace backward through the flow to find where the record variable should have been populated. Usually a Get Records returned no results, or a loop variable was referenced outside the loop. Add null checks before every Update Records element.

### "UNABLE_TO_LOCK_ROW"

**Cause:** Another transaction has an exclusive lock on the record the flow is trying to update. This happens when multiple automations, integrations, or users try to update the same record simultaneously.

**Fix:** Add a Fault path on the DML element and implement retry logic (for autolaunched flows) or display a user-friendly error (for screen flows). In record-triggered flows, evaluate whether the update can be moved to an asynchronous path to reduce lock contention.

### "CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY" with "System.LimitException: Too many SOQL queries: 101"

**Cause:** The flow (combined with other automations in the same transaction) exceeded the 100 SOQL query limit. This almost always indicates a Get Records element inside a loop, a subflow called from a loop, or cascading triggers.

**Fix:** Move Get Records elements outside the loop. Use collection variables and the collection filter pattern. See the Governor Limits & Bulkification reference doc.

### "MIXED_DML_OPERATION"

**Cause:** The flow performs DML on a setup object (User, PermissionSet, Group, QueueSobject) and a non-setup object (Account, Contact, custom objects) in the same transaction.

**Fix:** Move one of the DML operations to an asynchronous path or a separate transaction. In record-triggered flows, use a scheduled path or asynchronous path for the setup object DML.

### "FIELD_CUSTOM_VALIDATION_EXCEPTION"

**Cause:** A validation rule on the target object rejected the record the flow is trying to create or update.

**Fix:** Check all active validation rules on the target object. Ensure the flow populates fields in a way that satisfies every validation rule. Remember that validation rules run AFTER before-save flows and before-save triggers, so the flow's field values will be evaluated.

## Testing Strategies

### Strategy 1: Test a Single Record (Happy Path)

Create a Flow Test with initial values that satisfy all entry criteria and represent the most common use case. Assert that the expected field values are set after the flow runs. This is your baseline regression test.

### Strategy 2: Test Entry Criteria Exclusion

Create a Flow Test where the initial values do NOT meet the flow's entry criteria. Assert that the record is unchanged after the flow runs (or that specific fields remain at their initial values). This confirms the flow correctly skips records that shouldn't be processed.

### Strategy 3: Test Null and Missing Values

Create a Flow Test where key fields are left blank or null. This catches "tried to access a null record" errors and validates that your null checks work. Focus on fields used in:
- Get Records filter criteria
- Decision element conditions
- Formula fields referenced by the flow

### Strategy 4: Bulk Testing (200+ Records)

Declarative Flow Tests run single-record scenarios. For bulk testing, use Apex unit tests:

```apex
@IsTest
static void testBulkInsert() {
    List<Account> accounts = new List<Account>();
    for (Integer i = 0; i < 200; i++) {
        accounts.add(new Account(
            Name = 'Bulk Test ' + i,
            Industry = 'Technology'
        ));
    }
    Test.startTest();
    insert accounts;
    Test.stopTest();

    // assert that the flow processed all 200 records correctly
    List<Account> results = [SELECT Id, Custom_Field__c FROM Account WHERE Id IN :accounts];
    for (Account a : results) {
        System.assertEquals('Expected Value', a.Custom_Field__c,
            'Flow should have set Custom_Field__c on all 200 records');
    }
}
```

Alternatively, use Data Loader to insert 200+ records in a sandbox and then inspect the results. Review debug logs for governor limit consumption.

### Strategy 5: Test as Different User Profiles

Use Flow Builder's Debug tool with the "Run as another user" option to test with different profiles. Key profiles to test:
- **System Administrator** -- confirms baseline functionality
- **Standard User** -- catches missing field-level security and object permissions
- **Community/Portal User** -- catches sharing rule and guest user access issues
- **Integration User** -- catches API-triggered flow behavior

For automated testing, use Apex `System.runAs()`:

```apex
@IsTest
static void testAsStandardUser() {
    User standardUser = [SELECT Id FROM User WHERE Profile.Name = 'Standard User' AND IsActive = true LIMIT 1];
    System.runAs(standardUser) {
        // insert/update record to trigger flow
        // assert results
    }
}
```

### Strategy 6: Test Fault Paths

Intentionally trigger error conditions to verify that fault paths handle them correctly. For example:
- Delete a parent record before the flow tries to update a child's lookup field
- Set a field value that violates a validation rule
- Create a scenario where a Get Records returns no results

## Common Mistakes

1. **Only testing the happy path.** A flow that works for one well-formed record will fail when it encounters null values, missing related records, or bulk data loads. Always test edge cases.

2. **Assuming Flow Tests cover async paths.** Scheduled paths and asynchronous after-save paths are NOT executed by Flow Tests. Use Apex tests with `Test.startTest()` / `Test.stopTest()` to force async execution.

3. **Forgetting that Flow Tests run during deployment.** If a Flow Test fails in the target org (due to different data, missing custom metadata, or different field configurations), the entire deployment fails. Keep Flow Test assertions resilient to org-specific data.

4. **Setting Workflow log level to FINE instead of FINER.** FINE shows which elements executed but not the variable values. FINER shows both. Without variable values, you're debugging blind.

5. **Not checking the full error message.** Flow errors often appear as "An error occurred at element [Name]" in the UI with details hidden. Always check Setup > Flow > the specific flow's "Errors" section, or check debug logs for the complete error including the Salesforce error code.

6. **Ignoring the 200-test-per-flow limit.** Each flow can have a maximum of 200 declarative Flow Tests. Plan your test scenarios carefully. Consolidate similar scenarios rather than creating one test per field combination.

7. **Debugging screen flows by clicking through them manually instead of using Debug mode.** The Debug tool's rollback mode lets you test without creating real data, and the debug panel shows variable values at every step -- far more efficient than inserting test data and checking records.

8. **Not testing with "Skip start conditions."** When debugging a specific element deep in the flow, use the "Skip start conditions" debug option to bypass entry criteria and jump straight to the logic you're investigating.

9. **Relying solely on declarative Flow Tests for complex flows.** Flows that call Apex actions, interact with external services, or process bulk data need Apex unit tests in addition to declarative tests. Declarative tests are for regression checks, not comprehensive integration testing.

10. **Not creating a dedicated debug log level for flows.** Using the default debug level fills the 20 MB log with Apex, Validation, and System events you don't need. Create a custom debug level named "FlowDebug" with Workflow at FINER and everything else at ERROR.

## See Also

- [Governor Limits & Bulkification in Flow](governor-limits-and-bulkification.md) -- bulk testing patterns and governor limit details
- [Order of Execution](order-of-execution.md) -- understanding when flows fire relative to triggers and validation rules
- Salesforce Help: [Testing Your Flow Before Activation](https://help.salesforce.com/s/articleView?id=platform.flow_concepts_testing.htm&language=en_US&type=5)
- Salesforce Help: [Debug a Flow in Flow Builder](https://help.salesforce.com/s/articleView?id=sf.flow_test_debug.htm&language=en_US&type=5)
- Trailhead: [Automate Tests in Record-Triggered Flows](https://trailhead.salesforce.com/content/learn/modules/flow-implementation-1/create-flow-tests)
- Salesforce Ben: [Winter '26 Debug Panel Updates](https://www.salesforceben.com/salesforce-winter-26-release-the-new-debug-panel-in-flow-builder/)
