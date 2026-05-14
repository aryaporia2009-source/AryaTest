# Neon Veil: High-Tower Infiltration (Game Concept)

## 1) Core Fantasy
A stealth-puzzle game set in a neon-lit dystopian megacity. You play as an underground hacker infiltrating a megacorp skyscraper using a **cyberdeck** to manipulate security systems, open paths, and uncover a corporate conspiracy.

**Tone:** Techno-mystery (Blade Runner × Deus Ex vibes), high tension, no traditional combat.

---

## 2) Pillars
1. **Stealth First** — Avoid detection by guards, drones, and cameras.
2. **Systemic Hacking** — Toggle/interfere with world systems (lights, doors, elevators, cameras, turrets/barriers).
3. **Readable Tension** — Clear audiovisual feedback for danger, alerts, and opportunities.
4. **Atmosphere as Gameplay** — Neon contrast, synthwave, environmental storytelling.

---

## 3) Core Mechanic: Cyberdeck Hacking
### Player Action Loop
- Approach hackable object or terminal.
- Press **Hack** to open a short overlay minigame/animation.
- On success, object state flips (e.g., light OFF, door OPEN, camera DISABLED).
- Use resulting environmental change to progress or bypass threats.

### Hackable Object Types
- **Lights:** On/Off (controls visibility and stealth lanes).
- **Security Cameras:** Active/Disabled (controls surveillance coverage).
- **Security Doors/Elevators:** Locked/Unlocked or power-routed.
- **Turrets/Barriers (later floors):** Active/Disabled for traversal puzzles.

### Implementation Guidance
- Tag entities as `hackable` with:
  - `type`
  - `state` (bool/enum)
  - optional `duration` for temporary effects
- Trigger a shared hacking sequence UI and call object-specific state transition handlers.
- Keep puzzle complexity low (timed button press or 3-node wire route) for production safety.

---

## 4) Gameplay Systems
### Stealth
- Patrol guards with waypoint loops and vision cones.
- Rotating cameras with separate cone checks.
- Detection meter rises while in line-of-sight; threshold triggers alarm/fail state.

### Survival Constraints
- One-hit failure or severe penalty to keep stealth meaningful.
- No weaponized combat focus.

### Player Tools
- **Crouch/Shadow Hide**
- **Silent Dash** (short burst, cooldown)
- **EMP** (limited use; temporarily disables drones/cameras)

---

## 5) Narrative + Progression
Narrative is delivered via intercepted mail, terminal logs, and floor-specific discoveries.

```mermaid
graph LR
    Start("Street: High Tower Lobby") --> L1["Level 1: Secured Lobby"]
    L1 --> L2["Level 2: Office Floors"]
    L2 --> L3["Level 3: Server Farm"]
    L3 --> L4["Level 4: Executive Penthouse"]
    L4 --> Finale("Expose Corp & Escape")
```

### Floor Design Intent
- **L1 — Secured Lobby:** Learn shadows, line-of-sight, basic camera avoidance.
- **L2 — Office Floors:** Keycards + routing to unlock progress paths.
- **L3 — Server Farm:** Strongest hacking focus (power reroute puzzles).
- **L4 — Executive Penthouse:** Security chief encounter + final reveal.

### Structure
- Semi-nonlinear rooms per floor with gated objectives.
- Allow light backtracking for puzzle resolution.
- Recommend max 1 major puzzle per floor to control scope.

---

## 6) AI/Enemy Behavior
### Guards
- 2D waypoint patrol loops.
- Vision cone + alert response.
- If one detects player, nearby units converge (whistle/radio call behavior).

### Drones
- Introduced later.
- Overhead patrols, faster detection pressure.
- EMP is intended as emergency counterplay.

### Failure Model
- Choose one early and keep consistent:
  - Instant fail on confirmed detection, **or**
  - High alert state with rapid escalation and narrow recovery window.

---

## 7) UX / Art / Audio Direction
### UI
- Neon, minimal HUD.
- Alert bar with pulse/color shift near detection.
- Gadget bar with cooldown/readiness indicators.
- Distinct hacking overlay (matrix/circuit style).

### Visual Style
- Dark environments with strong emissive accents.
- Glowing visors, signage, and reactive UI effects.
- Prioritize readability over visual noise in stealth routes.

### Audio
- Ambient city + synthwave score.
- Alert-state music layers.
- Strong diegetic cues (camera sweep beeps, electric hum, material-specific footsteps).

---

## 8) Suggested Asset Strategy
- **Environment tiles:** Kenney industrial/sci-fi style packs.
- **Characters:** Cyberpunk-style sprites recolored for factions.
- **UI frames/icons:** Kenney UI packs with neon tinting.
- **SFX:** Interface/digital beeps, hums, alarm layers.
- **Music:** Loopable synth tracks with escalating alert variants.

---

## 9) Scope and Risk Management
### High-Risk Areas
- Maintaining clarity across many toggled systems.
- Balancing patrol AI + camera coverage fairness.
- Producing puzzle variety without bloating content.

### Mitigations
- Keep hack puzzles simple and reusable.
- Limit to **4 major puzzles total** (one per floor).
- Build one robust “hackable object” framework used everywhere.
- Add debug visualizations for cones, patrol nodes, and state toggles.

---

## 10) Build Order (Recommended)
1. Base movement + stealth detection meter.
2. Guard patrols + camera cones.
3. Core hackable framework (lights, doors, cameras).
4. Hacking overlay/minigame.
5. Single vertical slice (L1 complete).
6. Expand to L2–L4 with one new system twist each.

This sequencing keeps technical risk low while preserving the intended cyber-stealth fantasy.
