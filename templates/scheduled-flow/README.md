# Scheduled Flow Template

## Files

- `Scheduled_Batch_Update.flow-meta.xml` — Schedule-triggered flow that runs daily, queries stale Opportunities, and updates them

## Key Configuration Values

| Setting | Value |
|---|---|
| `processType` | `AutoLaunchedFlow` |
| `triggerType` | `Scheduled` |
| `frequency` | `Daily` / `Weekly` / `Once` |

## Notes

- Schedule-triggered flows query records via the Start element's filter conditions
- Records are processed in batches of 200
- Each interview (per record) gets the standard governor limits
- The Start element's filter acts like a SOQL WHERE clause — max 50,000 records
- No custom cron expressions — only Daily, Weekly, or Once
- For sub-daily scheduling, use Scheduled Apex to invoke an autolaunched flow
- Time zone is the running user's time zone (or org default)
