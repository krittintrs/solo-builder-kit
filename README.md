# solo-builder-kit

A personal SDLC kit for the Solo Builder Model: one person + AI subagents covering every software-development role, from a blank repo to a shipped release. Built by extracting a workflow that was actually run end-to-end on a real project, not designed in the abstract.

Two modes, one gate:

```
   ONE-TIME                          REPEATING
   ┌──────────────┐    gate     ┌────────────────────┐
   │ setup-kit    │ ─────────►  │ the loop           │ ──┐
   │ zero → live  │             │ (per task)         │ ◄─┘
   └──────────────┘             └────────────────────┘
```

## The Basic Workflow

**1. Setup, once.** Run `setup-kit`. New project → it interviews you on scale, primary actor, MVP, and stack, then writes `CLAUDE.md`, `docs/STATUS.md`, `docs/BACKLOG.md`, and materializes your three subagents. Existing project → it detects that, skips the interview, and just confirms + materializes the agents.

**2. Recap.** Activates at the start of every session. `loop/recap` reads `docs/STATUS.md` and tells you where things stand before you touch anything.

**3. Triage.** Pick one thing to do next. No kit skill here, use your triage prerequisite (see below), it's a generic problem that doesn't need project-specific logic.

**4. Read / Scope.** Understand before you plan. Use your `grill-with-docs` or `brainstorming` prerequisite, know what you want → grill it (stress-test); don't know yet → brainstorm it (explore).

**5. Plan.** Activates before any code gets written. `loop/plan` writes a disposable, step-by-step plan a cold executor can run without this session's context.

**6. Dev.** Activates once a plan exists. `loop/dev` spawns your project's `{{project}}-dev` subagent, isolated from this session's planning bias, to execute the plan.

**7. Review.** Activates after dev finishes. `loop/reviewer` spawns `{{project}}-reviewer`, fresh eyes on the diff using the `scrutinize` method, before anything ships.

**8. QA.** Activates once review is clean. `loop/qa` spawns `{{project}}-qa` to smoke-test the change in a browser (Playwright MCP if installed, manual walkthrough otherwise).

**9. Ship.** `loop/pr-prep` runs your DoD, checks the PR has what it needs, and generates the `gh pr create` command. After merge, `loop/release-cleanup` closes out STATUS, CHANGELOG, and the git tag.

Fail at any step → loop back into Read/Plan, not back to zero.

## Why subagents, not just skills, for dev/review/QA

Every step above passes an isolation test or it doesn't get a subagent: does it benefit from fresh eyes and no bias from the conversation so far, or does it need continuity (remembering what was just discussed)? Recap/triage/scope/plan need continuity, they stay in the main session. Dev/review/QA pass the isolation test, they're spawned as separate subagents, materialized once per project by `setup-kit` from the templates in `skills/setup/setup-kit/templates/`.

## Skills

### `skills/setup/`
| Skill | What it does |
|---|---|
| `setup-kit` | One-time project bootstrap. Run this first. |

### `skills/loop/`
| Skill | Step |
|---|---|
| `recap` | 2 — state-of-the-vibe summary |
| `plan` | 5 — disposable execution plan |
| `dev` | 6 — spawns the project's dev subagent |
| `reviewer` | 7 — spawns the project's reviewer subagent |
| `qa` | 8 — spawns the project's QA subagent |
| `pr-prep` | 9 — pre-flight checklist + PR command |
| `release-cleanup` | 9 — post-merge doc/version/tag cleanup |

Steps 3 (Triage) and 4 (Read/Scope) deliberately have no kit skill, they're already covered by generic prerequisites below, a project-specific wrapper would just proxy them with no added logic.

## Prerequisites

These aren't vendored into this kit, `setup-kit` checks for them and offers to install the real thing rather than shipping a copy that'll drift.

| Skill | Install | Verified against | Used by |
|---|---|---|---|
| `grill-with-docs`, `triage` | `npx skills add mattpocock/skills` | v1.1.0 | `loop/plan`, step 3 |
| `scrutinize` | `npx skills add thananon/9arm-skills` | commit `a1fc303` (no version tags in that repo) | `loop/reviewer` |
| `writing-plans`, `executing-plans`, `brainstorming` | `/plugin marketplace add obra/superpowers` | v6.1.1 | `loop/plan`, `loop/dev` |

See `CHANGELOG.md` when these are bumped.

## Install

```bash
npx skills@latest add krittintrs/solo-builder-kit
```

Then run `setup-kit` once in your target project before using anything under `loop/`.
