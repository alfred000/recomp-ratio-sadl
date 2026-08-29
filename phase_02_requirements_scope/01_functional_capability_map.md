# Functional Capability Map (FCM): RecompRatio Enterprise Architecture

## 1. Document Purpose
This document establishes the definitive, domain-driven capability architecture for RecompRatio. It enforces clear segregation of duties between low-level telemetry streams, background event listeners, strategic planning engines, and interactive entry layers. The architecture is explicitly designed to govern the three levers of physical transformation: Energy Intake, Energy Output, and Performance/Muscle Preservation.

---

## 2. Enterprise Domain Landscape

```text
[RecompRatio Enterprise System Architecture]
   ├── DM-1: IDENTITY & PROFILE DOMAIN (Access, Privacy, Onboarding & Biological Baselines)
   ├── DM-2: TELEMETRY INGESTION DOMAIN (Low-Level Hardware Streams & Background API Workers)
   ├── DM-3: INVERSE DATA HUB DOMAIN (The Centralized Daily Dashboard Aggregation Layer)
   ├── DM-4: INTELLIGENCE & INSIGHTS DOMAIN (Algorithmic Logic, Rebound & Predictive Guardrails)
   ├── DM-5: OBJECTIVES & EXECUTION DOMAIN (Calorie/Macro Settings, Meal Planning & Timelines)
   ├── DM-6: NUTRITION & INTEGRATED FOOD DOMAIN (Internal Database, Recipes & Ingredient Math)
   ├── DM-7: WORKOUT TRACKING DOMAIN (Training Splits, Progressive Overload & Gym Session Logs)
   ├── DM-8: BEHAVIORAL TRACKING DOMAIN (Sleep, Intermittent Fasting Timers, & Active Output)
   ├── DM-9: PROGRESS & BIO-ANALYTICS DOMAIN (Moving Averages, Composition Ratios & Anthropometrics)
   ├── DM-10: GAMIFICATION ENGINE DOMAIN (Asynchronous Event Listeners, Progression & Achievements)
   └── DM-11: JOURNAL DOMAIN (Universal Manual Fallback & "Tick-to-Commit" Verification)
```

---

## 3. Detailed Capability & Service Mapping

### 🔐 DM-1: Identity & Profile Domain
**Domain Focus:** Security verification, OAuth credential management, biological identity mapping, and localized multi-step onboarding diagnostics.

#### L2-ONB: Interactive Onboarding & Diagnostic Funnel
*   **L3-ONB-001 (Anthropometric Assessment Guide):** Conducts a step-by-step questionnaire capturing biological sex, height, date of birth, and regional measurement system preferences.
*   **L3-ONB-002 (Lifestyle Activity Modifier Recorder):** Prompts the user to select their non-exercise daily activity level (Sedentary, Lightly Active, Moderately Active, Highly Active) to initialize metabolic variables.
*   **L3-ONB-003 (Objective Alignment Capture):** Presents mutually exclusive primary targets (Weight Loss, Muscle Gain, Health Maintenance, Event Training) to structure downstream algorithmic suggestions.
*   **L3-ONB-004 (Metabolic Profile Initialization):** Pipes collected anthropometric metrics into isolated metabolic equation scripts to calculate the user's initial Total Daily Energy Expenditure (TDEE).
*   **L3-ONB-005 (Velocity Parameter Validator):** Prompts the user to define their preferred weekly progress speed (e.g., lose 0.25kg, 0.5kg, or 1kg per week) and validates that the goal sits within safe metabolic parameters.
*   **L3-ONB-006 (Global Telemetry Consent Requestor):** Presents system dialog prompts requesting user authorization to hook into native phone health data stores (Apple Health, Google Health Connect) and smart scale devices/APIs.
*   **L3-ONB-007 (Initial Macronutrient Split Proposer):** Recommends an initial daily distribution of Carbs, Fats, and Proteins based on the onboarding goal, allowing the user to accept or tweak percentages on a slider.
*   **L3-ONB-008 (Onboarding State Serializer):** Serializes the collected onboarding questionnaire array and writes it through a Data Access Object (DAO) to secure local encrypted storage before compiling the final profile.
*   **L3-ONB-009 (Virtual App Tutorial Overlay):** Overlays a guided interactive tour highlighting key functional zones (Journal, Progress, Goals) upon first landing on the main screen.
*   **L3-ONB-010 (Onboarding State Toggle):** Toggles a boolean database flag marking the user account as fully onboarded, permanently closing the diagnostic routing funnel for subsequent app launches.

#### L2-ATH: Athlete Biometrics & Customization
*   **L3-ATH-001 (Multipoint Anthropometric Circumference Tracker):** Provides clear entry fields to manually track physical measurements for the neck, chest, waist, hips, biceps, and thighs.
*   **L3-ATH-002 (Dynamic Caloric Multiplier Realignment):** Modifies basic biological flags (such as sex or base metrics), automatically forcing the background engine to re-run TDEE and BMR equations for current active goals.
*   **L3-ATH-003 (Localized Display Preference Handler):** Updates application-wide display parameters for language, weight scales (lbs/kg), fluid scales (oz/ml), and distance variables (miles/km).

