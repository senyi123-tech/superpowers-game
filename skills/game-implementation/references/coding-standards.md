# Coding Standards — Chongzhen Simulator

Project-specific coding standards. Follow these when writing or modifying code.

---

## JavaScript Standards

### Module Pattern
```javascript
// ✅ GOOD: ES6 modules with explicit imports
import { getState, setState } from '../state.js';
import { clampValue } from '../api/validators.js';

export function myFunction() { ... }
```

```javascript
// ❌ BAD: Global variables, no module structure
var gameState = {};
function myFunction() { ... }
```

### Function Documentation
```javascript
/**
 * Calculate combat outcome between two forces
 * @param {Object} attacker - { troopType: string, count: number, morale: number }
 * @param {Object} defender - { troopType: string, count: number, morale: number, terrain: string }
 * @returns {Object} { victory: boolean, losses: { attacker: number, defender: number }, events: string[] }
 */
export function resolveCombat(attacker, defender) { ... }
```

### Defensive Coding
```javascript
// ✅ GOOD: Validate inputs
export function applyPolicyEffect(policyId, target) {
  if (!policyId || typeof policyId !== 'string') {
    console.error('Invalid policyId:', policyId);
    return { success: false, error: 'Invalid policy ID' };
  }

  const policy = getPolicyById(policyId);
  if (!policy) {
    return { success: false, error: 'Policy not found' };
  }

  // ... implementation
}

// ❌ BAD: Trust inputs blindly
export function applyPolicyEffect(policyId, target) {
  const policy = getPolicyById(policyId);
  return policy.effects; // Crashes if policy is undefined
}
```

### Value Clamping
```javascript
import { clampValue } from '../api/validators.js';

// ✅ GOOD: Clamp game values
const newMorale = clampValue(currentMorale + change, 0, 100);
const newTreasury = clampValue(currentTreasury + income, 0, 999999);

// ❌ BAD: Unbounded values
const newMorale = currentMorale + change; // Can go negative or > 100
```

### State Mutations
```javascript
// ✅ GOOD: Merge through setState
setState({ treasury: newTreasury, morale: newMorale });

// ❌ BAD: Direct mutation
getState().treasury = newTreasury;
```

### LLM Response Handling
```javascript
// ✅ GOOD: Validate and fallback
export function parseLLMResponse(rawResponse) {
  try {
    const parsed = JSON.parse(rawResponse);
    return {
      narrative: String(parsed.narrative || '').slice(0, 2000),
      effects: {
        loyalty: clampValue(Number(parsed.effects?.loyalty) || 0, -50, 50),
        treasury: clampValue(Number(parsed.effects?.treasury) || 0, -10000, 10000),
      }
    };
  } catch (error) {
    console.error('LLM response parse failed:', error);
    return {
      narrative: '朝堂之上，群臣议论纷纷，却未有定论。',
      effects: { loyalty: 0, treasury: 0 }
    };
  }
}

// ❌ BAD: Trust LLM output
export function parseLLMResponse(rawResponse) {
  return JSON.parse(rawResponse); // Crashes on invalid JSON
}
```

---

## Naming Conventions

| Type | Style | Example |
|------|-------|---------|
| Functions | camelCase, verb-first | `resolveCombat()`, `applyPolicyEffect()` |
| Variables | camelCase | `treasuryAmount`, `currentPhase` |
| Constants | UPPER_SNAKE_CASE | `MAX_TROOP_COUNT`, `LOYALTY_THRESHOLD` |
| Files (JS) | camelCase | `coreGameplaySystem.js`, `nationView.js` |
| Files (CSS) | camelCase | `court.css`, `nation.css` |
| CSS classes | kebab-case with prefix | `.court-minister-card`, `.military-troop-row` |
| JSON keys | camelCase | `troopType`, `baseAttack` |
| Test descriptions | Plain English | `describe('resolveCombat', () => { it('should...') })` |

---

## CSS Standards

### Use Theme Variables
```css
/* ✅ GOOD */
.panel {
  background: var(--panel-bg);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  font-family: var(--font-main);
}

/* ❌ BAD */
.panel {
  background: #1a1a2e;
  border: 1px solid #333;
  color: #e0e0e0;
  font-family: 'Noto Serif SC', serif;
}
```

### Class Naming with Module Prefix
```css
/* ✅ GOOD: Module-prefixed */
.court-minister-card { ... }
.court-minister-name { ... }
.military-troop-row { ... }
.military-troop-icon { ... }

/* ❌ BAD: Generic names that will collide */
.card { ... }
.name { ... }
.row { ... }
```

### Responsive Breakpoints
```css
/* Follow existing patterns in layout.css */
@media (max-width: 768px) {
  .court-minister-card { flex-direction: column; }
}
```

---

## Testing Standards

### Test File Location
Tests live next to the source file:
```
js/systems/turnSystem.js
js/systems/turnSystem.test.js
js/ui/courtView.js
js/ui/courtView.test.js
```

### Test Structure
```javascript
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { resolveCombat } from './combatSystem.js';

describe('resolveCombat', () => {
  beforeEach(() => {
    // Reset any mocked state
  });

  it('should return victory when attacker strength exceeds defender', () => {
    const result = resolveCombat(
      { troopType: 'cavalry', count: 100, morale: 80 },
      { troopType: 'militia', count: 50, morale: 40 }
    );
    expect(result.victory).toBe(true);
    expect(result.losses.attacker).toBeGreaterThan(0);
  });

  it('should handle zero count gracefully', () => {
    const result = resolveCombat(
      { troopType: 'cavalry', count: 0, morale: 80 },
      { troopType: 'militia', count: 50, morale: 40 }
    );
    expect(result.victory).toBe(false);
    expect(result.error).toBeDefined();
  });

  it('should handle null input without crashing', () => {
    const result = resolveCombat(null, null);
    expect(result.error).toBeDefined();
  });
});
```

### What to Test
- Happy path (normal inputs, expected outputs)
- Edge cases (zero, null, undefined, empty arrays, negative numbers)
- Boundary values (min/max for game stats)
- Error handling (invalid inputs, missing data)
- State mutations (verify state changes correctly)

### What NOT to Test
- Implementation details (private functions)
- Third-party libraries (Leaflet, sql.js)
- LLM output content (unpredictable by design — test the parser, not the generator)

---

## Commit Conventions

```
feat(system): add memorial petition system
fix(combat): handle zero-troop edge case in resolveCombat
refactor(court): extract minister card rendering to shared function
test(harem): add edge case tests for heir succession
docs(readme): update API documentation
style(theme): adjust court panel border radius
perf(map): optimize GeoJSON rendering for 14 provinces
```

**Prefixes:** `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `perf`, `chore`

---

## File Size Guidelines

| Size | Action |
|------|--------|
| < 30KB | Healthy — no action needed |
| 30-50KB | Consider splitting if multiple responsibilities |
| 50-100KB | Should be split — extract related functions to new module |
| > 100KB | Must be split (existing `coreGameplaySystem.js` at 117KB is a known issue) |

When splitting:
- Extract by responsibility (combat → `combatSystem.js`, barracks → `barracksSystem.js`)
- Keep the original file as the orchestrator
- Move tests with the extracted code
