# Agile Product Backlog: User Stories & Acceptance Criteria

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
