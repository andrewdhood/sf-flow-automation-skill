# Common Pitfalls — Salesforce Flow & Automation

> **When to read this:** Before starting any Flow project, and whenever debugging
> an issue where the flow "should work" but doesn't.

## Governor Limit Pitfalls

1. **DML inside a loop.** Each Create/Update/Delete Records element inside a loop counts
   as one DML statement per iteration. A loop over 200 records = 200 DML statements,
   exceeding the 150 limit. Fix: Use a collection variable to accumulate records inside
   the loop, then place one Create/Update/Delete Records element AFTER the loop.

2. **SOQL inside a loop.** Each Get Records element inside a loop counts as one SOQL query
   per iteration. A loop over 200 records = 200 queries, exceeding the 100 limit.
   Fix: Query all needed records before the loop using a single Get Records element with
   appropriate filter conditions, then use Decision elements inside the loop.

3. **Hitting the 2,000 element execution limit.** Each flow interview can execute a maximum
   of 2,000 elements. Complex flows with deeply nested loops or many decision branches can
   exceed this. Fix: Break complex logic into subflows, or simplify loop logic. Remember
   that every assignment, decision outcome, and loop iteration counts as an element execution.

4. **Exceeding 50,000 records on Get Records.** A single Get Records element can return at
   most 50,000 rows. If you need more, use Apex invocable actions with queryMore patterns.
   Fix: Add filter conditions to narrow results, or use schedule-triggered flows that batch
   process records.

5. **Mixed DML errors.** Performing DML on setup objects (User, PermissionSet, Group) and
   non-setup objects (Account, Contact, custom objects) in the same transaction causes a
   mixed DML error. Fix: Use a Scheduled Path with 0-minute delay (runs in a separate
   transaction), Platform Events, or an `@future` Apex invocable action.

## Record-Triggered Flow Pitfalls

6. **Using after-save when before-save would suffice.** If you're only updating fields on
   the triggering record, before-save is faster and costs zero DML. After-save for the same
   purpose wastes a DML statement and risks recursive triggers. Fix: Use before-save flows
   for field updates on the triggering record. Reserve after-save for cross-object operations.

7. **Infinite recursion between flows and triggers.** An after-save flow updates a record,
   which triggers another flow, which updates again. Salesforce caps record-triggered flow
   re-entry at 2 executions per flow per transaction, but interplay with Apex triggers can
   still cause issues. Fix: Design entry conditions that prevent re-entry (e.g., check a
   "Processed" flag or use $Record__Prior to ensure the relevant field actually changed).

8. **Not using $Record__Prior to check field changes.** Entry conditions alone don't
   distinguish between "field was just changed" and "field already had this value." Without
   $Record__Prior checks, flows re-fire on every save even if the relevant field didn't
   change. Fix: Add a Decision element or entry condition using
   `{!$Record.Field} <> {!$Record__Prior.Field}` or use `ISCHANGED({!$Record.FieldName})`.

9. **Forgetting that before-save flows run BEFORE validation rules.** A before-save flow
   can set a field to a value that fails validation, causing a confusing error for the user
   that appears to come from validation, not the flow. Fix: Ensure before-save flow logic
   doesn't conflict with validation rules, or move the logic to after-save if validation
   must run first.

10. **Multiple record-triggered flows on the same object with no defined order.** Salesforce
    doesn't guarantee execution order between multiple flows on the same object and trigger
    type. Fix: Use the Flow Trigger Explorer (Setup → Flows → Flow Trigger Explorer) to
    review and set execution order. Design flows to be order-independent where possible.

## Screen Flow Pitfalls

