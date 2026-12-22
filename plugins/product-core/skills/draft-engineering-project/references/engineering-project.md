# Engineering Project Reference

Read this when drafting an engineering project from an approved PRD. It has two parts: the **template** (the exact structure to output) and the **section rules** (what each section must contain and what to avoid).

## Philosophy

The engineering project is the handoff from product definition to engineering ownership.

The PRD defines **what we're building** (Objective, User Stories + Gherkin Scenarios, Decision Log). The engineering project frames **the delivery container** — summary, scope boundaries, delivery milestones, dependencies, and kickoff questions — so developers can design the technical approach and break down their own tickets.

## Template

Output the engineering project in this structure. Text in `<angle brackets>` is a placeholder to replace.

````markdown
# Engineering: <Feature Name>

## Summary

<2-3 sentences summarizing what we are building and why, aligned with the PRD's Objective. Point engineers to the PRD for full user stories, Gherkin acceptance criteria, and product decisions.>

## Scope

### Included
- <capability grounded in the PRD's user stories>

### Explicitly Out of Scope
- <deferred or excluded capability from the PRD's Decision Log, or "None identified">

## Milestones

### Milestone 1: <user-facing increment name>
- **Covers:** <which user stories from the PRD are included in this slice>
- **Done when:** <observable capability that can be demoed or validated against the PRD's Gherkin scenarios>

### Milestone 2: <user-facing increment name>
- **Covers:** <which user stories from the PRD are included in this slice>
- **Done when:** <observable capability that can be demoed or validated against the PRD's Gherkin scenarios>

## Dependencies & Risks

- <cross-team dependency, external system, rollout/migration consideration, or "None identified">

## Open Questions for Engineering

- <technical feasibility, integration, or edge-case question to resolve during kickoff before ticket breakdown>

## References

- **PRD:** <link or path to approved PRD, or TBD>
- **Discovery Project:** <link or path to discovery project, if applicable>
````

## Section rules

### Feature Name
- Match the Feature Name from the PRD exactly so the two documents stay unmistakably linked.

### Summary
- 2–3 sentences distilled from the PRD's Objective. Don't copy-paste the entire PRD or repeat every Gherkin scenario.
- Make clear that the PRD is the source of truth for behavior and acceptance criteria.

### Scope
- **Included:** High-level bullet summary of the capabilities covered by the PRD's user stories. Every user story in the PRD should be represented here.
- **Explicitly Out of Scope:** Pull directly from exclusions or deferrals captured in the PRD's Decision Log (or explicitly stated by the user). Don't invent new scope cuts that weren't decided. If none, write `- None identified.`

### Milestones
- Group the PRD's user stories into 1–4 logical, user-facing delivery milestones (for a small feature, a single milestone is completely fine — don't split artificially).
- Slice vertically by user capability (e.g. "Save and apply filters" -> "Edit, rename, and delete filters"), never horizontally by technical layer ("Backend API", "Frontend UI").
- Keep milestones at the project level. **Do not** break them into individual engineering tickets, subtasks, or implementation steps — engineers own ticket creation.
- **Done when** should describe an observable outcome verified by the PRD's Gherkin scenarios.

### Dependencies & Risks
- Capture real cross-team dependencies, third-party integrations, data migrations, permissions, or rollout/feature-flag needs mentioned in the PRD or by the user.
- Don't pad with generic risks ("scope creep", "bugs might happen"). If none are known yet, write `- None identified.`

### Open Questions for Engineering
- Surface concrete questions engineers should answer during kickoff and technical design (e.g. performance/limit constraints, backwards compatibility, rollout strategy, or any `TBD`s carried from the PRD).
- Keep questions answerable. If there are none, write `- None.`

### References
- Always include the PRD link/path (use `TBD` if not provided yet).
- Include the Discovery Project link/path when one exists; omit the line if discovery was skipped.
