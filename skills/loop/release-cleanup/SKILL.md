---
name: release-cleanup
description: Runs the full phase/release completion checklist. Updates STATUS.md, CHANGELOG.md, version files, stale plan/spec files, and creates the git tag. Use when a phase completes, a PR merges, or a release ships.
---

# Release Cleanup

Run after every phase completion or release merge. Work top-to-bottom; tick each item.

## Step 1 — Determine release type

- **Phase only (no release):** do Steps 2-3, stop.
- **Patch / Minor / Major release:** do all steps.

## Step 2 — STATUS.md

- [ ] Update the phase header to reflect what just shipped and what's next
- [ ] Mark the version row shipped, if this project tracks versions on the roadmap
- [ ] Add a one-line Decision Log entry if the work produced an architectural decision. Pure feature work: skip.

## Step 3 — Stale plan/spec files

- [ ] Read `docs/plans/` and list every plan file for the completed phase
- [ ] Port durable insights to their permanent home first (behavior change → a reference doc, trade-off → an ADR, deferred scope → `docs/BACKLOG.md`)
- [ ] Delete the plan files

If only a phase completed (no version bump), commit and stop here.

## Step 4 — Release files (patch, minor, major only)

- [ ] `CHANGELOG.md` has the `## [X.Y.Z] — YYYY-MM-DD` entry (add now if missing)
- [ ] Version file (`package.json`, etc.) matches the release version
- [ ] Run this project's DoD command, zero errors
- [ ] If this project keeps per-minor release notes, create/append the entry for this line

## Step 5 — Git tag

```bash
# <default-branch> is this project's default branch, see CLAUDE.md
git log origin/<default-branch> --oneline -5
git tag -a vX.Y.Z <merge-commit-sha> -m "vX.Y.Z — <one-line description>"
git push origin vX.Y.Z
```

## Step 6 — Tracker issue

If this project tracks issues and the merge didn't auto-close it (only happens when the PR body contains `Closes #N`), close it manually with a comment pointing to the release.

## Quick-check: nothing stale?

- `docs/plans/` — empty or only future-phase plans remain
- `docs/STATUS.md` — phase header reflects current/next
- `CHANGELOG.md` — `[Unreleased]` section is empty
- Version file, CHANGELOG heading, and git tag all match

## 📂 Reads / Writes

- **Reads:** `docs/STATUS.md`, `docs/plans/`, `CHANGELOG.md`
- **Writes:** `docs/STATUS.md`, `CHANGELOG.md`, version file, `docs/releases/` (if used), deletes stale `docs/plans/*`
