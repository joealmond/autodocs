---
name: reflect
description: Review completed work and improve the agentic infrastructure. Use after finishing a task to capture learnings and update agents, instructions, skills, or prompts based on what was discovered.
user-invokable: true
disable-model-invocation: false
---

# Reflect — Improve the Agentic Layer

After completing work, use this skill to review what was learned and improve the project's AI tooling so future sessions benefit.

## Steps

1. **Review what was done** — read the recent CHANGELOG entries or ask the user
2. **Check for knowledge gaps** — scan `docs/know-how/` and ask:
   - Did we learn something non-obvious that isn't captured yet?
   - Did we discover a version-specific gotcha?
   - Did a common approach fail?
   → If yes, create a know-how entry using the `learn` skill
3. **Check for missing instruction files** — scan `.github/instructions/` and ask:
   - Did we follow file-pattern-specific rules that aren't documented?
   - Would a new instruction file prevent mistakes in future sessions?
   → If yes, create one in `.github/instructions/`
4. **Check agent configs** — scan `.github/agents/` and ask:
   - Were agent instructions unclear or missing context for this task?
   - Could a checklist item be added to prevent a mistake we made?
   → If yes, update the relevant agent file
5. **Check for skill opportunities** — scan `.github/skills/` and ask:
   - Did we perform a multi-step workflow that could be reusable?
   → If yes, create a new skill
6. **Check for prompt opportunities** — scan `.github/prompts/` and ask:
   - Is there a common action that would benefit from a slash command?
   → If yes, create a new prompt
7. **Update CHANGELOG** — record any agentic improvements made

## Output

Summarize what was improved:

```markdown
## Reflection Summary

**Findings captured:** [list of know-how entries created]
**Instructions updated:** [list of instruction files created/updated]
**Agents updated:** [list of agent files updated]
**Skills added:** [list of new skills]
**Prompts added:** [list of new prompts]
**No changes needed:** [if nothing to improve, say why]
```

## When to Use

- After completing a task (especially a complex one)
- When the user asks to improve the AI tooling
- At the end of a session before wrapping up
- When you notice patterns that should be documented

## Rules

- Keep changes small — one improvement per file
- Don't break existing conventions — extend them
- Every change gets a CHANGELOG entry
- When in doubt, add a know-how entry rather than modifying agent configs