#### L2-AUTH: Secure Authentication & Session Management
*   **L3-AUTH-001 (New User Registration Handler):** Captures basic registration fields, verifies password complexity rules, checks for email uniqueness in the local cache, and passes a creation request to the Core Network layer.
*   **L3-AUTH-002 (Cryptographic Email Verification Dispatcher):** Generates a unique cryptographic registration token, bundles it into an email template, and routes it via the system router to confirm user email ownership.
*   **L3-AUTH-003 (Secure Protocol User Authenticator):** Validates user-input email and password against encrypted database hashes, generating a short-lived JSON Web Token (JWT) upon success.
*   **L3-AUTH-004 (Background Session Token Refresh Loop):** Detect when an active JWT session token is within 5 minutes of expiring, securely broadcasts the refresh token in the background, and seamlessly extends the user session without interface interruption.
*   **L3-AUTH-005 (Password Reset Sequence Controller):** Accepts a requested email address, invalidates all currently active remote sessions, and issues a time-limited tokenized web link to input a replacement password.
*   **L3-AUTH-006 (Session Invalidator & Volatile Purger):** Terminates the current user session, purges token strings from active memory, flashes temporary application caches, and returns the view state to the landing login card.
*   **L3-AUTH-007 (Unauthenticated API Request Interceptor):** Captures HTTP 401 unauthorized errors across all domains or modules, locks the user interface down, and routes the user back to the login gateway to prevent local data exposure.
*   **L3-AUTH-008 (Remote Concurrent Session Terminator):** Fetches a list of active hardware device fingerprints tied to the user profile, allowing the user to select and manually revoke tokens for external devices.

#### L2-PRF: Account Profile & Preferences
*   **L3-PRF-001 (Account Schema Modifier):** Allows editing of account name, primary email address, and profile picture, checking network rules before committing modifications.
*   **L3-PRF-002 (Granular Notification Routing Matrix):** Provides an interactive checklist allowing the user to toggle push notifications, local alarms, and weekly email roundups on or off independently via the Notification Service.
*   **L3-PRF-003 (UI Theme Display Switcher):** Switches active UI stylesheets between light and dark typography scales across the entire application shell.

---

### 🎛️ DM-2: Inverse Data Ingestion Domain (The Centralized Daily Hub Dashboard)
**Domain Focus:** Real-time user-facing visualization and layout orchestration. Acts as a unified reactive engine that consumes and aggregates metrics across all feature domains to present a single source of truth dashboard.

#### L2-BAL: Energy & Macronutrient Balance Orchestration
*   **L3-BAL-001 (Calorie & Macro Balances Viewer):** Calculates and displays remaining daily calories alongside dynamic carbohydrate, fat, and protein gauges based on real-time tracking data.
*   **L3-BAL-002 (Calorie Netting & Exercise Compensation Engine):** Operates a live, reactive calculation module on the main dashboard to handle the "Earn Back" logic using the following tracking equation: `Calories Remaining = Daily Goal - Food Consumed + Exercise Burn`.
*   **L3-BAL-003 (Real-Time Macro Gram Breakdown Display):** Renders read-only progress bars showing current daily intake grams for Carbs, Fats, and Proteins directly against active targets determined by DM-5.
*   **L3-BAL-004 (Premium Nutrient View Switcher):** Intercepts profile authorization states to allow Premium tier athletes to toggle macro cards between absolute grams, relative percentages, or targeted display profiles (e.g., Carb Conscious, Heart Healthy).

#### L2-VNB: Visual Analytics & Biometric Widgets
*   **L3-VNB-001 (Dynamic Sparkline Graph Embed):** Renders a lean, non-interactive sparkline graph directly on the home screen view displaying a rolling 7-day trend of body weight data points.
*   **L3-VNB-002 (Weight Trend Delta Indicator):** Computes the mathematical variance between today's weight and the starting baseline or ultimate target weight, outputting a prominent `+ / -` data widget on the main banner.
*   **L3-VNB-003 (Biometric Card Color-Code Engine):** Evaluates incoming body composition and scale readings against standardized WHO health indices to dynamically shift dashboard UI accents (Green = Normal, Yellow = Elevated, Red = Critical/Severe).

#### L2-DSY: Telemetry Sync, Timers & Coach Feeds
*   **L3-DSY-001 (Hardware Connection Status Reflector):** Reads live states from background synchronization daemons to project real-time connectivity identifiers (e.g., "Watch Connected," "Syncing Scale...") onto the UI shell.
*   **L3-DSY-002 (Running Fasting Countdown Display):** Fetches the active time-restricted feeding state from DM-8 to operate a live, read-only countdown clock showing hours and minutes remaining in the fasting/eating block.
*   **L3-DSY-003 (Virtual Coach Highlight Banner):** Queries top-ranked algorithmic alert logs from DM-4 to dynamically project high-priority behavioral insight cards at the apex of the home screen feed.

