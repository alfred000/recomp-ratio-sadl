# Epic 03 Backlog: Intelligence Engine, Coaching & Strategic Objectives (`DM-4` & `DM-5`)

## 1. Architectural Context
This epic specifies the full implementation requirements for **Wave 2 (Core Intelligence & Execution Engine)** across two tightly coupled domains:
*   **`DM-4: Intelligence & Insights Domain`** — The retrospective Analytics Engine and prospective Simulation Engine governing 13-metric BIA body composition calculations, 7-day EMA weight smoothing, interactive recomposition forecasting sliders, adaptive recovery scaling, and stale coaching invalidation.
*   **`DM-5: Objectives & Execution Domain`** — The energy-balance roadmap architect enforcing evidence-based physiological calorie and rate-of-change guardrails, 2-free-meal weekly allocation budgets, baseline re-anchoring, fractional milestone push notifications, and post-goal Maintenance Mode transitions.

*   **Capabilities Mapped:** `L3-ANL-001..008`, `L3-SIM-001..004`, `L3-COA-001..005` (`DM-4`) and `L3-TDE-001..004`, `L3-SCH-002`, `L3-TRG-001..005`, `L3-PRG-001..006` (`DM-5`).
*   **Release Wave:** Wave 2 (Core Engine)
*   **Cross-References:** Builds alongside `US-AUT-001` (Dynamic Macro Cycling) and `US-ALG-003` (Monday Rebound Selector) in `02_user_stories_backlog.md`.

---

## 2. User Stories & Gherkin Acceptance Criteria

### 📋 US-OBJ-001: Evidence-Based Physiological Guardrails & 2-Free-Meal Weekly Allocation
*   **Capabilities:** `L3-TDE-001`, `L3-TDE-002`, `L3-TDE-003`, `L3-SCH-002`, `L3-TRG-001..002`
*   **Persona:** Daan Martens (The "8-to-17" Student Athlete — Leuven)

**As a** student athlete configuring a structured body recomposition target,  
**I want** the Objectives Engine to block overly restrictive calorie targets or unsustainable weekly weight-change rates while allowing two flexible social meals per week within a balanced energy plan,  
**So that** I pursue sustainable fat loss while protecting lean muscle tissue, metabolic health, and social balance.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Physiological Energy Floor & Sustainable Pace Validation (`HTTP 422`)**
    *   **Given** that Daan (`Male`, estimated TDEE `2,550 kcal`) attempts to configure an unsustainable weekly rate of change (`> 0.75–1.0%` body weight per week) or enters a daily energy budget falling below evidence-based minimum energy thresholds;
    *   **When** Daan taps "Save Target Plan" in `DM-5`;
    *   **Then** `L3-TDE-003: Biological Safety Threshold Enforcer` must reject the configuration with `HTTP 422 Unprocessable Entity` (`BIOLOGICAL_SAFETY_FLOOR`);
    *   **And** display a clear guidance modal explaining the physiological risks of excessive energy restriction (metabolic adaptation, nutrient deficiencies, lean tissue loss), recommending a sustainable moderate deficit alongside consultation with a healthcare professional or registered dietitian for specialized athletic cuts.
*   **Scenario 2: Automated 2-Free-Meals Weekly Energy Balancing (`L3-SCH-002`)**
    *   **Given** that Daan activates the **"2 Flexible Meals / Week"** option for Friday evening and Sunday lunch;
    *   **When** `DM-5` compiles his 7-day execution schedule (`DAILY_EXECUTION_PLANS`);
    *   **Then** the engine must allocate a moderate `+300 kcal` social buffer to those two specific meal slots while gently distributing a small, balanced adjustment (`~120 kcal/day`) across his remaining 5 structured days so his overall weekly energy balance remains steady without extreme restriction on any single day.

---

### 📋 US-OBJ-002: Baseline Re-Anchoring, Fractional Milestones & Maintenance Mode Transition
*   **Capabilities:** `L3-TRG-003`, `L3-TRG-004`, `L3-TRG-005`, `L3-PRG-001..006`
*   **Persona:** Julien Fontaine (The Post-Meet Preserver — Namur)

