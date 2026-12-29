# UI/UX Behavioral Wireframes: Workouts, Fasting, Bio-Analytics & XP (`DM-7` to `DM-10`)

## 1. Domain Scope & Purpose
Defines the interactive layouts for active gym logging with rest timers, 13-metric body composition comparison sheets, weekly "Hidden Culprit" digests, and non-blocking Gamification celebratory overlays (`epic_05_workouts_habits_analytics.md` and `US-FRE-007`).

---

## 2. Screen 1: Active Workout Session Logger & Rest Timer (`DM-7`)
*   **Capabilities:** `L3-EXE-001`, `L3-EXE-002`, `L3-WLA-001..004`, `L3-RUT-002`, `US-FRE-007`
*   **Primary Users:** Sarah Peeters (Ghent) & Mehdi Benali (Charleroi — Free Tier)

```text
┌──────────────────────────────────────────────────────────┐
│ [← Pause]     LOWER BODY POWER SPLIT     [Draft Saved ✓] │ ◄── L3-RUT-002 Auto-Save
├──────────────────────────────────────────────────────────┤
│ LIVE METRICS: Tonnage: 2,450 kg | HR: 148 BPM (185 kcal) │
│ ┌──────────────────────────────────────────────────────┐ │
│ │ ⏱️ REST TIMER: 01:14 remaining  [+15s] [Skip]        │ │ ◄── Auto-launches on Set ✓
│ └──────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────┤
│ 1. BARBELL BACK SQUAT (Quads / Glutes)                   │
│    Prev Best: 112.5 kg x 5 @ RPE 8.5  [🎯 Target: 115kg] │ ◄── L3-WLA-001 Overload Cue
│    Set 1: [ 115.0 kg ]  x  [ 5 reps ]  @ RPE [ 8.5 ] [✓] │ ◄── 🏆 PR Badge Triggered!
│    Set 2: [ 115.0 kg ]  x  [ _ reps ]  @ RPE [ ___ ] [ ] │
├──────────────────────────────────────────────────────────┤
│ WEEKLY MUSCLE FATIGUE DISTRIBUTION (L3-WLA-004)          │
│   Quads: 32%  |  Glutes/Hams: 28%  |  Upper Back: 20%    │
├──────────────────────────────────────────────────────────┤
│              [  FINISH WORKOUT & SYNC BURN  ]            │ ◄── Emits +150 XP (1.5x Streak)
└──────────────────────────────────────────────────────────┘
```

---

## 3. Screen 2: Progress, 13-Metric Bio-Analytics & Weekly Digest (`DM-9`)
*   **Capabilities:** `L3-VIS-001..004`, `L3-PDA-001..003`, `L3-WPS-001..005`, `L3-BPR-001..003`
*   **Primary User:** Maxime "Max" Laurent (Liège)

```text
┌──────────────────────────────────────────────────────────┐
│ [← Hub]       PROGRESS & BIO-ANALYTICS     [📤 Share]    │ ◄── L3-BPR-003 Infographic
├──────────────────────────────────────────────────────────┤
│ TIME HORIZON: [●Week] [Month] [Year]   Overlay: [BF % ▾] │ ◄── L3-VIS-001 & L3-VIS-002
│   92kg ┤●──● (Solid: 7d Weight EMA)                      │
│   90kg ┤     ●──●   [🏆 Badge: Lowest BF% in 6 Months]   │ ◄── L3-PDA-003 Milestone
│        └─ Dashed: Body Fat % (16.4% -> 15.8%)            │
├──────────────────────────────────────────────────────────┤
│ SUNDAY WEEKLY DIGEST & HIDDEN CULPRITS (L3-BPR-002)      │
│   Weekly Net Balance: -3,420 kcal (98% Target Adherence) │
│   ⚠️ Hidden Culprit Isolated:                            │
│      "Delhaize Teriyaki Sauce" drove 34% of sodium spike.│
├──────────────────────────────────────────────────────────┤
│ [📋 Open 13-Parameter Chronological BIA Comparison Sheet]│ ◄── L3-VIS-003 Full Table
└──────────────────────────────────────────────────────────┘
```

---

## 4. Screen 3: Gamification Level-Up & Streak Overlay (`DM-10`)
*   **Capabilities:** `L3-XP-003..004`, `L3-ACH-001..003`
*   **Behavior Rule:** Renders as a non-blocking celebratory overlay (`1-tap dismiss`) only when an asynchronous milestone event fires.

```text
┌──────────────────────────────────────────────────────────┐
│                                                          │
│              ✨ LEVEL 5 ATHLETE UNLOCKED! ✨              │
│                                                          │
│           🏆 Badge Earned: "7-Day Iron Streak"           │
│           ⚡ +150 XP Awarded (100 Base x 1.5x Streak)    │
│                                                          │
│              [  AWESOME — BACK TO TRAINING  ]            │
└──────────────────────────────────────────────────────────┘
```



