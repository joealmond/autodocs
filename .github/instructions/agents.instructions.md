---
name: Agentic Infrastructure Standards
description: Rules for editing agent configs, skills, prompts, and instructions
applyTo: '.github/**'
---

# Agentic Infrastructure Standards

When editing files in `.github/`:

## Agent Files (`.github/agents/*.agent.md`)

- Keep agent descriptions concise and role-focused
- Every agent must reference `AGENTS.md` for project rules
- Include a "What You Do" section with numbered steps
- Include relevant checklists for the agent's responsibilities
- Don't duplicate rules from `AGENTS.md` — reference them

## Instruction Files (`.github/instructions/*.instructions.md`)

- Must have valid YAML frontmatter with `name`, `description`, and `applyTo`
- The `applyTo` glob must be specific — avoid overly broad patterns
- One concern per file (e.g., don't mix styling and testing rules)
- Keep rules actionable — agents should know exactly what to do

## Skills (`.github/skills/<name>/SKILL.md`)

- Must have valid YAML frontmatter with `name` and `description`
- Include clear "Steps", "When to Use", and "Rules" sections
- Keep skills portable — they should work in any project context
- Include a template file if the skill creates structured output

## Prompts (`.github/prompts/*.prompt.md`)

- Must have valid YAML frontmatter with `name`, `description`, `agent`, and `tools`
- Include numbered steps for the agent to follow
- Keep prompts focused on a single workflow

## General Rules

- Don't break existing agent capabilities when adding new ones
- Test changes by reviewing how they'd affect a typical task
- Document new files in `CHANGELOG.md`
- Keep files under 100 lines — shorter is better for agent context windows
