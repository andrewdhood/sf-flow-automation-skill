# Flow Deployment & Versioning

> **When to read this:** When deploying flows between orgs (sandbox to production, sandbox to sandbox), managing flow versions, setting up CI/CD pipelines for flows, or troubleshooting deployment failures involving flows.

## Rules

- When deploying flows to production, always expect them to arrive as INACTIVE regardless of their status in the source org -- you must manually activate them in the target org (or enable the "Deploy processes and flows as active" setting in Setup > Process Automation Settings, which only appears in production orgs).
- Never assume flow version numbers match across orgs -- deploying v5 from a sandbox into a production org that has v2 creates v3 in production, not v5. Version numbers are org-specific and increment independently.
- Never include `FlowDefinition` metadata in deployment packages when using API v44.0 or later -- FlowDefinition is semi-deprecated since Winter '19. Use the `status` field on the Flow metadata type itself to control active/inactive state.
- When a flow has an unsaved draft version newer than the active version in the source org, always delete or save the draft before retrieving -- the Metadata API (v44+) retrieves only the latest version, and if that latest version is an incomplete draft, you will deploy broken metadata.
- Always deploy flow dependencies (custom objects, custom fields, Apex classes, custom labels, custom metadata types, email templates, subflows) BEFORE deploying the flow itself -- missing dependencies cause deployment failures.
- Never delete a flow version that has paused or waiting flow interviews -- Salesforce blocks deletion. Delete the interviews first (Setup > Paused and Failed Flow Interviews, or query the FlowInterview object via SOQL).
- When activating a new flow version, always remember that in-progress interviews on the old version continue running on the old version until they complete -- they do NOT switch to the new version mid-execution.
- Always deploy FlowTest metadata separately from Flow metadata -- FlowTest is a distinct metadata type and must be explicitly included in your package.xml or change set.
- When using change sets, always manually verify all flow dependencies are included because the Component Dependencies page does not display all components referenced by flow elements -- some must be added manually.
- Never deploy flows with hardcoded record IDs -- IDs are org-specific and will fail in the target org. Use Custom Metadata Types, Custom Labels, or Custom Settings for org-specific values.

## How It Works

### Flow Metadata Structure

Flows are stored as `.flow-meta.xml` files in your SFDX project at:

```
force-app/main/default/flows/
    My_Record_Triggered_Flow.flow-meta.xml
    My_Screen_Flow.flow-meta.xml
    My_Autolaunched_Flow.flow-meta.xml
```

Each `.flow-meta.xml` file contains the complete flow definition: elements, connectors, variables, start conditions, and a `status` field that controls activation:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Flow xmlns="http://soap.sforce.com/2006/04/metadata">
    <apiVersion>62.0</apiVersion>
    <status>Active</status>
    <!-- ... flow elements ... -->