#### L2-INT: Dashboard Interactivity & Fallback Actions
*   **L3-INT-001 (App Foreground Auto-Refresh Controller):** Detects when the application transitions from a suspended state to the active device OS foreground, immediately firing asynchronous read requests to reload all UI dashboard blocks.
*   **L3-INT-002 (Quick-Add Diagnostic Entry Form):** Provides a high-visibility manual trigger button on the dashboard layout allowing users to instantly type raw weight or body fat data parameters when a smart scale is unavailable.
*   **L3-INT-003 (Dashboard Athlete Mode Toggle):** Implements a direct setting switch on the dashboard panel to shift background calculation formulas to "Athlete Mode," adjusting how resistance data evaluates dense muscle tissue.
*   **L3-INT-004 (Wearable Ingestion Cluster Synchronization):** Interacts with integration pipelines to cleanly display ingested steps, sleep cycles, macros, and cardio adjustments inside the "Healthy Habits" dashboard cluster.

---

### 📡 DM-3: Telemetry Background Services Domain
*(Note: Relocated to DM-3 to keep low-level hardware code structures separated from the DM-2 Dashboard display layers)*
**Domain Focus:** Automated background data tracking, low-latency hardware signal processing, stream filtering, and API connectivity.
*   **L2-API: Wearable & Aggregator Background Workers**
    *   *L3-API-001 (Background Step Poller):* Fetch updated daily step metrics from native OS Health Vaults every 15 minutes.
    *   *L3-API-002 (Continuous Heart Rate Streamer):* Ingests streaming heart rate frequencies via native smartwatch API bridges.
    *   *L3-API-003 (Sleep Waveform Ingestor):* Downloads raw sleep duration, REM, Deep, and Light cycle boundaries upon device connection.
    *   *L3-API-004 (External Tracker Sync):* Pulls baseline macronutrient summaries from external applications (MyFitnessPal, MacroFactor).
*   **L2-SIG: Signal Processing & Redundancy Handlers**
    *   *L3-SIG-001 (Raw BIA Payload Parser):* Extracts raw bioelectrical impedance resistance values from a Bluetooth smart scale payload.
    *   *L3-SIG-002 (Heartbeat Listener & Connection Monitor):* Marks a wearable connection as "Dropped" if a signal fails for more than 45 seconds.
    *   *L3-SIG-003 (Spurious Sensor Noise Filter):* Applies a rolling median filter to incoming biometric streams to discard impossible spikes before writing data to storage.
    *   *L3-SIG-004 (Core Fallback Engine Trigger):* Intercepts the system state when a wearable signal drops midway through tracking and calls the Journal domain to spin up manual entry cards.
    *   *L3-SIG-005 (Asynchronous Sync Reconciliation Engine):* Background batch reconciliation process to merge locally cached historical steps and weight logs with the cloud database without duplicates.

---

### 🧠 DM-4: Intelligence & Insights Domain
**Domain Focus:** Virtual intelligence execution, predictive pattern-mining, biological state processing, and mathematical insight generation. Combines data-driven retrospective analysis with prospective metabolic simulations.

#### L2-ANL: Retrospective Analytics Engine
*   **L3-ANL-001 (Multi-Domain Tracking Integrity Auditor):** Reviews active database tables across tracking modules (Nutrition, Habits, Body Composition) to confirm if logging density satisfies minimum confidence thresholds required for insight generation.
*   **L3-ANL-002 (Behavioral Anomaly & Variance Miner):** Scans historical logs to identify structural lifestyle correlations and variance triggers (e.g., flagging a statistically significant drop in sleep duration following a late-night high-sodium caloric surplus).
*   **L3-ANL-003 (Weekly Caloric Balance Sheet Aggregator):** Aggregates 7 rolling days of net nutrition intake versus cumulative active exercise energy expenditure to formulate a clean, structural balance sheet showing the exact weekly deficit/surplus debt.
*   **L3-ANL-004 (7-Day Weight Exponential Moving Average Calculator):** Applies a 7-day Exponential Moving Average (EMA) mathematical formula to raw scale inputs, smoothing out daily hydration noise and sodium-driven fluid weight spikes on visual charts.
*   **L3-ANL-005 (Multi-Week Comparative Volume Compiler):** Compiles completed gym logging tables across historical ranges to structure bar chart vectors tracking cumulative volume over time.
*   **L3-ANL-006 (Time-Series Nutrition Intake Grouper):** Manages calendar date filtering constraints (Week, Month, Year) to organize daily raw macronutrient tracking sets into coherent time-series aggregations.
*   **L3-ANL-007 (Behavioral Compliance Threshold Auditor):** Evaluates multi-week habit tracking records to compute absolute user consistency and compliance scores, explicitly highlighting where adherence parameters are slipping or strengthening.
*   **L3-ANL-008 (Dual-Axis Biometric Correlation Mapper):** Correlates divergent variables onto a single dual-axis matrix (e.g., Sleep Duration mapped against Calorie Intake) to assist the athlete in visually locating non-obvious performance limiters.

