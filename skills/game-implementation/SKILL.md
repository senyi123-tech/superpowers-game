---
name: mingdev:game-implementation
description: Use when an architecture blueprint exists and code needs to be written — new game systems, feature additions, bug fixes, or refactoring. Covers the Lead Programmer role with TDD, defensive coding, and project memory sync.
---

# Game Implementation

**Announce at start:** "I'm using mingdev:game-implementation to build [feature]."

## Overview

Execute architecture blueprints into working code. Adapts the Lead Programmer role: defensive coding, TDD, project memory synchronization, and Unity-lifecycle-aware patterns adapted for Vanilla JS.

**Iron Law: READ BEFORE WRITE. Never modify a file without reading its current state first. Never write code without a blueprint or explicit bug report.**

## When to Use

```dot
digraph when_to_use {
    "Have architecture blueprint?" [shape=diamond];
    "New feature to implement?" [shape=diamond];
    "game-implementation" [shape=box style=filled fillcolor=lightblue];
    "Bug to fix?" [shape=diamond];
    "game-implementation (debug mode)" [shape=box style=filled fillcolor=lightyellow];
    "Need architecture first?" [shape=diamond];
    "game-architecture" [shape=box];

    "Have architecture blueprint?" -> "New feature to implement?" [label="yes"];
    "Have architecture blueprint?" -> "Need architecture first?" [label="no"];
    "New feature to implement?" -> "game-implementation" [label="yes"];
    "Need architecture first?" -> "game-architecture" [label="yes"];
    "Bug to fix?" -> "game-implementation (debug mode)" [label="yes, small fix"];
    "Bug to fix?" -> "game-implementation" [label="complex bug"];
}
```

**Use when:**
- Blueprint exists and code needs to be written
- Bug fix (small → direct debug mode, complex → full process)
- Refactoring existing code
- Adding tests to existing code

**Do NOT use when:**
- No blueprint and feature is non-trivial → use `game-architecture` first
- Just need code review → use `game-verification`
- Designing game mechanics → use `game-brainstorming`

## Mandatory Reading ⛔ BLOCKING

Before writing ANY code:
1. **Read the blueprint** — `docs/game-blueprints/<feature>-blueprint.md`
2. **Read target files** — every file you will modify, read it FULLY first
3. **Read related systems** — understand how your module connects to existing code
4. **Read project memory** — `docs/game-memory.md` if it exists

## Execution Mode Selection

After loading the blueprint, choose execution mode:

```dot
digraph execution_mode {
    "Tasks mostly independent?" [shape=diamond];
    "Subagent support available?" [shape=diamond];
    "Subagent-Driven (parallel)" [shape=box style=filled fillcolor=lightgreen];
    "Inline Execution (sequential)" [shape=box style=filled fillcolor=lightyellow];
    "Manual Execution" [shape=box];

    "Tasks mostly independent?" -> "Subagent support available?" [label="yes"];
    "Tasks mostly independent?" -> "Inline Execution (sequential)" [label="no - tightly coupled"];
    "Subagent support available?" -> "Subagent-Driven (parallel)" [label="yes"];
    "Subagent support available?" -> "Inline Execution (sequential)" [label="no"];
}
```

**Mode A: Subagent-Driven (parallel, recommended)**
- Fresh subagent per task — isolated context, no pollution
- Two-stage review after each task: spec compliance → code quality
- Faster iteration, higher quality
- Best for: multi-file features, independent modules

**Mode B: Inline Execution (sequential)**
- Execute tasks in current session
- Review checkpoints at task boundaries
- Simpler, no context switching
- Best for: tightly coupled changes, small features, no subagent support

---

## Mode A: Subagent-Driven Execution

### Step 1: Prepare Tasks

```
- [ ] Read blueprint file
- [ ] Extract ALL tasks with full text and context
- [ ] Create TodoWrite with all tasks
- [ ] Identify task dependencies (which tasks block which)
```

### Step 2: Per-Task Loop

For each task, execute this cycle:

```dot
digraph per_task {
    rankdir=TB;
    "Dispatch implementer subagent" [shape=box];
    "Implementer asks questions?" [shape=diamond];
    "Answer, provide context" [shape=box];
    "Implementer implements + tests + commits" [shape=box];
    "Dispatch spec reviewer" [shape=box];
    "Spec compliant?" [shape=diamond];
    "Implementer fixes spec gaps" [shape=box];
    "Dispatch code quality reviewer" [shape=box];
    "Quality approved?" [shape=diamond];
    "Implementer fixes quality issues" [shape=box];
    "Mark task complete" [shape=box];

    "Dispatch implementer subagent" -> "Implementer asks questions?";
    "Implementer asks questions?" -> "Answer, provide context" [label="yes"];
    "Answer, provide context" -> "Dispatch implementer subagent";
    "Implementer asks questions?" -> "Implementer implements + tests + commits" [label="no"];
    "Implementer implements + tests + commits" -> "Dispatch spec reviewer";
    "Dispatch spec reviewer" -> "Spec compliant?";
    "Spec compliant?" -> "Implementer fixes spec gaps" [label="no"];
    "Implementer fixes spec gaps" -> "Dispatch spec reviewer" [label="re-review"];
    "Spec compliant?" -> "Dispatch code quality reviewer" [label="yes"];
    "Dispatch code quality reviewer" -> "Quality approved?";
    "Quality approved?" -> "Implementer fixes quality issues" [label="no"];
    "Implementer fixes quality issues" -> "Dispatch code quality reviewer" [label="re-review"];
    "Quality approved?" -> "Mark task complete" [label="yes"];
}
```

