# Agile Product Backlog: User Stories & Acceptance Criteria

> 📌 **Document Scope (Executive Hero Slice):** This file showcases RecompRatio's core flagship workflows (Macro Cycling, Signal Dropout Fallback, Rebound Selector, 5x5 Matrix, & Freemium Acquisition) for rapid portfolio review.  
> 🛠️ **Full Implementation Specs:** For 100% coverage across all 11 domains (including Keycloak IAM, Polymorphic Recipes, & Gamification XP), see [`backlog_by_domain/`](./backlog_by_domain/) and [`04_traceability_matrix.md`](./04_traceability_matrix.md).

---
## 1. Domain Context: DM-5 Objectives & Execution Domain
This backlog file documents granular, development-ready user stories complete with behavior-driven development (BDD) acceptance criteria to map the execution parameters of the RecompRatio core domains.

---

## 2. Epic: Closed-Loop Performance Automation
*   **Capability Mapped:** `L3-SCH-001 (Day-of-the-Week Metric Cycler)`
*   **Primary Persona Target:** Sarah Peeters (The Overwhelmed Optimizer)

### 📋 User Story ID: US-AUT-001 (Dynamic Macro Cycling)
**As a** competitive hybrid athlete using RecompRatio,  
**I want** the system to automatically cycle my daily calorie and macronutrient targets based on my scheduled workout split,  
**So that** I am optimally fueled for intense lifting sessions and optimized for fat recovery on rest days without manual spreadsheet planning.

#### ⚙️ Acceptance Criteria (Gherkin Format)

##### Scenario 1: Successful Automated Macro Transition to Training Day State
*   **Given** that the user "Sarah Peeters" has an active account status in `ST-01: NOMINAL` state;
*   **And** her current global base rest target is set to `1,800 kcal` (Protein: 150g, Carbs: 150g, Fats: 66g);
*   **And** her registered workout calendar split marks today (Thursday) as a "Heavy Lifting Day" (Squat/Deadlift split);
*   **When** the system calendar hits `00:00:01 CET` for the active calendar date;
*   **Then** the engine must dynamically apply a Carbohydrate Coefficient modifier of `+1.5x` to her base carbohydrate allowance;
*   **And** re-calculate her day-of-the-week execution budget to `2,100 kcal` (Protein: 150g, Carbs: 225g, Fats: 66g);
*   **And** refresh her `DM-2: Inverse Data Ingestion Dashboard` to display the elevated training targets immediately upon app launch.

##### Scenario 2: Successful Automated Macro Transition to Rest/Recovery Day State
*   **Given** that the user "Sarah Peeters" is entering an "Active Recovery / Rest Day" on Friday according to her workout calendar split;
*   **When** the system clock rolls over to `00:00:01 CET` on Friday;
*   **Then** the engine must instantly revoke the carbohydrate modifier and shift the target back to baseline parameters;
*   **And** ensure her 5x5 Curated Food Matrix choices are updated to hide high-glycogen fueling profiles, showing high-satiety recovery profiles instead.

##### Scenario 3: Manual Workout Calendar Override Rule Interception
*   **Given** that today is designated as a "Heavy Lifting Day" and targets have scaled up programmatically;
*   **When** the user manually updates or changes today's calendar status to "Rest Day" due to unexpected lifestyle disruption or muscle fatigue;
*   **Then** the system must immediately trigger an asynchronous recalculation event;
*   **And** force the daily macro budget to instantly collapse back to recovery thresholds without requiring a full application restart;
*   **And** send a confirmation toast notification: *"Schedule shift captured. Target macros adjusted to maximize fat oxidation for today's recovery window."*

---

## 3. Epic: Bulletproof System Redundancy & Data Continuity
*   **Capabilities Mapped:** `L3-SIG-002 (Heartbeat Listener & Connection Monitor)`, `L3-SIG-004 (Core Fallback Engine Trigger)`, and `L3-UFB-001 (Manual Sensor Fallback Weight Recorder)`
*   **Primary Persona Target:** Thomas De Smet (The Stuck Athlete / Software PM)

### 📋 User Story ID: US-SYS-002 (Automated Signal Dropout Fallback)
**As a** data-driven athlete tracking my metrics in RecompRatio,  
**I want** the system to instantly detect when my wearable or smart scale API stream drops out during an active tracking window,  
**So that** the app programmatically deploys manual backup entry cards, ensuring my 12-week dataset never suffers from a missing day of metrics.

#### ⚙️ Acceptance Criteria (Gherkin Format)