</Flow>
```

Valid `status` values:
- `Active` -- the flow is live and executing
- `Draft` -- the flow is saved but not executing
- `Obsolete` -- the flow is deactivated (legacy status, rarely used in new flows)
- `InvalidDraft` -- the flow has validation errors and cannot be activated

### Version Numbering Across Orgs

Flow versions are **org-local counters**, not global identifiers. Here is what happens in practice:

| Action | Source Org | Target Org |
|--------|-----------|------------|
| Initial deploy of MyFlow | v1 (Active) | Creates v1 (Inactive) |
| Edit and activate in target | v1 (Active) | v1 (Active), v2 (Active, v1 now Inactive) |
| Deploy updated MyFlow from source | v1 (Active) | Creates v3 (Inactive) -- NOT v1 |
| Edit in source, now v2 | v2 (Active) | Still at v3 from last deploy |

The version number in the target org increments from whatever the current highest version is, regardless of the source org's version number. There is no mechanism to synchronize version numbers across orgs.

### The Metadata API v44 Change (Winter '19)

Before API v44, flows were versioned by filename (e.g., `My_Flow-2.flow`) and `FlowDefinition` metadata controlled which version was active. Starting with API v44:

- Filenames no longer contain version numbers
- The `status` field on the Flow metadata controls activation
- The API retrieves only the latest version (active or draft), not all versions
- `FlowDefinition` is no longer needed and should not be used

**If you include FlowDefinition in a v44+ deployment package**, you may get: `"Invalid version number <x>"` -- remove the FlowDefinition file from your package.

### The Draft Version Gotcha

The Metadata API always returns the **latest** version of a flow, regardless of its status. If someone opened a flow in Flow Builder and saved an incomplete draft (creating a version newer than the active one), the API retrieval pulls that draft -- not the active version.

**Scenario:**
1. Production has My_Flow v3 (Active)
2. An admin opens My_Flow in Flow Builder, makes edits, and clicks Save (not Activate) -- this creates v4 (Draft)
3. You run `sf project retrieve start -m Flow:My_Flow` -- you get v4 (the draft), not v3 (the active version)
4. You deploy that draft to another org -- it deploys broken/incomplete logic

**Prevention:**
- Establish a policy that draft versions must be cleaned up (activated or deleted) before any retrieval
- Before deploying, verify the `status` field in the retrieved `.flow-meta.xml` is `Active`, not `Draft`
- Use Gearset, Copado, or similar tools that can detect and warn about draft versions

### Deploying Active Flows to Production

By default, flows deploy as inactive to production. To deploy as active:

1. **Enable the setting:** Setup > Process Automation Settings > check **"Deploy processes and flows as active"**
2. **Set test coverage:** In the same screen, set the **"Flow Test Coverage Percentage"** field (default is 0%). If set above 0%, deployment fails unless enough active record-triggered flows have passing Flow Tests.
3. **Set status in metadata:** Ensure the `.flow-meta.xml` has `<status>Active</status>`

This setting is only available in production orgs. In sandboxes, scratch orgs, and Developer Edition orgs, flows can always be deployed as active regardless of this setting.

### In-Progress Interviews and Version Activation

When you activate a new version of a flow:
- The previously active version is automatically deactivated
- Any **new** invocations use the new version
- Any **in-progress interviews** (paused screen flows, waiting scheduled paths) continue executing on the old version they started with
- Paused interviews on the old version will resume on the old version -- they do not migrate

This means you cannot immediately "fix" a broken flow for users who are mid-interview. They must complete or abandon their current interview and start a new one to get the fixed version.

### Deleting Flow Versions

You cannot delete a flow version if:
- It is the currently active version (deactivate it first)
- It has paused or waiting flow interviews (delete the interviews first)
- It is the only version of the flow (delete the entire flow instead)

To delete paused interviews:
- **UI:** Setup > Paused and Failed Flow Interviews > select and delete
- **SOQL + Data Loader:**
  ```sql
  SELECT Id, InterviewLabel, InterviewStatus, CreatedDate
  FROM FlowInterview
  WHERE FlowDeveloperName = 'My_Flow'
  AND InterviewStatus IN ('Paused', 'Waiting')
  ```
  Export the IDs and delete via Data Loader.
- **Automation:** Build a scheduled flow or Apex batch job to periodically clean up stale interviews.

There is a 50,000 limit on paused flow interviews per org. Monitor this if you use Pause elements or scheduled paths heavily.

## Configuration Examples / Commands

### Retrieve a Specific Flow

```bash
sf project retrieve start -m Flow:My_Record_Triggered_Flow -o myOrg
```

### Retrieve All Flows

```bash
sf project retrieve start -m Flow -o myOrg
```

### Deploy a Specific Flow (Validation Only)

```bash
sf project deploy start -m Flow:My_Record_Triggered_Flow -o production --dry-run
```

### Deploy a Specific Flow (Actual Deployment)

```bash
sf project deploy start -m Flow:My_Record_Triggered_Flow -o production
```

### Deploy Flows with Test Execution

```bash
sf project deploy start -m Flow:My_Record_Triggered_Flow -o production --test-level RunLocalTests
```

### Deploy Using package.xml

Create a `manifest/package.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>My_Record_Triggered_Flow</members>
        <members>My_Screen_Flow</members>
        <name>Flow</name>
    </types>
    <types>
        <members>My_Record_Triggered_Flow_Test1</members>
        <members>My_Record_Triggered_Flow_Test2</members>
        <name>FlowTest</name>
    </types>
    <version>62.0</version>
