# Interface Contracts & API Specs: Workouts, Habits, Analytics & Gamification (`DM-7` to `DM-10`)

## 1. Domain Scope & Boundary Governance
Defines the REST endpoints for crash-safe workout set logging, intermittent fasting timers, habit streak toggles, 13-parameter bio-analytics digests, shareable infographics, and asynchronous Gamification XP queries (`epic_05_workouts_habits_analytics.md`, `erd_05_workouts_habits_gamify.md`, and `ui_05_workouts_fasting_analytics.md`).

*   **Base URL (EU-West):** `https://recompratio.be`
*   **Authorization Header:** `Authorization: Bearer <KEYCLOAK_OIDC_JWT>`

---

## 2. Endpoint 1: Auto-Save Set & Complete Workout Session (`DM-7`)
*   **Routes:**
    *   `POST /workouts/sessions/{session_id}/sets` (Incremental crash-safe draft save — `L3-RUT-002`)
    *   `POST /workouts/sessions/{session_id}/complete` (Finalizes tonnage, MET burn & emits XP — `L3-WLA-002..004`)

### 📥 Request Payload (`POST /workouts/sessions/{session_id}/complete`)
```json
{
  "completed_at": "2026-12-29T18:42:00+01:00",
  "avg_heart_rate_bpm": 148,
  "duration_minutes": 62
}
```

### 📤 Response Payload (`200 OK`)
```json
{
  "session_id": "ses_7710a2b4-19c0-4d88-9012-1190ab34cd56",
  "session_status": "COMPLETED",
  "analytics": {
    "total_volume_load_kg": 8420.0,
    "estimated_met_burn_kcal": 340,
    "personal_records_broken": 1,
    "weekly_muscle_fatigue_ratios": {
      "QUADS": 0.32,
      "GLUTES": 0.28,
      "BACK": 0.20,
      "CHEST": 0.12,
      "SHOULDERS": 0.08
    }
  },
  "gamification_event": {
    "emitted": true,
    "event_type": "WORKOUT_COMPLETED",
    "base_xp": 100,
    "streak_multiplier": 1.5,
    "total_xp_awarded": 150,
    "level_up_triggered": true,
    "new_level": 5
  }
}
```

---

## 3. Endpoint 2: Intermittent Fasting & Habit Streak Controllers (`DM-8`)

| Method & Route | Capability | Request Body | Response & System Side-Effect |
| :--- | :--- | :--- | :--- |
| **`POST /habits/fasting/start`** | `L3-FST-001` | `{"protocol_type": "16_8", "started_at": "2026-12-29T20:00:00+01:00"}` | `201 Created` — Computes `target_end_at` (`+16h`), schedules push notification 15m prior to eating window, and updates `DM-2` timer. |
| **`POST /habits/daily/toggle`** | `L3-HAB-002`, `L3-BHA-002` | `{"habit_code": "WATER_3L", "log_date": "2026-12-29", "completed": true}` | `200 OK` — Updates `current_streak_days`, recalculates 7-day adherence %, and emits async XP event if streak milestone hit. |

---

## 4. Endpoint 3: Weekly Progress Digest, Hidden Culprits & Infographic Export (`DM-9`)
*   **Route:** `GET /analytics/weekly-digest?week_start=2026-12-22&horizon=WEEK`
*   **Capabilities:** `L3-VIS-001..003`, `L3-WPS-001..005`, `L3-BPR-001..003`

### 📤 Response Payload (`200 OK`)
```json
{
  "week_start_date": "2026-12-22",
  "horizon": "WEEK",
  "caloric_ledger": {
    "weekly_target_kcal": 15750,
    "weekly_consumed_kcal": 15120,
    "weekly_exercise_burn_kcal": 2790,
    "net_weekly_deficit_kcal": -3420
  },
  "top_5_frequent_foods": [
    { "food_id": "food_colruyt_chicken", "name": "Colruyt Everyday Chicken Breast", "log_count": 6 },
    { "food_id": "food_alpro_skyr", "name": "Alpro Skyr Natural", "log_count": 5 }
  ],
  "hidden_culprits": [
    {
      "food_id": "food_delhaize_teriyaki",
      "name": "Delhaize Teriyaki Sauce",
      "spike_category": "SODIUM",
      "contribution_pct": 34.2
    }
  ],
  "shareable_infographic": {
    "share_url": "https://recompratio.be",
    "privacy_masked": true
  }
}
```