##### Scenario 1: Wearable Sensor Disconnection During Active Ingestion Window (The Signal Drop Exception)
*   **Given** that the user "Thomas De Smet" has an active Bluetooth connection paired with his smart scale/wearable;
*   **And** the system background thread is executing an active data-polling routine;
*   **And** the `L3-SIG-002: Heartbeat Listener` is tracking a healthy connection token;
*   **When** the hardware sensor signal drops out completely or fails to broadcast a validation response packet for more than 45 consecutive seconds;
*   **Then** the background sync engine must mark the connection state status as `DROPPED`;
*   **And** invoke the `L3-SIG-004: Core Fallback Engine Trigger` to intercept the standard interface routing state;
*   **And** dispatch a critical local push warning notification: *"Wearable sync interrupted. Activating RecompRatio Universal Manual Fallback to preserve today's data row."*

##### Scenario 2: Dynamic UI Adaptation and Manual Card Deployment
*   **Given** that the background sync engine has flagged a connection state status as `DROPPED`;
*   **When** Thomas opens or brings the app into the active device foreground;
*   **Then** the UI layer must modify the display shell to render isolated manual data entry cards managed by `DM-11: Journal Domain`;
*   **And** provide high-visibility, simplified numeric input boxes allowing him to manually override and type his current body mass, step counts, and macro metrics;
*   **And** block automated hardware re-polling queries for 15 minutes to prevent continuous background looping and interface stutter.

##### Scenario 3: Automated Offline Local Storage Caching (Data Survival Path)
*   **Given** that the system has entered the manual fallback configuration state due to total network or API loss;
*   **When** Thomas inputs his raw biometric tracking fields and taps the "Commit Manual Entry" validation block;
*   **Then** the application must bypass remote cloud database writing commands to prevent a time-out crash;
*   **And** securely write the serialized data string payload directly into the local native device storage using the encrypted cache buffer (`L3-MAN-002`);
*   **And** display a synchronization status tag on the UI dashboard: *"Metrics Saved Locally (Offline Guard Active)"*.

---

## 4. Epic: Algorithmic Timeline Accountability & Rebound Mechanics
*   **Capabilities Mapped:** `L3-RBD-001 (Fluid Noise Filter)`, `L3-RBD-002 (Caloric Debt Estimator)`, `L3-RBD-003 (Lever Balancer)`, and `L3-REB-003 (Interactive Rebound Selector Interface Handler)`
*   **Primary Persona Target:** Thomas De Smet (The Stuck Athlete / Software PM)

### 📋 User Story ID: US-ALG-003 (Monday Morning Rebound Protocol Selection)
**As a** timeline-bound athlete tracking metrics on RecompRatio,  
**I want** the system to automatically intercept my user interface on Monday morning if a strict timeline deviation is confirmed, forcing me to select an algorithmic recovery lever,  
**So that** my 12-week fat loss deadline is defended through precise mathematical adjustments rather than open-ended timeline drift.

#### ⚙️ Acceptance Criteria (Gherkin Format)

##### Scenario 1: Separation of True Caloric Deviation vs. Normal Fluid Retention Weight Noise
*   **Given** that the user "Thomas De Smet" steps on his Renpho scale on Monday morning between 05:00 and 09:00 CET;
*   **And** his current raw weight entry (`W_current`) shows a spike of `+1.2 kg` relative to his rolling weekly average (`W_7day_avg`);
*   **When** the system background Analytics Engine runs rule `BR-ALG-003`;
*   **And** the check confirms that his weekend logged calories exceeded his target budget (`Cal_tracked > Cal_budget`) OR his weekly step count collapsed beneath thresholds (`S_weekly_avg < Target * 0.85`);
*   **Then** the engine must bypass the `ST-02: TRANSIENT_NOISE` (Amber) fluid state;
*   **And** trigger system status `ST-03: DEVIATION_UNRESOLVED` (Red State - Locked);
*   **And** invoke the `Caloric Debt Estimator` to calculate his net baseline surplus (e.g., exactly 800 kcal debt).

