---
name: dev
description: Implement the current plan's code changes. Delegates to the project's materialized dev subagent for isolation (fresh context, no bias from the planning conversation). Use once a plan exists and it's time to write code.
---

# Dev (loop step)

Invoke `@{{project-slug}}-dev` (spawned via the Agent tool) with the current `docs/plans/PLAN-*.md` as its task.

If `.claude/agents/{{project-slug}}-dev.md` doesn't exist yet, this project hasn't been through `setup-kit`. Run that first, it materializes this agent from `skills/setup/setup-kit/templates/dev.template.md`.

This skill is intentionally thin: the persona, architecture rules, and DoD live in the materialized agent file, not here, so they stay project-specific and human-editable without touching this kit.

## 📂 Reads / Writes

- **Reads:** the active `docs/plans/PLAN-*.md` (hands it to the subagent)
- **Writes:** nothing directly (the spawned subagent does the writing)
