# Flow Metadata XML Quick Reference

> **When to read this:** When generating, reading, or debugging `.flow-meta.xml` files or approval process metadata for deployment.

## Rules

- When generating flow metadata XML, always set `status` to `Draft` — active flows deploy as inactive to the target org and must be activated manually after verifying dependencies.
- Always use `processType` value `AutoLaunchedFlow` for record-triggered, scheduled, platform event-triggered, and plain autolaunched flows. Use `Flow` only for screen flows.
- Always include `apiVersion` at 66.0 or higher for current features. Older versions may lack Transform elements, Custom Error, reactive screens, or Is Blank/Is Empty operators.
- When generating XML, order elements alphabetically by type name — this matches the canonical format produced by `sf project retrieve start` and prevents noisy diffs.

## Flow Type → Metadata Key Mapping

| Flow Type (UI Name) | `processType` | `triggerType` | `recordTriggerType` | `start` has `object`? |
|---|---|---|---|---|
| Record-Triggered Before Save | `AutoLaunchedFlow` | `RecordBeforeSave` | `Create` / `Update` / `CreateAndUpdate` / `Delete` | Yes |
| Record-Triggered After Save | `AutoLaunchedFlow` | `RecordAfterSave` | `Create` / `Update` / `CreateAndUpdate` / `Delete` | Yes |
| Schedule-Triggered | `AutoLaunchedFlow` | `Scheduled` | *(absent)* | Yes |
| Platform Event-Triggered | `AutoLaunchedFlow` | `PlatformEvent` | *(absent)* | Yes (`__e` object) |
| Autolaunched (No Trigger) | `AutoLaunchedFlow` | *(absent)* | *(absent)* | No |
| Screen Flow | `Flow` | *(absent)* | *(absent)* | No |
| Flow Orchestration | `OrchestrationFlow` | *(absent)* | *(absent)* | No |

## XML Element → Flow Builder Element Mapping

| XML Element | Flow Builder Name | Category |
|---|---|---|
| `<recordLookups>` | Get Records | Data |
| `<recordCreates>` | Create Records | Data |
| `<recordUpdates>` | Update Records | Data |
| `<recordDeletes>` | Delete Records | Data |
| `<assignments>` | Assignment | Logic |
| `<decisions>` | Decision | Logic |
| `<loops>` | Loop | Logic |
| `<collectionProcessors>` | Collection Sort / Filter / Transform | Logic |
| `<screens>` | Screen | Interaction |
| `<actionCalls>` | Action (Apex, Email, etc.) | Interaction |
| `<subflows>` | Subflow | Interaction |
| `<waits>` | Pause | Interaction |
| `<customErrors>` | Custom Error | Interaction |

## Resource XML Elements

| XML Element | Resource Type |
|---|---|
| `<variables>` | Variable (with `isInput`/`isOutput` flags for flow interface) |
| `<constants>` | Constant |
| `<formulas>` | Formula |
| `<textTemplates>` | Text Template |
| `<choices>` | Choice |
| `<dynamicChoiceSets>` | Record Choice Set / Picklist Choice Set |
| `<stages>` | Stage |

## Run Mode

The `<runInMode>` element controls the flow's security context:

| Value | Meaning |
|---|---|
| `DefaultMode` | Default for the flow type (User Context for screen flows, System Without Sharing for record-triggered) |
| `SystemModeWithSharing` | System context, respects sharing rules but bypasses CRUD/FLS |
| `SystemModeWithoutSharing` | System context, bypasses all sharing, CRUD, and FLS |

## Start Element Patterns

### Record-Triggered (Before or After Save)
```xml
<start>
    <locationX>50</locationX>
    <locationY>0</locationY>
    <connector>
        <targetReference>first_element</targetReference>
    </connector>
    <filterLogic>and</filterLogic>
    <filters>
        <field>Status</field>
        <operator>EqualTo</operator>
        <value>
            <stringValue>Active</stringValue>
        </value>
    </filters>
    <object>Account</object>
    <recordTriggerType>CreateAndUpdate</recordTriggerType>
    <triggerType>RecordAfterSave</triggerType>
</start>
```

### Schedule-Triggered
```xml
<start>
    <locationX>50</locationX>
    <locationY>0</locationY>
    <connector>
        <targetReference>first_element</targetReference>
    </connector>
    <object>Opportunity</object>
    <schedule>
        <frequency>Daily</frequency>
        <startDate>2026-04-05</startDate>
        <startTime>06:00:00.000Z</startTime>
    </schedule>
    <triggerType>Scheduled</triggerType>
</start>
```

### Platform Event-Triggered
```xml
<start>
    <locationX>50</locationX>
    <locationY>0</locationY>
    <connector>
        <targetReference>first_element</targetReference>
    </connector>
    <object>My_Event__e</object>
    <triggerType>PlatformEvent</triggerType>
</start>
```

### Screen Flow / Autolaunched (No Trigger)
```xml
<start>
    <locationX>50</locationX>
    <locationY>0</locationY>
    <connector>
        <targetReference>first_element</targetReference>
    </connector>
</start>
```

## Approval Process Metadata

| Setting | Value |
|---|---|
| File suffix | `.approvalProcess-meta.xml` |
| Metadata type | `ApprovalProcess` |
| Package.xml member format | `ObjectApiName.ProcessApiName` |

Key elements: `<active>`, `<entryCriteria>`, `<approvalStep>`, `<assignedApprover>`, `<initialSubmissionActions>`, `<finalApprovalActions>`, `<finalRejectionActions>`, `<recallActions>`, `<emailTemplate>`, `<recordEditability>`.

See `templates/approval-process/` for a complete example.

## Common Mistakes

1. **Setting `status` to `Active` in deployed metadata.** Active flows deploy as inactive anyway — the API ignores the Active status on deploy. Fix: Always deploy as `Draft` and activate via Setup UI or a post-deploy script.

2. **Using `processType: Flow` for a record-triggered flow.** `Flow` means screen flow. Record-triggered flows use `AutoLaunchedFlow` regardless of whether they're before-save, after-save, or async. Fix: Use `AutoLaunchedFlow` for all non-screen flows.

3. **Omitting `triggerType` on a record-triggered flow.** Without it, the flow deploys as a plain autolaunched flow with no trigger. Fix: Always include `<triggerType>RecordBeforeSave</triggerType>` or `RecordAfterSave` in the `<start>` element.

4. **XML elements in wrong order.** The Metadata API expects elements in alphabetical order by type name. Out-of-order elements may deploy but create noisy diffs on retrieve. Fix: Order elements alphabetically: `actionCalls`, `apiVersion`, `assignments`, `constants`, `customErrors`, `decisions`... etc.

5. **Missing `<environments>Default</environments>`.** Some API versions require this element. Fix: Always include it.

## See Also

- [Flow Elements & Resources](./elements-and-resources.md)
- [Flow Deployment & Versioning](../common-patterns/flow-deployment.md)
- [Record-Triggered Flows](../record-triggered/record-triggered-flows.md)
