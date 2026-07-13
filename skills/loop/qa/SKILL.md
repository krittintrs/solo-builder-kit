---
name: qa
description: Smoke-test the feature in a browser before shipping. Delegates to the project's materialized QA subagent for isolation (independent of what the dev thread believed it built). Use after the reviewer pass is clean, before pr-prep.
---

# QA (loop step)

Invoke `@{{project-slug}}-qa` (spawned via the Agent tool) against the relevant test checklist, or ask for a full regression pass.

If `.claude/agents/{{project-slug}}-qa.md` doesn't exist yet, run `setup-kit` first, it materializes this agent from `skills/setup/setup-kit/templates/qa.template.md`.

Uses Playwright MCP if installed (browser automation), falls back to a manual/chat-driven walkthrough otherwise, the materialized agent file says which.

## 📂 Reads / Writes

- **Reads:** `docs/STATUS.md`, active test checklist
- **Writes:** nothing directly (the spawned subagent reports PASS/FAIL in chat, or writes `docs/test-results/` if asked)