**Implementer subagent prompt includes:**
- Full task text from blueprint
- File paths and code snippets to modify
- TDD requirements (RED-GREEN-REFACTOR)
- Defensive coding rules (from `references/coding-standards.md`)
- Project memory sync instructions

**Stage 1 — Spec Compliance Review:**
- Does the code match the blueprint specification?
- Are all requirements implemented? Nothing extra?
- Are interfaces correct per the contract?
- If issues found → implementer fixes → re-review

**Stage 2 — Code Quality Review:**
- Input validation on public functions
- LLM response handling (fallback, clamping)
- State mutation safety
- Test coverage (edge cases, error paths)
- Code style matches project patterns
- If issues found → implementer fixes → re-review

**Both stages must pass before moving to next task.**

### Step 3: Handle Implementer Status

| Status | Action |
|--------|--------|
| `DONE` | Proceed to spec review |
| `DONE_WITH_CONCERNS` | Read concerns, assess, then review |
| `NEEDS_CONTEXT` | Provide missing info, re-dispatch |
| `BLOCKED` | Assess: context problem → provide more; complexity → upgrade model; scope → break down; plan wrong → escalate to user |

**Never** ignore a BLOCKED status. Never force retry without changes.

### Step 4: Final Verification

After all tasks complete:
> "All tasks complete. Invoking `game-verification` for final review."

---

## Mode B: Inline Execution

### Step 1: Context Loading

```
- [ ] Read blueprint file
- [ ] Read ALL files listed in blueprint's File Manifest
- [ ] Read related system files for integration points
- [ ] Read existing tests for patterns
- [ ] Create TodoWrite with implementation tasks
```

### Step 2: Implement with TDD

For each module in the blueprint:

**RED — Write failing test:**
```javascript
// Example: test for new combat resolution
describe('resolveCombat', () => {
  it('should return victory when attacker strength exceeds defender', () => {
    const result = resolveCombat(
      { troopType: 'cavalry', count: 100, morale: 80 },
      { troopType: 'militia', count: 50, morale: 40 }
    );
    expect(result.victory).toBe(true);
  });
});
```

Run test → verify it FAILS.

**GREEN — Write minimal implementation:**
```javascript
function resolveCombat(attacker, defender) {
  const attackPower = attacker.count * (attacker.morale / 100);
  const defensePower = defender.count * (defender.morale / 100);
  return {
    victory: attackPower > defensePower,
    losses: { attacker: Math.floor(defender.count * 0.3), defender: Math.floor(attacker.count * 0.2) }
  };
}
```

Run test → verify it PASSES.

**REFACTOR:**
- Extract constants to `data/balanceConfig.json`
- Add input validation (defensive coding)
- Check edge cases (zero counts, negative morale)

### Step 3: Defensive Coding Rules

**Input validation:**
```javascript
function resolveCombat(attacker, defender) {
  if (!attacker || !attacker.troopType) return { error: 'Invalid attacker' };
  if (typeof attacker.count !== 'number' || attacker.count < 0) return { error: 'Invalid count' };
  // ... implementation
}
```

**State safety:**
- Never mutate input objects directly — clone first
- Clamp values to valid ranges (use `js/api/validators.js` patterns)
- Handle missing data gracefully (game state may be incomplete)

**LLM integration safety:**
- Always provide fallback when LLM fails
- Parse LLM responses with try/catch
- Validate extracted effects before applying to state
- Never trust LLM output as-is — clamp values

### Step 4: UI Integration (if applicable)

For UI modules, follow existing patterns:
- Views are functions that return DOM elements or innerHTML strings
- CSS goes in `css/modules/<feature>.css`
- Event listeners use delegation where possible
- State reads go through `state.js`
- Follow dark ancient Chinese theme (`css/theme.css` variables)

### Step 5: Per-Task Review Checkpoint

After each module is implemented (inline mode), run a quick self-review:

**Spec compliance check:**
- [ ] Code matches blueprint specification
- [ ] All requirements implemented, nothing extra
- [ ] Interfaces match the contract defined in blueprint

