---
name: pr-prep
description: Pre-flight checklist before opening a PR. Runs the project's DoD, verifies required PR content is in place, then generates the gh pr create command with the body pre-filled. Use when the user says "open a PR", "create PR", "ship this", or after a plan has been executed and is ready to merge.
---

# PR Prep

Run before every `gh pr create`. Works through a checklist then generates the command.

## Step 1 — Run DoD

Run this project's DoD command (from `CLAUDE.md`). Must be zero errors before continuing. If it fails, stop and report what's failing, don't proceed to the PR.

## Step 2 — Pre-flight checklist

Work through each item. Fix anything missing before continuing.

**Issue linkage** (if this project tracks issues)
- [ ] `Closes #N` appears in the PR body

**Docs in the same PR**
- [ ] `CHANGELOG.md` has a `## [X.Y.Z] — YYYY-MM-DD` entry for user-facing changes (if this project keeps one)
- [ ] `docs/STATUS.md` Decision Log has a one-liner if the PR produces an architectural decision. Pure feature PRs: skip.

**Impact-map** (only if this project has one, skip otherwise)
- [ ] List affected rows in the PR body, confirm each row's contract still holds

**Smoke test cases**
- [ ] List concrete user actions that verify the change
- [ ] Mark each as needing a deployed preview or a local dev server, whichever actually applies

## Step 3 — Generate the PR command

```bash
gh pr create \
  --title "type(scope): subject under 70 chars" \
  --body "$(cat <<'EOF'
## Summary
- bullet 1
- bullet 2

## Smoke test
- [ ] action 1
- [ ] action 2

Closes #N

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

## Branch rules

Follow this project's branch strategy and default branch name from `CLAUDE.md` (default recommendation: rebase onto the default branch before opening, merge via `--no-ff`, never fast-forward).

## After opening

Report to the user: the PR URL, the smoke test checklist, and a reminder to run `loop/release-cleanup` after it merges.

## 📂 Reads / Writes

- **Reads:** `CLAUDE.md`, `CHANGELOG.md`, `docs/STATUS.md`
- **Writes:** nothing directly (the `gh pr create` command it generates writes the PR)
