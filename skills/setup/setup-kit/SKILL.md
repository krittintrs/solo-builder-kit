---
name: setup-kit
description: Configure a repo for solo-builder-kit — one-time project bootstrap. Runs the 4.1 Frame interview for a brand-new project, or a lighter confirm pass for an existing one, then writes CLAUDE.md/STATUS.md/BACKLOG.md, materializes the 3 subagents, and checks prerequisites. Run once before using any loop/ skill.
disable-model-invocation: true
---

# Setup Kit

Scaffold the per-repo configuration every `loop/` skill assumes exists: `CLAUDE.md`, `docs/STATUS.md`, `docs/BACKLOG.md`, and the three `{{project}}-dev/-reviewer/-qa` subagents.

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write. Don't literally string-replace `{{PLACEHOLDER}}` tokens in the templates, read them and write a customized version that fits this project.

## Step 0 — Explore

Look at the current repo before assuming anything:

- Does `CLAUDE.md` already exist? Does it already have an "Agent Team" / subagent section?
- Does `docs/STATUS.md` exist? Read it if so, don't overwrite silently.
- `git remote -v` — what's the repo host, if any.
- **Default branch** — if the repo already has commits, this is a fact, not a decision: `git symbolic-ref refs/remotes/origin/HEAD` (or `git branch --show-current` if there's no remote yet). Don't ask an existing project what its default branch is, look it up.
- Stack signals: `package.json`, framework config files, a `supabase/` folder, etc.
- Is `.claude/agents/` already populated?

**If `CLAUDE.md` and `docs/STATUS.md` both already exist and look substantive:** this is an **existing project**. Skip Step 1 (Frame interview) entirely, go to Step 2 with a "confirm, don't ask from scratch" posture.

**Otherwise:** this is a **new project**. Run Step 1 in full.

<!-- No solo-vs-team branch here. The user hasn't decided whether this kit should also support a
     team/multi-human mode (file-ownership + escalation rules).
     Don't ask about it, don't build it. Revisit when they've decided. -->

## Step 1 — Frame interview (new project only)

One section at a time. Lead with your recommended answer so the user can accept it in a word.

**A. Scale.** personal / internal / public — the one decision that cascades into auth, multi-tenancy, and the security bar.

**B. Primary actor + main flow.** Name the primary actor and their main flow now. Secondary actors come later. This stops the dev agent from silently guessing access rules.

**C. MVP + definition of done.** User stories + priority + what "done" looks like for v1.

**D. Stack.** Pick a kit, don't deliberate item-by-item:

| Kit | Framework | Host | DB / Auth | Pick when |
|---|---|---|---|---|
| 1. Modern default | Next.js | Vercel | Supabase | default for almost everyone |
| 2. Beginner all-in-one | Next.js / plain HTML | Firebase Hosting | Firebase | simple document-shaped data, fine with Google lock-in |
| 3. Lightweight SPA | Vite + React | Vercel | Supabase | client-heavy, or want a clean frontend/backend split |

**E. Default branch name.** Since this is a brand-new repo, there's no fact to look up, ask directly. Recommend `main` unless the user has a reason to use something else (e.g. `master` for consistency with an older personal convention).

After Frame is settled, don't execute the 4.1 Step B build-out (claiming a URL, wiring the DB) yourself, that phase is deliberately hands-on. Instead write it as the first roadmap items in `STATUS.md` (see Step 3): claim URL → model hardest problem on mocks → wire real DB (timing depends on Scale) → iterate features.

## Step 2 — Existing project confirm pass

Present what Step 0 detected (stack, scale signals, current phase from `STATUS.md`) in one short summary. Ask the user to correct anything that's wrong. Don't re-ask Frame questions whose answers are already implemented in code.

## Step 3 — Write the docs

Using `templates/CLAUDE.template.md`, `templates/STATUS.template.md`, `templates/BACKLOG.template.md`:

- **New project:** write all three from scratch, filled in from Step 1's answers.
- **Existing project:** don't overwrite. If `CLAUDE.md` is missing the Agent Team / Doc System sections, offer to append them. If `STATUS.md`/`BACKLOG.md` don't exist, offer to create them (see `docs/status-backlog-format.md` in this kit for the target shape existing projects should migrate toward).

## Step 4 — Materialize the 3 subagents

Read `templates/dev.template.md`, `templates/reviewer.template.md`, `templates/qa.template.md`. For each, write a filled-in copy to `.claude/agents/{{project-slug}}-{dev,reviewer,qa}.md`, substituting the project's real architecture rules (pulled from the `CLAUDE.md` you just wrote or confirmed), stack, DoD command, and test command.

If the project also targets another harness that reads `.agent/agents/` (Antigravity, Cursor, etc.), write there instead and symlink `.claude/agents -> ../.agent/agents`, matching the dual-tool convention some solo-builder-kit projects use. Ask if unsure.

## Step 5 — Prerequisite check (version-pinned, no vendoring)

Check for these, each `loop/` skill depends on at least one:

| Skill | Source | Verified against | Used by |
|---|---|---|---|
| `grill-with-docs` / `triage` | `npx skills add mattpocock/skills` | v1.1.0 | `loop/plan`, triage step (no kit skill) |
| `scrutinize` | `npx skills add thananon/9arm-skills` | commit `a1fc303` (no version tags in that repo) | `loop/reviewer` |
| `writing-plans` / `executing-plans` / `brainstorming` | `/plugin marketplace add obra/superpowers` | v6.1.1 | `loop/plan`, `loop/dev` |

If any are missing, or present at a version this kit wasn't verified against (see this kit's `CHANGELOG.md` for the last-verified versions), warn explicitly and offer to run the install command above. Don't copy these skills' content into the project, that creates a stale fork.

## Step 6 — Report

Tell the user:
- Which files were created vs. updated
- Which of the 3 agents were materialized, and where
- Any prerequisite warnings from Step 5
- The suggested next step: run `loop/recap` (new project: nothing to recap yet, so suggest `loop/plan` for the first task instead)
