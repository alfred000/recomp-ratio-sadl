# Bounded Context ERD: Daily Hub Dashboard & Telemetry Ingestion (`DM-2` & `DM-3`)

## 1. Domain Scope & Purpose
Defines the relational persistence layer for **`DM-2: Inverse Data Ingestion Domain (Daily Hub)`** and **`DM-3: Telemetry Background Services`** (`epic_02_dashboard_telemetry.md`). Stores normalized 13-parameter BIA smart scale readings, 15-minute step/heart-rate streams, sleep stage waveforms, hardware heartbeat status logs, and offline SQLite batch reconciliation keys.

---

## 2. Sub-Domain Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ TELEMETRY_BIOMETRICS : "ingests 13 BIA"
    USERS ||--o{ ACTIVITY_STREAMS : "polls steps & HR"
    USERS ||--o{ SLEEP_WAVEFORMS : "syncs sleep stages"
    USERS ||--o{ TELEMETRY_HEARTBEAT_LOGS : "monitors sync health"
    USERS ||--|| DASHBOARD_VIEW_PREFS : "configures hub view"

    USERS {
        uuid user_id PK
        enum subscription_tier "FREE | PREMIUM (Gates BIA & Nutrient Views)"
        enum engine_state "ST01_NOMINAL | ST02_AMBER | ST03_RED_LOCK | ST04_REBOUND"
    }

    TELEMETRY_BIOMETRICS {
        uuid metric_id PK
        uuid user_id FK
        string idempotency_key UK "user_id + source + timestamp_bucket (L3-SIG-005)"
        enum source "RENPHO_API | APPLE_HEALTH | HEALTH_CONNECT | MANUAL_FALLBACK"
        decimal raw_bia_impedance_ohms "Parsed from BLE payload (L3-SIG-001)"
        boolean athlete_mode_applied
        decimal weight_kg
        decimal weight_7d_ema
        decimal bmi
        enum who_status_color "GREEN_NORMAL | YELLOW_ELEVATED | RED_HIGH_RISK (L3-VNB-003)"
        decimal body_fat_pct "Premium Tier"
        decimal fat_free_mass_kg "Premium Tier"
        decimal subcutaneous_fat_pct "Premium Tier"
        int visceral_fat_index "Premium Tier"
        decimal body_water_pct "Premium Tier"
        decimal skeletal_muscle_pct "Premium Tier"
        decimal muscle_mass_kg "Premium Tier"
        decimal bone_mass_kg "Premium Tier"
        decimal protein_pct "Premium Tier"
        int bmr_kcal "Premium Tier"
        int metabolic_age "Premium Tier"
        boolean is_anomaly_discarded "Flagged by Median Noise Filter (L3-SIG-003)"
        timestamp recorded_at
    }

    ACTIVITY_STREAMS {
        uuid stream_id PK
        uuid user_id FK
        string idempotency_key UK
        date activity_date
        enum source "APPLE_HEALTH | GARMIN | OURA | MANUAL_FALLBACK"
        int cumulative_steps "Polled every 15m (L3-API-001)"
        int active_exercise_burn_kcal "Feeds Earn-Back formula (L3-BAL-002)"
        int avg_workout_hr_bpm "L3-API-002"
        timestamp synced_at
    }

    SLEEP_WAVEFORMS {
        uuid sleep_id PK
        uuid user_id FK
        date sleep_date
        enum source "OURA | GARMIN | APPLE_HEALTH | MANUAL_SLIDER"
        int total_sleep_minutes "L3-API-003"
        int rem_minutes
        int deep_minutes
        int light_minutes
        timestamp wake_detected_at
    }

    TELEMETRY_HEARTBEAT_LOGS {
        uuid heartbeat_id PK
        uuid user_id FK
        enum sensor_type "BLE_SCALE | SMARTWATCH_HR | OS_HEALTH_VAULT"
        enum connection_state "CONNECTED | DROPPED_TIMEOUT_45S | FALLBACK_ACTIVE"
        int latency_ms
        timestamp checked_at
    }

    DASHBOARD_VIEW_PREFS {
        uuid view_pref_id PK
        uuid user_id FK
        enum nutrient_display_mode "GRAMS | PERCENTAGES | CARB_CONSCIOUS | HEART_HEALTHY (UC-03)"
        timestamp last_foreground_refresh_at
    }
```

---

## 3. PostgreSQL Schema Constraints & Governance Rules
1. **Idempotent Offline Flush (`TELEMETRY_BIOMETRICS` & `ACTIVITY_STREAMS`):** Composite unique keys (`idempotency_key`) prevent duplicate weigh-ins or double-counted step bursts when offline SQLite caches flush upon network restoration (`L3-SIG-005`).
2. **Median Noise Filter Audit (`is_anomaly_discarded`):** Spurious hardware spikes (`> +8%` 24h body fat jump or impossible HR readings) are retained with `is_anomaly_discarded = true` for telemetry diagnostics while excluded from `DM-2` sparklines and `DM-4` EMA calculations (`L3-SIG-003`).
3. **Free vs. Premium Column Projection (`US-FRE-006`):** API serializers check `USERS.subscription_tier`; if `FREE`, bio-impedance columns (`body_fat_pct` through `metabolic_age`) return `null` with a `LOCKED_PREMIUM` metadata flag.


