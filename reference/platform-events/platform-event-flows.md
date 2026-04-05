# Platform Event-Triggered Flows

> **When to read this:** When building automation that responds to platform events, when publishing events from flows, when integrating external systems via the event bus, or when deciding between platform events and record-triggered flows for decoupled processing.

## Rules

- When you need a flow to respond to an event published by an external system, Apex, or another flow, always use a platform event-triggered flow because it subscribes to the event bus and fires automatically when messages arrive.
- Never use a platform event-triggered flow when a record-triggered flow would suffice, because platform events add architectural complexity (event definition, publish/subscribe pattern, eventual consistency) that is unnecessary for straightforward record-change automation.
- When publishing platform events from a flow that modifies records in the same transaction, always use the "Publish After Commit" behavior on the event definition because "Publish Immediately" can cause subscribers to receive the event before the triggering transaction's data is committed, leading to stale reads.
- Never assume exactly-once delivery for platform events -- Salesforce uses at-least-once delivery. Always design platform event-triggered flows to be idempotent (safe to process the same event message multiple times).
- When publishing a platform event from a flow, always use a Create Records element with the platform event as the object because platform events are published via record creation syntax, not a dedicated "Publish Event" element.
- Never rely on platform events for synchronous, same-transaction logic because events are asynchronous by nature -- subscribers process events in a separate transaction after the publishing transaction commits (for Publish After Commit) or independent of transaction outcome (for Publish Immediately).
- When subscribing to high-volume events, always add condition filters on the Start element of the platform event-triggered flow to reduce unnecessary interview invocations because every matching event message creates a flow interview.
- When building error handling for platform event flows, always subscribe a monitoring flow to `FlowExecutionErrorEvent` because platform event-triggered flows fail silently by default with no user-facing error.

## How It Works

### Platform Events: Publish/Subscribe Model

Platform events implement a publish/subscribe (pub/sub) messaging pattern on the Salesforce event bus. A **publisher** creates an event message (a record of the platform event custom object), and one or more **subscribers** receive and process that message. Publishers and subscribers are fully decoupled -- the publisher does not know who will consume the event, and subscribers do not know who published it.

Platform events are defined as custom objects in Setup with fields that carry the event payload. They use the `__e` suffix (e.g., `Order_Fulfillment__e`). Unlike standard/custom objects, platform events are not stored in the database as persistent records. They are transient messages that live on the event bus for a retention period.

**Retention:** High-volume platform events are retained on the event bus for **72 hours**. After 72 hours, event messages are no longer available for replay. Standard-volume events are not retained.

### Publish Behavior: Immediate vs After Commit

When defining a platform event, you choose one of two publish behaviors:

**Publish Immediately** (default): The event is placed on the bus as soon as the `EventBus.publish()` call executes (in Apex) or the Create Records element executes (in Flow), regardless of whether the surrounding transaction succeeds or fails. Use this for logging, audit trails, or scenarios where the event must fire even if the transaction rolls back. Each publish call counts against a separate limit of **150 immediate publish calls per transaction** (checked via `Limits.getPublishImmediateDML()`).

**Publish After Commit**: The event is held until the transaction commits successfully. If the transaction rolls back, the event is never published. Use this when subscribers need to read committed data from the publishing transaction (e.g., querying a record that was just created). Each publish call counts as **1 DML statement** against the standard 150 DML limit per transaction.

### Platform Event-Triggered Flow Execution

When a platform event-triggered flow is active, Salesforce subscribes it to the specified event channel. Each time an event message is published, the flow receives the message and creates a flow interview. The flow interview runs in its own transaction, separate from the publishing transaction. The `{!$Record}` variable in the flow contains the event message fields.

Platform event-triggered flows process events **one at a time** by default. If multiple events arrive in rapid succession, the platform queues them and processes them sequentially. The flow resumes from where it left off if it encounters a Pause element.

### Change Data Capture (CDC)

