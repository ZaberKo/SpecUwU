# SpecUwU

A chill, zero-CLI, pure-skill **Spec-as-Source** workflow for modern AI coding agents (Antigravity, Claude Code, Cursor, Codex, Pi, and any agent supporting `.agents/skills/`).

The `UwU` in **SpecUwU** stands for a relaxed, low-friction vibe — no CLI wrapper to install, no global agent-folder pollution, no brittle regex parsers, and no high-pressure walls of text. Just drop plain Markdown files (`spec/` + `.agents/skills/`) into a repository and let frontier models do what they already do best while keeping human decisions calm and clear.

## Core Ideas

- **Spec-as-Source (Intent Completeness + Design Freedom)**: `spec/` (`OVERVIEW.md`, `CONSTITUTION.md`, and `spec/specs/**`) defines every required behavior, external contract, project boundary, and incremental bug or requirement decision made during development — so any LLM building from `spec/` satisfies all required behavior without regressing past feedback, while leaving unconstrained UI styling and internal implementation choices free.
- **Stateless Agent Continuity**: Every agent session is disposable. All active state lives on disk (`spec/grill.md`, `spec/changes/<change-slug>/`, `- [ ]` / `- [x]` checkboxes in `tasks.md`, and clean Git checkpoints), so a fresh agent session can pick up mid-interview or mid-implementation without relying on prior chat memory.
- **Immutable Main Ledger Until Acceptance**: `spec/OVERVIEW.md`, `spec/CONSTITUTION.md`, and `spec/specs/**` stay strictly read-only during interviewing, planning, and coding, and are updated atomically only when you accept the finished change in `spec-sync`.

## Repository Layout

```text
.
├── AGENTS.md                           # Concise language & collaboration rules
├── .agents/skills/                     # 6 pure-Markdown skills (zero scripts)
│   ├── spec-grill/SKILL.md             # 1. Adaptive 3-layer interview & conflict check
│   ├── spec-bootstrap/SKILL.md         #    (Day-0 baseline capture for existing repos)
│   ├── spec-plan/SKILL.md              # 2. Change package planner (proposal + deltas + tasks)
│   ├── spec-apply/SKILL.md             # 3. Cohesive multi-commit implementation driver
│   ├── spec-verify/SKILL.md            # 4. Fresh-subagent live & ledger verification
│   └── spec-sync/SKILL.md              # 5. Post-acceptance ledger merge & archiving
└── spec/
    ├── OVERVIEW.md                     # [Main Ledger] Mission, glossary & capability map
    ├── CONSTITUTION.md                 # [Main Ledger] Stack allowlist, boundaries & taste
    ├── specs/<domain>/<capability>.md  # [Main Ledger] Accepted living specifications
    ├── grill.md                        # [Transient] Active pre-slug interview scratchpad
    └── changes/
        ├── <change-slug>/              # [In-Flight] proposal.md, delta specs/, tasks.md, grill.md
        └── archive/                    # [Archived] Completed or dropped change packages
```

## How It Flows

Skills are designed to auto-trigger from natural conversation — you do not need to memorize or manually invoke slash commands:

1. **Align (`spec-grill` / `spec-bootstrap`)**: Propose a feature, bug fix, or new project in plain language. The agent inspects disk facts first and interviews you **one focused topic at a time** in short, emoji-free turns (saving answers silently to `spec/grill.md`):
   - *Layer 1*: Open brainstorming on top-level intent, user roles, end-to-end flow, and scope boundaries.
   - *Layer 2*: Grounded convergence on product branches, edge cases, and spec conflicts.
   - *Layer 3*: An opt-in gate asking whether you want to discuss technical architecture together or leave internal details to the agent.
   *(On an existing codebase without specs, `spec-bootstrap` runs a read-only repository census first so you never repeat facts already in code.)*
2. **Plan (`spec-plan`)**: Once scope converges, the agent names `<change-slug>`, moves `spec/grill.md` into `spec/changes/<change-slug>/grill.md`, compiles `proposal.md` (including optional `## Global Updates`), 1:1 behavioral deltas under `specs/`, and `tasks.md`, creates a clean plan commit, and **stops for your approval**.
3. **Build & Verify (`spec-apply` + `spec-verify`)**: After approval, the agent implements the work across cohesive verified Git checkpoints (updating `spec/changes/<change-slug>/` first on any mid-flight feedback), then delegates a fresh-context verifier subagent (`spec-verify`) to exercise the real changed surface live, audit spec/ledger compliance and code/test quality, and clean up findings before **stopping for your acceptance**.
4. **Sync & Archive (`spec-sync`)**: Once you accept the result, `spec-sync` idempotently merges behavioral deltas and global updates into `spec/specs/`, `spec/OVERVIEW.md`, and `spec/CONSTITUTION.md`, moves the change folder to `spec/changes/archive/`, and commits.

## Quick Start

1. Use this repository as a template — or copy `.agents/skills/`, `spec/`, and (optionally) `AGENTS.md` into the root of any new or existing repository.
2. Open the repository in your AI coding agent and describe what you want to build (or ask to initialize specs for an existing codebase).

## Relationship to SpecOvO

**SpecUwU** and **[SpecOvO](https://github.com/ZaberKo/SpecOvO)** are sibling projects built around the same Spec-as-Source philosophy at two different scales:

- **SpecUwU** (`UwU` — chill, local, single-player): A standalone, zero-dependency skill suite that lives directly inside any repository for calm 1-on-1 development in your local IDE or CLI agent.
- **SpecOvO** (`OvO` — eyes wide open, team control plane): A full multi-agent Software Factory and orchestration service for teams — wiring chat threads, collaborative review docs and control tables, isolated `git worktree` sandboxes, and background coding/verification agent slots into a governed delivery pipeline (and itself bootstrapped and built using SpecUwU).