</Package>
```

```bash
sf project deploy start --manifest manifest/package.xml -o production
```

### Deploy with Flow Dependencies

Order your deployment to ensure dependencies land first. Use a multi-step pipeline or a comprehensive `package.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>MyObject__c</members>
        <name>CustomObject</name>
    </types>
    <types>
        <members>MyObject__c.My_Field__c</members>
        <name>CustomField</name>
    </types>
    <types>
        <members>MyApexAction</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>My_Subflow</members>
        <members>My_Record_Triggered_Flow</members>
        <name>Flow</name>
    </types>
    <version>62.0</version>
</Package>
```

### Check Flow Status After Deployment

```bash
sf data query -q "SELECT DeveloperName, ActiveVersionId, LatestVersionId FROM FlowDefinitionView WHERE DeveloperName = 'My_Record_Triggered_Flow'" -o production
```

If `ActiveVersionId` is null, the flow deployed but is not active. If `ActiveVersionId` differs from `LatestVersionId`, there is a newer inactive/draft version.

### Pre-Deployment Scanning with Salesforce Code Analyzer

Install and run the Flow Scanner engine (included in Salesforce Code Analyzer):

```bash
# install Code Analyzer plugin
sf plugins install @salesforce/sfdx-scanner

# scan specific flows
sf code-analyzer run --rule-selector flow --workspace force-app/main/default/flows/

# scan all flows with output to file
sf code-analyzer run --rule-selector flow --workspace force-app/main/default/flows/ --output-file flow-scan-results.html
```

### Pre-Deployment Scanning with Lightning Flow Scanner (Community Plugin)

```bash
# install the plugin
sf plugins install lightning-flow-scanner

# scan all flows in the project
sf flow:scan

# scan specific flows
sf flow:scan -p "force-app/main/default/flows/My_Flow.flow-meta.xml"
```

Lightning Flow Scanner checks for 20+ issues including:
- DML statements inside loops (governor limit risk)
- Hardcoded record IDs (non-portable)
- Missing fault paths (unhandled errors)
- Get Records without null checks
- Duplicate DML operations
- Unconnected elements (dead code)
- Unsafe running context (missing sharing considerations)

## CI/CD Pipeline Pattern

The recommended deployment sequence for flows in a CI/CD pipeline:

```
1. VALIDATE
   sf project deploy start --manifest package.xml -o production --dry-run --test-level RunLocalTests

2. SCAN
   sf code-analyzer run --rule-selector flow --workspace force-app/main/default/flows/
   sf flow:scan  (if Lightning Flow Scanner is installed)

3. DEPLOY (as inactive)
   sf project deploy start --manifest package.xml -o production

4. VERIFY
   sf data query -q "SELECT DeveloperName, LatestVersionId, ActiveVersionId FROM FlowDefinitionView WHERE DeveloperName IN ('Flow1','Flow2')" -o production

5. ACTIVATE (manual step or automated with Apex)
   - Manual: Setup > Flows > open flow > Activate
   - Automated: Use Tooling API or Metadata API with status=Active