Change Data Capture is a specialized event type that Salesforce publishes automatically when records of enabled objects are created, updated, deleted, or undeleted. CDC events use the `ChangeEvent` suffix (e.g., `AccountChangeEvent`). They carry the changed field values, the operation type, and record IDs.

**Critical limitation:** CDC events cannot directly trigger a platform event-triggered flow or an autolaunched flow. CDC events can only be consumed by **Apex triggers** (on the change event object) or **external subscribers** (via Streaming API / Pub/Sub API). To invoke a flow from a CDC event, you must write an Apex trigger on the change event that calls `Flow.Interview.YourFlowName` and passes event data as input variables. This requires a custom Apex-defined data type because the `ChangeEventHeader` is not natively compatible with flow input variables.

### Replay ID and Event Recovery

Every event message receives a system-assigned **Replay ID** when it is delivered. The Replay ID represents the event's position in the event stream. Subscribers can store the last successfully processed Replay ID and, on reconnection, resume from that point to recover missed events within the 72-hour retention window. Replay IDs are **not guaranteed to be contiguous** -- there may be gaps between consecutive events.

In platform event-triggered flows, Salesforce manages the replay position automatically. If a flow fails mid-processing, the platform retries from the last successful checkpoint. You do not manually manage Replay IDs in flow-based subscriptions.

## When to Use Platform Events vs Record-Triggered Flows

| Scenario | Use Platform Events | Use Record-Triggered Flow |
|---|---|---|
| React to a record change on a single object | No | Yes -- simpler, same-transaction |
| Decouple publisher from subscriber | Yes -- loose coupling is the point | No -- tightly coupled to the object |
| Integrate with external systems | Yes -- external apps subscribe via Pub/Sub API | No -- record-triggered flows are internal only |
| Fire-and-forget logging | Yes -- Publish Immediately survives rollbacks | No -- record-triggered flow rolls back with the transaction |
| Need same-transaction data consistency | No -- events are async | Yes -- before/after-save flows are synchronous |
| Multiple independent subscribers for one event | Yes -- multiple flows/triggers can subscribe | No -- you would need multiple record-triggered flows on the same object |
| React to changes across multiple objects | Yes -- multiple objects can publish the same event type | No -- each record-triggered flow is bound to one object |

## Flow Builder Navigation

### Defining a Platform Event

Setup > Platform Events > New Platform Event
- Label: e.g., "Order Fulfillment Event"
- API Name: auto-generated with `__e` suffix (e.g., `Order_Fulfillment_Event__e`)
- Publish Behavior: Publish After Commit (recommended for most cases) or Publish Immediately
- Add custom fields for the event payload (Text, Number, Checkbox, Date/Time, etc.)

### Creating a Platform Event-Triggered Flow

Setup > Flows > New Flow > Platform Event-Triggered Flow > Create
- Start element: Select the platform event (e.g., `Order_Fulfillment_Event__e`)
- Optionally add conditions to filter which event messages trigger the flow
  - Condition: `{!$Record.Priority__c}` Equals "High"
  - Condition Logic: All Conditions Are Met (AND)
- Build flow logic after the Start element using any available elements

### Publishing a Platform Event from a Flow

Inside any flow (record-triggered, screen, autolaunched, scheduled):
- Add a **Create Records** element
- Object: Select the platform event (e.g., `Order_Fulfillment_Event__e`)
- Set field values for the event payload
- The Create Records element publishes the event -- there is no separate "Publish" element

### Enabling Change Data Capture

Setup > Integrations > Change Data Capture
- Move objects from "Available Entities" to "Selected Entities"
- Click Save
- CDC events will now publish automatically when records of those objects change

## Configuration Examples

### Example 1: Platform Event-Triggered Flow -- Process Incoming Order Events

**Platform Event:** `Order_Event__e`
**Fields:**
- `Order_Id__c` (Text)
- `Customer_Id__c` (Text)
- `Total_Amount__c` (Number)
- `Priority__c` (Text)

