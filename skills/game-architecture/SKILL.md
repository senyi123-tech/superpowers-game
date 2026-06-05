---
name: mingdev:game-architecture
description: Use when a GDD spec exists and needs to be translated into a technical architecture blueprint — module boundaries, data structures, interface contracts, and file organization for the Chongzhen Simulator project.
---

# Game Architecture

**Announce at start:** "I'm using mingdev:game-architecture to design the architecture for [feature]."

## Overview

Translate Game Design Documents into technical blueprints. Adapts the Architect role: produce module boundaries, data contracts, and file structure — never write business implementation code.

**Iron Law: MACHINE-TO-MACHINE CONTRACTS. Every module boundary must have explicit interface definitions (function signatures, data shapes, event contracts) before any code is written.**

## When to Use

```dot
digraph when_to_use {
    "Have GDD spec?" [shape=diamond];
    "Need technical design?" [shape=diamond];
    "game-architecture" [shape=box style=filled fillcolor=lightblue];
    "Ready to code?" [shape=diamond];
    "game-implementation" [shape=box];
    "No spec yet?" [shape=diamond];
    "game-brainstorming" [shape=box];

    "Have GDD spec?" -> "Need technical design?" [label="yes"];
    "Have GDD spec?" -> "No spec yet?" [label="no"];
    "Need technical design?" -> "game-architecture" [label="yes"];
    "Need technical design?" -> "Ready to code?" [label="already has blueprint"];
    "Ready to code?" -> "game-implementation" [label="yes"];
    "No spec yet?" -> "game-brainstorming" [label="need spec first"];
}
```

**Use when:**
- GDD spec exists and needs technical decomposition
- New system needs module design before implementation
- User asks "how should we structure the code for X?"
- Refactoring a system that has grown unwieldy

**Do NOT use when:**
- No GDD spec exists → use `game-brainstorming` first
- Small bug fix → use `game-implementation` directly
- Just need code review → use `game-verification`

## HARD-GATE

**Do NOT write implementation code.** This skill produces architecture blueprints only. Business logic belongs in `game-implementation`.

## Mandatory Reading ⛔ BLOCKING

Before designing anything:
1. **Read the GDD spec** — `docs/game-specs/<feature>-gdd.md`
2. **Read existing architecture** — scan `ChongzhenSim/js/systems/` for related modules
3. **Read project patterns** — check how similar systems are structured (e.g., `coreGameplaySystem.js` for game systems, `courtView.js` for UI modules)
4. **Read game algorithms** — `游戏算法.md` for existing formulas and data flows

If the GDD doesn't exist, STOP and invoke `game-brainstorming`.

## The Process

### Phase 1: Entity Extraction

From the GDD, identify:
- **Entities** — data objects (Troop, Province, Policy, Minister, etc.)
- **Controllers** — logic processors (CombatResolver, PolicyEngine, etc.)
- **Events** — system communication (turnStart, battleResolved, loyaltyChanged)
- **Data Sources** — JSON configs, runtime state, LLM responses

### Phase 2: Module Design

For each module, define:

```markdown
## Module: [name]
**File:** `js/systems/[name].js`
**Responsibility:** [one sentence — what it does, nothing more]
**Depends on:** [list of other modules/data]
**Exposes:** [public API — function signatures]
**State:** [what it reads/writes from global state]
```

**Project-specific patterns to follow:**
- Game systems → `js/systems/` (e.g., `turnSystem.js`, `haremSystem.js`)
- UI views → `js/ui/` (e.g., `nationView.js`, `courtView.js`)
- API calls → `js/api/` (e.g., `llmStory.js`, `saveClient.js`)
- Rigid mode → `js/rigid/` (e.g., `engine.js`, `mechanisms.js`)
- Static data → `data/*.json`
- Styles → `css/modules/*.css`

### Phase 3: Interface Contracts

Define explicit contracts between modules:

```javascript
// Example: Combat system interface
/**
 * @param {Object} attacker - { troopType, count, morale, training }
 * @param {Object} defender - { troopType, count, morale, terrain }
 * @returns {Object} - { victory: boolean, losses: { attacker, defender }, events: string[] }
 */
function resolveCombat(attacker, defender) { ... }
```