#### L2-SIM: Prospective Simulation & Forecasting Engine
*   **L3-SIM-001 (Metabolic Budget Target Recommender):** Programmatically compares actual physical rate-of-change velocities against strict target timelines to formulate optimized baseline modifications for daily calorie and macronutrient budgets.
*   **L3-SIM-002 (Metabolic Predictive Projection Service):** Routes current lean body mass configurations, active deficits, and timeline constraints through isolated thermodynamic metabolic equations to output high-accuracy physical body composition projections.
*   **L3-SIM-003 (Interactive Recomposition Prediction Slider Handler):** Manages backend math calculations for interactive predictive UI widgets, letting users modify hypothetical calorie/step limits to immediately visualize future lean mass-to-fat ratio drift parameters.
*   **L3-SIM-004 (13-Core Body Composition Calculator):** Consumes raw scale mass and bioelectrical impedance (BIA) resistance values from DM-3, passing them through initialized biological profiles (age, height, sex) to instantly calculate BMI, Body Fat %, Muscle Mass, Visceral Fat, and Metabolic Age.

#### L2-COA: Dynamic Coaching & Notification Delivery
*   **L3-COA-001 (Personalized Coach Insight Generator):** Synthesizes structural findings from the Analytics Engine with logical guidance templates to generate custom, context-aware text advice cards served up to DM-2.
*   **L3-COA-002 (Nutrient Deficiency & Optimization Alerter):** Flags micro or macronutrient deficiency vectors across logging records and cross-references them with the internal food domain to output optimal food alternative recommendations.
*   **L3-COA-003 (Adaptive Workout Recovery Scale Service):** Evaluates depressed sleep scores, extended fasting windows, or depressed heart rate variability (HRV) indices to dynamically generate downscaled training volume recommendations for active workout sessions.
*   **L3-COA-004 (High-Urgency Lifestyle Intervention Queue):** Monitored by the Notification Service; intercepts dangerous biological combinations (e.g., severe chronic caloric deprivation mixed with excessive training volumes) to force high-urgency recovery notifications.
*   **L3-COA-005 (Stale Coaching Insight Invalidator):** Programmatically purges outdated, active advice cards from cache structures the moment a user updates their core roadmap configuration or targets, preventing legacy guidance bleed.

---

### 🎯 DM-5: Objectives & Execution Domain
**Domain Focus:** Strategy formulation, thermodynamic roadmap calculations, safety validation, and multi-variant caloric scheduling. Converts long-term physical targets into strict daily action plans.

#### L2-TDE: Dynamic Metabolic Budgeting & Scaling
*   **L3-TDE-001 (Dynamic Energy Expenditure Estimator):** Processes biological attributes (Current Weight, Height, Age, Sex, Activity Multiplier) from DM-1 through integrated metabolic calculation scripts (e.g., Harris-Benedict, Mifflin-St Jeor) to generate a baseline daily Total Daily Energy Expenditure (TDEE).
*   **L3-TDE-002 (Weight Velocity Trajectory Scaler):** Maps preferred weekly progress trajectories (e.g., lose 0.5 kg or 1 lb per week) to mathematical calorie adjustments based on thermodynamic constants (e.g., subtracting exactly 500 kcal/day for a 1 lb/week fat loss target).
*   **L3-TDE-003 (Biological Safety Threshold Enforcer):** Validates configuration entries against physiological floors (hard limit of 1,200 kcal/day for biological females, 1,500 kcal/day for biological males; max weekly velocity cap of 2 lbs or 1 kg per week), triggering system exceptions to block non-compliant setups.
*   **L3-TDE-004 (Interdependent Macronutrient Ratio Calculator):** Enforces a strict 100% total verification rule across macronutrient percentage sliders; locks configuration saves if sums mismatch. Upgrades to absolute absolute gram allocation mapping for Premium tier athletes.

#### L2-SCH: Multi-Variant Dynamic Scheduling
*   **L3-SCH-001 (Day-of-the-Week Metric Cycler):** Tracks calendar day states to let users override global baselines with independent calorie/macro caps for custom dates, enabling high energy targets on heavy lifting days and low targets on rest days without manual daily updates.
*   **L3-SCH-002 (The 2-Free-Meals Allocation Engine):** Programmatically schedules and tracks exactly two calculated weekly free meals, balancing the localized surplus anomalies within the broader 12-week net deficit ledger.

#### L2-TRG: Target Profiles & Horizon Modeling
*   **L3-TRG-001 (Long-Term Absolute Weight Configurator):** Captures ultimate target body mass values, subjecting inputs to biological safety criteria before saving to storage layers.
*   **L3-TRG-002 (Target Composition Benchmark Handler):** Processes desired body fat percentage configurations to compute lean tissue mass goals and determine required change vectors.
*   **L3-TRG-003 (Goal Completion Horizon Predictor):** Consumes actual progress speeds and remaining target distances to calculate estimated target achievement dates via the Analytics Engine.
*   **L3-TRG-004 (Status Transition Maintenance Protocol):** Detects weight goal completion and prompts the user to migrate their account state to "Maintenance Mode," automatically re-balancing calorie settings to match calculated TDEE.
*   **L3-TRG-005 (Cross-Domain Goal Changer Cascade):** Instantly broadcasts updated target benchmarks to all connected tracking layers (Nutrition, Workouts, Habits) upon core roadmap reconfigurations.