11. **Assuming system context bypasses all security.** Even in system context without sharing,
    Lookup, Address, Dependent Picklist, File Upload, and Dynamic Forms components still query
    in user context. Fix: Use Get Records elements (which respect the flow's run mode) instead
    of screen components for data access that needs to bypass sharing.

12. **Not understanding screen transaction boundaries.** Every screen element creates a new
    transaction. If you perform DML before a screen, that DML is committed when the screen
    renders — the user's "Previous" button won't undo it. Fix: Place DML elements after the
    final screen, not between screens. If mid-flow DML is unavoidable, warn users that
    Previous won't roll back changes.

13. **Forgetting the "Run Flow" permission.** Users need the "Run Flows" permission (in their
    profile or permission set) to execute screen flows. Without it, they get a generic access
    error. Fix: Verify the permission is assigned. For guest users on Experience Cloud, grant
    it on the guest user profile.

14. **Not handling the flow finish behavior.** When a screen flow finishes, the default behavior
    depends on how it was launched (Lightning page → stays on page, Quick Action → closes modal,
    Experience Cloud → varies). Unexpected redirects confuse users. Fix: Configure the finish
    behavior explicitly, or use a final screen with a confirmation message.

## Approval Process Pitfalls

15. **Entry criteria using AND logic when OR is needed.** Approval process entry criteria
    default to "all conditions must be met" (AND). If you need OR logic, switch to formula-based
    criteria. Fix: Use a formula like `OR(field1 = "A", field2 > 100)` in the entry criteria.

16. **Email alerts referencing templates that don't exist.** If the email template is deleted or
    not deployed to the target org, the approval process fails silently — no email is sent, but
    no error appears. Fix: Always deploy email templates before the approval process that
    references them.

17. **Not configuring delegated approvers.** If the designated approver is unavailable and no
    delegated approver is configured, the approval request sits in limbo. Fix: Configure
    delegated approvers on user records, and enable "Allow Delegated Approver" in the
    approval step.

18. **Forgetting that records are locked during approval.** When a record enters an approval
    process, it's locked for editing by default. Users and flows that try to update the record
    get an error. Fix: Use "Unlock Record" in approval actions if edits are needed during
    approval, or use Apex `Approval.unlock()` for programmatic unlocking.

## Scheduled Flow Pitfalls

19. **Expecting sub-daily scheduling.** Schedule-triggered flows only support Once, Daily, and
    Weekly frequencies — no hourly or custom cron expressions. Fix: For sub-daily execution,
    use Scheduled Apex to invoke an autolaunched flow, or use a record-triggered flow with
    a scheduled path.

20. **Scheduled path not re-evaluating entry conditions.** Scheduled paths re-evaluate entry
    conditions at execution time by default. If the record no longer meets the conditions,
    the path doesn't run — but this requires the "Re-evaluate entry conditions" checkbox to
    be checked. Fix: Always check "When the conditions aren't met, remove the schedule"
    in the scheduled path configuration to prevent stale scheduled interviews.

## Platform Event Pitfalls

21. **Using Publish Immediately instead of Publish After Commit.** Publish Immediately fires
    the event even if the transaction rolls back, causing subscribers to process events for
    operations that never completed. Fix: Use Publish After Commit (the default for most
    contexts) unless you specifically need immediate delivery regardless of transaction outcome.

22. **Expecting platform event flows to have access to the triggering record.** Platform event
    flows receive the event message, not a record. There's no `$Record` variable. Fix: Include
    the record ID in the event payload, then use a Get Records element to fetch the record.

## Deployment Pitfalls

23. **Deploying a flow without its dependencies.** Flows reference Apex classes, custom objects,
    fields, email templates, and other flows (subflows). If any dependency is missing in the
    target org, the deployment fails. Fix: Deploy all dependencies before the flow, or include
    them in the same deployment package.

24. **Forgetting that only one flow version can be active.** Activating a new version
    deactivates the old one. In-progress flow interviews on the old version continue running
    the old version until they complete. Fix: Deploy and activate during low-usage periods.
    Test thoroughly in sandbox before activating in production.

25. **Not using Flow Tests for automated testing.** Flow Tests (Setup → Flow Tests) let you
    create automated tests for record-triggered and autolaunched flows. Without them, you
    rely on manual testing that doesn't scale. Fix: Create Flow Tests that cover the main
    paths and edge cases. They run as part of deployment validation.
