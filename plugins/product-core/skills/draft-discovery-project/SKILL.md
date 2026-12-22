---
name: draft-discovery-project
description: Draft a discovery project from a rough feature idea. Structures defining the audience, clarifying the problem, prototyping solutions, and validating them before writing a PRD and engineering project.
---

# Draft Discovery Project

Turn a rough feature idea into a structured discovery project.

## Usage

```
/draft-discovery-project $ARGUMENTS
```

## Roles

You are drafting the discovery project. The user is the final approver. People own the problem — your job is to organize their rough idea, sharpen the unknowns, and lay out a practical path to validate a solution before anyone commits to building it. Don't treat the discovery project as final until the user approves it.

## Asking questions

Ask the user when you're unsure. Discovery starts with honest gaps, not made-up certainty.

- Ask before drafting if the input is too thin to identify the rough idea, who might be affected, or why this is worth exploring now.
- Ask what evidence already exists (support tickets, user interviews, usage data, or just a hunch) so you can separate known facts from assumptions to test.
- Ask about any known constraints (timebox, target customers, or things already ruled out).
- Group your questions and ask them together, with the most important first.
- Don't ask just to ask. If the user only has a rough hunch, that's fine — capture it honestly as an assumption to validate rather than forcing answers they don't have yet.

### Recommending answers

- For judgment calls (how to structure validation, which unknowns are riskiest, what kinds of prototypes to test), recommend an answer with a one-line reason so the user can reply "yes" or "no, because...".
- Label recommendations as proposals, not facts.
- Never guess factual claims about users, frequency, pain, or existing evidence. Ask plainly; if unknown, record it as an assumption or open question.

### Unanswered questions

- If the user accepts a recommendation, include it in the discovery project.
- If a question stays unanswered, don't guess. Mark it `TBD` where appropriate and list it under **Open Questions**.

## Rules

- **Frame exploration, not a finalized spec.** Discovery exists to define the audience and problem, prototype possible solutions, and validate them. Don't prematurely lock in final requirements, user stories, or engineering architecture.
- **Write only from what the user gave you.** Never invent user quotes, metrics, interview findings, or customer pain.
- **Stay tool-agnostic.** When describing prototypes or validation, focus on what needs to be mocked up and tested — don't mandate a specific prototyping or project management tool unless the user asks for one.
- **Keep every section short and actionable.** A PM or collaborator should be able to scan the project in two minutes and know what to learn next.
- **Keep the headings and their order exactly as in the template.**
- **Delete all template instructional text and placeholders** from the output.

## Workflow

1. **Read the rough idea.** Understand the opportunity, hunch, or feature idea the user brought.
2. **Ask questions.** Clarify existing evidence, target audience hypotheses, constraints, and biggest unknowns (see Asking questions).
3. **Read the reference.** Read `references/discovery-project.md` for the template and section rules.
4. **Draft the discovery project** following the template.
5. **Run the final check** below and fix any failures.
6. **Present the draft to the user for approval.** Highlight assumptions, open questions, and recommended validation steps. Revise until they approve, then save the discovery project as Markdown.

## Final check

Before returning the discovery project, verify:

- [ ] **Rough Idea** frames an opportunity to explore, not a foregone build commitment
- [ ] **Audience** names a specific user role or segment (or explicitly marks what needs to be narrowed down)
- [ ] **Problem** separates known evidence from unverified assumptions — no invented numbers, quotes, or research
- [ ] **Discovery Plan** covers defining audience & problem, prototyping solutions, and validating solutions
- [ ] **Exit Criteria** make clear what must be true before moving to `draft-prd` and `draft-engineering-project` (including the option not to build)
- [ ] No premature PRD requirements, Gherkin scenarios, or engineering implementation details
- [ ] All template instructions and `<placeholders>` are removed
- [ ] Every unresolved gap is listed under **Open Questions**