#### L2-PRG: Analytics Progress Ingestion & Triggers
*   **L3-PRG-001 (Absolute Total Weight Loss Calculator):** Computes and renders net absolute weight deltas from day-one baselines alongside the exact percentage of the target distance covered against the main goal.
*   **L3-PRG-002 (Absolute Body Fat Reduction Compiler):** Aggregates bioelectrical impedance metrics to track net reductions in body fat percentage, dynamically mapping the delta to a total progress completion rate toward the user's targeted body fat threshold.
*   **L3-PRG-003 (Baseline Re-anchoring Progress Recalculator):** Allows users to update or shift their historical starting origin point (e.g., resetting a baseline post-holiday), instantly wiping old trend histories to execute a full recalculation of progress percentages.
*   **L3-PRG-004 (Fractional Milestone Notification Trigger):** Monitored by the Notification Engine; periodically audits tracking rows to identify when users cross custom fractional completion thresholds (e.g., passing 40% of the way toward a target), firing a smart motivational push notification.
*   **L3-PRG-005 (Milestone Accomplishment Status Freezer):** Detects target completion vectors, freezes historical metrics to archive records, and broadcasts a validation flag to the Gamification Engine to trigger reward cycles.
*   **L3-PRG-006 (Target Parameter Factory Resetter):** Executes a total clear command that purges current active metrics and goals, returning the module configuration variables to factory defaults.

---

### 🥗 DM-6: Nutrition & Integrated Food Domain
**Domain Focus:** Energy Intake infrastructure management. Governs relational food data catalogs, structural recipe inheritance, batch ingredient mathematics, and complex entry grouping mechanics.

#### L2-DB: Internal Repository & Index Search Services
*   **L3-DB-001 (Keyword Lookup Global Search Engine):** Queries remote cloud and local food dictionary indices using string keywords, returning filtered matching product arrays categorized by localized search relevance.
*   **L3-DB-002 (Public Database Personal Favorite Flag):** Establishes an explicit relational data link between the user account and verified global food items, forcing marked selections to prioritize at the apex of search index caches.
*   **L3-DB-003 (Daily Cumulative Macro Balance Engine):** Totals real-time calorie, carbohydrate, fat, and protein inputs from active meal logs to update downstream balance indicators.
*   **L3-DB-004 (Interconnected Meal Proportion Configurator):** Allows configuring structural percentage boundaries across distinct eating windows (e.g., maintaining Breakfast thresholds to a strict 20% limit of daily caloric budget constraints).
*   **L3-DB-005 (Excessive Micronutrient Guardrail Monitor):** Scans daily log logs against security thresholds (e.g., sodium ceilings, sugar limits), broadcasting high-urgency notifications if values breach safe parameters.

#### L2-CFM: Custom Food Library Management
*   **L3-CFM-001 (Custom Single-Item Food Creator):** Writes a brand-new, unlisted food item into the user's private schema database library based on explicit parameters: product name, brand, reference serving scale mass, calories, and mandatory macronutrient breakdowns.
*   **L3-CFM-002 (Custom Food Profile Modifier):** Updates nutritional values or serving metrics of an existing custom food item; cascades alterations onto future journal choices while preserving legacy tracking timelines.

#### L2-MMG: Meal Management & Diary Grouping
*   **L3-MMG-001 (Food Entry Slot Binder):** Binds selected food identifiers and corresponding serving scale multipliers to specific diary slot indices (Breakfast, Lunch, Dinner, Snack) for a specified calendar timestamp.
*   **L3-MMG-002 (Diary Slot Reusable Meal Packager):** Groups multiple discrete entries currently logged within a food diary slot and packages them as a single combined shortcut asset (e.g., "Standard Breakfast") for rapid injection later.
*   **L3-MMG-003 (Reusable Meal Layout Purger):** Deletes saved meal layout shortcuts from the user library without modifying or corrupting past database journal rows where that shortcut was previously used.
*   **L3-MMG-004 (Historical Meal Block Duplicator):** Clones a historical collection of diary slot rows from a past date directly into today's timeline grid to minimize data logging exhaustion.
*   **L3-MMG-005 (Manual Quick-Calorie Logging Interface):** Provides a rapid entry override channel to log isolated caloric and macronutrient numbers when an active food choice cannot be found within the curated database.

#### L2-RMG: Recipe Management & Ingredient Mathematics
*   **L3-RMG-001 (Multi-Ingredient Recipe Container):** Structures an ingredient-based dish by nesting existing database items into a master recipe list, calculating absolute total batch macronutrients divided by a specified serving denominator.
*   **L3-RMG-002 (Dynamic Cooked-Batch Weight Simulation Engine):** Executes a mathematical aggregation of raw-to-cooked item transformations, calculating precise macro distributions per gram of a cooked batch matrix.
*   **L3-RMG-003 (Active Recipe Quantity Calibrator):** Modifies ingredient quantities, adds alternative sub-components, or re-scales serving denominators within a saved recipe container, automatically executing mass recalculation rules.
*   **L3-RMG-004 (Polymorphic Multi-Level Recipe Nester):** Enables nesting an existing custom recipe (e.g., Homemade Tomato Sauce) as a fractional ingredient inside a larger recipe container (e.g., Homemade Lasagna) while maintaining proper data inheritance and calculations.
*   **L3-RMG-005 (Recipe Diary Decompressor Shortcut):** Unpacks a custom recipe down into its constituent atomic sub-ingredients straight into the Food Diary layout as individual lines, letting users tweak or change independent portions on the fly.