**As a** competitive athlete who has reached a physical milestone or needs to reset my starting baseline after an off-season break,  
**I want** the system to recognize incremental progress milestones, allow clean baseline re-anchoring, and smoothly transition my account into "Maintenance Mode" upon goal completion,  
**So that** I maintain steady energy intake, recover properly, and sustain my physique long-term.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Fractional Incremental Milestone Push Alerts (`L3-PRG-004`)**
    *   **Given** that Julien's target weight-change vector is `6.0 kg` (`89.0 kg -> 83.0 kg`);
    *   **When** his smoothed 7-day weight reaches `86.6 kg` (`2.4 kg` lost = `40%` target distance covered);
    *   **Then** the `Fractional Milestone Notification Trigger` must dispatch a localized smart push notification (`fr-BE` / `nl-BE` / `en-BE`): *"Milestone Unlocked: 2.4 kg change — you have crossed 40% of your target timeline!"*
*   **Scenario 2: Goal Accomplishment Freeze & Transition to Maintenance Protocol (`L3-TRG-004`)**
    *   **Given** that Julien reaches his `83.0 kg` target benchmark on his competition deadline;
    *   **When** `L3-PRG-005` flags the goal as `ACHIEVED`, archives his historical phase records, and notifies `DM-10: Gamification Engine`;
    *   **Then** `DM-5` must present a one-tap **"Transition to Preservation / Maintenance Mode"** prompt;
    *   **And** upon confirmation, gradually adjust his daily budget back to `100% TDEE Maintenance` (`~2,650 kcal`), cascade the updated macros across `DM-2`, `DM-6`, and `DM-11` (`L3-TRG-005`), and invalidate all legacy fat-loss coaching insights (`L3-COA-005`).
*   **Scenario 3: Historical Baseline Re-Anchoring (`L3-PRG-003`)**
    *   **Given** that an athlete returns from an off-season break and taps **"Re-Anchor Starting Baseline"** in `DM-5`;
    *   **When** they confirm today's weigh-in as the new origin point;
    *   **Then** the `Simulation Engine` must reset Day-1 delta calculations (`0.0 kg` net change, `0%` progress) from the new anchor date without deleting historical telemetry rows.

---

### 📋 US-INT-003: 13-Metric BIA Calculation, Interactive Forecast Sliders & Stale Coaching Invalidation
*   **Capabilities:** `L3-ANL-001`, `L3-ANL-002`, `L3-SIM-002`, `L3-SIM-003`, `L3-SIM-004`, `L3-COA-001..005`
*   **Persona:** Maxime "Max" Laurent (Data-Driven Bodybuilder — Liège)

**As a** precision-focused bodybuilder analyzing my weekly trajectory,  
**I want** every smart scale weigh-in to compute all 13 core body composition metrics, let me test hypothetical adjustments via interactive forecast sliders within safe bounds, and automatically adapt or purge coaching advice when my sleep drops or my goals change,  
**So that** every insight on my dashboard reflects my current physiological state.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Instant Computation of 13 Core Body Composition Metrics (`L3-SIM-004`)**
    *   **Given** that `DM-3` ingests raw weight (`91.2 kg`) and BIA impedance (`475 ohms`) from Max's Renpho scale;
    *   **When** `DM-4` combines those values with his `DM-1` biological profile (`Male`, `26 yrs`, `180 cm`, `Athlete Mode = ON`);
    *   **Then** the engine must compute and persist all **13 core metrics** (`Weight`, `BMI`, `Body Fat %`, `Fat-Free Body Weight`, `Subcutaneous Fat %`, `Visceral Fat`, `Body Water %`, `Skeletal Muscle %`, `Muscle Mass kg`, `Bone Mass`, `Protein %`, `BMR`, `Metabolic Age`) in `< 300ms`.
*   **Scenario 2: Interactive Recomposition Prediction Slider (`L3-SIM-003`)**
    *   **Given** that Max opens the **Timeline Forecaster** inside `DM-4`;
    *   **When** he drags the hypothetical daily energy slider within safe, evidence-based bounds (e.g., `-300 kcal` to `-500 kcal`) or adjusts daily steps from `10,000` to `12,500`;
    *   **Then** the `Simulation Engine` must recalculate projected weekly composition trends and estimated completion horizon in real time (`< 150ms`) without overwriting his saved plan until he taps "Apply New Target".
*   **Scenario 3: Adaptive Recovery Downscaling & Stale Insight Purging (`L3-COA-003` & `L3-COA-005`)**
    *   **Given** that `DM-3` ingests two consecutive nights of poor sleep (`< 5.5 hours`) paired with depressed HRV (`L3-ANL-002`);
    *   **Then** `DM-4` must generate a high-priority coaching alert (`L3-COA-003`) recommending a `-20%` training volume deload for today's leg session in `DM-7`;
    *   **And** if Max subsequently modifies his core goal parameters in `DM-5`, `L3-COA-005` must immediately purge all stale pre-change coaching cards from `DM-2` cache.