**Flow Type:** Platform Event-Triggered Flow
**Start Conditions:** `{!$Record.Priority__c}` Equals "Urgent"

**Flow Logic:**
1. Get Records: Query Account where `External_Id__c` = `{!$Record.Customer_Id__c}`
2. Decision: "Account Found?"
   - If null: Create a Case for manual review
   - If found: Continue
3. Create Records: Create an Order record with fields mapped from the event
4. Create Records: Create a Task assigned to Account Owner for follow-up

### Example 2: Publishing a Platform Event from a Record-Triggered Flow

**Scenario:** When a Case is escalated, publish an event so multiple downstream systems can react independently.

**Flow Type:** Record-Triggered Flow (After Save) on Case
**Entry Conditions:**
- `{!$Record.Priority}` Equals "High"
- When to run: Only when a record is updated to meet the condition requirements

**Flow Logic:**
1. Create Records element:
   - Object: `Case_Escalation_Event__e`
   - Field values:
     - `Case_Id__c` = `{!$Record.Id}`
     - `Case_Number__c` = `{!$Record.CaseNumber}`
     - `Account_Id__c` = `{!$Record.AccountId}`
     - `Priority__c` = `{!$Record.Priority}`
     - `Escalation_Reason__c` = `{!$Record.Reason}`

Multiple subscribers (other flows, Apex triggers, external systems) can independently react to this event.

### Example 3: CDC Event to Flow via Apex Bridge

**Apex trigger on AccountChangeEvent:**
```apex
trigger AccountCDCTrigger on AccountChangeEvent (after insert) {
    for (AccountChangeEvent event : Trigger.new) {
        EventBus.ChangeEventHeader header = event.ChangeEventHeader;

        // only process updates, not creates or deletes
        if (header.getChangeType() == 'UPDATE') {
            Map<String, Object> inputs = new Map<String, Object>();
            inputs.put('recordIds', header.getRecordIds());
            inputs.put('changeType', header.getChangeType());
            inputs.put('changedFields', String.join(header.getChangedFields(), ','));

            Flow.Interview.Account_CDC_Handler flow =
                new Flow.Interview.Account_CDC_Handler(inputs);
            flow.start();
        }
    }
}
```

**Flow:** Autolaunched Flow `Account_CDC_Handler`
**Input Variables:**
- `recordIds` (Text Collection, Available for Input)
- `changeType` (Text, Available for Input)
- `changedFields` (Text, Available for Input)

### Example 4: Error Monitoring Flow

**Flow Type:** Platform Event-Triggered Flow
**Platform Event:** `FlowExecutionErrorEvent` (standard Salesforce event)

**Flow Logic:**
1. Get the error details from `{!$Record}`:
   - `{!$Record.FlowApiName}` -- which flow failed
   - `{!$Record.ElementApiName}` -- which element failed
   - `{!$Record.ErrorMessage}` -- the error message
2. Create Records: Create a custom `Flow_Error_Log__c` record with error details
3. Send Email: Notify the admin team with error context

This pattern catches silent failures in platform event-triggered flows and record-triggered flows.

## Governor Limits and Allocations

| Limit | Value | Notes |
|---|---|---|
| Maximum event messages published per hour | 250,000 (Performance/Unlimited Edition) | Shared across all platform events in the org |
| Maximum event messages published per hour (Enterprise) | 25,000 | Lower editions have lower allocations |
| Event retention period (high-volume) | 72 hours | After this, events are no longer replayable |
| DML statements per transaction (Publish After Commit) | 150 | Each Create Records for an event counts as 1 DML |
| Immediate publish calls per transaction | 150 | Separate from the DML limit; for Publish Immediately events |
| Maximum platform event definitions per org | 200 (high-volume) + 5 (standard-volume) | High-volume is the recommended type |
| SOQL queries per transaction (subscriber flow) | 100 | Standard per-transaction limit |
| DML statements per transaction (subscriber flow) | 150 | Standard per-transaction limit |
| CPU time per transaction (subscriber flow) | 10,000 ms | Standard per-transaction limit |
| Maximum CometD clients (daily delivery) | Varies by edition; typically 50,000-150,000 deliveries/day | CometD delivery limit is shared across all subscribers |

