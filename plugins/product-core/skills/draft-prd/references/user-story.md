# User Story Reference

Read this when writing the user stories in a PRD. Scenarios for each story are written per `gherkin-scenario.md`.

## Format

```markdown
### User Story <n>: <short title>

As a <user type>, I want to <do something> so that I can <accomplish something>.
```

## Rules

- **One goal per story.** If the story needs "and" to describe what the user wants, split it.
- **User type is a real role**, not "the user" or "the system". Use specific roles from the discovery project or notes (e.g. "workspace admin", "first-time visitor"). If none were named, use the most specific role implied and flag it for confirmation.
- **"I want to" is a user action or capability**, not a feature name or UI element. Good: "save a set of filters". Bad: "have a Save button".
- **"So that I can" is the user's real motivation**, not a restatement of the action. Good: "reuse them next session without re-entering them". Bad: "so that I can save filters".
- **Stay in scope.** Don't write stories for capabilities explicitly deferred in the Decision Log.
- **Order by user journey or priority**, with the core happy-path story first.
- **Keep stories right-sized:** if a story would need more than about 6 scenarios, it's probably two stories.

## Check each story

Before keeping a story, confirm it is:

- **Independent**: can be understood without reading another story
- **Valuable**: the "so that" names a real user benefit
- **Testable**: you can write concrete Gherkin scenarios with observable outcomes
- **Small**: one goal, not an entire workflow

## Examples

Good:

```markdown
### User Story 1: Save a filter set

As a workspace admin, I want to save my current filters under a name so that I can reapply them in later sessions without re-entering them.
```

Bad (and why):

- "As a user, I want a Save button so that I can save." Vague role, UI element instead of goal, circular benefit.
- "As an admin, I want to save, rename, share, and delete filters so that I can manage them." Four goals in one story. Split it.
- "As the system, I want to persist filters so that the database is updated." Not a user, and it's an implementation detail.
