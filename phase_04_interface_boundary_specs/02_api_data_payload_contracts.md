# Interface Contracts & API Data Payload Specifications

> 📌 **Document Scope (Core Integration Overview):** This file highlights RecompRatio's primary biometric webhook, Rebound state mutation, and HTTP `401`/`422`/`423` governance contracts.  
> 🛠️ **Full Implementation Endpoints:** For complete REST/OIDC payload specifications across all 11 domains, see [`api_by_domain/`](./api_by_domain/).

---

## 1. Document Purpose
Defines the RESTful API endpoints, webhook ingestion schemas, Keycloak OIDC bearer governance, and HTTP error contracts governing communication between RecompRatio's mobile client and EU-hosted microservices (`NFR-SEC-004`).

*   **Base URL (EU-West):** `https://recompratio.be`
*   **Authentication:** `Authorization: Bearer <KEYCLOAK_OIDC_JWT>` (15-min TTL per `NFR-SEC-005`)
*   **Content-Type:** `application/json; charset=utf-8`

---

## 2. Endpoint 1: Inbound Biometric Telemetry Ingestion (`DM-3` $\rightarrow$ `DM-4`)
*   **Route:** `POST /telemetry/biometrics`
*   **Capabilities:** `L3-API-001`, `L3-SIG-001`, `L3-SIG-003`, `L3-SIG-005`, `L3-SIM-004`

### 📥 Request Payload
```json
{
  "idempotency_key": "usr_9f82a1_RENPHO_2026-12-28T07:15:00Z",
  "user_id": "9f82a1c4-7b12-4e89-9a10-33d8e1b04c21",
  "source": "RENPHO_API",
  "recorded_at": "2026-12-28T07:15:00+01:00",
  "timezone": "Europe/Brussels",
  "biometrics": {
    "weight_kg": 87.0,
    "raw_bia_impedance_ohms": 482.5,
    "athlete_mode_applied": true
  },
  "activity_summary": {
    "step_count_7d_avg": 8864,
    "sleep_duration_minutes": 415
  }
}
```

### 📤 Response Payload (`200 OK` — 13 BIA Metrics + `ST-03` Rebound Trigger)
```json
{
  "status": "PROCESSED",
  "metric_id": "met_7741b09e-12cd-49f1-88a2-99012f3a110b",
  "bia_13_metrics": {
    "weight_kg": 87.0,
    "weight_7d_ema": 86.07,
    "bmi": 27.4,
    "body_fat_pct": 19.2,
    "fat_free_mass_kg": 70.3,
    "subcutaneous_fat_pct": 16.4,
    "visceral_fat_index": 8,
    "body_water_pct": 58.9,
    "skeletal_muscle_pct": 51.8,
    "muscle_mass_kg": 66.1,
    "bone_mass_kg": 3.4,
    "protein_pct": 18.6,
    "bmr_kcal": 1945,
    "metabolic_age": 26
  },
  "engine_state_transition": {
    "previous_state": "ST01_NOMINAL",
    "current_state": "ST03_DEVIATION_UNRESOLVED",
    "rebound_required": true,
    "calculated_debt_kcal": 850,
    "timeline_drift_days": 5.5
  }
}
```

---

## 3. Endpoint 2: Rebound Protocol Lever Commitment (`DM-2` $\rightarrow$ `DM-4` / `DM-5` / `DM-10`)
*   **Route:** `POST /intelligence/rebound/commit`
*   **Capabilities:** `L3-RBD-003`, `L3-REB-003`, `L3-XP-001`, `L3-XP-004`

### 📥 Request Payload
```json
{
  "user_id": "9f82a1c4-7b12-4e89-9a10-33d8e1b04c21",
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

## 4. Standardized HTTP Governance & Exception Contracts

| HTTP Code | Error Identifier | Triggering Domain / Rule | JSON Error Body & Client Behavior |
| :--- | :--- | :--- | :--- |
| **`401 Unauthorized`** | `KEYCLOAK_TOKEN_EXPIRED` | `DM-1` (`L3-AUTH-007` / `NFR-SEC-005`) | `{"error": "KEYCLOAK_TOKEN_EXPIRED", "action": "PURGE_VOLATILE_AND_LOCK"}` — App locks UI `< 100ms` and routes to Keycloak OIDC gateway. |
| **`422 Unprocessable`** | `BIOLOGICAL_SAFETY_FLOOR` | `DM-5` (`L3-TDE-003`) | `{"error": "BIOLOGICAL_SAFETY_FLOOR", "message": "Configuration breaches safe physiological energy floor."}` — Blocks unsafe crash-diet setup. |
| **`422 Unprocessable`** | `RECIPE_NESTING_LIMIT` | `DM-6` (`L3-RMG-004`) | `{"error": "RECIPE_NESTING_LIMIT", "message": "Max recipe depth (3) or circular loop detected."}` — Blocks invalid recipe nesting. |
| **`423 Locked`** | `REBOUND_STATE_LOCKED` | `DM-4` / `DM-11` (`ST03_DEVIATION_UNRESOLVED`) | `{"error": "REBOUND_STATE_LOCKED", "rebound_debt_kcal": 850}` — Blocks standard journal/meal mutations until Rebound modal option is committed. |
| **`403 Forbidden`** | `PREMIUM_TIER_REQUIRED` | `DM-1` / `DM-2` (`US-FRE-006`) | `{"error": "PREMIUM_TIER_REQUIRED", "feature": "ATHLETE_MODE_BIA"}` — Triggers non-intrusive Freemium upgrade sheet. |