```

**Why separate deploy and activate:**
- Deploying inactive lets you verify the flow arrived intact before it starts processing records
- If activation fails (missing dependencies, test coverage below threshold), the deployment itself isn't rolled back
- You can coordinate activation timing with business stakeholders (e.g., activate during low-traffic hours)

## Change Set Deployment

When using change sets instead of CLI/Metadata API:

1. **Add the Flow:** In the change set, add the Flow component. You can only include one version per change set.
2. **Add ALL dependencies manually:** Custom objects, custom fields, Apex classes, Apex triggers, custom labels, custom metadata types, email templates, permission sets, record types, subflows. The change set dependency checker does NOT catch all flow references.
3. **Add FlowTest components separately** if you want tests to deploy with the flow.
4. **Upload and validate** in the target org before deploying.
5. **Activate after deployment:** Change sets deploy flows as inactive by default. Navigate to Setup > Flows in the target org and manually activate.

## Common Mistakes

1. **Deploying without checking for draft versions in the source org.** The Metadata API retrieves the latest version regardless of status. If someone saved an incomplete draft, you deploy that draft instead of the active version. Always verify `<status>Active</status>` in retrieved metadata before deploying.

2. **Including FlowDefinition metadata in v44+ deployments.** This causes "Invalid version number" validation errors. Remove all `FlowDefinition` entries from your `package.xml` and delete any `.flowDefinition-meta.xml` files from your project. The `status` field on the Flow itself controls activation.

3. **Expecting version numbers to match across orgs.** Developers often say "deploy v5 to production" but production creates its own version number. Do not reference version numbers in deployment documentation or scripts -- reference the flow's API name and status instead.

4. **Forgetting to deploy flow dependencies.** The most common deployment failure is a missing custom field, Apex class, or subflow in the target org. Build a dependency checklist for each flow: list every object, field, Apex action, subflow, custom label, and custom metadata type the flow references.

5. **Trying to delete a flow that has paused interviews.** Salesforce blocks deletion. Query FlowInterview to find and delete paused interviews first. In production orgs, communicate with users before deleting their paused interviews.

6. **Deploying active flows during business hours without warning.** Record-triggered flows start executing immediately on activation. If the flow has a bug, every record save on that object hits the bug. Deploy as inactive, verify, and coordinate activation timing.

7. **Not setting up Flow Test coverage before enabling "Deploy as active."** If you enable "Deploy processes and flows as active" and set a test coverage percentage above 0%, deployments fail if you haven't created Flow Tests. Either set the coverage to 0% initially or create tests for all active record-triggered flows first.

8. **Using the Metadata API to deactivate flows.** You cannot deactivate a flow by deploying it with `<status>Draft</status>` or `<status>Obsolete</status>` via the Metadata API. Deactivation must be done manually in Setup or via the Tooling API. Plan for this in your CI/CD pipeline -- the "activate" step can be automated, but "deactivate old version" cannot be done via standard metadata deployment.

9. **Ignoring the 50-version limit per flow.** Salesforce allows up to 50 versions of a single flow. Frequent deployments without cleanup can hit this limit. Periodically delete old inactive versions that have no paused interviews.

10. **Not scanning flows before deployment.** Deploying a flow with DML in a loop, hardcoded IDs, or missing fault paths passes validation but fails at runtime. Use Salesforce Code Analyzer or Lightning Flow Scanner in your CI/CD pipeline to catch these issues before they reach production.

## See Also

- [Governor Limits & Bulkification in Flow](governor-limits-and-bulkification.md) -- understanding why DML-in-loop flows fail at scale
- [Flow Testing Framework](flow-testing.md) -- creating Flow Tests for deployment validation
- [Order of Execution](order-of-execution.md) -- understanding what happens when an activated flow starts firing
- Salesforce Help: [Deploy Processes and Flows as Active](https://help.salesforce.com/s/articleView?id=platform.flow_distribute_deploy_active.htm&language=en_US&type=5)
- Salesforce Help: [Change Set Considerations for Flows](https://help.salesforce.com/s/articleView?id=platform.flow_considerations_change_sets.htm&language=en_US&type=5)
- Gearset: [How Flows and Flow Definitions Changed with Metadata API v44](https://gearset.com/blog/flows-and-flow-definitions/)
- Salesforce Developers: [Flow Metadata API Reference](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_visual_workflow.htm)
- GitHub: [Lightning Flow Scanner](https://github.com/Flow-Scanner/lightning-flow-scanner) -- open-source flow scanning tool
