---
name: done
description: "Record completed work in the CHANGELOG"
agent: coder
tools: ['read', 'editFiles', 'search']
---

Record completed work by updating the changelog. This is how future AI sessions (and humans) will know what happened.

## Steps

1. Ask the user: "What did you just finish?"
2. Read `CHANGELOG.md` to see the current state and avoid duplicate entries
3. Append an entry under `## [Unreleased]` with:
   - The date
   - The type (Added, Changed, Fixed, Removed, Improved)
   - A brief summary of what was completed
   - Reference to the GitHub Issue if applicable (e.g., `Closes #42`)
4. If a lesson was learned, suggest using the `learn` skill to capture it
5. Check if any agentic improvements are warranted — suggest using the `reflect` skill if:
   - A non-obvious pattern was followed that should become an instruction file
   - An agent's instructions could be improved based on this task
   - A new skill or prompt would help with similar work in the future

## Changelog Entry Format

```markdown
### [type]: title (YYYY-MM-DD)
Brief description of what was done.
Closes #NN (if applicable)
```

Where type is one of: Added, Changed, Fixed, Removed, Improved
