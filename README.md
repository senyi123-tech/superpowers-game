<div align="center">

# 🎮 Game Dev Skills Workflow

### Claude Code Skills for Game Development

[![Claude Code](https://img.shields.io/badge/Claude-Code-7C3AED?style=flat-square&logo=anthropic)](https://claude.ai/code)
[![Vanilla JS](https://img.shields.io/badge/Vanilla-JS-F7DF1E?style=flat-square&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Vite](https://img.shields.io/badge/Vite-6.4-646CFF?style=flat-square&logo=vite)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=node.js)](https://expressjs.com/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=flat-square)](LICENSE)

**A structured AI workflow for game development — from idea to verified code.**

**English** | [简体中文](README_CN.md)

</div>

---

## Overview

This is a set of [Claude Code](https://claude.ai/code) skills designed for game development. Inspired by the [superpowers](https://github.com/nichochar/superpowers) skills system, it provides a complete pipeline from game design to verified implementation.

The workflow is tailored for the **Chongzhen Simulator** project (Vanilla JS + Vite + Express + Leaflet + sql.js), but the patterns apply to any browser-based game.

Each skill has a **single Iron Law** — one non-negotiable rule that governs the entire skill.

## Pipeline

```
User Idea
    │
    ▼
┌──────────────────────┐
│  using-game-workflow  │  ← Meta-router: picks the right skill
└──────────┬───────────┘
           │
     ┌─────┼─────┬──────────┐
     ▼     ▼     ▼          ▼
   Design Architect Implement Verify
   Skill  Skill   Skill     Skill
     │     │      │          │
     ▼     ▼      ▼          ▼
   GDD   Blueprint Code+Tests Pass/
   Spec  Doc      +Memory    Revise
```

## Skills

| # | Skill | Role | Iron Law | Input → Output |
|---|-------|------|----------|----------------|
| 0 | [`mingdev`](using-game-workflow/SKILL.md) | Meta | IF A GAME SKILL APPLIES, YOU MUST INVOKE IT | Task → Route to correct skill |
| 1 | [`mingdev:game-brainstorming`](game-brainstorming/SKILL.md) | Designer | MECHANICS OVER IDEAS | Idea → `docs/game-specs/` GDD |
| 2 | [`mingdev:game-architecture`](game-architecture/SKILL.md) | Architect | MACHINE-TO-MACHINE CONTRACTS | GDD → `docs/game-blueprints/` Blueprint |
| 3 | [`mingdev:game-implementation`](game-implementation/SKILL.md) | Lead Programmer | READ BEFORE WRITE | Blueprint → Code + Tests + Memory |
| 4 | [`mingdev:game-verification`](game-verification/SKILL.md) | QA | NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION | Code → Verified / Revise |

## Directory Structure

```
游戏开发skills/
├── README.md                              ← You are here
├── README_CN.md                           ← Chinese version
├── 参考命令.md                              ← Role definitions (Planner / Architect / Programmer)
│
├── using-game-workflow/
│   └── SKILL.md                           ← Meta-router skill
│
├── game-brainstorming/
│   ├── SKILL.md                           ← Design skill (Socratic inquiry → GDD)
│   └── references/
│       └── gdd-template.md               ← GDD document template
│
├── game-architecture/
│   ├── SKILL.md                           ← Architecture skill (GDD → Blueprint)
│   └── references/
│       └── architecture-patterns.md       ← Project architecture patterns
│
├── game-implementation/
│   ├── SKILL.md                           ← Implementation skill (Blueprint → Code)
│   └── references/
│       └── coding-standards.md            ← Project coding standards
│
└── game-verification/
    └── SKILL.md                           ← Verification gate (Tests + Balance + Security)
```

## Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/code) CLI, desktop app, or VS Code extension
- Project with the `游戏开发skills/` directory in the project root

### Two Ways to Invoke

**1. Explicit `/` command:**
```
/mingdev:game-brainstorming
> I want to add an "impeachment system" where ministers can impeach each other
```

**2. Auto-routing (describe your need):**
```
> I want to add a new game system for minister impeachment
Claude detects game dev task → loads mingdev:game-brainstorming automatically
```

Both methods work. `/` commands are direct; auto-routing is conversational.

## Standard Workflow

### Step 1: Design (`game-brainstorming`)

Claude asks Socratic questions to refine your idea:
- What player emotion is this targeting?
- What does the player actually DO?
- How does it interact with existing systems?
- What's the MVP scope?

**Output:** `docs/game-specs/YYYY-MM-DD-feature-gdd.md`

**You must review and approve the GDD before proceeding.**

### Step 2: Architecture (`game-architecture`)

Claude reads the GDD and produces a technical blueprint:
- Module boundaries + file manifest
- Interface contracts (function signatures, data shapes)
- Data flow sequence diagrams (Mermaid)
- Integration points with existing systems

**Output:** `docs/game-blueprints/YYYY-MM-DD-feature-blueprint.md`

**You must review and approve the blueprint before proceeding.**

### Step 3: Implementation (`game-implementation`)

Claude implements code per the blueprint. **Choose execution mode:**

| Mode | How | Best For |
|------|-----|----------|
| **Subagent-Driven** (recommended) | Fresh subagent per task, two-stage review after each | Multi-file, independent modules |
| **Inline** | Sequential in current session, review checkpoints | Tightly coupled changes, small features |

**Two-stage review per task:**
1. Spec Compliance — does code match the blueprint?
2. Code Quality — input validation, LLM safety, test coverage, style

Both stages must pass before the next task starts.

**Output:** Code files + test files + `docs/game-memory.md` update

### Step 4: Verification (`game-verification`)

Final gate before merge:
- Run all tests (vitest + jest)
- Code quality review (correctness, defensive coding, performance, style)
- Game-specific checks (numerical balance, exploit detection, LLM safety)
- Security review (API keys, XSS, save data validation)

**Output:** P0-P3 issue report. P0/P1 must be fixed before merge.

### Step 5: Done

```
Verification complete. All tests pass, no critical issues. Ready to merge.
```

## Quick Reference

| Situation | Skill to Use |
|-----------|-------------|
| "I want to add a new game system" | `mingdev:game-brainstorming` |
| "Design the architecture for X" | `mingdev:game-architecture` |
| "Implement this feature" | `mingdev:game-implementation` |
| "Fix this bug" | `mingdev:game-implementation` (debug mode) |
| "Review / balance / test this code" | `mingdev:game-verification` |
| "Is this ready to merge?" | `mingdev:game-verification` |
| "The game balance feels off" | `mingdev:game-verification` (balance check) |
| "How should we structure code for X?" | `mingdev:game-architecture` (explore mode) |

## Execution Modes

The implementation skill supports two execution modes, similar to superpowers' `subagent-driven-development` vs `executing-plans`:

| Mode | superpowers Equivalent | Description |
|------|----------------------|-------------|
| **Subagent-Driven** | `subagent-driven-development` | Fresh agent per task, isolated context, two-stage review |
| **Inline** | `executing-plans` | Current session, sequential, review checkpoints |

### Per-Task Review (Subagent-Driven Mode)

Each task goes through two review stages before the next task starts:

```
Task N: Implementer → Spec Review → Quality Review → ✅ Complete
                                                       │
Task N+1: Implementer → Spec Review → Quality Review → ✅ Complete
```

### Final Verification Gate

After all tasks complete, `game-verification` runs cross-module checks that per-task reviews can't catch:

| Layer | Where | Catches |
|-------|-------|---------|
| Per-task spec review | `game-implementation` | Wrong interface, missing requirements |
| Per-task quality review | `game-implementation` | Bad validation, style issues, missing tests |
| **Final verification** | **`game-verification`** | **Cross-module bugs, balance, exploits, security** |

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | Vanilla JavaScript ES6+ | Modular architecture, no framework |
| Backend | Node.js + Express | LLM API proxy server |
| AI Engine | Xiaomi MiMo v2.5-pro | Dynamic narrative generation |
| Build | Vite 6.4.2 | Dev server, HMR, build |
| Testing | Vitest 3.0 / Jest 30.3 / Playwright 1.60 | Unit + integration + E2E |
| Map | Leaflet.js 1.9.4 + TopoJSON 3.1.0 | Interactive vector map |
| Database | sql.js (SQLite) + localStorage | Save game persistence |
| Data | Static JSON files | Characters, policies, provinces, stories |

## Relationship with superpowers

This workflow is **fully independent** from the superpowers skills system. Both can coexist:

- **Game dev tasks** → Use skills in `游戏开发skills/`
- **General dev tasks** (git worktrees, TDD discipline, code review flow) → Use superpowers skills

## License

The game dev skills workflow is part of the Chongzhen Simulator project.

Secondary development content: **All Rights Reserved** (Copyright 2026, kenson).
Commercial use, modification, and redistribution prohibited without written authorization.
