---
name: mingdev:game-verification
description: Use before claiming any game feature is complete — run tests, verify balance, review code quality, check for exploits. Covers verification-before-completion plus game-specific review (numerical balance, exploit detection, LLM safety).
---

# Game Verification

**Announce at start:** "I'm using mingdev:game-verification to verify [feature]."

## Overview

Gate function: before ANY completion claim, run fresh verification. Combines code quality review with game-specific checks — numerical balance, exploit detection, LLM integration safety.

**Iron Law: NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE.**

Words like "should work", "probably fine", "seems correct" are forbidden. Run the test. Read the output. Then claim.

## Per-Task Review vs Final Verification

This skill is the **final gate** — cross-module integration, balance, security. Per-task reviews happen inside `game-implementation`:

| Review Layer | Where | What It Catches |
|-------------|-------|-----------------|
| **Per-task spec review** | `game-implementation` (each task) | Code doesn't match blueprint, missing requirements |
| **Per-task quality review** | `game-implementation` (each task) | Bad input handling, style violations, missing tests |
| **Final verification** | `game-verification` (this skill) | Cross-module bugs, balance issues, exploits, security |

**Both layers are required.** Per-task reviews catch module-level issues cheaply. Final verification catches system-level issues that only appear when modules interact.

## When to Use

```dot
digraph when_to_use {
    "Claiming work is done?" [shape=diamond];
    "game-verification" [shape=box style=filled fillcolor=lightblue];
    "Pre-merge check?" [shape=diamond];
    "game-verification" [shape=box style=filled fillcolor=lightblue];
    "Balance feels off?" [shape=diamond];
    "game-verification (balance)" [shape=box style=filled fillcolor=lightyellow];

    "Claiming work is done?" -> "game-verification" [label="yes"];
    "Pre-merge check?" -> "game-verification" [label="yes"];
    "Balance feels off?" -> "game-verification (balance)" [label="yes"];
}
```

**Use when:**
- Implementation complete, before claiming done
- Before merging a branch
- Game balance feels wrong (too easy, too hard, degenerate strategies)
- After any change to `data/balanceConfig.json` or game formula code
- Before final commit of a feature branch

**Do NOT use when:**
- Still brainstorming → use `game-brainstorming`
- Writing code → use `game-implementation`
- Designing architecture → use `game-architecture`

## The Process

### Phase 1: Fresh Test Run ⚠️ REQUIRED

**Run ALL tests, not just the ones you think are relevant:**

```bash
# Frontend tests
cd ChongzhenSim && npx vitest run

# Backend tests
cd ChongzhenSim/server && npx jest

# If Playwright tests exist
cd ChongzhenSim && npx playwright test
```

**Read the FULL output.** Not just "did it pass?" — look for:
- Warnings (deprecation, unused variables)
- Slow tests (performance regression)
- Skipped tests (coverage gaps)

### Phase 2: Code Quality Review

Review each changed file against these dimensions:

**Correctness:**
- Does the code match the blueprint/architecture?
- Are all edge cases handled (null, undefined, empty arrays, zero values)?
- Are game formulas correct per `游戏算法.md`?
- Do state mutations go through proper channels?

**Defensive Coding:**
- Input validation on all public functions
- LLM response validation (never trust raw API output)
- Error boundaries (try/catch around risky operations)
- Graceful degradation (game continues if non-critical system fails)

**Performance:**
- No O(n²) loops over game entities (provinces, troops, ministers)
- DOM updates are batched (no single-element loops for lists)
- LLM calls are debounced/throttled
- Large JSON files are loaded once, not per-render

**Code Style:**
- Follows existing project patterns (vanilla JS, no framework)
- CSS uses theme variables, not hardcoded colors
- Functions are pure where possible
- No console.log in production code (use proper error handling)

### Phase 3: Game-Specific Checks

**Numerical Balance:**
Load `data/balanceConfig.json` and verify:
- No stat can reach zero through normal gameplay (division by zero risk)
- No stat can overflow reasonable bounds (>100 for percentages, >10000 for absolute values)
- Resource costs scale properly (exponential vs linear vs logarithmic per design)
- Time-to-complete feels right (not instant, not grindy)

