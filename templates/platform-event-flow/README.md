# Platform Event-Triggered Flow Template

## Files

- `Platform_Event_Triggered.flow-meta.xml` — Listens for a custom platform event, fetches the related record, creates a Task

## Key Configuration Values

| Setting | Value |
|---|---|
| `processType` | `AutoLaunchedFlow` |
| `triggerType` | `PlatformEvent` |
| `object` | The platform event API name (ends in `__e`) |

## Notes

- Platform event flows receive the event message — there is NO `$Record` variable for the underlying record
- Include the record ID in the event payload, then use Get Records to fetch the actual record
- Events fire AFTER the publishing transaction commits (Publish After Commit, the default)
- Platform event flows run in system context without sharing
- Always add fault handlers — platform event flow errors are silent by default
- Monitor errors by subscribing to the `FlowExecutionErrorEvent` standard platform event
