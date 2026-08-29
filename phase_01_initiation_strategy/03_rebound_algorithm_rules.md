# Business Rules & Algorithmic Logic: Rebound Protocol Trigger Engine

## 1. Objective & Scope
This document defines the automated logic and data validation rules required to differentiate between **physiological fluid fluctuations (normal weight noise)** and an **actual protocol deviation (caloric surplus/NEAT collapse)**. The goal is to avoid false positives while protecting the athlete's 12-week timeline.

---

## 2. Core Data Inputs & Variables
The algorithm evaluates metrics ingested asynchronously from third-party APIs every Monday morning between 05:00 and 09:00 CET:

*   `W_current`: Today's raw weight entry from the Renpho smart scale (kg).
*   `W_7day_avg`: The rolling 7-day mathematical moving average of weight (kg).
*   `BF_current`: Current body fat percentage from the Renpho scale (%).
*   `S_weekly_avg`: The rolling 7-day average of steps from Apple HealthKit.
*   `S_target`: The user's prescribed daily baseline step target (e.g., 10,000 steps).
*   `Cal_tracked`: Total calories logged in the 5x5 Matrix over the weekend (Fri–Sun).
*   `Cal_budget`: The user's prescribed weekend calorie budget.

---

## 3. Threshold Logic & Trigger Evaluation Matrix
When Thomas steps on the scale on Monday morning, the system executes an automated conditional validation flow.

```text
[ Data Entry Ingested ] 
       │
       ▼
Is Weight Spike > 1.0% of 7-Day Avg? ──(NO)──► Status: GREEN (Normal Fluctuation)
       │
     (YES)
       ▼
Evaluate Secondary Levers ─────────────► Check Cal_tracked vs. Cal_budget
                                       ► Check S_weekly_avg vs. S_target
                                       │
                  ┌────────────────────┴────────────────────┐
                  ▼                                         ▼
     Surplus or NEAT Drop Detected             No Tracker Deviations Tracked
                  │                                         │
                  ▼                                         ▼
       Status: RED (Trigger REBOUND)             Status: AMBER (Fluid Spike Only)
```

### 📋 Algorithmic Rule Matrix

| Rule ID | Condition Evaluated | Algorithmic Threshold | System Status | Downstream System Action |
| :--- | :--- | :--- | :--- | :--- |
| **BR-ALG-001** | Standard Weight Noise | `W_current` <= (`W_7day_avg` * 1.01) | **GREEN** | Log data point normally. Maintain standard 5x5 Matrix options for Monday. |
| **BR-ALG-002** | Macro & Activity Compliant Fluid Spike | `W_current` > (`W_7day_avg` * 1.01) **AND** `Cal_tracked` <= `Cal_budget` **AND** `S_weekly_avg` >= `S_target` | **AMBER** | Identify as transient sodium/cortisol water retention. Suppress panic alerts. Push high-hydration notification. |
| **BR-ALG-003** | Unlogged/Logged Surplus Deviation | `W_current` > (`W_7day_avg` * 1.01) **AND** (`Cal_tracked` > `Cal_budget` **OR** `S_weekly_avg` < (`S_target` * 0.85)) | **RED** | **Trigger Rebound Protocol.** Calculate `Calorie_Debt` and render the Monday Morning Rebound Selector UI. |

---

## 4. Mathematical Calculation of Calorie Debt
If **BR-ALG-003** is met, the engine calculates the total caloric debt to be cleared within a strict **72-hour execution window**:

$$\text{Calorie Debt} = (\text{Cal\_tracked} - \text{Cal\_budget}) + \left( \frac{\text{S\_target} - \text{S\_weekly\_avg}}{20} \right)$$

*Note: The algorithm assumes 20 steps roughly equals 1 active kcal burned.*

### Example Scenario (Thomas De Smet):
*   Weekend Calorie Surplus: +600 kcal logged/estimated.
*   Weekend NEAT Collapse: Dropped 4,000 steps below target total over 2 days (+200 kcal debt equivalent).
*   **Total Calorie Debt calculated by engine = 800 kcal.**

---

## 5. Functional Requirements for the Rebound Options

When a **RED** status is established, the application state changes to enforce the user's selection of a recovery lever. The options must be balanced programmatically as follows:

### ⚙️ Option A: The Engine Burn (Activity-Driven)
*   **System Action:** Keeps the 5x5 Matrix food targets exactly the same.
*   **Formula:** `Elevated_Steps` = `S_target` + (`Calorie_Debt` / 3 days * 20 steps).
*   **Thomas's UI Output:** Baseline target shifts from 10,000 to **15,333 steps/day** for Monday, Tuesday, and Wednesday.

### ⚙️ Option B: The Time Shift (Dietary-Driven)
*   **System Action:** Constrains meal slots to a 16:8 window (12:00 PM to 20:00 PM). Shaves exactly 15% off standard carbs/fats while maintaining 100% of protein targets.
*   **Formula:** `Daily_Shave` = `Calorie_Debt` / 3 days (Max limit capped at 250 kcal/day to protect muscle catabolism).
*   **Thomas's UI Output:** Daily target reduced by **250 kcal/day** for 3 days, with Breakfast options hidden in the UI.

### ⚙️ Option C: The Hybrid Split (Balanced)
*   **System Action:** Evenly splits the deficit burden between a post-workout cardio prescription and a minor calorie shave.
*   **Formula:** 50% derived from step scaling, 50% derived from nutritional shaving.
