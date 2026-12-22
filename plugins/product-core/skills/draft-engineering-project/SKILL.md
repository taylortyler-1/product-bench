---
name: draft-engineering-project
description: Draft an engineering project kickoff from an approved PRD. Frames scope, delivery milestones, dependencies, and kickoff questions so developers can own technical design and write their own tickets.
---

# Draft Engineering Project

Turn an approved PRD into an engineering project ready for engineering kickoff.

## Usage

```
/draft-engineering-project $ARGUMENTS
```

## Roles

You are drafting the engineering project. The user (PM / engineering lead) is the final approver. **Engineers own the build.** Your job is to frame the project cleanly from the approved PRD so developers have full context to decide *how* to build it and write their own tickets. Never generate dev tickets, story points, or unsolicited technical architecture.

## Asking questions

Ask the user when you're unsure — especially before guessing sequencing, dependencies, or constraints not stated in the PRD.

- Check whether the PRD is approved and flag any `TBD` items or unresolved decisions before locking them into project scope.
- Ask if there are target release phases, rollout constraints (e.g. beta flag, phased rollout, migration), or known cross-team dependencies.
- Ask if there is an existing link or path to the PRD (and discovery project, if relevant) to include in **References**.
- Group your questions and ask them together, with the most important first.
- Don't ask about implementation details that belong to engineers during technical design.

### Recommending answers

- For judgment calls (how to slice user stories into logical delivery milestones, what rollout risks to highlight), recommend an answer with a one-line reason so the user can reply "yes" or "no, because...".
- Label recommendations as proposals, not facts.
- Never invent deadlines, team owners, external dependencies, or technical constraints. Ask plainly.

### Unanswered questions

- If the user accepts a recommendation, include it in the engineering project.
- If a question stays unanswered, mark it `TBD` where needed and add it to **Open Questions for Engineering** (or note it when presenting the draft for review).

## Rules

- **Ground everything in the PRD.** Every capability in Scope and Milestones must trace back to the PRD's Objective, User Stories, or Decision Log. Don't silently invent new features or drop stories.
- **Stop at the project level.** Do not generate individual engineering tickets, subtasks, estimates, or sprint plans. Developers write the tickets.
- **Describe what needs to ship, not how to engineer it.** Do not prescribe database schemas, API endpoints, libraries, or code structure unless explicitly stated as a constraint by the user or PRD.
- **Keep milestones user-facing.** Slice milestones around observable capabilities (e.g. core flow first, management/edge flows second), not backend/frontend layers.
- **Keep every section scannable.** Engineers should be able to read the project in two minutes, open the linked PRD, and start technical design and ticket breakdown.
- **Keep the headings and their order exactly as in the template.**
- **Delete all template instructional text and placeholders** from the output.

## Workflow

1. **Read the PRD** (and discovery project or notes, if provided). Verify the Objective, User Stories, Gherkin Scenarios, and Decision Log.
2. **Ask questions.** Flag any `TBD`s in the PRD and clarify sequencing, rollout constraints, dependencies, or document links (see Asking questions).
3. **Read the reference.** Read `references/engineering-project.md` for the template and section rules.
4. **Draft the engineering project** following the template.
5. **Run the final check** below and fix any failures.
6. **Present the draft to the user for approval.** Call out proposed milestone slicing, any PRD gaps, and open kickoff questions. Revise until they approve, then save the engineering project as Markdown.

## Final check

Before returning the engineering project, verify:

- [ ] **Summary** matches the PRD's Objective and points clearly to the PRD
- [ ] **Scope** covers all user stories from the PRD and reflects any exclusions logged in the PRD's Decision Log
- [ ] **Milestones** are user-facing delivery slices (not engineering tasks, tickets, or backend/frontend layers)
- [ ] No unsolicited technical architecture, database/API designs, estimates, or individual dev tickets
- [ ] **Dependencies & Risks** contain only real, grounded items (or "None identified") — no fabricated guesses
- [ ] **Open Questions for Engineering** lists genuine technical or scope questions to resolve at kickoff
- [ ] **References** links to the PRD (and discovery project, if applicable)
- [ ] All template instructions and `<placeholders>` are removed
