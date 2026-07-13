# Changelog

All notable changes to this repo are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.0] — 2026-07-13

### Added
- `setup-kit`: one-time project bootstrap (new-project Frame interview + existing-project confirm pass), materializes the three project subagents and checks prerequisites.
- `loop/` skills: `recap`, `plan`, `dev`, `reviewer`, `qa`, `pr-prep`, `release-cleanup`.
- Agent + doc templates under `skills/setup/setup-kit/templates/`.
- `docs/status-backlog-format.md`: the STATUS/BACKLOG convention and doc-system pillar, ported from a real project's `dev-workflow.md`.
- `.claude-plugin/plugin.json` for `npx skills` group listing.

### Prerequisites verified against
- `mattpocock/skills` v1.1.0
- `thananon/9arm-skills` @ `a1fc303` (2026-06-14) — no version tags exist in this repo, pinned by commit instead
- `obra/superpowers` v6.1.1

### Deliberately out of scope
- Solo-vs-team branch in `setup-kit` — not yet decided whether this kit should support a multi-human team mode.
- Escalation/file-ownership matrix, parked as a future optional module.
