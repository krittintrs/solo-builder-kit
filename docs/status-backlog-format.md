# STATUS & BACKLOG format

The convention `setup-kit` scaffolds and `loop/recap`, `loop/plan`, and `loop/release-cleanup` all assume. Derived by comparing several real solo/small-team projects, each of which had independently evolved its own status convention with no shared template, this is the merged result.

## Roadmap: board + table, kept in sync by discipline

Both representations live in the same file (`STATUS.md`). Not auto-derived from each other, kept in sync by an explicit rule in whichever skill edits the roadmap.

- **Board** (ASCII, bucket-grouped) — the roadmap-at-a-glance view. Buckets: `DONE / READY / IN REVIEW / IN PROGRESS / BLOCKED / MILESTONE GATE / PARKED`. `Impact` and `Who` are inline tags (`(minor) ... · Agent`). Blocking edges drawn with `◄──` arrows.
- **Table** — the triage/sort view, columns `Impact | Issue | Description | Blocked by | Who | Status`. Stays at **parent-issue granularity**, an epic gets one row, not one row per sub-task.
- **Epics** (issues with 3+ interdependent sub-tasks) get a **nested indent tree** inline in their bucket instead of being flattened into the top-level board, a flat bucket layout can't show a multi-level chain or a diamond dependency once it crosses bucket boundaries. Example:

  ```
  IN PROGRESS ⚙️  (epic)
   #29  (minor) Loans revamp · Agent
     │
     ├─✅ #29a  DB schema: peer_settled + settlement_date
     │     │
     │     ├─🟢 #29b  RPC: atomic settle-loan
     │     ├─🟢 #29c  Service: peer_settled bucket + sort
     │     │     │
     │     │     ├─⛔ #29d  UI: Peer Settled bucket component      ◄ #29c
     │     │     └─────┴─⛔ #29e  UI: co-settle multi-peer         ◄ #29b + #29d
     │     │
     │     ├─🟢 #29f  UI: settlement date picker
     │     └─🟢 #29g  Golden snapshot tests                       ◄ #29c
  ```

- **Issue tracking itself** (GitHub Issues vs. a local markdown tracker) is out of scope here, that's a project-setup decision, not this convention's.

## Decision log

Columns: `Date | Decision | Rationale | By`, keep Rationale as its own column, don't fold it into the Decision text, the point is a Decision column you can skim, with Rationale read only on demand.

- **Location:** inline in `STATUS.md` by default. Split to a separate `DECISION-LOG.md` once it passes **~15-20 rows or STATUS.md exceeds ~150 lines**, a concrete trigger, not a vibe call.
- **`By` values** are whoever's actually in the room, roles (Dev/User/Reviewer) for solo AI-native projects, named people for team projects. Not a fixed enum.
- Keep a `→ ADR-000N` escalation link when a decision graduates to a full ADR.
- A **numbered, revisable spec-decision doc** (items get inline-revised later, marked locked/parked) is a **different genre**, not a decision log. Decision log = flat chronological receipt; that other thing = a living scope/spec record.

## Unique sections: an optional-module library, not separate STATUS genres

Fold project-specific needs into optional sections rather than forking the whole format per project type:

- **Impact-map** — only for systems with cross-cutting invariants worth protecting (a registry of every user-visible number + the contract that governs it).
- **Infra / architecture facts** — deploy IDs, monorepo gotchas, ops runbook knowledge.
- **"Waiting on others"** — external non-engineering blockers (client creds, designer deliverables), an optional STATUS section, not a separate file.
- **Sub-status docs** — for a project with sub-tracks (e.g. per-student progress in a curriculum repo), just reuse the same STATUS format recursively, not a bespoke structure.

## Backlog skeleton

Depth of detail per row is intentionally NOT standardized, it scales with project complexity. What *is* shared:

- **Filename: `BACKLOG.md`** (not `IDEAS.md` or similar).
- Non-active-development caveat at the top + "promote to STATUS.md roadmap, then delete here" rule.
- **Grouped, not flat**, by theme/priority or by timing/occasion, project's choice.
- **A "Removed / Done" audit section at the bottom**, prevents re-litigating ideas already rejected or shipped.

## Doc system (the 4th pillar)

Distinct from the STATUS/BACKLOG convention above, that's progress-tracking ("what's the state of the work"), this is the architecture/domain/reference layer ("what the system actually is"). Most of it is already solved by existing skills, not something to redesign per project:

- **CONTEXT.md (domain glossary) + ADRs** — generic. A domain-modeling / setup skill from your prerequisites (see this kit's README) sets this up. Nothing new to design here.
- **Design docs** (principles doc + a values/tokens doc, tokens win on conflict) — NOT generic, only relevant to UI-facing projects. Treat as an **optional module**, same pattern as the STATUS optional-module library above.
- **An impact-map file** — already has a home, it's one of the STATUS optional modules, not a separate concern.
- **`CLAUDE.md` itself** — not a 5th pillar, it's the binding artifact. It references this convention, the subagent roster, and the project's own architecture rules plus whichever optional modules apply. One constitution file per project, not a pile of loose parts to assemble each time.
- **Branch/merge strategy + approval policy** — fully specified inside `CLAUDE.md`'s own sections (see `templates/CLAUDE.template.md`), nothing orphaned.
