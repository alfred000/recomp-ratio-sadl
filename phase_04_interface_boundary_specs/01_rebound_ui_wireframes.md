# UI/UX System Behavioral Wireframe Specifications

> 📌 **Document Scope (Flagship Screen States):** This file illustrates RecompRatio's three primary behavioral screen states (Daily Hub, Monday Rebound Lockdown Modal, & 5-Second Fail-Safe Card).  
> 🛠️ **Full Implementation Wireframes:** For complete UI/UX specifications across onboarding, recipe building, workout timers, and analytics sheets, see [`wireframes_by_domain/`](./wireframes_by_domain/).

---

## 1. Document Purpose
This document defines the low-fidelity wireframe layouts, interactive state transitions, and front-end behavioral rules for RecompRatio's three primary screens. Each UI component is explicitly traced back to its governing Functional Capability (`DM-1` through `DM-11`) and database state.

---

## 2. Screen 1: Centralized Daily Hub Dashboard (`DM-2`)
*   **System State:** `ST-01: NOMINAL` (Green)
*   **Primary User:** Sarah Peeters / Thomas De Smet
*   **Latency SLA:** Full hydration `< 800ms` upon app foreground shift (`NFR-PRF-003`, `L3-INT-001`).

### 📱 Low-Fidelity Wireframe Blueprint

```text
┌──────────────────────────────────────────────────────────┐
│ [FR | NL | EN]     RECOMPRATIO            [⚡ 5s LOG] ⚙️ │ ◄── Top Nav & Quick Fallback
├──────────────────────────────────────────────────────────┤
│ 🧠 COACH INSIGHT (DM-4 / L3-DSY-003)                     │
│ "Heavy Squat Day active (+1.5x Carbs). Hit 225g Carbs    │
│  to protect lifting power. 12-Week Goal: 86% on track."  │
├──────────────────────────────────────────────────────────┤
│ DAILY ENERGY BALANCE (DM-2 / L3-BAL-002)                 │
│   2,400 Goal  -  1,650 Food  +  320 Burn  =  1,070 LEFT  │
│                                                          │
│   Protein: [██████████████░░] 145g / 185g (40g left)     │
│   Carbs:   [███████████░░░░░] 160g / 225g (65g left)     │
│   Fats:    [████████████░░░░]  52g /  66g (14g left)     │
├──────────────────────────────────────────────────────────┤
│ BIOMETRIC SPARKLINE (DM-2 / L3-VNB-001)     [ATHLETE: ON]│
│   Current: 85.9 kg (-2.1 kg vs Start)   7-Day EMA: 86.0  │
│   Trend:   ▁▂▃▂▄▅▆  [Card Border: GREEN - WHO Normal]    │
│   Body Fat: 19.0% (-1.0%)  |  Muscle Mass: 66.2 kg (+0.3)│
├──────────────────────────────────────────────────────────┤
│ HEALTHY HABITS & TIMERS (DM-8 / L3-DSY-002)              │
│   ⏱️ Fasting (16:8): 02h 14m left   👟 Steps: 8,420/10k  │
│   📡 Sync: Apple Health [● LIVE] | Renpho Scale [● LIVE] │
├──────────────────────────────────────────────────────────┤
│ [ 🏠 Hub ]    [ 📓 Journal ]    [ 🏋️ Train ]   [ 📊 Stats ] │
└──────────────────────────────────────────────────────────┘
```

### ⚙️ Behavioral Rules & Field Specifications
1.  **Trilingual Hot-Swap (`NFR-LOC-001`):** Tapping `[FR | NL | EN]` in the top-left corner immediately re-renders all static labels, coach templates, and food matrix names in `< 300ms` without reloading the session.
2.  **Reactive "Earn Back" Math (`L3-BAL-002`):** Whenever `DM-3` ingests new workout MET burn (`320 kcal`), the `LEFT` balance updates instantaneously (`2400 - 1650 + 320 = 1070`).
3.  **Free-Tier Visual Gating (`US-FRE-006`):** For `FREE_TIER` users (e.g., Mehdi Benali), the `Body Fat %`, `Muscle Mass`, and `[ATHLETE: ON]` switch render with a muted lock icon; tapping them opens a non-intrusive Premium comparison sheet.

---

