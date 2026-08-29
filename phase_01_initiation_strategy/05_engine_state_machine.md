# System State Machine Specification: RecompRatio Core Engine

## 1. Functional Context
This document translates the mathematical rules defined in `rebound_algorithm_rules.md` into a structured, technical State Machine. It outlines how the system backend changes states, restricts user access, and alters the user interface based on data streams ingested from third-party APIs (Renpho, Apple HealthKit).

---

## 2. System States Defined

The RecompRatio Engine must exist in exactly one of the following four functional states at any given moment:

*   **ST-01: NOMINAL (Green State)**
    *   *Description:* The athlete is executing within their prescribed timeline parameters. Weight and activity fluctuations are within normal variances.
    *   *UI Impact:* Standard 5x5 Matrix options are visible.
*   **ST-02: TRANSIENT_NOISE (Amber State)**
    *   *Description:* The system detects a significant weight/fluid spike, but validation checks confirm macro and step compliance.
    *   *UI Impact:* Standard 5x5 Matrix remains active; background warning banner prompts high hydration.
*   **ST-03: DEVIATION_UNRESOLVED (Red State - Locked)**
    *   *Description:* A clear protocol deviation is detected. The athlete has a calculated caloric/NEAT debt that threatens the 12-week timeline.
    *   *UI Impact:* The application UI forces a modal overlay blocking standard tracking actions until a Rebound Protocol option is selected.
*   **ST-04: REBOUND_EXECUTION (Active Protocol State)**
    *   *Description:* A recovery option (Engine Burn, Time Shift, or Hybrid Split) has been selected. The system enforces specialized macro modifications or step targets for a 72-hour period.
    *   *UI Impact:* UI displays real-time countdown progress bars tracking the resolution of the calorie debt.

---

## 3. State Transition Matrix

The table below maps the strict systemic inputs required to shift the engine between operational states.

| Initial State | Trigger Event / Input | Algorithmic Evaluation | Target State | Downstream System Side-Effect |
| :--- | :--- | :--- | :--- | :--- |
| **ST-01: NOMINAL** | Monday Ingestion Sync | `W_current` <= (`W_7day_avg` * 1.01) | **ST-01: NOMINAL** | Refreshes weekly 5x5 Matrix profile. |
| **ST-01: NOMINAL** | Monday Ingestion Sync | `W_current` > (`W_7day_avg` * 1.01) AND Compliant Macros/NEAT | **ST-02: TRANSIENT_NOISE** | Logs fluid spike; suppresses caloric restriction triggers. |
| **ST-01: NOMINAL** | Monday Ingestion Sync | `W_current` > (`W_7day_avg` * 1.01) AND Non-Compliant Macros/NEAT | **ST-03: DEVIATION_UNRESOLVED** | Suspends standard UI tracking state; calculates `Calorie_Debt`. |
| **ST-03: DEVIATION_UNRESOLVED** | User Selects Option [A, B, or C] via UI | `User_Input` validated | **ST-04: REBOUND_EXECUTION** | Alters core database macro targets/step targets for 72-hour window. |
| **ST-04: REBOUND_EXECUTION** | 72-Hour Epoch Expiration | `Time_Elapsed` == 72hrs AND `Debt_Cleared` == True | **ST-01: NOMINAL** | Reverts application behavior back to standard configuration. |

