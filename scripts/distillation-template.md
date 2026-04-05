# Distillation Template

Every reference doc in `reference/` MUST follow this format. The goal is to produce
**instruction-oriented** content that changes downstream automation design quality.
NOT summaries. NOT documentation rewrites. INSTRUCTIONS.

---

## Template

```markdown
# [Topic Title]

> **When to read this:** [1-sentence trigger — e.g., "When building a record-triggered
> flow that needs to update related records after save"]

## Rules

<!-- Hard rules that must always be followed. Imperative voice. -->

- When [situation], always [do this] because [reason].
- Never [anti-pattern] in Flow because [consequence].
- [Feature/element] requires [prerequisite] — without it, [failure mode].

## How It Works

<!-- 2-4 paragraphs explaining the mechanism. Keep it tight. -->

[Explain the underlying system so Claude understands WHY the rules exist,
not just WHAT they are. This prevents hallucination on edge cases.]

## Flow Builder Navigation (if applicable)

<!-- Screen-by-screen walkthrough using → arrows for menu paths -->

Setup → Flows → New Flow → [specific type]
→ [specific element] → [specific configuration]

## Configuration Examples

<!-- Real configurations. Include element settings, formulas, metadata XML. -->

### [Pattern Name]

**Element Type:** [Record-Triggered Flow / Screen / Decision / etc.]
**Configuration:**
- Entry Conditions: [field] [operator] [value]
- Run Mode: [Before Save / After Save / Run Asynchronously]
- ...

**Flow Metadata (if relevant):**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Flow xmlns="http://soap.sforce.com/2006/04/metadata">
    <!-- annotated example -->
</Flow>
```

## Common Mistakes

<!-- Numbered list of specific failure modes with fixes -->

1. **[Mistake]** — [Why it happens]. Fix: [concrete fix].
2. **[Mistake]** — [Why it happens]. Fix: [concrete fix].

## See Also

<!-- Links to related reference docs within this skill -->

- [Related topic](../category/related-doc.md)
```

---

## Key Principles

1. **Instruction over description.** "Always move DML elements outside of loops
   because each DML inside a loop counts against the 150 DML statement limit" beats
   "Governor limits apply to DML statements in flows."

2. **Concrete over abstract.** Include the actual element types, the actual
   configuration settings, the actual formula syntax. Not "configure the flow element."

3. **Failure modes are gold.** Every "Common Mistakes" section should contain things
   that Claude (and junior admins) actually get wrong. These are the highest-value
   lines in the entire doc.

4. **Navigation paths must be exact.** "Setup → Flows → New Flow → Record-Triggered
   Flow → Configure Start" not "create a new flow."

5. **Governor limits are critical.** Always mention the specific limit number and
   what triggers it. "150 DML statements per transaction" not "DML limits apply."

6. **Before-Save vs After-Save distinction.** Always specify which context the
   guidance applies to. Many rules differ between these two modes.
