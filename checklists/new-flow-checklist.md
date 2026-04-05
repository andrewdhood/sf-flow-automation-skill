# New Flow — Design & Deployment Checklist

> Use this checklist when building a new flow from scratch. Work top-to-bottom;
> order matters for some steps.

## 1. Requirements Analysis

- [ ] **Identify the trigger:** What starts this automation? (Record change, user action, schedule, event, manual invocation)
- [ ] **Identify the flow type:** Record-Triggered, Screen, Schedule-Triggered, Autolaunched, Platform Event-Triggered, or Orchestrator
- [ ] **If record-triggered, choose the run mode:**
  - [ ] Before-save — only modifying the triggering record (zero DML cost)
  - [ ] After-save — creating/updating related records, sending emails, calling Apex
  - [ ] Run asynchronously — callouts, heavy processing, eventual consistency OK
- [ ] **Identify the objects involved:** Triggering object + any related objects to query or modify
- [ ] **Identify the user context:** Does this need to run as the current user (sharing enforced) or system context (bypass sharing)?
- [ ] **Identify bulk scenarios:** Will this be triggered by data loads, imports, or batch operations? (200 records per batch)

## 2. Design

- [ ] **Map out the flow logic** before building in Flow Builder:
  - Entry conditions (when should the flow run?)
  - Decision points (what branching logic is needed?)
  - Data operations (what records to query, create, update, delete?)
  - Actions (emails, Apex calls, subflows, platform events?)
  - Error handling (what happens when something fails?)
- [ ] **Check governor limits:** Count the expected SOQL queries and DML statements per interview
  - Each Get Records = 1 SOQL (limit: 100)
  - Each Create/Update/Delete Records = 1 DML (limit: 150)
  - Multiply by batch size for record-triggered flows
- [ ] **Ensure no DML or SOQL inside loops** — use collection variables instead
- [ ] **Plan entry conditions carefully:**
  - Use `$Record__Prior` checks to prevent unnecessary re-firing
  - Consider recursive trigger scenarios
  - Check for conflicts with existing flows on the same object (Flow Trigger Explorer)
- [ ] **Plan error handling:**
  - Add fault connectors on all DML and callout elements
  - Decide on Custom Error (record-triggered) vs screen error display (screen flows)

## 3. Build

- [ ] **Name the flow clearly:** `[Object]_[Trigger]_[Purpose]` (e.g., `Account_AfterSave_UpdateRelatedContacts`)
- [ ] **Set entry conditions** with appropriate field change detection
- [ ] **Add descriptive labels** on all elements (not "Decision 1" — describe what it decides)
- [ ] **Use meaningful variable names:** `colAccountsToUpdate` not `var1`
- [ ] **Build the happy path first,** then add branching and error handling
- [ ] **Add fault connectors** on all Get Records, Create/Update/Delete Records, and Action elements
- [ ] **Move DML outside loops:** Accumulate into collection variables, then one DML element after the loop
- [ ] **Add the description field** on the flow itself explaining its purpose and trigger conditions

## 4. Test in Sandbox

- [ ] **Test single-record scenarios:** Create/update one record manually and verify behavior
- [ ] **Test bulk scenarios:** Use Data Loader to create/update 200+ records and verify:
  - No governor limit errors
  - All records processed correctly
  - No unintended recursion
- [ ] **Test edge cases:**
  - Null field values
  - Records that don't meet entry conditions (should NOT trigger)
  - Records that meet entry conditions but hit a Decision "Default Outcome"
  - Error scenarios (e.g., required field missing on related record)
- [ ] **Test as different users:** Admin, standard user, guest user (if applicable)
- [ ] **Check debug logs:** Setup → Debug Logs → Verify no unexpected errors or excessive SOQL/DML
- [ ] **Create Flow Tests** (Setup → Flow Tests) for automated regression testing

## 5. Review

- [ ] **Check for existing automations** on the same object:
  - Other flows (Flow Trigger Explorer)
  - Apex triggers
  - Validation rules (especially for before-save flows)
  - Workflow rules (legacy)
- [ ] **Review governor limit consumption:**
  - Total SOQL queries per transaction (including other automations)
  - Total DML statements per transaction
- [ ] **Review security:**
  - Is the run context (user vs system) appropriate?
  - Are the right profiles/permission sets granted "Run Flows"?
  - No sensitive data exposed in screen flow labels or error messages
- [ ] **Peer review** the flow logic in Flow Builder (share the sandbox link)

## 6. Deploy to Production

- [ ] **Deploy all dependencies first:** Custom objects, fields, Apex classes, email templates, subflows
- [ ] **Deploy the flow** via change set, `sf project deploy start`, or unlocked package
- [ ] **Activate the flow** in production (Setup → Flows → [Flow Name] → Activate)
- [ ] **Verify in production:**
  - Test with a single record
  - Check debug logs for errors
  - Monitor for 24-48 hours
- [ ] **Communicate the change** to affected users/admins
- [ ] **Document the flow** in your team's automation inventory

## 7. Post-Deployment

- [ ] **Monitor error emails:** Flow failures send email notifications to the flow creator and last modifier
- [ ] **Check Paused and Failed Interviews:** Setup → Paused and Failed Flow Interviews
- [ ] **Review Flow Tests** pass in production
- [ ] **Set up monitoring** for scheduled flows: verify they run on expected cadence
