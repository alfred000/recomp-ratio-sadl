# Epic 05 Backlog: Workouts, Behavioral Habits, Bio-Analytics & Gamification (`DM-7` to `DM-10`)

## 1. Architectural Context
This epic completes **100% functional backlog coverage** across RecompRatio's 11-domain enterprise architecture, specifying the implementation rules for four interconnected execution and retention domains:
*   **`DM-7: Workout Tracking Domain` (Wave 1/2)** — Custom split templates, crash-safe active session auto-saving, RPE logging, cumulative tonnage load, Functional MET caloric burn, and multi-group muscle fatigue ratios.
*   **`DM-8: Behavioral Tracking Domain` (Wave 2)** — Recurring daily habit checklists, sleep window consistency bounds, customizable Intermittent Fasting timers (`16:8`, `18:6`, `OMAD`), streak counters, and habit-to-biometric correlation logging.
*   **`DM-9: Progress & Bio-Analytics Domain` (Wave 3)** — Multi-horizon trend charts (`Week`/`Month`/`Year`), 13-parameter chronological comparison sheets, weekly nutrition digests, nutritional "Hidden Culprit" isolation, and shareable weekly progress infographics.
*   **`DM-10: Gamification Engine Domain` (Wave 3)** — Event-driven asynchronous XP listeners, streak bonus multipliers, level-up progression evaluators, midnight dynamic challenge resets, and celebratory UI overlays.

*   **Capabilities Mapped:** `L3-RUT-001..002`, `L3-EXE-001..002`, `L3-WLA-001..004` (`DM-7`), `L3-HAB-001..003`, `L3-FST-001`, `L3-BHA-001..004` (`DM-8`), `L3-VIS-001..004`, `L3-PDA-001..003`, `L3-WPS-001..005`, `L3-ETU-001..003`, `L3-BPR-001..003` (`DM-9`), and `L3-XP-001..004`, `L3-ACH-001..003` (`DM-10`).
*   **Cross-References:** Builds alongside `US-FRE-007` (Basic Gym Logger) and `US-BIO-005` (Athlete Mode BIA Overlay) in `02_user_stories_backlog.md`.

---

## 2. User Stories & Gherkin Acceptance Criteria

### 📋 US-WRK-001: Custom Split Builder, Crash-Safe Session Drafts & Muscle Fatigue Ratios
*   **Capabilities:** `L3-RUT-001`, `L3-RUT-002`, `L3-EXE-001`, `L3-WLA-002`, `L3-WLA-003`, `L3-WLA-004`, `NFR-REL-002`
*   **Persona:** Sarah Peeters (Competitive Powerlifter — Ghent)

**As a** competitive powerlifter running structured multi-day lifting splits,  
**I want** to build reusable training templates, log RPE alongside weight and reps with automatic crash-recovery drafts, and view my session tonnage, MET calorie burn, and weekly muscle-group fatigue ratios,  
**So that** I protect progressive overload and prevent overtraining during a weight-class cut.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Custom Template Construction & Set-Level Auto-Save Crash Recovery (`NFR-REL-002`)**
    *   **Given** that Sarah builds a reusable `"Lower Body Power Split"` template (`L3-RUT-001`) and begins an active session;
    *   **When** she logs Set 1 (`Back Squat: 115 kg x 5 reps @ RPE 8.5`) and her mobile phone runs out of battery or force-closes mid-workout;
    *   **Then** `L3-RUT-002` must have persisted the session in `WORKOUT_SESSIONS` with `session_status = DRAFT_AUTOSAVED`, restoring her exact completed sets immediately upon app relaunch with `0%` data loss.
*   **Scenario 2: Session Tonnage, Live HR MET Burn & Muscle Fatigue Distribution (`L3-WLA-002..004`)**
    *   **Given** that Sarah completes and saves her workout session while streaming heart rate telemetry from her wearable (`DM-3`);
    *   **When** `DM-7` finalizes the session;
    *   **Then** the Analytics Engine must compute `Total Volume Load` (`sum(load_kg * reps_completed)`), calculate active `MET Caloric Burn` (`L3-WLA-003`) to feed `DM-2`'s "Earn Back" equation, and update her weekly `Multi-Group Muscle Fatigue Index` (e.g., `Quads: 32% | Glutes/Hamstrings: 28% | Upper Back: 20%`).

---

### 📋 US-BHV-002: Intermittent Fasting Countdown, Sleep Windows & Habit Adherence Streaks
*   **Capabilities:** `L3-HAB-001..003`, `L3-FST-001`, `L3-BHA-001..004`
*   **Persona:** Alexandre "Alex" Dubois (Senior Strategy Consultant — Brussels)

**As a** time-pressed consultant managing irregular travel and fasting protocols,  
**I want** to track customizable intermittent fasting windows (`16:8`, `18:6`, `OMAD`), log sleep windows, check off daily habits from the home screen, and receive timely accountability reminders before streaks break,  
**So that** my circadian rhythm and daily discipline stay consistent under work stress.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Customizable Intermittent Fasting Protocol & Countdown Alerts (`L3-FST-001`)**
    *   **Given** that Alex selects the `16:8` fasting protocol (`Fast: 20:00 -> 12:00 CET`) in `DM-8`;
    *   **When** he taps **"Start Fast"** at `20:05 CET`;
    *   **Then** `DM-8` must initialize a live countdown thread (`16h 00m`), push real-time remaining time to `DM-2` (`L3-DSY-002`), and dispatch localized push notifications (`fr-BE` / `nl-BE` / `en-BE`) 15 minutes before the eating window opens.
