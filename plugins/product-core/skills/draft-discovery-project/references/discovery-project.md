# Discovery Project Reference

Read this when drafting a discovery project. It has two parts: the **template** (the exact structure to output) and the **section rules** (what each section must contain and what to avoid).

## Philosophy

Discovery takes a rough feature idea and answers four things before we write a PRD or kick off engineering:
1. **Who is the audience?**
2. **What problem are we trying to solve?**
3. **What could solutions look like (prototypes)?**
4. **Does a solution actually solve the problem (validation)?**

The endpoint of discovery is either high enough conviction to run `draft-prd` and `draft-engineering-project`, or a clear decision not to build.

## Template

Output the discovery project in this structure. Text in `<angle brackets>` is a placeholder to replace.

````markdown
# Discovery: <Feature or Initiative Name>

## Rough Idea

<2-3 sentences capturing the rough feature idea or opportunity being explored and why it is worth investigating now.>

## Audience

- **Target role / segment:** <specific user type or segment>
- **What we know:** <known context about this audience, or "TBD">
- **What we need to clarify:** <open questions about who experiences this problem and how they work today>

## Problem

<2-3 sentences describing the problem we believe this audience faces and the cost of leaving it unsolved.>

- **Evidence so far:** <support tickets, interviews, usage data, or "None yet — hypothesis only">
- **Key assumptions to verify:**
  - <assumption>

## Discovery Plan

### 1. Define Audience & Problem
- <question to answer or research activity to sharpen who has the problem and how painful it is>

### 2. Prototype Solutions
- <solution direction to explore and lightweight prototype to build — e.g. sketches, clickable flow, interactive mockup, or quick spike>

### 3. Validate Solutions
- <how we will test prototypes with the target audience — e.g. user sessions, workflow walkthroughs, customer feedback>
- **Validation signal:** <what we need to observe to believe a solution solves the problem, and what would cause us to pivot or stop>

## Exit Criteria

Discovery is complete when:
- [ ] The target audience and problem are clearly defined and backed by evidence
- [ ] One or more solution prototypes have been tested with the target audience
- [ ] We have validated a solution direction (or explicitly decided not to proceed)
- [ ] Key product decisions are settled and ready to feed into a PRD (`draft-prd`) and engineering project (`draft-engineering-project`)

## Open Questions

- <question> *(Owner: <name or TBD>)*
````

## Section rules

### Feature or Initiative Name
- Short noun phrase naming the area or rough idea, e.g. "Saved Search Filters" or "Bulk Member Onboarding". Not a sentence or ticket ID.

### Rough Idea
- Capture the spark that prompted discovery without locking in a specific UI or technical design.
- Good: "Workspace admins frequently ask for a way to reuse complex member filters across sessions. We want to explore whether saved filter presets meaningfully reduce repetitive work."
- Bad: "Build a saved filters dropdown backed by a user_filters table."

### Audience
- Name a real role or segment ("workspace admins managing 50+ seats", "newly invited editors"), never generic "users".
- Be explicit about what is still unverified so discovery actually investigates it.

### Problem
- Describe the user's pain, not the missing feature. If it says "users need X feature", rewrite it around what's hard or broken today.
- Be honest about evidence. Writing `None yet — hypothesis only` is far better than padding or inventing research.

### Discovery Plan
- Keep all three sub-sections concise and concrete (2–4 bullets each).
- **1. Define Audience & Problem:** What do we need to learn to be sure the problem is real and worth solving?
- **2. Prototype Solutions:** Focus on exploring options quickly and cheaply. Keep the method tool-agnostic unless the user specifies one.
- **3. Validate Solutions:** Name *who* you'll test with and *what signal* will confirm or disconfirm the solution. Avoid vague goals like "get feedback".

### Exit Criteria
- Keep the checklist concrete and grounded in the handoff: discovery ends in either `draft-prd` + `draft-engineering-project` or a documented decision to stop.
- Add 1–2 project-specific criteria if the user mentioned specific risks or gates (e.g. "Legal review of data retention behavior"), without turning it into a long list.

### Open Questions
- List gaps surfaced while drafting the discovery project. Every question should be answerable and carry an owner or `TBD`.
- If none, write `- None.`
