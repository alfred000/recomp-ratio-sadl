# Interface Contracts & API Specs: Intelligence, Rebound & Objectives (`DM-4` & `DM-5`)

## 1. Domain Scope & Boundary Governance
Defines the REST endpoints for Rebound Protocol state transitions, interactive trajectory simulation sliders, physiological safety floor validation, baseline re-anchoring, and Maintenance Mode transitions (`epic_03_intelligence_objectives.md`, `erd_03_intelligence_objectives.md`, and `ui_03_rebound_coach_forecaster.md`).

*   **Base URL (EU-West):** `https://recompratio.be`
*   **Authorization Header:** `Authorization: Bearer <KEYCLOAK_OIDC_JWT>`

---

## 2. Endpoint 1: Commit Monday Morning Rebound Lever (`POST /intelligence/rebound/commit`)
*   **Capabilities:** `L3-RBD-003`, `L3-REB-003`, `L3-XP-001`, `L3-XP-004`
*   **Description:** Unlocks `ST03_DEVIATION_UNRESOLVED`, activates `ST04_REBOUND_EXECUTION` for 72 hours, updates `DAILY_EXECUTION_PLANS` for Monday–Wednesday, and emits an asynchronous Gamification XP event.

### 📥 Request Payload
```json
{
  "selected_lever": "OPT_C_HYBRID",
  "accepted_at": "2026-12-28T07:18:12+01:00"
}
```

### 📤 Response Payload (`200 OK`)
```json
{
  "rebound_id": "rbd_5510e8a2-901b-4c33-b711-00492a8e19f0",
  "engine_state": "ST04_REBOUND_EXECUTION",
  "window": {
    "starts_at": "2026-12-28T07:18:12+01:00",
    "expires_at": "2026-12-31T07:18:12+01:00",
    "duration_hours": 72
  },
  "cascaded_adjustments": {
    "daily_kcal_shave": 140,
    "protein_floor_locked_g": 185,
    "daily_step_override": 10000,
    "daily_liss_prescription": {
      "modality": "STAIRMASTER",
      "duration_minutes": 15
    }
  },
  "gamification_event": {
    "emitted": true,
    "event_type": "REBOUND_PROTOCOL_ACCEPTED",
    "base_xp": 50,
    "streak_multiplier": 1.5,
    "total_xp_awarded": 75
  }
}
```

---

## 3. Endpoint 2: Interactive Trajectory Simulation (`POST /intelligence/simulate-trajectory`)
*   **Capabilities:** `L3-SIM-002`, `L3-SIM-003`, `L3-TDE-003`
*   **Latency SLA:** `< 150ms` (`US-INT-003`).
*   **Description:** Stateless what-if projection endpoint for the Timeline Forecaster sliders. Validates physiological calorie and rate-of-change floors without writing to `GOAL_ROADMAPS`.

### 📥 Request Payload
```json
{
  "hypothetical_daily_deficit_kcal": 450,
  "hypothetical_daily_steps": 12000,
  "two_free_meals_enabled": true
}
```

### 📤 Response Payload (`200 OK`)
```json
{
  "safety_floor_valid": true,
  "projected_weekly_change_kg": -0.58,
  "estimated_completion_date": "2027-02-24",
  "projected_curve_points": [
    { "date": "2027-01-05", "weight_kg": 90.6, "body_fat_pct": 15.5 },
    { "date": "2027-01-26", "weight_kg": 89.2, "body_fat_pct": 13.8 },
    { "date": "2027-02-24", "weight_kg": 88.0, "body_fat_pct": 11.0 }
  ]
}
```

---

## 4. Endpoint 3: Roadmap Lifecycle Actions (`DM-5`)

| Method & Route | Capability | Request Body | Response & Cross-Domain Side-Effect |
| :--- | :--- | :--- | :--- |
| **`PUT /objectives/roadmap`** | `L3-TDE-003`, `L3-COA-005` | `{"weekly_velocity_kg": -0.5, "two_free_meals_enabled": true}` | `200 OK` — Updates `GOAL_ROADMAPS`, regenerates 7-day `DAILY_EXECUTION_PLANS`, and invalidates stale `COACHING_INSIGHTS`. Returns `422` if below safe calorie floor. |
| **`POST /objectives/roadmap/re-anchor`** | `L3-PRG-003` | `{"new_anchor_weight_kg": 86.4, "anchor_date": "2026-12-29"}` | `200 OK` — Resets cumulative progress delta to `0.0 kg` (`0%`) from new anchor date without deleting telemetry history. |
| **`POST /objectives/roadmap/transition-maintenance`** | `L3-TRG-004` | `{"roadmap_id": "rm_8812a"}` | `200 OK` — Archives completed cut goal, shifts `status = MAINTENANCE_MODE`, and scales daily calories back to `100% TDEE`. |