---

### 🏋️‍♂️ DM-7: Workout Tracking Domain
**Domain Focus:** Performance monitoring and training split management. Coordinates muscle stimulation, tracks athletic progressive overload vectors, and analyzes structural fatigue distributions to preserve absolute power metrics during a fat-loss restriction phase.

#### L2-RUT: Routine Architecture & Design
*   **L3-RUT-001 (Multi-Exercise Workout Template Constructor):** Constructs reusable weight-training routine blueprints by querying, ordering, and saving distinct exercise entities selected from the core system database library.
*   **L3-RUT-002 (Incomplete Workout Session Auto-Saver):** Intercepts active tracking state arrays to continuously cache workout entries locally, preventing data destruction or session loss during background app crashes or unexpected exit events.

#### L2-EXE: Active Session Execution & Interactivity
*   **L3-EXE-001 (Multiplex Set Performance Logger):** Operates secure input fields within an active workout panel to document exact mass loads, reps performed, and Rate of Perceived Exertion (RPE) tokens for every exercise set.
*   **L3-EXE-002 (Automated Rest-Window Countdown Timer):** Launches an interactive countdown timer modal immediately upon a user saving a completed training set, coordinating local thread signals to fire haptic feedback alerts when the rest period terminates.

#### L2-WLA: Retrospective Workout Load Analytics
*   **L3-WLA-001 (Real-Time Progressive Overload Evaluator):** Queries historical exercise profile rows via the Analytics Engine to contrast the active logged set against past personal records, outputting prominent UI target indicators to encourage overload execution.
*   **L3-WLA-002 (Session Cumulative Volume-Load Calculator):** Computes total lifting tonnage metrics at gym session termination by running a batch aggregation script multiplying cumulative reps by respective mass weight loads across all successfully logged working sets.
*   **L3-WLA-003 (Functional MET Caloric Expenditure Calculator):** Communicates with the Telemetry (DM-3) stream to combine raw incoming heart rate arrays with exercise specific profile constants, feeding the Simulation Engine to calculate an accurate active Metabolic Equivalent (MET) calorie burn.
*   **L3-WLA-004 (Multi-Group Muscle Fatigue Indexer):** Cross-references completed workout set matrices against muscle target metadata tags to map local fatigue distributions, providing the user with weekly percentage charts tracking relative volume allocations per muscle region.

---

### 👣 DM-8: Behavioral Tracking Domain
**Domain Focus:** Non-exercise lifestyle habit tracking, active calorie control intervals, and recovery routine validation. Collects and quantifies recurring daily routines to calculate behavioral consistency and isolate lifestyle variances.

#### L2-HAB: Lifestyle Habit & Routine Tracker
*   **L3-HAB-001 (Core Daily Habit Initializer):** Captures user-defined configuration preferences from DM-1 to establish and pin recurring daily behavioral checklists (e.g., fluid intake parameters, meditation windows, target sleep thresholds).
*   **L3-HAB-002 (Quick-Check Routine Progress Toggle):** Renders high-responsiveness home screen interface triggers enabling immediate check-off actions for active routine cards, instantly updating the underlying daily completion scores.
*   **L3-HAB-003 (Structured Sleep Window Bounder):** Configures absolute user-defined target bedtimes and wake times, initializing background calculation arrays to evaluate week-over-week circadian consistency.

#### L2-FST: Time-Restricted Feeding & Fasting Engine
*   **L3-FST-001 (Intermittent Fasting Interval Countdown Controller):** Commands customizable fasting and eating window configurations (e.g., 16:8, OMAD), launching local countdown notification threads tracking exact hours and minutes remaining within the target ingestion bracket.

#### L2-BHA: Retrospective Behavioral Adherence Analytics
*   **L3-BHA-001 (Cumulative Weekly Adherence Success Calculator):** Queries historical habit logs via the Analytics Engine to compile total routine task executions across a rolling 7-day scale, outputting absolute percentage-based behavioral consistency profiles.
*   **L3-BHA-002 (Consecutive Habit Completion Streak Engine):** Runs background logic arrays tracking consecutive daily compliance records for discrete habit parameters, projecting dynamic visual progress indicators onto user dashboards.
*   **L3-BHA-003 (Accountability Benchmark Reminder Dispatcher):** Interfaces with the Notification Service to evaluate pending habit rows as daily cutoffs approach, firing localized alert reminders for outstanding checklist tasks.
*   **L3-BHA-004 (Habit-to-Biometric Correlation Matrix Logger):** Passes aggregated daily habit tracking data frames to DM-4 to mathematically identify if completing specific non-exercise behaviors directly maps to accelerated body composition trajectory optimization.

