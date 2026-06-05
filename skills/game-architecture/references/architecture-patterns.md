# Architecture Patterns — Chongzhen Simulator

Reference guide for module design patterns used in this project. Follow these when designing new systems.

---

## Module Categories

### Game Systems (`js/systems/`)
Core game logic. Pure functions where possible. No direct DOM manipulation.

**Pattern:**
```javascript
// js/systems/exampleSystem.js
import { getState, setState } from '../state.js';
import { clampValue } from '../api/validators.js';

/**
 * Process example game action
 * @param {string} playerId - Player identifier
 * @param {Object} action - Action parameters
 * @returns {Object} Result with effects applied
 */
export function processAction(playerId, action) {
  const state = getState();
  // Pure calculation
  const effect = calculateEffect(action, state);
  // State mutation through proper channel
  setState({ ...state, ...effect });
  return { success: true, effects: effect };
}

// Private helper (not exported)
function calculateEffect(action, state) {
  // Pure logic, no side effects
  return { treasury: clampValue(state.treasury + action.value, 0, 999999) };
}
```

**Examples:** `turnSystem.js`, `haremSystem.js`, `memorialSystem.js`, `kejuSystem.js`

### UI Views (`js/ui/`)
DOM rendering. Reads state, generates HTML, attaches event listeners.

**Pattern:**
```javascript
// js/ui/exampleView.js
import { getState } from '../state.js';
import { processAction } from '../systems/exampleSystem.js';

export function renderExampleView(container) {
  const state = getState();
  container.innerHTML = buildHTML(state);
  attachEventListeners(container, state);
}

function buildHTML(state) {
  return `
    <div class="example-container">
      <h2 class="example-title">Title</h2>
      ${renderItems(state.items)}
    </div>
  `;
}

function renderItems(items) {
  return items.map(item => `
    <div class="example-item" data-id="${item.id}">
      <span class="example-item-name">${item.name}</span>
    </div>
  `).join('');
}

function attachEventListeners(container, state) {
  container.addEventListener('click', (e) => {
    const item = e.target.closest('.example-item');
    if (item) {
      processAction(state.playerId, { targetId: item.dataset.id });
      renderExampleView(container); // Re-render after state change
    }
  });
}
```

**Examples:** `courtView.js`, `nationView.js`, `militaryView.js`, `haremView.js`

### API Layer (`js/api/`)
HTTP communication. LLM calls, save/load, user management.

**Pattern:**
```javascript
// js/api/exampleClient.js
import { httpClient } from './httpClient.js';

const API_BASE = '/api/example';

export async function fetchExample(id) {
  try {
    const response = await httpClient.get(`${API_BASE}/${id}`);
    return { data: response.data, error: null };
  } catch (error) {
    console.error('Failed to fetch example:', error);
    return { data: null, error: error.message };
  }
}

export async function submitExample(data) {
  try {
    const response = await httpClient.post(API_BASE, data);
    return { success: true, data: response.data };
  } catch (error) {
    console.error('Failed to submit example:', error);
    return { success: false, error: error.message };
  }
}
```

**Examples:** `llmStory.js`, `saveClient.js`, `ministerChat.js`

### Rigid Mode (`js/rigid/`)
Hard mode constraint engine. Modifies game behavior with personality simulation.

**Pattern:**
```javascript
// js/rigid/exampleModule.js
import { getState } from '../state.js';

/**
 * Check if rigid mode allows this action
 * @param {string} actionType - Type of action being attempted
 * @param {Object} context - Current game context
 * @returns {Object} { allowed: boolean, reason: string, modifier: number }
 */
export function checkRigidConstraint(actionType, context) {
  const state = getState();
  if (!state.rigidMode?.enabled) return { allowed: true, modifier: 1.0 };

  // Personality-based veto check
  const vetoChance = calculateVetoChance(actionType, state.rigidMode);
  if (Math.random() < vetoChance) {
    return { allowed: false, reason: 'Emperor distrusts this advisor', modifier: 0 };
  }

  // Execution discount
  const discount = calculateExecutionDiscount(state.rigidMode);
  return { allowed: true, modifier: discount };
}
```

**Examples:** `engine.js`, `mechanisms.js`, `decisionCheck.js`

---

## Data Flow Patterns

### State → View → State Cycle
```
State (state.js) → View reads → View renders DOM
                                    ↓
                            User interaction
                                    ↓
                            System processes → State updates → View re-renders
```

### LLM Integration Flow
```
System builds context (requestContext.js)
    → API call (httpClient.js → Express server → LLM API)
    → Response parsed (storySystem.js extracts effects)
    → Effects validated (validators.js clamps values)
    → State updated
    → View re-rendered with narrative
```

### Turn System Flow
```
Morning Court Phase:
    → Generate memorials (memorialSystem.js)
    → Player decisions
    → Apply effects
    → LLM narrative (storySystem.js)

Afternoon Phase:
    → Policy execution
    → Military resolution
    → Province updates

Evening Phase:
    → Harem events
    → Court gossip
    → Monthly settlement (turnSystem.js)
```

---

## State Management

Global state lives in `js/state.js`. All mutations go through it.

```javascript
// Reading state
const state = getState();
const treasury = state.treasury;

// Writing state (merge, not replace)
setState({ treasury: newTreasury, morale: newMorale });

// Never do this:
state.treasury = newTreasury; // Direct mutation — breaks reactivity
```

**State shape categories:**
- Nation stats: `treasury`, `military`, `morale`, `corruption`, `disasters`
- Turn info: `currentMonth`, `currentPhase`, `year`
- Game mode: `rigidMode`, `difficulty`, `storyMode`
- Player: `playerId`, `username`
- UI: `currentView`, `selectedTab`

---

## CSS Architecture

Follow the modular CSS pattern:

```
css/
  main.css          → @imports all modules
  theme.css         → CSS variables (colors, fonts, spacing)
  layout.css        → App shell (topbar, bottombar, main-view)
  reset.css         → CSS reset
  modules/
    court.css       → Court view styles
    nation.css      → Nation/policy/military styles
    map.css         → Map view styles
    harem.css       → Harem styles
    edict.css       → Edict/memorial styles
```

**Always use theme variables:**
```css
/* ✅ GOOD */
.card { background: var(--card-bg); color: var(--text-primary); }

/* ❌ BAD */
.card { background: #2a2a2a; color: #e0e0e0; }
```

---

## File Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Game system | camelCase + System | `coreGameplaySystem.js` |
| UI view | camelCase + View | `nationView.js` |
| API client | camelCase + Client | `saveClient.js` |
| Rigid module | camelCase | `mechanisms.js` |
| Data config | camelCase | `balanceConfig.json` |
| CSS module | camelCase | `court.css` |
| Test file | name.test.js | `turnSystem.test.js` |

---

## Integration Checklist

When designing a new module, verify:

- [ ] Module has single clear responsibility
- [ ] Public API is documented (JSDoc comments)
- [ ] Dependencies are explicit (import statements)
- [ ] State mutations go through `state.js`
- [ ] No direct DOM manipulation in game systems
- [ ] LLM calls go through API layer, not directly
- [ ] Input validation on all public functions
- [ ] Error handling with graceful fallbacks
- [ ] CSS uses theme variables
- [ ] Test file exists for the module
