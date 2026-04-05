# Approval Process Template

## Files

- `High_Value_Opportunity_Approval.approvalProcess-meta.xml` — Single-step manager approval for high-value Opportunities

## Key Configuration

| Setting | Value |
|---|---|
| File suffix | `.approvalProcess-meta.xml` |
| Metadata type (package.xml) | `ApprovalProcess` |
| Member format | `ObjectApiName.ProcessApiName` (e.g., `Opportunity.High_Value_Opportunity_Approval`) |

## Notes

- Deploy as `inactive` — activate manually in the target org after verifying dependencies
- Email templates referenced in `emailTemplate` must be deployed BEFORE the approval process
- Field Updates referenced in actions must also be deployed first
- The `entryCriteria` formula uses standard formula syntax (same as formula fields)
- `allowDelegate` enables delegated approvers configured on user records
- `recordEditability`: `AdminOnly` or `AdminOrCurrentApprover`
- Approver `type` options: `user`, `queue`, `relatedUserField`, `userHierarchyField`

## Schema caveat

This template is synthesized from the Metadata API WSDL schema and documentation.
Always retrieve an existing approval process from your org to validate the exact
format before building from scratch: `sf project retrieve start --metadata ApprovalProcess`