---

### 📊 DM-9: Progress & Bio-Analytics Domain
**Domain Focus:** Long-term historical data aggregation, time-series chart orchestration, predictive rate-of-change modeling, and executive performance summary reporting. Minimizes scale-weight data noise by isolating fluid shifts from lean tissue trends over strict deadlines.

#### L2-VIS: Time-Series Visualization & Chart Engine
*   **L3-VIS-001 (Time Horizon Trend Graph Filter):** Renders interactive tab controls above primary trend charts to aggregate and re-render historical data into daily values (Weekly view), weekly averages (Monthly view), or monthly averages (Yearly view).
*   **L3-VIS-002 (Dual-Axis Composition Metric Overlay):** Enables users to overlay secondary bio-impedance indices (e.g., Body Fat % or Skeletal Muscle Mass) as a dual-axis line chart over the primary weight curve to visually isolate body recomposition vectors.
*   **L3-VIS-003 (Cross-Sectional Biometric Sheet Builder):** Constructs a comprehensive chronological spreadsheet grid aligning all 13 core body parameters side-by-side for longitudinal scrollable records.
*   **L3-VIS-004 (Dual-Axis Local Metric Grapher):** Generates timeline charts plotting localized anthropometric inputs (e.g., Waist circumference) simultaneously against their target destination coordinates.

#### L2-PDA: Predictive Analytics & Milestone Auditing
*   **L3-PDA-001 (Biometric Rolling Average Filter):** Processes raw telemetry inputs through a rolling 7-day or 14-day exponential moving average (EMA) script via the Analytics Engine to minimize weight deviations caused by temporary water retention or digestion cycles.
*   **L3-PDA-002 (Predictive Weight Horizon Forecaster):** Analyzes the user's historical 30-day rate-of-change data frames to project linear or polynomial trendline matrices into the future, visualizing estimated goal achievement dates.
*   **L3-PDA-003 (Historical Milestone Achievement Auditor):** Audits raw scale entries against historical maximums, minimums, and targets, injecting visual achievement badges (e.g., "Lowest Body Fat in 6 Months") directly into the history timeline view.

#### L2-WPS: Weekly Performance Summaries & Aggregations
*   **L3-WPS-001 (Weekly Nutrition Digest Generator):** Aggregates a rolling 7-day tracking frame to output structured behavioral patterns, macro distribution bars, and automated nutritionist-backed coaching advice blocks.
*   **L3-WPS-002 (Week-at-a-Glance Caloric Budget Ledger):** Compiles 7 days of historical tracking data into a consolidated bar chart mapping daily target energy balances against actual net calories consumed to expose budget variances.
*   **L3-WPS-003 (Rolling Weekly Macro Distribution Analyzer):** Evaluates total weekly grams of Carbs, Fats, and Proteins to generate average macronutrient distribution pie charts contrasted directly against baseline target thresholds.
*   **L3-WPS-004 (Average Daily Nutrient Variance Compiler):** Runs 7 days of micronutrient records through the Analytics Engine to display an index scoring whether average weekly intakes of critical components (e.g., Sodium, Iron, Fiber) fell safely within health parameters.
*   **L3-WPS-005 (Cross-Week Intake Total Comparator):** Overlays current 7-day caloric and macronutrient totals over the previous week's performance matrices to perform a trend analysis identifying positive or negative trajectory shifts.

#### L2-ETU: Exercise & Activity Output Analysis
*   **L3-ETU-001 (Weekly Exercise Volume Aggregator):** Collects all manual and wearably-synced gym entries across a 7-day period to map total workout minutes completed and total active calorie expenditure loads.
*   **L3-ETU-002 (Weekly Step Density & Allowance Mapper):** Visualizes daily step count vectors across a weekly scale, calculating the cumulative bonus caloric allowance injected into the user's diet diary as a result of active steps.
*   **L3-ETU-003 (Exercise-to-Intake Metabolic Ratio Highlighter):** Computes the exact percentage of total weekly energy expenditure generated by active workouts versus base resting metabolic rates to illustrate the structural impact of movement on the net energy balance sheet.

#### L2-BPR: Behavioral Profiling & Sharing Services
*   **L3-BPR-001 (Frequently Logged Food Ranking Service):** Parses the 7-day food entry database to rank the specific food identifiers logged with the highest density, rendering them on a behavioral profiling summary card.
*   **L3-BPR-002 (Nutritional Hidden Culprit Isolator):** Automatically isolates which recurring food items or snacks were the highest statistical contributors to weekly saturated fat, sugar, or sodium spikes.
*   **L3-BPR-003 (Weekly Progress Infographic Exporter):** Generates a clean, visually scannable infographic summary of the weekly report (e.g., streaks maintained, steps completed, or calorie consistency) and publishes it to the user's social feed or export it as an external link.

---

### 🏆 DM-10: Gamification Engine Domain
**Domain Focus:** Asynchronous engagement orchestration and behavioral reinforcement. Leverages an event-driven architecture to intercept successful logging states across tracking modules, calculating user experience points (XP), evaluating level-up progression thresholds, and deploying celebratory visual layers without blocking core database threads.

