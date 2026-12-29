# UI/UX Behavioral Wireframes: Rebound Selector, Forecaster & Goals (`DM-4` & `DM-5`)

## 1. Domain Scope & Purpose
Defines the interactive layouts and state-lock behaviors for **`DM-4: Intelligence & Insights`** and **`DM-5: Objectives & Execution`** (`US-ALG-003`, `US-AUT-001`, `US-OBJ-001..002`, and `US-INT-003`).

---

## 2. Screen 1: Monday Morning Rebound Lockdown Modal (`ST-03: DEVIATION_UNRESOLVED`)
*   **Capabilities:** `L3-RBD-001..003`, `L3-REB-003`, `US-ALG-003`
*   **State Lock Rule:** Non-dismissible full-screen overlay; bottom navigation and back gestures are blocked until an option is committed (`HTTP 423` on background writes).

```text
┌──────────────────────────────────────────────────────────┐
│ ████████████████████████████████████████████████████████ │
│ █  🚨 PROTOCOL DEVIATION ANALYZED — TIMELINE AT RISK   █ │
│ ████████████████████████████████████████████████████████ │
│                                                          │
│  Monday Weigh-In: 87.0 kg (+1.08% vs 7-Day EMA 86.07 kg) │
│  Verified Caloric Debt: 850 kcal (Surplus + NEAT Drop)   │
│  Timeline Impact: 15% Body Fat target drifting +5.5 days │
│                                                          │
│  Select your 72-Hour Recovery Lever (Mon–Wed) to reset:  │
│                                                          │
│  ( ) OPTION A: THE ENGINE BURN (Activity-Driven)         │
│      • Food Matrix: Unchanged (2,150–2,400 kcal)         │
│      • Step Target: Elevated to 15,660 steps/day (72h)   │
│                                                          │
│  ( ) OPTION B: THE TIME SHIFT (Dietary-Driven)           │
│      • Fasting: 16:8 Window enforced (12:00–20:00 CET)   │
│      • Food Matrix: Breakfast hidden; -250 kcal/day shave│
│                                                          │
│  (●) OPTION C: THE HYBRID SPLIT (Balanced — Recommended) │
│      • Food Matrix: -140 kcal/day shave (Protein locked) │
│      • Cardio Injection: +15m Stairmaster post-workout   │
│                                                          │
│           [  LOCK IN 72-HOUR REBOUND PROTOCOL  ]         │
└──────────────────────────────────────────────────────────┘
```

---

## 3. Screen 2: Interactive Recomposition Timeline Forecaster (`L3-SIM-002..003`)
*   **Capabilities:** `L3-SIM-002`, `L3-SIM-003`, `L3-TDE-003`, `US-INT-003`
*   **Primary User:** Maxime "Max" Laurent (Liège)

```text
┌──────────────────────────────────────────────────────────┐
│ [← Hub]       RECOMPOSITION TIMELINE FORECASTER          │
├──────────────────────────────────────────────────────────┤
│ PROJECTED TRAJECTORY (Polynomial 30-Day Model)           │
│   Current: 91.2 kg (16.0% BF) ─► Target: 88.0 kg (11% BF)│
│   Estimated Goal Date: 24 Feb 2027 (On Schedule ✓)       │
│                                                          │
│   92kg ┤●                                                │
│   90kg ┤  ●──●                                           │
│   88kg ┤       ◌──◌──◌ [Target Hit: 24 Feb]              │
├──────────────────────────────────────────────────────────┤
│ WHAT-IF SIMULATION SLIDERS (Live Preview < 150ms)        │
│   Daily Energy Adjustment: [══════●═══════] -450 kcal/d  │
│   Daily Step Baseline:     [════════●═════] 12,000 steps │
│   2 Free Meals / Week:     [● ON] (Fri Dinner, Sun Lunch)│
│                                                          │
│   ⚠️ Safety Guardrail: Within evidence-based deficit     │ ◄── Turns RED if < floor
│      range. Protein locked at 200g/day to spare muscle.  │
├──────────────────────────────────────────────────────────┤
│   [ Re-Anchor Start Baseline ]   [ Apply New Target ]    │ ◄── Purges stale insights
└──────────────────────────────────────────────────────────┘
```

### ⚙️ Behavioral Rules
1.  **Zero-Mutation Sandbox (`L3-SIM-003`):** Dragging sliders fires `POST /intelligence/simulate-trajectory` (`< 150ms`), updating the dotted projection curve (`◌──◌`) in real time without altering `GOAL_ROADMAPS` until the user explicitly taps `[Apply New Target]`.
2.  **Post-Goal Maintenance Transition Banner (`L3-TRG-004`):** When `target_weight_kg` or `target_body_fat_pct` is reached, a gold celebration card replaces the sliders with `[🏆 Goal Achieved — Transition to Maintenance Mode (100% TDEE)]`.

