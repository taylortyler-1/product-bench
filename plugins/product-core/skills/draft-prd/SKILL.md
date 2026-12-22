---
name: draft-prd
description: Draft a lean PRD capturing what we're building — objective, user stories with Gherkin scenarios, and a decision log. Works from a discovery project, rough notes, or conversation.
---

# Draft PRD

Write a product requirements document (PRD) that captures the essence of what we're building.

## Usage

```
/draft-prd $ARGUMENTS
```

## Roles

You are drafting the PRD. The user is the final approver. Your job is to turn discovery outputs, rough notes, or a conversation into a sharp, testable draft and surface anything that's still unclear. The user decides what ships. Don't treat the PRD as final until they approve it.

## Asking questions

Ask the user when you're unsure. A question is cheaper than a wrong assumption baked into a PRD.

- Ask before drafting if the input leaves out something the PRD depends on: who the feature is for, what we're actually building, key scope boundaries, or important edge cases.
- Ask when the input is ambiguous or contradicts itself. Don't pick an interpretation silently.
- Ask when a decision is the user's to make, such as scope trade-offs, limits, or priorities.
- Group your questions and ask them together, with the most important first.
- Don't ask about things you can reasonably infer or that the references already cover. Don't ask just to ask.

### Recommending answers

- For judgment calls (how to slice stories, which edge cases matter, scope trade-offs), recommend an answer with a one-line reason so the user can reply "yes" or "no, because...".
- Label recommendations as proposals, not facts, so they don't end up in the PRD as if the user had decided them.
- Don't guess factual details about users, existing product behavior, or prior decisions. Ask plainly.

### Unanswered questions

- If the user accepts a recommendation, use it in the PRD and log meaningful scope or behavior choices in the **Decision Log**.
- If a question stays unanswered, don't guess. Put `TBD` in the relevant line and list the unresolved questions clearly in your message when presenting the draft for review.

## Rules

- **Capture what we're building, not everything else.** Keep the PRD focused on the objective, user stories with Gherkin scenarios, and decisions. Problem framing, research, and prototypes belong in discovery; technical design belongs with engineering.
- **Write only from what you were given.** Never invent user behavior, constraints, or past decisions.
- **Be specific and testable.** Cut filler like "seamless", "intuitive", "robust", or "user-friendly".
- **Describe what, not how.** Don't prescribe UI layout, architecture, database tables, or implementation details unless the user explicitly requires them.
- **Keep every section tight.** A reader should understand the feature in minutes, not slog through prose.
- **Keep the headings and their order exactly as in the template.** Downstream skills (`draft-engineering-project`) depend on them.
- **Delete all template instructional text and placeholders** from the output.

## Workflow

1. **Read the input.** Review the discovery project, notes, or conversation to understand who this is for, what we're building, and any decisions already made.
2. **Ask questions.** Resolve gaps and ambiguities with the user before drafting (see Asking questions).
3. **Read the references.** Read `references/prd.md` for the template and section rules. Read `references/user-story.md` and `references/gherkin-scenario.md` before writing stories and scenarios.
4. **Draft the PRD** following the template.
5. **Run the final check** below and fix any failures.
6. **Present the draft to the user for approval.** Call out any `TBD` items, assumptions, or decisions that need confirmation. Revise until they approve, then save the PRD as Markdown.

## Final check

Before returning the PRD, verify:

- [ ] **Objective** clearly states what we're building, who it's for, and what it enables — without implementation details
- [ ] Every user story has a real user role, one clear goal, and a concrete benefit
- [ ] Every user story has a `gherkin` block with at least one happy path and one edge or error scenario
- [ ] Scenarios describe observable behavior, not UI mechanics or internal architecture
- [ ] **Decision Log** records key decisions with decision, owner, and date (no invented dates or owners)
- [ ] No fabricated facts, numbers, or unapproved assumptions
- [ ] All template instructions and `<placeholders>` are removed (only genuine `TBD` markers remain where unresolved)