*   **Scenario 2: One-Tap Habit Toggles, Streak Calculation & Deadline Reminders (`L3-HAB-002`, `L3-BHA-001..004`)**
    *   **Given** that Alex has pinned `"Drink 3.0L Water"` and `"Target Sleep Window (23:00–06:30)"` as daily habits;
    *   **When** `21:00 CET` arrives and `"Drink 3.0L Water"` remains unchecked;
    *   **Then** `L3-BHA-003` must fire a smart accountability reminder via the Notification Service;
    *   **And** upon checking the tile (`L3-HAB-002`), `DM-8` must increment his consecutive streak bar (`L3-BHA-002`), recalculate his rolling 7-day adherence score (`L3-BHA-001`), and pass the compliance row to `DM-4` (`L3-BHA-004`) for correlation analysis.

---

### 📋 US-PRG-003: Multi-Horizon Charts, Hidden Culprit Isolation & Shareable Infographics
*   **Capabilities:** `L3-VIS-001..004`, `L3-PDA-001..003`, `L3-WPS-001..005`, `L3-ETU-001..003`, `L3-BPR-001..003`
*   **Persona:** Maxime "Max" Laurent (Biopharmaceutical Data Analyst — Liège)

**As an** analytical bodybuilder reviewing weekly and monthly performance trends,  
**I want** to filter biometric charts across Week/Month/Year horizons, inspect a 13-parameter chronological comparison table, isolate dietary "Hidden Culprits" driving sodium/sugar spikes, and export a visual weekly summary infographic,  
**So that** I can audit every variable influencing my physique and share verified milestones.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Time Horizon Aggregation & 13-Parameter Cross-Sectional Sheet (`L3-VIS-001`, `L3-VIS-003`)**
    *   **Given** that Max opens `DM-9: Progress & Bio-Analytics`;
    *   **When** he switches chart horizon tabs between `Week` (daily points), `Month` (weekly averages), and `Year` (monthly averages), or opens the **Cross-Sectional Biometric Sheet** (`L3-VIS-003`);
    *   **Then** the system must render all 13 body parameters side-by-side chronologically alongside polynomial 30-day target projections (`L3-PDA-002`) and milestone badges (`"Lowest Body Fat in 6 Months"` — `L3-PDA-003`).
*   **Scenario 2: Weekly Nutrition Digest & "Hidden Culprit" Isolation (`L3-WPS-001..005`, `L3-BPR-001..002`)**
    *   **Given** that Sunday `20:00 CET` triggers the weekly digest compilation;
    *   **When** `DM-9` evaluates Max's 7-day food logs, exercise-to-intake metabolic ratios (`L3-ETU-003`), and Top 5 frequently logged foods (`L3-BPR-001`);
    *   **Then** `L3-BPR-002: Nutritional Hidden Culprit Isolator` must rank the specific recurring food items responsible for the highest percentage of weekly sodium, sugar, or saturated fat spikes.
*   **Scenario 3: Weekly Progress Infographic Export (`UC-60` / `L3-BPR-003`)**
    *   **Given** that Max taps **"Share Weekly Report"** on his digest card;
    *   **Then** `DM-9` must render a clean, localized summary infographic (displaying weekly adherence %, step total, and smoothed weight delta—with sensitive private fields masked per `L3-SEC-002`) ready for external export.

---

### 📋 US-GAM-004: Asynchronous XP Event Engine, Streak Multipliers & Midnight Challenge Resets
*   **Capabilities:** `L3-XP-001..004`, `L3-ACH-001..003`
*   **Persona:** Mehdi Benali (The Skeptical Gym Regular — Charleroi)

**As a** gym regular building long-term tracking consistency,  
**I want** my validated meal logs, workouts, and habit streaks to asynchronously award Experience Points (XP) with streak multipliers, unlock consistency badges, and refresh daily challenges at midnight,  
**So that** daily discipline feels rewarding without slowing down my logging workflow.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Non-Blocking Asynchronous XP Apportionment & Streak Multiplier (`L3-XP-001..004`)**
    *   **Given** that Mehdi holds an active `7-Day Habit Streak` in `DM-8` (qualifying for a `1.5x` Streak Bonus Multiplier — `L3-XP-004`);
    *   **When** he completes a workout in `DM-7` (`base = 100 XP`);
    *   **Then** `DM-7` must emit an asynchronous `WORKOUT_COMPLETED` event without blocking the UI thread;
    *   **And** `DM-10` must consume the event, calculate `100 XP * 1.5 = 150 XP`, write the row to `GAMIFICATION_LEDGER`, and evaluate whether Mehdi's cumulative XP crosses a level-up threshold (`L3-XP-003`).
*   **Scenario 2: Historical Badge Audit & Celebratory UI Overlay (`L3-ACH-001`, `L3-ACH-003`)**
    *   **Given** that Mehdi's cumulative XP crosses the `Level 5` threshold or his 30-day audit verifies `"Logged Nutrition for 30 Straight Days"`;
    *   **When** `DM-10` broadcasts the `MILESTONE_UNLOCKED` state;
    *   **Then** the front-end UI must render a dismissible celebratory animation overlay (`L3-ACH-003`) and pin the earned badge to his profile.
*   **Scenario 3: Midnight Dynamic Challenge Matrix Reset (`L3-ACH-002`)**
    *   **Given** that the system clock reaches `00:00:01 CET` (`Europe/Brussels`);
    *   **When** the `Daily Challenge Matrix Controller` cron job executes;
    *   **Then** it must archive yesterday's completed challenge states to historical records and populate fresh daily/weekly challenge checklists.