## 3. Screen 2: Monday Morning Rebound Selector Modal (`DM-4`)
*   **System State:** `ST-03: DEVIATION_UNRESOLVED` (RED — Interface Locked)
*   **Trigger Condition:** Rule `BR-ALG-003` (`W_current > 1.0%` over `W_7day_avg` + verified surplus/NEAT drop).
*   **HTTP Governance:** All background write routes return `HTTP 423 Locked` until a selection is committed.

### 📱 Low-Fidelity Wireframe Blueprint

```text
┌──────────────────────────────────────────────────────────┐
│ ████████████████████████████████████████████████████████ │
│ █  🚨 PROTOCOL DEVIATION ANALYZED — TIMELINE AT RISK   █ │
│ ████████████████████████████████████████████████████████ │
│                                                          │
│  Monday Weigh-In: 87.0 kg (+1.2 kg vs Friday)            │
│  Verified Caloric Debt: 850 kcal (Weekend Surplus/NEAT)  │
│  Timeline Impact: 15% Body Fat deadline drifting +6 days │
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

### ⚙️ Behavioral Rules & State Transitions
1.  **Non-Dismissible Modal Lock (`US-ALG-003`):** Hardware back-buttons, swipe-to-dismiss gestures, and bottom tab navigation are strictly disabled while in `ST-03`.
2.  **Atomic Commit (`ST-03 -> ST-04`):** Tapping `[LOCK IN 72-HOUR REBOUND PROTOCOL]` writes a new row to `REBOUND_PROTOCOLS`, updates `USERS.engine_state` to `ST04_REBOUND`, recalculates `DAILY_EXECUTION_PLANS` for Monday–Wednesday, and emits `REBOUND_PROTOCOL_ACCEPTED` to `DM-10` (`+50 XP`).

---

## 4. Screen 3: 5-Second Fail-Safe Manual Log & Tick-to-Commit (`DM-11`)
*   **System State:** Triggered via `[⚡ 5s LOG]` button or `L3-SIG-004` (`DROPPED` sensor signal).
*   **Latency SLA:** End-to-end logging completed in `<= 5.0 seconds` and `<= 3 taps` (`NFR-PRF-001`).

### 📱 Low-Fidelity Wireframe Blueprint

```text
┌──────────────────────────────────────────────────────────┐
│ [← Hub]       JOURNAL & 5-SECOND FAIL-SAFE   [OFFLINE 🛡️] │
├──────────────────────────────────────────────────────────┤
│ ✅ TICK-TO-COMMIT: LUNCH MATRIX (Colruyt Budget Tier)    │
│   [ ] Opt 1: Skyr Bowl & Oats (640 kcal | 52g P)         │
│   [✓] Opt 2: Chicken, Basmati & Broccoli (650 kcal|55g P)│ ◄── 1-Tap Logged!
│   [ ] Opt 3: Lean Beef & Sweet Potato (655 kcal | 54g P) │
├──────────────────────────────────────────────────────────┤
│ ⚡ UNIVERSAL MANUAL FALLBACK (Sensor Dropout Override)   │
│   [ Weight (kg): 86.3 ]    [ Steps Today: 10,450 ]       │ ◄── Numeric Keypad
│   [ Quick Kcal:  ____ ]    [ Quick Protein (g): __ ]     │     Auto-Focused
│                                                          │
│   Energy Level: (1)──(2)──(3)──(●4)──(5)                 │
│   Sentiment:    [Energized]  [Stressed]  [Rested]        │
│                                                          │
│            [  COMMIT TO LOCAL CACHE (1 TAP)  ]           │
└──────────────────────────────────────────────────────────┘
```

### ⚙️ Behavioral Rules & Offline Protection
1.  **One-Tap Matrix Commit (`L3-TTC-001`):** Tapping `[✓]` next to `Opt 2` immediately inserts a `TICK_TO_COMMIT` record into `JOURNAL_LOGS` without opening a secondary confirmation dialog.
2.  **Offline Guard Badge (`NFR-PRF-002`):** When the device lacks cellular connectivity (e.g., basement Basic-Fit gym), the top-right badge turns amber (`[OFFLINE 🛡️]`), writing payloads directly to encrypted local SQLite storage with an `idempotency_key` for automatic background sync once connectivity returns.
