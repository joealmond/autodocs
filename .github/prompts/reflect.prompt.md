---
name: reflect
description: "Review completed work and improve agentic infrastructure"
agent: coder
tools: ['read', 'editFiles', 'search']
---

Review what was just done and look for opportunities to improve the project's AI tooling.

## Steps

1. Read `CHANGELOG.md` — what was recently completed?
2. Scan `docs/know-how/` — are there missing entries for what was learned?
3. Scan `.github/instructions/` — are there file-pattern rules that should be documented?
4. Scan `.github/agents/` — could agent instructions be improved based on this task?
5. Scan `.github/skills/` — would a new skill help with similar work in the future?
6. Scan `.github/prompts/` — would a new slash command help with a common action?

## For Each Improvement Found

1. Describe what you'd change and why
2. Ask the user for confirmation before making changes
3. Make the change
4. Add a CHANGELOG entry

## Rules

- Focus on improvements that would help the NEXT session, not the current one
- Keep changes small — one concern per file
- Don't break existing conventions — extend them
- When in doubt, add a know-how entry rather than modifying agent configs