**For LLM integration points**, define:
- Request context shape (what data goes to the LLM)
- Response parsing rules (how to extract effects from LLM text)
- Fallback behavior (what happens when LLM fails)

### Phase 4: Data Flow Mapping

Create a Mermaid sequence diagram for the primary use case:

```mermaid
sequenceDiagram
    Player->>UI: Click action
    UI->>System: Call systemMethod()
    System->>State: Read game state
    System->>LLM: Generate narrative (if needed)
    LLM-->>System: Response + effects
    System->>State: Apply effects
    System->>UI: Return result
    UI->>Player: Display feedback
```

### Phase 5: Blueprint Documentation

**Silent Writing** — write blueprint directly to file:
- Save to `docs/game-blueprints/YYYY-MM-DD-<feature>-blueprint.md`
- Chat summary: "Blueprint saved. Ready for implementation with `game-implementation`."

## Blueprint Document Structure

```markdown
# [Feature Name] — Architecture Blueprint

## Overview
2-3 sentences: what this builds and the architectural approach.

## Module Map
[Mermaid class diagram or component diagram]

## Modules
### Module: [name]
[Interface contract, dependencies, responsibility]

### Module: [name]
[...]

## Data Structures
[JSON schemas for key data objects]

## Data Flow
[Mermaid sequence diagram for primary use case]

## State Changes
[What global state fields are added/modified]

## LLM Integration Points
[Request/response shapes, prompt construction, fallback behavior]

## File Manifest
| Action | Path | Purpose |
|--------|------|---------|
| Create | `js/systems/x.js` | ... |
| Modify | `js/ui/yView.js` | Add section for ... |
| Create | `data/x.json` | Initial data config |

## Testing Strategy
[What needs unit tests, what needs integration tests]

## Migration Notes
[If modifying existing code, what changes and what stays compatible]
```

## Architectural Constraints

**Pragmatism over purity:**
- No global event bus for tightly coupled logic — use direct function calls
- Follow existing patterns — if `coreGameplaySystem.js` uses a flat function style, new systems should too
- `[SerializeField]` equivalent: expose config via `data/*.json`, not hardcoded values

**Data separation:**
- Static config → `data/*.json` files
- Runtime state → `state.js` global state object
- LLM context → built in `js/api/requestContext.js`

**File size awareness:**
- Existing codebase has files up to 117KB (`coreGameplaySystem.js`)
- New modules should target < 30KB
- If a module exceeds 50KB, split by responsibility

## Red Flags — STOP

- Writing implementation code (this is architecture, not coding)
- Designing for hypothetical future features (YAGNI)
- Ignoring existing project patterns ("I'll do it differently")
- Skipping the mandatory reading step
- Creating interfaces that no existing code can consume
- Over-engineering (abstract factory pattern for a 3-function module)

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I'll figure out the interface as I code" | Untyped interfaces = integration bugs. Define first. |
| "This module is simple, no blueprint needed" | Simple modules interact with complex ones. Document the boundary. |
| "The existing code is messy, I'll start fresh" | Follow existing patterns. Refactor separately if needed. |
| "We don't need data flow diagrams" | Diagrams catch design flaws before they become code bugs. |
| "Just put everything in one file" | 117KB files are the problem, not the solution. Split by responsibility. |

## Quick Reference

| Task | Action |
|------|--------|
| New game system | Full Phase 1-5 |
| Extend existing system | Read existing code → Phase 2-5 (skip 1) |
| Refactor large module | Phase 1 (extract entities) → Phase 2 (split design) → Phase 5 |
| "How should X be structured?" | Phase 1-2 only (exploratory) |

## Terminal State

After blueprint is written and approved:

> "Architecture complete. Next step: `mingdev:game-implementation` to build the system."

**Do NOT invoke `mingdev:game-implementation` until the user has reviewed and approved the blueprint.** `mingdev:game-implementation` is the ONLY next step.
