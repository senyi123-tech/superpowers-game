---
name: ai-for-game
description: Use when starting any game development task — feature design, system implementation, bug fixing, or code review. Loaded at conversation start for game dev sessions.
---

<EXTREMELY-IMPORTANT>
If you think there is even a 1% chance a game dev skill might apply to what you are doing, you ABSOLUTELY MUST invoke the skill.

IF A GAME DEV SKILL APPLIES TO YOUR TASK, YOU DO NOT HAVE A CHOICE. YOU MUST USE IT.

This is not negotiable. This is not optional. You cannot rationalize your way out of this.
</EXTREMELY-IMPORTANT>

# Using Game Workflow (mingdev)

## Overview

Meta-skill that routes game development tasks to the correct specialized skill. This is the entry point for all game dev work on the Chongzhen Simulator project.

**Iron Law: IF A GAME SKILL APPLIES, YOU MUST INVOKE IT.**

Every game dev task has a skill. Skipping it means freestyling — inconsistent quality, missed edge cases, wasted effort.

## Instruction Priority

mingdev skills override default system prompt behavior, but **user instructions always take precedence**:

1. **User's explicit instructions** (CLAUDE.md, direct requests) — highest priority
2. **mingdev skills** — override default system behavior where they conflict
3. **Default system prompt** — lowest priority

## How to Invoke

**Via `/` command:**
```
/mingdev:game-brainstorming
/mingdev:game-architecture
/mingdev:game-implementation
/mingdev:game-verification
```

**Via Skill tool (auto-routing):**
When a user's request matches a skill's description, invoke it via the Skill tool. Always announce:

> "I'm using mingdev:game-brainstorming to design [feature]."

**Create TodoWrite:** After invoking a skill with a checklist, create a TodoWrite with one todo per checklist item.

## When to Use

```dot
digraph game_workflow_routing {
    "Game dev task?" [shape=diamond];
    "New feature/system?" [shape=diamond];
    "game-brainstorming" [shape=box style=filled fillcolor=lightblue];
    "Has spec/blueprint?" [shape=diamond];
    "game-architecture" [shape=box style=filled fillcolor=lightblue];
    "Ready to implement?" [shape=diamond];
    "game-implementation" [shape=box style=filled fillcolor=lightblue];
    "Need review/verify?" [shape=diamond];
    "game-verification" [shape=box style=filled fillcolor=lightblue];
    "Use general superpowers skills" [shape=box];

    "Game dev task?" -> "New feature/system?" [label="yes"];
    "Game dev task?" -> "Use general superpowers skills" [label="no"];
    "New feature/system?" -> "game-brainstorming" [label="idea stage"];
    "New feature/system?" -> "Has spec/blueprint?" [label="has requirements"];
    "Has spec/blueprint?" -> "game-architecture" [label="no blueprint yet"];
    "Has spec/blueprint?" -> "Ready to implement?" [label="has blueprint"];
    "Ready to implement?" -> "game-implementation" [label="yes"];
    "Ready to implement?" -> "Need review/verify?" [label="after implementation"];
    "Need review/verify?" -> "game-verification" [label="yes"];
}
```

## Pipeline

The standard game dev pipeline follows these stages in order:

| Stage | Skill | Input | Output |
|-------|-------|-------|--------|
| 1. Design | `mingdev:game-brainstorming` | User idea/concept | GDD spec → `docs/game-specs/` |
| 2. Architecture | `mingdev:game-architecture` | GDD spec | Blueprint → `docs/game-blueprints/` |
| 3. Implementation | `mingdev:game-implementation` | Blueprint + plan | Working code + tests |
| 4. Verification | `mingdev:game-verification` | Implemented code | Verified, reviewed, balanced code |

**Skipping stages is allowed when:**
- Bug fix → jump to `game-implementation` (small, isolated)
- Code review only → use `game-verification` directly
- Existing spec → skip `game-brainstorming`, start at `game-architecture`

**Skipping stages is NOT allowed when:**
- New feature without spec → MUST go through `game-brainstorming`
- New system without architecture → MUST go through `game-architecture`
- "Simple enough" is never a valid reason to skip

## Priority Order

When multiple skills could apply, use this priority:

1. **Process skills first** (game-brainstorming → game-architecture → game-implementation → game-verification)
2. **Most specific skill wins** — if game-implementation applies, don't use a generic superpowers skill

## Red Flags — STOP

These thoughts mean STOP — you're rationalizing:

| Thought | Reality |
|---------|---------|
| "This is just a simple feature" | Simple features break in combination. Use the skill. |
| "I don't need a GDD for this" | If it touches game mechanics, it needs a GDD. |
| "I'll skip architecture, I know how to code it" | Architecture catches design flaws before they become bugs. |
| "This is too small for verification" | Small changes cause big bugs. Verify anyway. |
| "I remember how this system works" | Systems change. Read before writing. |
| "Let me just code it quickly" | Undisciplined action wastes time. Skills prevent this. |
| "The player won't notice this edge case" | Players WILL find it. Design for it. |
| "I can figure out the interface as I go" | Untyped interfaces = integration bugs. Define first. |

## Quick Reference

| Situation | Skill to Use |
|-----------|-------------|
| "I want to add a new game system" | `mingdev:game-brainstorming` |
| "Design the architecture for X" | `mingdev:game-architecture` |
| "Implement this feature" | `mingdev:game-implementation` |
| "Review/balance/test this code" | `mingdev:game-verification` |
| "Fix this bug" | `mingdev:game-implementation` (debug mode) |
| "Is this code safe to merge?" | `mingdev:game-verification` |
| "How should we structure data for X?" | `mingdev:game-architecture` |
| "The game balance feels off" | `mingdev:game-verification` (balance check) |