## Common Mistakes

1. **Using Publish Immediately when subscribers need committed data** -- A subscriber receives the event and queries the record, but the publishing transaction has not committed yet, so the query returns stale data or no data. Fix: Set the platform event's publish behavior to "Publish After Commit" for any event where subscribers will query Salesforce data related to the publishing transaction.

2. **Not designing for idempotency** -- Platform events use at-least-once delivery. A subscriber may receive the same event twice (during retries, reconnection, or system recovery). Processing the same event twice creates duplicate records or sends duplicate emails. Fix: Include a unique identifier in the event payload (e.g., a transaction ID or record ID) and check for duplicates before processing. Use an "already processed" flag or a deduplication record.

3. **Using platform events for simple same-object automation** -- A developer publishes a platform event from an Apex trigger on Account, then has a platform event-triggered flow subscribe to it to update the same Account. This adds unnecessary complexity and latency. Fix: Use a record-triggered flow on Account instead. Reserve platform events for cross-system integration, decoupled multi-subscriber scenarios, or fire-and-forget patterns.

4. **Ignoring the 72-hour retention window** -- If an external subscriber goes offline for more than 72 hours, it loses events that were published during the gap. There is no dead-letter queue or automatic retry beyond the retention window. Fix: For critical integrations, implement a reconciliation mechanism (e.g., a nightly batch that compares source and target data) as a safety net alongside event-driven processing.

5. **Not filtering events in the Start element** -- A platform event-triggered flow that processes every event message without conditions wastes interviews on irrelevant events. Fix: Add condition filters on the Start element to restrict which event messages trigger the flow (e.g., only events where `Priority__c` equals "High").

6. **Assuming CDC events can trigger flows directly** -- They cannot. CDC events can only be consumed by Apex triggers or external subscribers. Fix: If you need flow-based processing of CDC events, create an Apex trigger on the change event that invokes an autolaunched flow, passing event data as input variables.

7. **Not monitoring for silent failures** -- Platform event-triggered flows that encounter unhandled errors fail silently. There is no error email to the admin by default. Fix: Create a separate platform event-triggered flow that subscribes to `FlowExecutionErrorEvent` and logs errors or sends notifications.

8. **Publishing too many events in a tight loop** -- A flow or Apex code that publishes thousands of events in a single transaction can hit the 150 DML limit (Publish After Commit) or the 150 immediate publish limit (Publish Immediately). Fix: Batch your publish calls. In Apex, pass a list of events to a single `EventBus.publish()` call. In Flow, use a collection-based Create Records element.

9. **Not understanding the transaction boundary** -- A platform event-triggered flow runs in its own transaction, separate from the publisher. If the subscriber flow fails and rolls back, the publishing transaction is not affected (and vice versa). This is by design, but developers who expect transactional consistency are surprised. Fix: Understand that platform events provide eventual consistency, not transactional consistency. Build compensating logic for failure scenarios.

10. **Confusing platform events with outbound messages** -- Platform events are internal to the Salesforce event bus (though external systems can subscribe via Pub/Sub API). Outbound messages are SOAP-based callbacks to a specific endpoint. Fix: Use platform events for modern event-driven architecture. Use outbound messages only for legacy SOAP-based integrations that expect a specific WSDL contract.

## See Also

- [Record-Triggered Flows](../record-triggered/record-triggered-flows.md) -- for when record-change automation does not need event decoupling
- [Scheduled & Autolaunched Flows](../scheduled-autolaunched/scheduled-and-autolaunched-flows.md) -- for autolaunched flows used as CDC bridge targets
- [Common Patterns](../common-patterns/) -- for error handling patterns and collection processing
