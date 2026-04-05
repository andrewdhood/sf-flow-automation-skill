# Record-Triggered Flow Templates

These templates show minimal but correct Flow metadata XML for record-triggered flows.
Use them as starting points — modify entry conditions, elements, and field mappings
for your specific use case.

## Files

- `Before_Save_Set_Fields.flow-meta.xml` — Before-save flow that sets field values on the triggering record (zero DML cost)
- `After_Save_Create_Related.flow-meta.xml` — After-save flow that creates a related record when conditions are met

## Key Configuration Values

| Flow Type | processType | triggerType | recordTriggerType |
|---|---|---|---|
| Before Save | `AutoLaunchedFlow` | `RecordBeforeSave` | `Create` / `Update` / `CreateAndUpdate` |
| After Save | `AutoLaunchedFlow` | `RecordAfterSave` | `Create` / `Update` / `CreateAndUpdate` |

## Notes

- `apiVersion` should be 66.0+ for current features
- `status` is `Active` or `Draft` — deploy as Draft, then activate
- `triggerOrder` controls execution order when multiple flows exist on the same object
- Before-save flows use Assignment elements to set `$Record.FieldName` — no DML needed
- After-save flows use Create/Update/Delete Records elements — each costs 1 DML statement
