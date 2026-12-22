# PRD Reference

Read this when drafting a PRD. It has two parts: the **template** (the exact structure to output) and the **section rules** (what each section must contain and what to avoid).

Companion references:
- `user-story.md`: how to write a user story
- `gherkin-scenario.md`: how to write Gherkin scenarios

## Philosophy

A PRD answers one question: **what are we building?**

Discovery covers the problem, audience research, prototypes, and validation. Engineering owns how it gets built. The PRD sits cleanly between them: a lean, testable contract with an objective, user stories + Gherkin scenarios, and a decision log.

## Template

Output the PRD in this structure. Text in `<angle brackets>` is a placeholder to replace.

````markdown
# <Feature Name>

## Objective

<2-4 sentences: what we're building, who it's for, and the outcome it enables.>

## User Stories & Gherkin Scenarios

### User Story 1: <short title>

As a <user type>, I want to <do something> so that I can <accomplish something>.

```gherkin
Feature: <story goal>

  Scenario: <happy path>
    Given <starting state>
    When <user action>
    Then <observable outcome>

  Scenario: <edge case or error path>
    Given <starting state>
    When <user action>
    Then <observable outcome>
```

## Decision Log

- **<YYYY-MM-DD>** — **<Decision>** *(Owner: <name>)* — <short rationale or trade-off>
````

## Section rules

### Feature Name
- Short noun phrase naming the capability, e.g. "Saved Search Filters". Not a sentence, not a ticket ID.

### Objective
- 2–4 sentences explaining **what we're building**, **for whom**, and **what it enables**.
- Keep it focused on the product outcome, not a long problem essay or a technical design.
- Good: "We are building saved search filters for workspace admins so they can store and reapply frequently used member filter combinations across sessions without recreating them each time."
- Bad: "Users need a better filtering experience. We will add a PostgreSQL table and a React dropdown in the top toolbar to improve engagement."

### User Stories & Gherkin Scenarios
- Write each story following `user-story.md` and its scenarios following `gherkin-scenario.md`. Read both before drafting this section.
- Stories and scenarios *are* the specification. Don't add a separate Requirements list that duplicates them.
- Each story gets its own `gherkin` fenced block directly underneath it, with at least one happy path and at least one edge or error scenario.
- Order stories by user journey or priority, with the core happy-path story first.

### Decision Log
- A simple bulleted list capturing key product, scope, and behavior decisions made during discovery or PRD drafting — including explicit exclusions ("Out of scope for v1: shared team filters").
- Format each entry as:
  `- **<YYYY-MM-DD>** — **<Decision>** *(Owner: <name>)* — <short rationale>`
- Omit the trailing rationale if the decision is self-explanatory; keep it to one line when included.
- Order chronologically (oldest first) or reverse-chronologically, and stay consistent within the doc.
- Never invent a decision, owner, or date. If an owner or date wasn't provided, use `TBD` and flag it for the user.
- If no decisions have been made yet, write `- None yet.` rather than padding with filler.
