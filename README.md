# SpecUwU

A chill, zero-CLI, pure-skill **Spec-as-Source** workflow for modern AI coding agents (Antigravity, Claude Code, Cursor, Codex, Pi, OpenCode, and any agent supporting [Agent Skills](https://agentskills.io)).

The `UwU` in **SpecUwU** stands for a relaxed, low-friction vibe — no CLI wrapper to install, no global agent-folder pollution, no brittle regex parsers, and no high-pressure walls of text. Install the skills at the project level and let frontier models do what they already do best while keeping human decisions calm and clear.

## Installation (Project-Level Recommended)

Install directly into your target project with [`npx skills`](https://skills.sh) — using `-p` (`--project`) keeps everything scoped to your repository without touching global agent folders:

```bash
# Interactive project-level install (select your coding agent)
npx skills add ZaberKo/SpecUwU -p

# Non-interactive project-level install (all 7 skills)
npx skills add ZaberKo/SpecUwU -p -s '*' -a <agent> -y
# <agent>: antigravity, claude-code, cursor, codex, pi, windsurf, opencode, ...
```

To pull skill updates later within a project:

```bash
npx skills update -p
```

## Core Ideas

- **Spec-as-Source (Intent Completeness + Design Freedom)**: `spec/` (`OVERVIEW.md`, `CONSTITUTION.md`, and `spec/specs/**`) defines every required behavior, external contract, project boundary, and incremental bug or requirement decision made during development — so any LLM building from `spec/` satisfies all required behavior without regressing past feedback, while leaving unconstrained UI styling and internal implementation choices free.
- **Stateless Agent Continuity**: Every agent session is disposable. All active state lives on disk (`spec/grill.md`, `spec/changes/<change-slug>/`, `- [ ]` / `- [x]` checkboxes in `tasks.md`, and clean Git checkpoints), so a fresh agent session can pick up mid-interview or mid-implementation without relying on prior chat memory.
- **Immutable Main Ledger Until Acceptance**: `spec/OVERVIEW.md`, `spec/CONSTITUTION.md`, and `spec/specs/**` stay strictly read-only during interviewing, planning, and coding, and are created or updated atomically only when you accept the finished change in `spec-sync`.

## Included Skills

```text
skills/
├── spec-grill/      # Adaptive 3-layer interview & conflict check
├── spec-bootstrap/  # Day-0 baseline capture for existing codebases
├── spec-plan/       # Change package planner (proposal + deltas + tasks)
├── spec-apply/      # Cohesive multi-commit implementation driver
├── spec-verify/     # Fresh-subagent live & ledger verification
├── spec-sync/       # Post-acceptance ledger merge & archiving
└── spec-reconcile/  # Periodic out-of-band ledger reconciliation
```

## Runtime `spec/` Structure (Generated in Your Project)

You do not need to pre-create `spec/` manually — the skills generate and maintain it inside your project as you work:

```text
spec/
├── OVERVIEW.md                     # [Main Ledger] Mission, glossary & capability map
├── CONSTITUTION.md                 # [Main Ledger] Stack allowlist, boundaries & taste
├── specs/<domain>/<capability>.md  # [Main Ledger] Accepted living specifications
├── grill.md                        # [Transient] Active pre-slug interview scratchpad
└── changes/
    ├── <change-slug>/              # [In-Flight] proposal.md, delta specs/, tasks.md, grill.md
    └── archive/                    # [Archived] Completed or dropped change packages
```

## How It Flows

Skills auto-trigger from natural conversation — no manual slash commands required:

1. **Align (`spec-grill` / `spec-bootstrap`)**: Describe a feature, bug fix, or new project in plain language. The agent checks disk facts first and interviews you **one focused topic at a time** in short, emoji-free turns (saving answers silently to `spec/grill.md`):
   - *Layer 1*: Open brainstorming on top-level intent, user roles, end-to-end flow, and scope boundaries.
   - *Layer 2*: Grounded convergence on product branches, edge cases, and spec conflicts.
   - *Layer 3*: An opt-in gate asking whether you want to discuss technical architecture together or leave internal details to the agent.
   *(On an existing codebase without `spec/`, `spec-bootstrap` runs a read-only repository census first so you never repeat facts already in code.)*
2. **Plan (`spec-plan`)**: Once scope converges, the agent names `<change-slug>`, moves `spec/grill.md` into `spec/changes/<change-slug>/grill.md`, compiles `proposal.md` (including optional `## Global Updates`), 1:1 behavioral deltas under `specs/`, and `tasks.md`, creates a clean plan commit, and **stops for your approval**.
3. **Build & Verify (`spec-apply` + `spec-verify`)**: After approval, the agent implements the work across cohesive verified Git checkpoints (updating `spec/changes/<change-slug>/` first on any mid-flight feedback), then delegates a fresh-context verifier subagent (`spec-verify`) to exercise the real changed surface live, audit spec/ledger compliance and code/test quality, and clean up findings before **stopping for your acceptance**.
4. **Sync & Archive (`spec-sync`)**: Once you accept the result, `spec-sync` creates or idempotently merges behavioral deltas and global updates into `spec/specs/`, `spec/OVERVIEW.md`, and `spec/CONSTITUTION.md`, moves the change folder to `spec/changes/archive/`, and commits.

*Out-of-band ledger upkeep (`spec-reconcile`)*: Every once in a while, ask your agent to reconcile `spec/` — it cross-checks past conversations, `spec/changes/archive/`, and recent commits/code to surface stale clauses and confirmed decisions that never landed in `spec/`, updating the main ledger cleanly after your confirmation.

## Relationship to SpecOvO

**SpecUwU** and **[SpecOvO](https://github.com/ZaberKo/SpecOvO)** are sibling projects built around the same Spec-as-Source philosophy at two different scales:

- **SpecUwU** (`UwU` — chill, local, single-player): A standalone, zero-dependency skill suite installed directly into any project for calm 1-on-1 development in your local IDE or CLI agent.
- **SpecOvO** (`OvO` — eyes wide open, team control plane): A full multi-agent Software Factory and orchestration service for teams — wiring chat threads, collaborative review docs and control tables, isolated `git worktree` sandboxes, and background coding/verification agent slots into a governed delivery pipeline (and itself bootstrapped and built using SpecUwU).
