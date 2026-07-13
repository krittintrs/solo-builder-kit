---
name: plan
description: Writes an implementation plan for this project. Enforces the correct save path, naming convention, DoD block, and issue reference. Use when the user says "write a plan", "plan this", or before any multi-step feature or fix begins.
---

# Plan

Writes a disposable execution plan that a cold executor (a subagent, another AI tool, or future-you) can run step-by-step without needing context from this session.

## Before writing

Collect these — ask if any are missing:

1. **Issue reference** — the tracker ID this plan delivers, if this project tracks issues
2. **Slug** — determines the filename (include a version if the project uses semver phases)
3. **Scope** — what changes, what stays untouched
4. **Does it touch the project's core logic layer?** — if this project has an optional-module contract doc (an IMPACT-MAP or equivalent), yes → that section is required below

## Save path + naming

```
docs/plans/PLAN-slug.md
```

or, for projects using semver phases: `docs/plans/PLAN-vX.Y-slug.md`. Never save anywhere else (not to a generic skills-plugin scratch folder).

## Required sections (in order)

### 1. Header
```md
# [Feature] Implementation Plan

**Issue:** #N (if applicable)
**Goal:** one sentence
**Architecture:** 2-3 sentences on approach
```

### 2. Global Constraints
Pull the Core Architecture bullets straight from this project's `CLAUDE.md` — every task inherits them.

### 3. File Map
Which files are created or modified and what each is responsible for. Lock this before writing tasks.

### 4. Tasks
Use `superpowers:writing-plans` task structure (prerequisite skill, see this kit's README): checkbox steps, actual code in every code step, exact commands with expected output, commit at the end of each task.

### 5. DoD block (always include)
```md
## Definition of Done

<this project's DoD command, from CLAUDE.md>
```
Zero errors. All tests green.

### 6. Impact-map section (only if this project has one)
```md
## Impact Map

Affected rows: [list]
Contract still holds? [confirm yes/no per row]
```

## After writing

Tell the user the file path, and the suggested handoff line: *"Execute `docs/plans/PLAN-slug.md` task by task using `superpowers:executing-plans`."*

## 📂 Reads / Writes

- **Reads:** `CLAUDE.md`, `docs/STATUS.md`, any tracker issue referenced
- **Writes:** `docs/plans/PLAN-*.md`