##### Scenario 2: UI Lockdown and Presentation of the Interactive Rebound Interface
*   **Given** that the application state has successfully transitioned into `ST-03: DEVIATION_UNRESOLVED`;
*   **When** Thomas opens or launches the app on his phone;
*   **Then** the UI layer must render a non-dismissible modal overlay that temporarily locks and blocks standard entry logs, journals, or dashboard actions;
*   **And** display a personalized telemetry warning text card: *"Protocol Deviation Analyzed. Your 15% body fat timeline is at risk of drifting by 6 days. Let's engineer the fix."*;
*   **And** render exactly three branching, interactive radio-button choice cards presenting his custom calculated 72-hour recovery levers:
    *   **Option A (The Engine Burn):** Scale baseline steps to 15,333 steps/day for 72 hours; keep food targets constant.
    *   **Option B (The Time Shift):** Enforce a 16:8 Intermittent Fasting window + shave 250 kcal/day off matrix meal plans.
    *   **Option C (The Hybrid Split):** Shave 75 kcal/day off meals + add 15 minutes of post-workout Stairmaster cardio.

##### Scenario 3: Execution State Switch Upon User Selection (The Branching Path)
*   **Given** that the Rebound Selector modal is actively locking the user interface;
*   **When** Thomas taps and validates his choice for **"Option B: The Time Shift"**;
*   **Then** the system state machine must immediately unlock the UI shell and transition into state `ST-04: REBOUND_EXECUTION`;
*   **And** update the `DM-5: Objectives & Execution` data tables to programmatically shave 250 kcal from his Monday-through-Wednesday targets while keeping his protein targets locked at 100% optimization;
*   **And** update `DM-11: Journal Domain` interfaces to structurally hide all Breakfast meal matrix profile templates until the 72-hour recovery window epoch expires;
*   **And** render a real-time countdown progress widget on the home dashboard banner tracking hours remaining in the protocol (e.g., *"Rebound Protocol Active: 72 Hours Remaining"*).

---

## 5. Epic: Zero-Friction Nutrition Execution (The 5x5 Curated Food Matrix)
*   **Capabilities Mapped:** `L3-DB-001 (5x5 Curated Food Catalog)`, `L3-BIO-001 (Profile Ingestion - Budget & Allergen Constraints)`, `L3-TTC-001 (One-Tap Matrix Validator)`, and `L3-XP-001 (Asynchronous Event Validation Listener)`
*   **Primary Persona Target:** Daan Martens (The "8-to-17" Shredded Student in Leuven)

### 📋 User Story ID: US-MTX-004 (Localized 5x5 Matrix Generation & Tick-to-Commit Logging)
**As a** budget-conscious student athlete using RecompRatio,  
**I want** the system to generate 5 pre-calculated, macro-matched meal options per slot using affordable Belgian supermarket staples that I can log with a single tap,  
**So that** I eliminate tracking exhaustion, stay within my student grocery budget, and hit my fat-loss macros without scanning barcodes.

#### ⚙️ Acceptance Criteria (Gherkin Format)

##### Scenario 1: Automated Generation of Budget-Constrained Belgian Meal Matrix
*   **Given** that the user "Daan Martens" has configured his profile in `DM-1` with a "Budget / Student" tier preference and a `2,100 kcal` daily cutting target;
*   **And** he has set his preferred meal frequency to 3 main meals + 1 post-workout snack;
*   **When** the `DM-5: Objectives & Execution Engine` compiles his daily meal plan at `00:00:01 CET`;
*   **Then** the `DM-6: Nutrition Domain` must query the internal `5x5 Curated Food Catalog` (`L3-DB-001`) filtering strictly for cost-effective retail staples available at Belgian chains (**Colruyt / Aldi**);
*   **And** render exactly 5 distinct, macro-matched meal profiles per slot (e.g., Breakfast Options 1–5) where each option sits within a `±15 kcal` and `±2g Protein` variance of that slot's target budget.

##### Scenario 2: One-Tap "Tick-to-Commit" Intake Logging & Asynchronous XP Dispatch
*   **Given** that Daan is viewing his "Lunch" slot inside `DM-11: Journal Domain` showing his 5 curated options;
*   **And** he eats "Option 2: Colruyt Everyday Chicken Breast, Basmati Rice & Frozen Broccoli (650 kcal | 55g P | 70g C | 12g F)";
*   **When** Daan taps the **"Tick-to-Commit"** validation checkbox next to Option 2;
*   **Then** the system must immediately commit the exact macronutrient values to today's active intake ledger without requiring barcode scanning or weight adjustments;
*   **And** update the `DM-2: Daily Hub Dashboard` remaining calorie and macro gauges in real time (`< 200ms` latency);
*   **And** fire an asynchronous `MEAL_COMMITTED` event to `DM-10: Gamification Engine` (`L3-XP-001`) to silently award `+25 XP` toward his daily consistency streak.

