# Structural Data Modeling: Core Domain ERD & Relational Schema

> 📌 **Document Scope (Master Hub-and-Spoke Overview):** This diagram presents the high-level relational architecture connecting RecompRatio's core entities across domains for executive review.  
> 🛠️ **Full Implementation Schemas:** For normalized PostgreSQL tables, indexes, and constraints per bounded context, see [`erd_by_domain/`](./erd_by_domain/).

---

## 1. Document Purpose
Defines the normalized relational database schema (hosted in `eu-west-1` / `eu-central-1` per `NFR-SEC-004`) supporting all 11 domains, **Keycloak OIDC identity linking**, **13-parameter BIA composition records**, **polymorphic recipes**, **fasting/habit streaks**, and **Rebound state tracking**.

---

## 2. Core Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--|| BIOLOGICAL_PROFILES : "has baseline"
    USERS ||--o{ TELEMETRY_BIOMETRICS : "ingests 13 BIA"
    USERS ||--o{ ANTHROPOMETRIC_LOGS : "measures tape"
    USERS ||--o{ DAILY_EXECUTION_PLANS : "follows"
    USERS ||--o{ REBOUND_PROTOCOLS : "triggers"
    USERS ||--o{ WORKOUT_SESSIONS : "logs"
    USERS ||--o{ FASTING_WINDOWS : "tracks fasts"
    USERS ||--o{ HABIT_STREAKS : "maintains"
    USERS ||--o{ JOURNAL_LOGS : "commits"
    USERS ||--o{ GAMIFICATION_LEDGER : "earns XP"

    DAILY_EXECUTION_PLANS ||--o{ MATRIX_MEAL_SLOTS : "generates 5x5"
    MATRIX_MEAL_SLOTS }o--|| FOOD_CATALOG : "references"
    FOOD_CATALOG ||--o{ RECIPE_INGREDIENTS : "composes"
    FOOD_CATALOG ||--o{ RECIPE_INGREDIENTS : "nested sub-recipe"

    WORKOUT_SESSIONS ||--o{ WORKOUT_SETS : "contains"
    JOURNAL_LOGS }o--o| MATRIX_MEAL_SLOTS : "ticks to commit"

    USERS {
        uuid user_id PK
        uuid keycloak_sub UK "External OIDC Subject ID (DM-1)"
        string email UK
        enum subscription_tier "FREE | PREMIUM"
        enum preferred_locale "fr-BE | nl-BE | en-BE"
        enum engine_state "ST01_NOMINAL | ST02_AMBER | ST03_RED_LOCK | ST04_REBOUND"
        int current_level
        int total_xp
        boolean onboarding_complete
        jsonb gdpr_consent_flags "Per-stream opt-in timestamps"
    }

    BIOLOGICAL_PROFILES {
        uuid profile_id PK
        uuid user_id FK
        enum biological_sex "M | F"
        date birth_date
        decimal height_cm
        decimal start_weight_kg
        decimal target_weight_kg
        decimal target_body_fat_pct
        date target_deadline
        boolean athlete_mode_enabled
        jsonb dietary_exclusions "e.g. ['LACTOSE']"
        int preferred_meal_frequency
        boolean two_free_meals_enabled
    }

    TELEMETRY_BIOMETRICS {
        uuid metric_id PK
        uuid user_id FK
        string idempotency_key UK "user_id + source + timestamp_bucket"
        enum source "RENPHO_API | APPLE_HEALTH | MANUAL_FALLBACK"
        decimal weight_kg
        decimal weight_7d_ema
        decimal bmi
        decimal body_fat_pct
        decimal fat_free_mass_kg
        decimal subcutaneous_fat_pct
        int visceral_fat_index
        decimal body_water_pct
        decimal skeletal_muscle_pct
        decimal muscle_mass_kg
        decimal bone_mass_kg
        decimal protein_pct
        int bmr_kcal
        int metabolic_age
        int step_count
        int sleep_minutes
        timestamp recorded_at
    }

    ANTHROPOMETRIC_LOGS {
        uuid measurement_id PK
        uuid user_id FK
        decimal neck_cm
        decimal chest_cm
        decimal waist_cm
        decimal hips_cm
        decimal biceps_cm
        decimal thighs_cm
        date measured_on
    }

    DAILY_EXECUTION_PLANS {
        uuid plan_id PK
        uuid user_id FK
        date calendar_date
        enum day_type "HEAVY_LIFTING | HYPERTROPHY | ACTIVE_RECOVERY | REST"
        int target_kcal
        int target_protein_g
        int target_carbs_g
        int target_fats_g
        int target_steps
        boolean weekend_shield_active
    }

    FOOD_CATALOG {
        uuid food_id PK
        uuid owner_user_id FK "NULL if system-verified"
        string name_fr
        string name_nl
        string name_en
        enum belgian_retailer "COLRUYT | DELHAIZE | CARREFOUR | ALDI | INTERMARCHE"
        enum item_type "ATOMIC_FOOD | COMPOSITE_RECIPE"
        decimal raw_batch_weight_g
        decimal cooked_batch_weight_g "Supports L3-RMG-002 batch math"
        decimal serving_size_g
        int kcal_per_serving
        decimal protein_g
        decimal carbs_g
        decimal fats_g
        decimal sodium_mg
        boolean is_budget_friendly
        jsonb allergen_tags
    }

    RECIPE_INGREDIENTS {
        uuid link_id PK
        uuid parent_recipe_id FK
        uuid child_food_id FK "Polymorphic nesting max depth 3 (L3-RMG-004)"
        decimal quantity_grams
    }

    MATRIX_MEAL_SLOTS {
        uuid slot_id PK
        uuid plan_id FK
        uuid food_id FK
        enum meal_window "BREAKFAST | LUNCH | DINNER | SNACK"
        int option_rank "1 to 5 (5x5 Matrix)"
        decimal serving_multiplier
        boolean is_free_meal_slot
        boolean is_hidden_by_fasting
    }

    REBOUND_PROTOCOLS {
        uuid rebound_id PK
        uuid user_id FK
        int calculated_debt_kcal
        enum selected_lever "OPT_A_ENGINE_BURN | OPT_B_TIME_SHIFT | OPT_C_HYBRID"
        int daily_kcal_shave
        int daily_step_override
        int daily_liss_minutes
        timestamp starts_at
        timestamp expires_at
        boolean debt_cleared
    }

    WORKOUT_SESSIONS {
        uuid session_id PK
        uuid user_id FK
        string split_name
        enum session_status "DRAFT_AUTOSAVED | COMPLETED"
        decimal total_volume_load_kg
        int estimated_met_burn_kcal
        jsonb muscle_fatigue_ratios "e.g. {'QUADS': 0.32, 'GLUTES': 0.28}"
        timestamp started_at
        timestamp completed_at
    }

    WORKOUT_SETS {
        uuid set_id PK
        uuid session_id FK
        string exercise_code
        int set_number
        decimal load_kg
        int reps_completed
        decimal rpe_score
    }

    FASTING_WINDOWS {
        uuid fast_id PK
        uuid user_id FK
        enum protocol_type "16_8 | 18_6 | OMAD | CUSTOM"
        timestamp started_at
        timestamp target_end_at
        timestamp actual_end_at
        boolean completed
    }

    HABIT_STREAKS {
        uuid habit_id PK
        uuid user_id FK
        string habit_code "WATER_3L | SLEEP_WINDOW | STEP_GOAL"
        int current_streak_days
        int longest_streak_days
        date last_completed_date
    }

    JOURNAL_LOGS {
        uuid log_id PK
        uuid user_id FK
        uuid committed_slot_id FK "NULL if manual quick-entry"
        date log_date
        enum entry_mode "TICK_TO_COMMIT | MANUAL_FALLBACK"
        int logged_kcal
        decimal logged_protein_g
        int subjective_sleep_1_to_5
        int subjective_energy_1_to_5
        string sentiment_badge
        text training_notes
    }

    GAMIFICATION_LEDGER {
        uuid event_id PK
        uuid user_id FK
        string event_type "MEAL_COMMITTED | WORKOUT_DONE | REBOUND_ACCEPTED"
        int base_xp
        decimal streak_multiplier
        int total_xp_awarded
        timestamp awarded_at
    }
```

---

## 3. Updated Architectural Data Governance Rules
1. **Keycloak OIDC Identity Separation (`USERS.keycloak_sub`):** Passwords and refresh token chains never touch RecompRatio's PostgreSQL tables; all API requests validate short-lived Keycloak JWTs (`15-min` TTL) and map the `sub` UUID claim.
2. **Polymorphic Recipe Nesting (`RECIPE_INGREDIENTS`):** Enforces a maximum depth of `3 levels` and blocks circular references (`HTTP 422`).
3. **Cooked-Batch Energy Density (`FOOD_CATALOG.cooked_batch_weight_g`):** Stores both raw and post-cooking weights so batch-prepped meals calculate exact per-gram macros after moisture evaporation.
4. **Idempotent Offline Reconciliation (`TELEMETRY_BIOMETRICS.idempotency_key`):** Ensures SQLite offline flushes deduplicate cleanly via `ON CONFLICT (idempotency_key) DO UPDATE`.

