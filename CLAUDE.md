# Salesforce Flow & Automation Skill Builder

## Project Purpose

This project builds a Claude skill (and Claude Code reference library) for developing Salesforce Flows and automation — Screen Flows, Record-Triggered Flows, Scheduled Flows, Approval Processes, Orchestrator, and Platform Event-Triggered Flows. The skill teaches Claude to design correct, production-grade automations, understand governor limits and order of execution, and avoid the common pitfalls that LLMs get wrong.

## Current Phase: Content Research & Distillation

We are searching for high-value Salesforce documentation, crawling pages, and distilling them into instruction-oriented reference docs.

## Directory Structure

```
sf-flow-automation-skill/
├── CLAUDE.md                   ← you are here
├── SKILL.md                    ← skill definition (trigger logic + instructions)
├── reference/                  ← distilled reference docs
│   ├── flow-builder/           ← Flow Builder UI, elements, resources, debugging
│   ├── approval-processes/     ← approval process setup, actions, email alerts
│   ├��─ record-triggered/       ← before-save, after-save, async paths, entry conditions
│   ├── scheduled-autolaunched/ ← scheduled flows, autolaunched flows, batch processing
│   ├── platform-events/        ← platform event triggers, CDC flows
│   ├── orchestrator/           ← orchestration, stages, steps, interactive steps
│   └── common-patterns/        ← bulkification, error handling, governor limits, order of execution
├── templates/                  ← starter flow metadata examples
│   ├���─ screen-flow/
│   ├── record-triggered-flow/
│   ├── approval-process/
│   ├── scheduled-flow/
│   └── platform-event-flow/
├── checklists/
├── exa-data/                   ← raw search results + processing log
└── scripts/
```

## Distillation Format

Every reference doc MUST follow the instruction-oriented format:
- "When building X, always do Y because Z"
- "Never do A in Flow because B"
- Include concrete examples (Flow metadata XML, element configurations, formulas)
- Include Flow Builder navigation paths where applicable

## Triage Rules

**HIGH VALUE — always crawl and distill:**
- Flow Builder developer guide pages
- Record-Triggered Flow documentation (before-save, after-save, run asynchronously)
- Order of execution documentation
- Governor limits in Flow context
- Approval Process setup and administration
- Screen Flow best practices and components
- Flow error handling and fault paths
- Bulkification and performance patterns
- Orchestrator documentation
- Platform Event-Triggered Flow docs

**MEDIUM VALUE — crawl if not redundant:**
- General automation decision guides (Flow vs Process Builder vs Workflow Rules)
- Custom Flow screen components (LWC in Flow)
- Flow testing and debugging
- Invocable actions and Apex-called flows

**LOW VALUE — skip:**
- Process Builder docs (deprecated, migrated to Flow)
- Workflow Rules docs (deprecated)
- Generic Salesforce admin getting-started content
- Duplicate content at different URL paths

## Code Style Preferences (for templates)

### Flow Metadata XML
- Always specify `apiVersion` (66.0+ for current features)
- Include meaningful element labels and descriptions
- Use API names that follow pattern: `[ObjectOrContext]_[Action]_[Detail]`
- Document decision logic with description fields

### Apex (Invocable Actions)
- Comments with `// ` (one space after slashes)
- Disembodied narrator tone
- Every method gets param/output comments
- Use `@InvocableMethod` and `@InvocableVariable` annotations correctly
- Consider governor limits and bulkification

### Formulas (Flow Formulas)
- Comment complex formulas with the formula description field
- Use meaningful variable names
- Document null-handling logic

## Key Domain Knowledge to Preserve

1. **Order of Execution**: Record-triggered flows run at specific points in the save order. Before-save flows run before validation rules. After-save flows run after DML but before commit. Understanding this prevents infinite loops and unexpected behavior.

2. **Bulkification**: Flows triggered by data loads process 200 records per batch. Every DML/query element inside a loop hits governor limits. Move DML outside loops using collection variables.

3. **Before-Save vs After-Save**: Before-save flows can modify the triggering record without DML (no governor limit cost). After-save flows are needed for creating/updating related records or performing cross-object operations.

4. **Approval Process Gotchas**: Approval actions fire in a specific order. Entry criteria use AND logic by default. Delegated approvers need explicit configuration. Email templates must exist before the approval process references them.

5. **Screen Flow Security**: Screen flows run in user context by default. System context requires explicit configuration. Record access is enforced unless running in system mode without sharing.

6. **Flow Versioning**: Only one version of a flow can be active. Activating a new version deactivates the old one. Test in sandbox, deploy via change sets or metadata API.
