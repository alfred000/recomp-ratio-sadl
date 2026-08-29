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
*(Next in sequence, awaiting your capability mapping...)*
