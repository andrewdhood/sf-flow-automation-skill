# Flow Security Model

> **When to read this:** When choosing a run context for any flow, granting flow access to users or guest profiles, calling subflows or invocable Apex from a flow, or troubleshooting "insufficient privileges" errors and unexpected data visibility.

## Rules

- Always choose the most restrictive run context that still allows your flow to function. Default to User Context for screen flows and only escalate to System Context With Sharing or System Context Without Sharing when users genuinely need access to data beyond their own permissions.
- Never set a screen flow to System Context Without Sharing when that flow is accessible by guest users or community/portal users, because this gives unauthenticated or low-privilege users unrestricted access to every record in the org.
- When a screen flow needs to perform one privileged operation (e.g., creating a Case owned by a queue the user can't see), always isolate that operation in an autolaunched subflow running in System Context, rather than escalating the entire parent screen flow.
- Always remember that record-triggered flows, scheduled-triggered flows, and platform-event-triggered flows run in System Context Without Sharing by default -- they bypass CRUD, FLS, sharing rules, and profile object permissions entirely.
- Never assume invocable Apex inherits the flow's run context. Apex classes execute according to their own class-level sharing declaration (`with sharing`, `without sharing`, or `inherited sharing`), not the flow's context setting.
- Always check that users have the "Run Flows" permission (via profile or permission set) before expecting them to execute screen flows or autolaunched flows launched from buttons/links.
- When using the "Override default behavior" setting on a flow, always re-verify the profile/permission-set assignments after creating a new flow version, because a known issue can reset this setting when a new version is saved.
- Never trust that a screen flow running in System Context protects all data operations on the screen -- Lookup, Address, Dependent Picklist, File Upload, and Record Field (Dynamic Forms) screen components always query in the running user's context regardless of the flow's run context setting.
- Always run Salesforce Code Analyzer with the Flow Scanner engine (`--rule-selector flow`) against your flow metadata before deploying to production, especially for flows running in System Context Without Sharing.
- After the "Restrict User Access to Run Flows" enforcement (rolled out September-October 2024), always confirm that every user who needs to run a flow has the "Run Flows" permission explicitly assigned through a profile or permission set -- the old implicit access no longer works.

## How It Works

### The Three Run Contexts

Every flow in Salesforce executes in one of three run contexts, which determines what data the flow can see and modify:

**User Context** enforces the running user's full security model: CRUD (object-level create/read/update/delete), FLS (field-level security), sharing rules (org-wide defaults, role hierarchy, sharing rules, manual shares, teams, territories), and profile object permissions. If the running user cannot see a field, the flow cannot read or write that field. If the running user cannot access a record due to sharing, the flow cannot query or modify it. This is the most restrictive and most secure context.

**System Context With Sharing** bypasses CRUD and FLS -- the flow can read and write any object and any field regardless of the running user's profile permissions. However, it still enforces record-level sharing: org-wide defaults, role hierarchies, sharing rules, manual sharing, teams, and territories. Use this when users need to interact with objects or fields their profile doesn't grant access to, but you still want to restrict which specific records they can see based on the sharing model.

**System Context Without Sharing** bypasses everything: CRUD, FLS, sharing rules, and all record-level access controls. The flow has unrestricted access to every record and every field in the org. This is the most dangerous context and should be used only when absolutely necessary (e.g., a record-triggered flow that must update records owned by other users across sharing boundaries).

### Default Run Context by Flow Type

| Flow Type | Default Run Context | Can Be Changed? |
|-----------|-------------------|-----------------|
| Screen Flow | User Context | Yes -- can be set to System Context With Sharing (but NOT Without Sharing for top-level screen flows) |
| Record-Triggered Flow (before-save) | System Context Without Sharing | No |
| Record-Triggered Flow (after-save) | System Context Without Sharing | No |
| Autolaunched Flow (no trigger) | Inherits from caller context by default | Yes -- can be explicitly set to User, System With Sharing, or System Without Sharing |
| Schedule-Triggered Flow | System Context Without Sharing | No |
| Platform Event-Triggered Flow | System Context Without Sharing | No |
| Autolaunched Flow called from Apex | System Context Without Sharing (always, regardless of flow setting) | No -- Apex overrides the flow's context setting |

Important nuance for autolaunched flows: when called from Apex, the flow always runs in System Context Without Sharing, even if the flow is configured for User Context. However, a Winter '25 versioned update changed this so that when an Apex class declared with `with sharing` launches an autolaunched flow in the default context, the flow now respects sharing rules.

### What Each Context Bypasses

| Security Layer | User Context | System With Sharing | System Without Sharing |
|---------------|-------------|-------------------|----------------------|
| Object CRUD permissions | Enforced | Bypassed | Bypassed |
| Field-Level Security (FLS) | Enforced | Bypassed | Bypassed |
| Record sharing (OWD, role hierarchy, sharing rules) | Enforced | Enforced | Bypassed |
| Profile object permissions | Enforced | Bypassed | Bypassed |

### How to Change the Run Context

For flow types that support changing the run context:

1. Open the flow in Flow Builder.
2. Click the gear icon (Flow Properties) in the upper left.
3. Click **Show Advanced**.
4. Under **How to Run the Flow**, select the desired context: User Context, System Context With Sharing, or System Context Without Sharing.
5. Save and activate.

For screen flows specifically, you can only select User Context or System Context With Sharing. You cannot set a top-level screen flow to run Without Sharing -- you must use a subflow pattern for that.

## Configuration Examples

### Example 1: Screen Flow with Isolated Privilege Escalation

**Scenario:** A customer-facing screen flow collects case details. The flow needs to assign the Case to a queue that the portal user cannot see.

**Architecture:**
- Parent screen flow: **User Context** (default). Collects input, validates data.
- Child autolaunched subflow: **System Context Without Sharing**. Receives the Case fields as input variables, creates the Case, assigns it to the queue, returns the Case Id.

This pattern ensures the portal user's screen interactions respect their permissions, while only the Case creation step has elevated access.

### Example 2: Override Default Behavior to Restrict Access

**Scenario:** A sensitive screen flow should only be runnable by the HR team.

1. Open the flow, go to **Flow Detail** page (not Flow Builder).
2. Scroll to **Flow Access**.
3. Check **Override default behavior and restrict access to enabled profiles or permission sets**.
4. Move only the HR-related profiles (e.g., "HR Manager", "HR Specialist") to the **Enabled Profiles** panel.
5. Save.

Now, even users with the "Run Flows" permission cannot execute this flow unless their profile is explicitly enabled.

**Known issue:** When you create a new version of a flow that has this override enabled, the setting may be silently reset to unchecked. Always re-verify after activating a new version.

### Example 3: Guest User Flow Security

**Scenario:** A public-facing Experience Cloud site has a "Contact Us" screen flow.

- Set the screen flow to **User Context** (the default).
- For operations that require elevated access (e.g., creating a Case record when the guest user profile lacks Create permission on Case), use an autolaunched subflow in **System Context Without Sharing**.
- In the subflow, hardcode or tightly constrain all filter criteria -- never pass user-supplied values directly into SOQL filters in a system-context flow without validation.
- Use the "Override default behavior" setting to explicitly enable only the site's guest user profile.

### Example 4: Checking Flow Scanner Results

Run Salesforce Code Analyzer against your flow metadata:

```bash
sf scanner run --rule-selector flow --target force-app/main/default/flows/
```

Key rules the scanner checks:

| Rule | Severity | What It Detects |
|------|----------|----------------|
| CRUD in System Context Without Sharing | High (2) | User-controlled data in CRUD operations within System Without Sharing flows -- privilege escalation risk |
| CRUD in System Context With Sharing | Low (4) | User-controlled data in CRUD operations within System With Sharing flows |
| Database Operations in Loops | High (2) | DML inside loops -- governor limit risk |
| Missing Fault Handlers | High (2) | CRUD elements without fault paths |
| Circular Subflow References | Critical (1) | Flows that call subflows creating circular dependencies |

## Common Mistakes

1. **Setting an entire screen flow to System Context Without Sharing instead of isolating privileged operations in a subflow.** This gives every user who can run the flow unrestricted access to all org data. Instead, keep the parent screen flow in User Context and move only the specific DML operations that need elevation into a tightly scoped autolaunched subflow.

2. **Assuming record-triggered flows respect the triggering user's permissions.** Record-triggered flows always run in System Context Without Sharing. If your before-save flow sets a field value based on a Get Records query, that query returns all matching records regardless of the triggering user's sharing access. Validate data defensively.

3. **Assuming invocable Apex inherits the flow's run context.** If your flow runs in User Context but calls an Apex class declared `without sharing`, that Apex code runs without sharing regardless. Conversely, if your flow runs in System Context Without Sharing but calls an Apex class declared `with sharing`, the Apex respects sharing rules. Always check the sharing declaration on the Apex class itself.

4. **Forgetting that screen components query in User Context even when the flow is in System Context.** The Lookup component, Address component, Dependent Picklist component, File Upload component, and Record Field (Dynamic Forms) component all query data using the running user's permissions. If a user cannot see an Account due to sharing, the Lookup component will not return it -- even if the flow itself is running in System Context With Sharing.

5. **Not granting the "Run Flows" permission after the Winter '25 enforcement.** Since the "Restrict User Access to Run Flows" release update was enforced (September-October 2024), users without the "Run Flows" permission on their profile or an assigned permission set cannot execute screen flows or button/link-launched autolaunched flows. Record-triggered and scheduled flows (which run in system context) are unaffected.

6. **Leaving the "Override default behavior" checkbox unchecked on sensitive flows.** Without this override, any user with "Run Flows" can execute the flow. For flows that access sensitive data or perform privileged operations, always override and restrict to specific profiles or permission sets.

7. **Not re-verifying the "Override default behavior" setting after saving a new flow version.** A documented known issue causes this setting to silently reset when a new version is created. Always check the Flow Detail page after activating a new version.

8. **Exposing subflows as standalone entry points.** Subflows are technically independent flows that can be invoked directly via the `$runInterview` API or by URL. If a subflow runs in System Context Without Sharing, an attacker who discovers its API name could invoke it directly. Always use the "Override default behavior" setting on privileged subflows and restrict their access to only the profiles that should be calling them.

9. **Passing unvalidated user input into SOQL filters in system-context flows.** In a System Context Without Sharing flow, a Get Records element with user-supplied filter values can return any record in the org. This is the CRUD privilege escalation vulnerability that Flow Scanner detects. Always validate and constrain filter values before using them in data operations in system-context flows.

10. **Forgetting that the "Automated Process" user runs scheduled and platform-event flows.** When a schedule-triggered flow or platform-event-triggered flow executes, the running user is the "Automated Process" user, not a real person. This matters for audit trails (CreatedById, LastModifiedById) and for any logic that checks `$User` fields -- those fields reflect the Automated Process user, not the person who originally caused the event.

## See Also

- [Flow Run Context](https://help.salesforce.com/s/articleView?id=platform.flow_distribute_context.htm&language=en_US&type=5) -- Official Salesforce documentation on the three run contexts.
- [Set Flow Run Context to System Mode](https://help.salesforce.com/s/articleView?id=platform.flow_distribute_system_mode.htm&language=en_US&type=5) -- How to change the run context setting.
- [Understanding Salesforce Flows and Common Security Risks (AppOmni)](https://appomni.com/ao-labs/understanding-salesforce-flows-and-common-security/) -- Detailed analysis of flow privilege escalation risks.
- [Flow Scanner Rules Reference](https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/rules-flow.html) -- All Salesforce Code Analyzer rules for flows.
- [Limit User Access to Execute Flows](https://help.salesforce.com/s/articleView?id=platform.flow_distribute_security.htm&language=en_US&type=5) -- Override default behavior and restrict flow access.
- [Restrict User Access to Run Flows (Release Update)](https://help.salesforce.com/s/articleView?id=release-notes.rn_automate_flow_release_update_restrict_user_access.htm&language=en_US&release=258&type=5) -- Enforcement details.
- [Building Secure Screen Flows for External User Access (Salesforce Architects)](https://medium.com/salesforce-architects/building-secure-screen-flows-for-external-user-access-0d925cecf564) -- Best practices for portal/community flows.
- [Your Guide to Determining the Flow Running User and Its Execution Context](https://admin.salesforce.com/blog/2022/your-guide-to-determining-the-flow-running-user-and-its-execution-context) -- Salesforce Admins blog post with context comparison.