##### Scenario 3: Allergen & Intolerance Exclusion Boundary Check
*   **Given** that a user profile (e.g., Sarah Peeters) has a `Lactose Intolerance` flag saved in `DM-1: Biological Baseline Mapping`;
*   **When** the `5x5 Curated Food Matrix` generates her 5 meal profiles for any slot;
*   **Then** the engine must strictly exclude all dairy-containing ingredients (e.g., standard whey, cow's milk, regular quark) from the generated options;
*   **And** substitute verified lactose-free Belgian retail equivalents (e.g., Alpro soy alternatives or lactose-free skyr) while preserving identical protein-to-calorie ratios.

---

## 6. Epic: Deep Bio-Impedance Analytics & Athlete Mode Calibration
*   **Capabilities Mapped:** `L3-INT-003 (Dashboard Athlete Mode Toggle)`, `L3-BIO-003 (Athlete Mode Calculator)`, `L3-ANL-004 (7-Day Weight Exponential Moving Average Calculator)`, and `L3-VIS-002 (Dual-Axis Composition Metric Overlay)`
*   **Primary Persona Target:** Maxime "Max" Laurent (The Data-Driven Bodybuilder in Liège)

### 📋 User Story ID: US-BIO-005 (Athlete Mode BIA Calibration & Recomposition Trend Overlay)
**As a** competitive natural bodybuilder with dense skeletal muscle mass,  
**I want** to toggle "Athlete Mode" on my bio-impedance calculations and view a 7-day smoothed composition overlay against raw scale weight,  
**So that** standard clinical formulas do not misclassify my dense muscle tissue as excess body fat, and I do not prematurely slash calories during normal scale plateaus.

#### ⚙️ Acceptance Criteria (Gherkin Format)

##### Scenario 1: Switching Bioelectrical Impedance (BIA) Formulas to Athlete Mode
*   **Given** that the user "Maxime Laurent" (92 kg, 180 cm) has paired his Renpho smart scale with `DM-3: Telemetry Background Services`;
*   **And** standard clinical BIA equations calculate his body fat at `19.5%` due to high intracellular water and dense lean tissue;
*   **When** Max activates the **"Athlete Mode"** toggle inside `DM-2: Daily Hub Dashboard` settings (`L3-INT-003`);
*   **Then** the `DM-4: Simulation Engine` (`L3-SIM-004`) must immediately switch its impedance resistance coefficients to athletic population constants (`L3-BIO-003`);
*   **And** recalculate his 13 core body composition parameters within `500ms`, updating his dashboard Body Fat % card to `16.0%` and adjusting his Skeletal Muscle Mass index accordingly;
*   **And** retroactively apply the Athlete Mode coefficient across his historical scale logs so trend lines remain mathematically consistent.

##### Scenario 2: Suppressing Calorie-Cut Panic During a Scale Plateau via Dual-Axis Overlay
*   **Given** that Max's raw morning scale weight has remained flat at `90.2 kg` for 6 consecutive days;
*   **And** his `DM-9: Progress & Bio-Analytics` logs show his Skeletal Muscle Mass increased by `+0.3 kg` while his Body Fat % dropped by `-0.4%`;
*   **When** Max opens `DM-9: Progress & Bio-Analytics` and selects the **Dual-Axis Composition Overlay** (`L3-VIS-002`) pairing `7-Day Weight EMA` against `Body Fat %`;
*   **Then** the system must render a smooth dual-axis line chart isolating the downward fat-mass vector from the flat total-mass line;
*   **And** the `DM-4: Coaching Generator` (`L3-COA-001`) must suppress any automatic calorie-reduction triggers;
*   **And** display a tactical insight banner: *"True Recomposition Detected: Scale mass is stable (+0.3 kg lean tissue gained, -0.4% fat stripped). Maintain current 2,450 kcal budget."*

##### Scenario 3: Handling Missing BIA Impedance Data (Scale Weight-Only Fallback)
*   **Given** that Max logs a manual morning weight via `DM-11: Journal Domain` (`L3-UFB-001`) without stepping on a BIA smart scale;
*   **When** the `DM-9: Trend Smoothing Filter` processes the new entry;
*   **Then** the system must update the `7-Day Weight EMA` line (`L3-ANL-004`) using the manual mass value;
*   **And** carry forward the last verified Body Fat % as a dotted projection line rather than plotting a `0%` null drop on the dual-axis chart.

---

## 7. Epic: Freemium Acquisition & Core Data Ingestion (Free Tier)
*   **Capabilities Mapped:** `L3-API-001 (Background Step Poller)`, `L3-HUB-002 (Unified Stream Display)`, `L3-UFB-001 (Manual Sensor Fallback Weight Recorder)`, `L3-UFB-002 (Manual Activity Output Step Estimator)`, and `L3-EXE-001 (Multiplex Set Performance Logger)`
*   **Primary Persona Target:** Mehdi Benali (The Skeptical Gym Regular — Charleroi, Wallonia)

### 📋 User Story ID: US-FRE-006 (The Inverted Sync & 5-Second Fail-Safe Manual Log)
**As** Mehdi Benali, a skeptical gym-goer onboarding onto RecompRatio's Free Tier,  
**I want** the app to automatically pull my basic daily steps and body weight from Apple Health while giving me a 5-second manual entry fallback screen,  
**So that** I can replace my scattered spreadsheet and Apple Health checks with one unified dashboard without paying upfront or losing data when my Bluetooth scale fails to sync.

#### ⚙️ Acceptance Criteria (Gherkin Format)

##### Scenario 1: Automated Background Ingestion of Basic Health Metrics (The Inverted Sync)
*   **Given** that Mehdi holds an active `FREE_TIER` account in `DM-1: Identity & Profile Domain`;
*   **And** has granted read-only OS permissions for `Steps` and `Body Mass` via Apple HealthKit (`L3-ONB-006`);
*   **When** the `DM-3: Background Step Poller` (`L3-API-001`) executes its scheduled 15-minute sync cycle;
*   **Then** the system must ingest his latest cumulative step count and raw body weight payload;
*   **And** render both values cleanly inside `DM-2: Inverse Data Ingestion Dashboard` (`L3-HUB-002`);
*   **And** enforce tier boundaries by locking deep bio-impedance fields (Visceral Fat, Skeletal Muscle Mass, Athlete Mode) behind a non-intrusive Premium upgrade badge.

##### Scenario 2: Rapid 5-Second Fail-Safe Manual Entry Override
*   **Given** that Mehdi's entry-level Bluetooth scale fails to push his morning weigh-in to Apple Health;
*   **When** Mehdi taps the **"5-Second Fail-Safe Log"** quick-action button on the dashboard (`L3-INT-002`);
*   **Then** `DM-11: Journal Domain` must open a lightweight, single-screen manual entry card (`L3-UFB-001` / `L3-UFB-002`) featuring pre-focused numeric keypads for `Weight (kg)`, `Steps`, `Calories`, and `Protein (g)`;
*   **And** allow Mehdi to input and commit all four values in under 5 seconds (`<= 3 taps` from dashboard to save);
*   **And** immediately recalculate his dashboard's remaining calorie balance (`L3-BAL-001`).

---

### 📋 User Story ID: US-FRE-007 (Basic Gym Workout Set & Rep Logger)
**As** Mehdi Benali, a regular lifter training 4x/week at Basic-Fit in Charleroi,  
**I want** to digitally log my exercises, working weights, and repetitions during my session with an integrated rest timer,  
**So that** I can ditch my messy iPhone Notes workout logs and track progressive overload inside the same app as my daily weight and steps.

#### ⚙️ Acceptance Criteria (Gherkin Format)

##### Scenario 1: Logging Standard Sets, Reps, and Load Weight
*   **Given** that Mehdi (`FREE_TIER`) starts an active Push-Day training session inside `DM-7: Workout Tracking Domain`;
*   **And** selects "Barbell Bench Press" from the core exercise library;
*   **When** Mehdi enters `85 kg` for Load and `8` for Reps and taps the set-completion checkmark (`L3-EXE-001`);
*   **Then** the system must save the completed set to his active session log and display his previous best set directly above the input row for quick progressive-overload reference;
*   **And** automatically launch the `L3-EXE-002: Automated Rest-Window Countdown Timer` (default `90 seconds`).

##### Scenario 2: Tier Boundary Enforcement on Closed-Loop Macro Cycling
*   **Given** that Mehdi (`FREE_TIER`) completes and saves his Push-Day resistance workout in `DM-7`;
*   **When** the session finishes and writes to the database;
*   **Then** the system must log his completed workout duration and basic tonnage to his history;
*   **And** keep his `DM-5` daily calorie and carbohydrate targets static at his baseline setting, displaying a contextual conversion prompt: *"Upgrade to RecompRatio Premium to auto-boost training-day carbs based on today's lifting volume."*
