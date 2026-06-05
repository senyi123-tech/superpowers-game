---
name: mingdev:game-brainstorming
description: Use when the user has a new game feature idea, system concept, or design question that needs to be shaped into a concrete Game Design Document (GDD). Covers game mechanics, systems, balance, and player experience design.
---

# Game Brainstorming

**Announce at start:** "I'm using mingdev:game-brainstorming to design [feature]."

## Overview

Turn game ideas into production-ready Game Design Documents through Socratic questioning. Adapts the Producer/Planner role from the Chongzhen Simulator development workflow.

**Iron Law: MECHANICS OVER IDEAS. Every concept must become concrete mechanics with data tables before it leaves this skill.**

No "cool ideas" survive without: interaction rules, numerical framework, edge case analysis, and scope control.

## When to Use

```dot
digraph when_to_use {
    "User has game idea?" [shape=diamond];
    "Is it a new feature/system?" [shape=diamond];
    "game-brainstorming" [shape=box style=filled fillcolor=lightblue];
    "Bug fix or small change?" [shape=diamond];
    "game-implementation" [shape=box];
    "Architecture question?" [shape=diamond];
    "game-architecture" [shape=box];

    "User has game idea?" -> "Is it a new feature/system?" [label="yes"];
    "User has game idea?" -> "game-architecture" [label="architecture question"];
    "Is it a new feature/system?" -> "game-brainstorming" [label="yes"];
    "Is it a new feature/system?" -> "Bug fix or small change?" [label="no"];
    "Bug fix or small change?" -> "game-implementation" [label="yes"];
}
```

**Use when:**
- User describes a new game feature, system, or mechanic
- User wants to redesign or rework an existing system
- User asks "how should X work in the game?"
- Requirements are vague and need exploration

**Do NOT use when:**
- Bug fix or small code change → use `game-implementation`
- Architecture/tech design question → use `game-architecture`
- Code review or testing → use `game-verification`

## HARD-GATE

**Do NOT write any code, create any files, or invoke implementation skills until the user has approved the GDD.**

This applies to EVERY game feature regardless of perceived simplicity. A simple mechanic still needs: interaction rules, data values, edge cases.

## The Process

### Step 1: Context Loading ⛔ BLOCKING

Before asking any questions:
1. Read existing game docs: `游戏算法.md`, `机制.md`, `经济设计说明.md`
2. Check `CHANGELOG.md` for recent related changes
3. Read relevant system files if the idea touches existing code
4. Check `docs/game-specs/` for any existing specs on related topics

**Never brainstorm in a vacuum.** Know what exists before proposing what's new.

### Step 2: Socratic Inquiry (Loop A)

When the user presents an idea:
1. **Ask 1-3 focused questions per message** — never overwhelm
2. **Multiple choice preferred** — easier to answer than open-ended
3. **Focus on:** player experience goal, core interaction loop, success/failure conditions
4. **Reject premature documentation** — no writing until mechanics are closed

**Question priorities (ask in this order):**
1. What player emotion/experience is this targeting?
2. What does the player actually DO (inputs, decisions)?
3. How does this interact with existing systems?
4. What are the win/lose/fail conditions?
5. What's the MVP scope (cut everything non-essential)?

### Step 3: Mechanics Blueprinting (Loop B)

When requirements are closed:
1. **Exploit Check** — identify 2 extreme failure cases (numerical overflow, infinite loops, degenerate strategies)
2. **Draft GDD outline** containing:
   - One-sentence Pitch
   - Core loop description
   - Player inputs → system outputs
   - Numerical framework (structured tables, NOT prose)
   - MVP scope boundary
   - Edge case / exploit prevention
3. **Present outline in chat** for user review before writing full doc

### Step 4: GDD Documentation (Loop C)

When user approves outline:
1. Check `docs/game-specs/` directory exists (create if not)
2. **Silent Writing** — write full GDD directly to file, do NOT dump thousands of words in chat
3. Save to `docs/game-specs/YYYY-MM-DD-<feature-name>-gdd.md`
4. Chat summary only: "GDD saved to `docs/game-specs/<filename>.md`. Ready for architecture review with `game-architecture`."

## GDD Document Structure

Every GDD MUST contain these sections (see `references/gdd-template.md` for full template):

```markdown
# [Feature Name] — Game Design Document

## Pitch
One sentence. What is this and why does it matter?

## Core Loop
What does the player do? What happens? What's the feedback?

## Mechanics
### Player Inputs
### System Processing
### Outputs / Feedback

## Data Framework
[Structured tables with numerical placeholders — NOT prose]

## Interactions
How does this connect to existing systems?

## MVP Scope
IN: [list]
OUT: [list — what we're explicitly NOT building]

## Edge Cases & Exploits
| Scenario | Prevention |
|----------|-----------|

## Testing Criteria
How do we know this works?
```

## Data-Driven Design Rules

**CRITICAL: All numerical values MUST be in structured tables or JSON examples.**

```
# ❌ BAD: Prose description
"The soldier's attack power should be around 10-15, scaling with level..."

# ✅ GOOD: Structured table
| Troop Type | Base ATK | Level Multiplier | Max ATK |
|-----------|----------|-----------------|---------|
| Militia   | 5        | ×1.2/level      | 29      |
| Cavalry   | 12       | ×1.1/level      | 36      |
```

## Scope Control

**YAGNI ruthlessly.** If the user proposes a large system (new game mode, major subsystem), flag it immediately:

> "This describes 3+ independent subsystems. Let's decompose: which is the core piece that delivers the most player value? We'll design that first."

Each sub-system gets its own GDD → architecture → implementation cycle.

## Red Flags — STOP

- Writing code before GDD is approved
- Describing mechanics in prose instead of structured data
- "We can add that later" without explicitly scoping it out
- Skipping the exploit check
- Designing for hypothetical features instead of the current one
- Accepting "make it like [other game]" without defining specific mechanics

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "This is too simple for a GDD" | Simple mechanics break in combination. Document interactions. |
| "I already know how this works" | The implementation team (you, later) won't remember. Write it down. |
| "We can figure out numbers during implementation" | Numbers ARE the design. Vague numbers = rebalance forever. |
| "Let's just start coding and iterate" | Iteration without direction is random walk. Design first. |
| "The player will understand intuitively" | If it's not in the GDD, it won't be in the code. |

## Quick Reference

| Task | Action |
|------|--------|
| New game system | Full Loop A → B → C |
| Rework existing system | Read existing code first, then Loop A |
| "How should X work?" | Loop A (exploratory) |
| Balance adjustment | Direct to `game-verification` |
| Small mechanic tweak | Abbreviated Loop A → write directly |

## Terminal State

After GDD is written and approved:

> "GDD complete. Next step: `mingdev:game-architecture` to create the technical blueprint."

**Do NOT invoke any implementation skill.** `mingdev:game-architecture` is the ONLY next step.