#### L2-XP: Progression & XP Engine
*   **L3-XP-001 (Asynchronous Event Validation Listener):** Runs background event listeners across the application environment to intercept successful tracking operations (e.g., completing a workout, saving a food diary entry, closing a fasting window) to immediately calculate and award corresponding Experience Points (XP) to the active user profile schema.
*   **L3-XP-002 (Multi-Module XP Apportioner):** Aggregates cross-functional logging completion tokens from disjointed sub-modules (Journal logs, completed gym session arrays) to compute unified, multi-module behavioral XP yields.
*   **L3-XP-003 (Level-Up Progress Threshold Evaluator):** Evaluates cumulative user XP balances against scaled algorithmic progression metrics, programmatically triggering level updates, state transitions, and feature unlocks the exact moment an athlete crosses a designated milestone scale.
*   **L3-XP-004 (Streak Bonus Multiplier Service):** Continuously queries habit and compliance streak counters managed by DM-8 to automatically compute and apply bonus XP multipliers when core consistency milestones (e.g., a perfect 7-day habit target adherence loop) are verified.

#### L2-ACH: Achievement Rows & Interface Orchestration
*   **L3-ACH-001 (Historical Achievement Rows Auditor):** Scans historical tracking timelines and database entries via background batch processing to unlock specific, long-term consistency badges (e.g., "Logged 8 Glasses of Water for 14 Days Straight" or "Logged Nutrition for 30 Straight Days") when cumulative criteria benchmarks are met.
*   **L3-ACH-002 (Daily Challenge Matrix Controller):** Operates an automated midnight cron scheduler to refresh temporary fitness challenge matrix checklists, systematically clearing current progress trackers while archiving completed challenge structures to the user's historical achievement profile.
*   **L3-ACH-003 (Interactive Celebratory Overlay Trigger):** Commands front-end layout controllers to halt standard rendering cycles and launch full-screen, high-fidelity immersive celebratory animation overlays across the application UI whenever a major level-up or milestone badge completion event is broadcast by the engine.

---

### 📓 DM-11: Journal Domain
**Domain Focus:** System redundancy, structural validation boundaries, qualitative context gathering, and user interaction manual fail-safes. Protects data continuity when hardware sensors, power states, or third-party APIs fail.

#### L2-TTC: "Tick-to-Commit" & Core Intake Logging
*   **L3-TTC-001 (Keyword Lookup Food Search Logger):** Provides lightning-fast keyword lookups against the curated food catalog, filtering results to present verified matches and saving entries directly into designated meal slots (Breakfast, Lunch, Dinner, Snacks).
*   **L3-TTC-002 (Cross-Date Meal History Duplicator):** Coordinates quick-copy shortcuts ("Copy To" / "Copy From") to mirror a structured combination of food items or entire macro blocks from a previous date directly onto today's list.
*   **L3-TTC-003 (Day Finalizer & Forecast Trigger):** Processes the "Complete Journal" confirmation action, executing system validations to verify logging completeness before triggering a predictive 5-week body weight simulation projection.

#### L2-UFB: Universal Manual Fallback Services
*   **L3-UFB-001 (Manual Sensor Fallback Weight Recorder):** Deploys isolated text input overrides for typing body weight metrics manually when smart scale sensors or cloud hook webhooks fail.
*   **L3-UFB-002 (Manual Activity Output Step Estimator):** Accepts manual step estimation entries to preserve energy expenditure accuracy for users whose wearable devices are missing, uncharged, or unsynced.
*   **L3-UFB-003 (Ongoing Unfinished Snippet Auto-Saver):** Monitors uncommitted text inputs and periodically caches draft string matrices to local encrypted memory, ensuring total data survival if background operating systems force-close the app app.

#### L2-QLT: Qualitative Context & Annotation Gathering
*   **L3-QLT-001 (Subjective Sleep & Energy Slider):** Captures manual ratings via 1-5 slider intervals for subjective sleep latency and daily energy levels to add essential user context to raw telemetry lines.
*   **L3-QLT-002 (Qualitative Sentiment Badge Processor):** Renders a selectable array of emotional state metadata badges (e.g., Stressed, Energized, Anxious, Rested) to flag psychological wellness bounds alongside physiological metrics.
*   **L3-QLT-003 (Free-Text Training Annotation Canvas):** Opens an un+constrained text canvas field allowing athletes to record unstructured contextual notes, gym performance observations, injury symptoms, or lifestyle barriers.

#### L2-JED: Journal Editing, Purging & Calendar Previews
*   **L3-JED-001 (Historical Journal Entry Field Modifier):** Queries historical records for custom calendar dates, pushing saved attributes back into editable state interfaces to commit verified field modifications.
*   **L3-JED-002 (Single-Day Record Purger & Cache Resetter):** Executes a targeted database deletion command on a single day's records, wiping all entries and resetting qualitative indices back to baseline defaults.
*   **L3-JED-003 (Calendar-Linked Input Preview Generator):** Renders an interactive historical summary grid layout, letting users see at a glance exactly which past dates contain saved logs, text journals, or qualitative annotations.