**Code quality check:**
- [ ] Input validation on public functions
- [ ] LLM responses handled with fallback + clamping
- [ ] State mutations go through `state.js`
- [ ] Edge cases tested (null, zero, empty, negative)
- [ ] No hardcoded values that belong in `data/*.json`

If issues found → fix before moving to next module.

### Step 6: Commit

```bash
git add <files>
git commit -m "feat(<system>): <description>"
```

## The Process — Bug Fix (Loop B)

### Step 1: Error Analysis

1. Read the error message / bug report
2. Read the file where the error occurs
3. Trace the call chain — who calls this, with what data?

### Step 2: Root Cause Fix

**Not just `if (x != null)` patches.** Analyze:
- Is this a lifecycle issue (wrong initialization order)?
- Is this a data issue (unexpected shape from JSON/LLM)?
- Is this a state mutation issue (shared reference)?
- Is this an edge case in game logic?

### Step 3: Write Regression Test

```javascript
it('should handle empty troop array in combat', () => {
  const result = resolveCombat(null, { troopType: 'militia', count: 10, morale: 50 });
  expect(result.error).toBeDefined();
});
```

### Step 4: Fix and Commit

Write fix, run tests, commit with `fix:` prefix.

## Project Memory Sync

After creating or modifying any file, update `docs/game-memory.md`:

```markdown
## [YYYY-MM-DD] — [Feature Name]

### Files Changed
- `js/systems/combatSystem.js` — New module. Exposes: `resolveCombat()`, `calculateLosses()`. Depends on: `state.js`, `balanceConfig.json`.
- `js/ui/militaryView.js` — Added combat result display section.

### Key Decisions
- Combat uses morale-weighted strength calculation (see `游戏算法.md` §3.2)
- LLM fallback: hardcoded "battle inconclusive" narrative on API failure
```

If `docs/game-memory.md` doesn't exist, create it.

## Code Standards

**Follow existing project patterns:**
- ES6+ modules (import/export)
- No framework — vanilla DOM manipulation
- Functional style for game logic (pure functions where possible)
- State mutations only through `state.js`
- CSS uses theme variables from `css/theme.css`

**Naming conventions (match existing code):**
- Functions: camelCase (`resolveCombat`, `applyPolicyEffect`)
- Files: camelCase (`coreGameplaySystem.js`, `nationView.js`)
- Constants: UPPER_SNAKE (`MAX_TROOP_COUNT`, `LOYALTY_THRESHOLD`)
- CSS classes: kebab-case with module prefix (`.court-minister-card`, `.military-troop-row`)

**File organization:**
- Game logic → `js/systems/`
- UI rendering → `js/ui/`
- API communication → `js/api/`
- Data configs → `data/`
- Styles → `css/modules/`

## Red Flags — STOP

- Modifying a file without reading it first
- Writing code without a failing test
- Hardcoding values that should be in `data/*.json`
- Skipping input validation ("it'll always get valid data")
- Trusting LLM output without validation
- Committing without running tests
- Writing to `docs/game-memory.md` before the code actually works
- Implementing features not in the blueprint (scope creep)
- **Starting code quality review before spec compliance passes** (wrong order)
- **Moving to next task with open review issues** (both stages must pass)
- **Ignoring implementer BLOCKED status** (something must change before retry)

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "I read it earlier in this session" | Files change. Read again before modifying. |
| "This is too small for a test" | Small code breaks in combination. Write the test. |
| "I'll add validation later" | Later never comes. Validate on write. |
| "The LLM usually returns correct data" | Usually = 90% = 1 in 10 crashes. Validate always. |
| "I'll update the memory doc after" | You'll forget. Update immediately after each file. |
| "I know how this system works" | You won't remember in 2 weeks. Document now. |

## Quick Reference

| Task | Mode | Steps |
|------|------|-------|
| New system (independent modules) | Subagent-Driven | Blueprint → dispatch per task → 2-stage review → commit |
| New system (coupled changes) | Inline | Blueprint → TDD per module → per-task checkpoint → commit |
| Bug fix | Inline (Loop B) | Read error → trace root cause → regression test → fix → commit |
| Refactor | Either | Read existing → tests for current behavior → refactor → verify |
| Add test coverage | Inline | Read code → write tests → verify pass → commit |

## Model Selection (Subagent-Driven Mode)

Use the least powerful model that handles each role:

| Task Type | Model | Signal |
|-----------|-------|--------|
| Isolated function, clear spec, 1-2 files | Fast/cheap | Mechanical implementation |
| Multi-file integration | Standard | Cross-module dependencies |
| Architecture judgment, complex debugging | Most capable | Design decisions needed |

## Terminal State

After all implementation tasks complete:

> "Implementation complete. Next step: `mingdev:game-verification` for final review and balance check."

**Do NOT skip `mingdev:game-verification`.** Per-task reviews catch module-level issues; final verification catches cross-module integration, balance, and security issues. `mingdev:game-verification` is the ONLY next step.
