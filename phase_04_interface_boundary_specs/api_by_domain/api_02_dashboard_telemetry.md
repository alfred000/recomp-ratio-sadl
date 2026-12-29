# Interface Contracts & API Specs: Daily Hub & Telemetry (`DM-2` & `DM-3`)

## 1. Domain Scope & Boundary Governance
Defines the REST endpoints and background synchronization payloads supporting **`DM-2: Daily Hub Dashboard`** and **`DM-3: Telemetry Background Services`** (`epic_02_dashboard_telemetry.md`, `erd_02_telemetry_biometrics.md`, and `ui_02_daily_hub_dashboard.md`).

*   **Base URL (EU-West):** `https://recompratio.be`
*   **Authorization Header:** `Authorization: Bearer <KEYCLOAK_OIDC_JWT>`

---

## 2. Endpoint 1: Hydrate Centralized Daily Hub (`GET /hub/daily-summary`)
*   **Capabilities:** `L3-BAL-001..004`, `L3-VNB-001..003`, `L3-DSY-001..003`, `L3-INT-001`
*   **Latency SLA:** `< 800ms` end-to-end (`NFR-PRF-003`).
*   **Description:** Single aggregated endpoint called on app launch or OS foreground resume to hydrate all dashboard widgets in one round-trip.

### 📤 Response Payload (`200 OK` — Premium User Example)
```json
{
  "calendar_date": "2026-12-29",
  "timezone": "Europe/Brussels",
  "engine_state": "ST01_NOMINAL",
  "coach_highlight": {
    "alert_id": "coa_9012a",
    "priority": "HIGH",
    "message": "Heavy Squat Day (+1.5x Carbs). Hit 225g Carbs to fuel top sets. 12-Week Timeline: 86% on track."
  },
  "energy_balance": {
    "display_mode": "GRAMS",
    "goal_kcal": 2100,
    "food_consumed_kcal": 1450,
    "exercise_burn_kcal": 340,
    "remaining_kcal": 990,
    "macros": {
      "protein": { "consumed_g": 110, "target_g": 150, "remaining_g": 40, "pct": 29 },
      "carbs": { "consumed_g": 160, "target_g": 225, "remaining_g": 65, "pct": 43 },
      "fats": { "consumed_g": 41, "target_g": 66, "remaining_g": 25, "pct": 28 }
    }
  },
  "biometric_summary": {
    "athlete_mode_enabled": true,
    "current_weight_kg": 85.9,
    "baseline_delta_kg": -2.1,
    "weight_7d_ema": 86.0,
    "who_status_color": "GREEN_NORMAL",
    "sparkline_7d_kg": [86.4, 86.3, 86.1, 86.2, 86.0, 85.9, 85.9],
    "premium_bia": {
      "locked": false,
      "body_fat_pct": 19.0,
      "muscle_mass_kg": 66.2,
      "visceral_fat_index": 7
    }
  },
  "healthy_habits_cluster": {
    "fasting": { "active": true, "protocol": "16_8", "seconds_remaining": 11880 },
    "steps": { "current": 8420, "target": 10000 },
    "sleep_last_night": { "total_minutes": 435, "rem_minutes": 100, "deep_minutes": 85 },
    "telemetry_sync_status": {
      "apple_health": "CONNECTED",
      "renpho_scale": "CONNECTED",
      "last_sync_at": "2026-12-29T07:12:00+01:00"
    }
  }
}
```

---

## 3. Endpoint 2: Batch Reconcile Offline Telemetry & Activity (`POST /telemetry/batch-sync`)
*   **Capabilities:** `L3-API-001..003`, `L3-SIG-003`, `L3-SIG-005`, `NFR-PRF-002`
*   **Description:** Flushes locally queued SQLite biometric, step, and sleep payloads upon network restoration, applying median noise filtering and idempotent deduplication.

### 📥 Request Payload
```json
{
  "device_id": "dev_iphone15_sarah",
  "batch_records": [
    {
      "idempotency_key": "usr_9f82a1_APPLE_HEALTH_2026-12-29T14:45:00Z",
      "record_type": "ACTIVITY_STREAM",
      "source": "APPLE_HEALTH",
      "activity_date": "2026-12-29",
      "cumulative_steps": 8420,
      "active_exercise_burn_kcal": 340,
      "avg_workout_hr_bpm": 146
    },
    {
      "idempotency_key": "usr_9f82a1_OURA_2026-12-29T07:05:00Z",
      "record_type": "SLEEP_WAVEFORM",
      "source": "OURA",
      "sleep_date": "2026-12-29",
      "total_sleep_minutes": 435,
      "rem_minutes": 100,
      "deep_minutes": 85,
      "light_minutes": 250
    }
  ]
}
```

### 📤 Response Payload (`200 OK`)
```json
{
  "batch_status": "RECONCILED",
  "records_inserted": 2,
  "duplicates_skipped": 0,
  "anomalies_discarded": 0,
  "updated_remaining_kcal": 990
}
```

---

## 4. Endpoint 3: Dashboard Toggles (`Athlete Mode` & `Nutrient Display View`)
*   **Capabilities:** `L3-INT-003`, `L3-BAL-004`

| Method & Route | Capability | Request Body | Response & Tier Rule |
| :--- | :--- | :--- | :--- |
| **`PATCH /hub/preferences/nutrient-view`** | `L3-BAL-004` (`UC-03`) | `{"display_mode": "CARB_CONSCIOUS"}` | `200 OK` for `PREMIUM`; returns `403 Forbidden` (`PREMIUM_TIER_REQUIRED`) for `FREE_TIER`. |
| **`PATCH /hub/preferences/athlete-mode`** | `L3-INT-003` | `{"athlete_mode_enabled": true}` | `200 OK` for `PREMIUM` (triggers `< 500ms` retroactive BIA recalculation); `403 Forbidden` for `FREE_TIER`. |


