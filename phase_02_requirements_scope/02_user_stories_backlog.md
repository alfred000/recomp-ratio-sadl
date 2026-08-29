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

