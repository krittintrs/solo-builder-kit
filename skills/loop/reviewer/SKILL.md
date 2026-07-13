---
name: reviewer
description: Review the diff the dev subagent just produced, before opening a PR. Delegates to the project's materialized reviewer subagent for isolation (fresh eyes, no bias from the thread that wrote the code). Use after dev finishes, before pr-prep.
---

# Reviewer (loop step)

Invoke `@{{project-slug}}-reviewer` (spawned via the Agent tool) against the current diff (`git diff` against the base branch).

If `.claude/agents/{{project-slug}}-reviewer.md` doesn't exist yet, run `setup-kit` first, it materializes this agent from `skills/setup/setup-kit/templates/reviewer.template.md`.

This skill is intentionally thin, same reasoning as `loop/dev`: persona and enforced rules live in the materialized agent file, not here.

## 📂 Reads / Writes

- **Reads:** the current diff
- **Writes:** nothing directly (the spawned subagent reports findings in chat)
