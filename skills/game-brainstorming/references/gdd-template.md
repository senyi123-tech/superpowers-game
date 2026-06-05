# GDD Template — Chongzhen Simulator

Use this template structure when writing Game Design Documents. Adapt sections to the feature — omit irrelevant sections, expand critical ones.

---

# [Feature Name] — Game Design Document

**Author:** AI Producer/Planner
**Date:** YYYY-MM-DD
**Status:** Draft | Review | Approved
**Related Systems:** [list existing systems this touches]

---

## Pitch

One sentence. What is this and why does it matter for the player?

> Example: "A memorial system where ministers submit petitions that the Grand Secretariat summarizes, creating a realistic bureaucratic decision-making loop."

---

## Player Experience Goal

What emotion or experience should the player have?

- **Target feeling:** [e.g., "The weight of bureaucratic compromise"]
- **Player role in this system:** [e.g., "Decision-maker who never has full information"]
- **Success feels like:** [e.g., "Finding the best option among bad choices"]
- **Failure feels like:** [e.g., "Being overwhelmed by cascading problems"]

---

## Core Loop

What does the player actually DO, step by step?

```
1. Player receives [input]
2. Player evaluates [information]
3. Player makes [decision]
4. System processes [logic]
5. Player sees [feedback]
6. Loop back to step 1
```

---

## Mechanics

### Player Inputs
| Input | Method | Constraints |
|-------|--------|-------------|
| [e.g., "Approve memorial"] | Click button | Only available during Morning Court phase |
| [e.g., "Reject with comment"] | Click + text input | Max 200 characters |

### System Processing
| Step | Logic | Formula Reference |
|------|-------|-------------------|
| [e.g., "Calculate loyalty effect"] | Minister loyalty ± based on approval | `游戏算法.md` §4.2 |

### Outputs / Feedback
| Output | Display Method | Timing |
|--------|---------------|--------|
| [e.g., "Loyalty change"] | Toast notification + stat update | Immediate |
| [e.g., "Minister reaction"] | LLM-generated dialogue | Next court phase |

---

## Data Framework

**CRITICAL: All values in structured tables. No prose for numerical data.**

### Configuration Values
| Parameter | Default | Min | Max | Description |
|-----------|---------|-----|-----|-------------|
| `memorial_frequency` | 3/month | 1 | 10 | How many memorials per month |
| `loyalty_impact_range` | ±15 | -50 | +50 | Max loyalty change per decision |
| `secretariat_accuracy` | 0.8 | 0.0 | 1.0 | How well the Grand Secretariat summarizes |

### Data Structures
```json
{
  "memorial": {
    "id": "string",
    "minister_id": "string",
    "type": "petition|report|recommendation|complaint",
    "content": "string (LLM generated)",
    "secretariat_summary": "string (LLM generated)",
    "recommended_action": "approve|reject|modify",
    "effects": {
      "loyalty": "number",
      "treasury": "number",
      "military": "number"
    }
  }
}
```

---

## Interactions

How does this connect to existing systems?

| Existing System | Interaction | Data Flow |
|----------------|-------------|-----------|
| Court System | Ministers generate memorials based on loyalty/faction | courtSystem → memorialSystem |
| Turn System | Memorials processed during Morning Court phase | turnSystem triggers memorialSystem |
| LLM Story | Narrative generated for memorial content and reactions | memorialSystem → llmStory → memorialSystem |
| Rigid Engine | Hard mode: memorials can be fabricated by hostile ministers | rigid engine modifies memorial generation |

---

## MVP Scope

### IN (build this now)
- [ ] [Core feature 1]
- [ ] [Core feature 2]
- [ ] [Minimum viable UI]

### OUT (explicitly NOT building now)
- [ ] [Deferred feature 1] — reason: [why]
- [ ] [Deferred feature 2] — reason: [why]

---

## Edge Cases & Exploits

| Scenario | Risk | Prevention |
|----------|------|-----------|
| Player rejects all memorials | Minister revolt cascade | Cap negative loyalty at -30 per month |
| Player approves everything blindly | Treasury drain from bad policies | Secretariat warns on dangerous approvals |
| LLM generates contradictory memorial | Confusing player experience | Validation: effects must match content tone |
| No ministers alive to generate memorials | System does nothing | Fallback: citizen petitions with reduced effects |

---

## Testing Criteria

How do we know this works?

| Test | Pass Condition |
|------|---------------|
| Basic flow | Player can read, evaluate, and respond to memorial |
| Effect application | Approved memorial effects appear in game state |
| LLM failure | Game shows fallback content, doesn't crash |
| Balance | Player can't exploit approval/rejection for infinite gain |
| Edge case | Empty minister list handled gracefully |

---

## Art / UI Notes

- Memorial display follows dark ancient Chinese theme (`css/theme.css`)
- Use existing card patterns from `courtView.js`
- Toast notifications for effects (existing `danmuSystem.js` pattern)
- No new CSS files — extend existing `css/modules/edict.css`

---

## Open Questions

- [ ] [Question 1 that needs answering before implementation]
- [ ] [Question 2]