**Formula Verification:**
Cross-reference game formulas against `游戏算法.md`:
- Combat resolution matches documented algorithm
- Economy calculations (tax, expenses, treasury) are correct
- Loyalty/morale decay rates match design
- Policy effects are correctly applied

**Exploit Detection:**
Think like a min-maxer:
- Can any action be spammed for infinite resources?
- Is there a degenerate strategy that trivializes the game?
- Can the player bypass intended constraints?
- Are there timing exploits (action during settlement, etc.)?

**LLM Integration Safety:**
- API failures don't crash the game
- Malformed LLM responses are caught and handled
- Effects extracted from LLM text are clamped to valid ranges
- Fallback narratives exist for critical story points

### Phase 4: Security Review

- No API keys in client-side code
- User input is sanitized before display (XSS prevention)
- Save data is validated on load (corrupt save shouldn't crash)
- Server endpoints validate request structure

### Phase 5: Report Findings

Present findings categorized by severity:

| Level | Meaning | Action |
|-------|---------|--------|
| P0 | Game-breaking bug, crash, data loss | Must fix before any claim of completion |
| P1 | Major gameplay issue, exploit, wrong formula | Should fix before merge |
| P2 | Minor issue, edge case, style inconsistency | Create follow-up task |
| P3 | Enhancement suggestion, nice-to-have | Optional |

**Never claim "done" with open P0/P1 issues.**

## Balance Check Mode

When the user reports "the game feels off" or after changing balance numbers:

1. **Read current balance config:** `data/balanceConfig.json`
2. **Trace the formula:** How does this number affect gameplay?
3. **Simulate edge cases:**
   - Player at min resources → what breaks?
   - Player at max resources → what's trivialized?
   - Average player → is the experience right?
4. **Compare to documented design:** `游戏算法.md`, `经济设计说明.md`
5. **Report with specific numbers:** "At treasury=0, the monthly expense formula produces -50, which the UI displays as 'undefined'. Suggest: add floor clamp."

## Pre-Merge Checklist

```markdown
- [ ] All tests pass (vitest + jest)
- [ ] No new warnings in test output
- [ ] Code matches blueprint (no scope creep)
- [ ] Input validation on all public functions
- [ ] LLM responses validated and clamped
- [ ] Balance values within expected ranges
- [ ] No known exploits
- [ ] No API keys in client code
- [ ] Game memory doc updated
- [ ] CHANGELOG.md updated (if user-facing change)
```

## Red Flags — STOP

- Claiming "done" without running tests
- Skipping balance checks for numerical changes
- Ignoring P0/P1 findings
- "It works on my machine" — test in clean state
- Trusting LLM output without validation
- Claiming "probably fine" without evidence
- Merging without full test suite pass

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Tests passed last time" | Code changed. Run them again. |
| "It's just a number tweak" | Number tweaks break balance. Check the formula. |
| "The LLM usually handles it right" | Usually = not always. Validate. |
| "This edge case never happens in practice" | Players WILL find it. Fix it now. |
| "I tested it manually" | Manual testing misses edge cases. Write automated tests. |
| "It's a small change, no need to review" | Small changes cause big bugs. Review anyway. |

## Quick Reference

| Task | Phase Focus |
|------|-------------|
| Feature completion | All phases |
| Pre-merge | Phase 1 + Phase 4 checklist |
| Balance issue | Phase 3 (numerical balance) |
| Bug fix verification | Phase 1 + Phase 2 (correctness) |
| Security concern | Phase 4 |
| "Is this ready?" | Full process |

## Terminal State

After verification passes with no P0/P1 issues:

> "Verification complete. All tests pass, no critical issues. Ready to merge."

If P0/P1 found:

> "Verification found [N] critical issues. Returning to `mingdev:game-implementation` for fixes."

**After fixing, always return to `mingdev:game-verification` for re-verification.** The loop repeats until no P0/P1 issues remain.
