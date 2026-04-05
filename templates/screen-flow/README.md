# Screen Flow Template

## Files

- `Screen_Flow_Record_Edit.flow-meta.xml` — Screen flow with input variable (recordId), Get Records, editable screen, Update Records with fault handling

## Key Configuration Values

| Setting | Value |
|---|---|
| `processType` | `Flow` (screen flows use this, not `AutoLaunchedFlow`) |
| `triggerType` | Not applicable (screen flows have no trigger) |
| Input variable `recordId` | `isInput: true` — passed from Lightning page, quick action, or URL |

## Distribution

To use this screen flow:
- **Lightning Record Page:** Add a Flow component, select the flow, pass `{!recordId}`
- **Quick Action:** Create a Flow quick action on Contact, map `recordId` input
- **Experience Cloud:** Embed with `<lightning-flow>` component
- **URL:** `/flow/Edit_Contact_Details?recordId=003XXXXXXXXXXXX`

## Notes

- DML (Update Records) is placed AFTER the screen, not between screens
- Fault connectors route to an error screen for user-friendly error display
- The `recordId` input variable name is a convention — Lightning record pages auto-pass it
