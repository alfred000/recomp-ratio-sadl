# Structural Data Modeling: Core Domain ERD & Relational Schema

## 1. Document Purpose
This document defines the normalized relational database schema (hosted in EU-West / EU-Central per `NFR-SEC-004`) supporting RecompRatio's 11 domains. It maps how user profiles, biometric telemetry streams, 5x5 meal matrices, workout sets, and Rebound Protocol state transitions relate to one another.

*Note: Rendered natively on GitHub via Mermaid.js `erDiagram` syntax.*

---

## 2. Core Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--|| BIOLOGICAL_PROFILES : "has baseline"
    USERS ||--o{ TELEMETRY_BIOMETRICS : "ingests"
    USERS ||--o{ DAILY_EXECUTION_PLANS : "follows"
    USERS ||--o{ REBOUND_PROTOCOLS : "triggers"
    USERS ||--o{ WORKOUT_SESSIONS : "logs"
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
        string email UK
        string password_hash
        enum subscription_tier "FREE | PREMIUM"
        enum preferred_locale "fr-BE | nl-BE | en-BE"
        enum engine_state "ST01_NOMINAL | ST02_AMBER | ST03_RED_LOCK | ST04_REBOUND"
        boolean onboarding_complete
        timestamp gdpr_consent_at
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
    }

    TELEMETRY_BIOMETRICS {
        uuid metric_id PK
        uuid user_id FK
        string idempotency_key UK "user_id + source + timestamp_bucket"
        enum source "RENPHO_API | APPLE_HEALTH | MANUAL_FALLBACK"
        decimal weight_kg
        decimal weight_7d_ema
        decimal body_fat_pct
        decimal skeletal_muscle_kg
        int visceral_fat_index
        int step_count
        int sleep_minutes
        timestamp recorded_at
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
        decimal serving_size_g
        int kcal_per_serving
        decimal protein_g
        decimal carbs_g
        decimal fats_g
        boolean is_budget_friendly
        jsonb allergen_tags
    }

    RECIPE_INGREDIENTS {
        uuid link_id PK
        uuid parent_recipe_id FK
        uuid child_food_id FK "Supports polymorphic recipe nesting (L3-RMG-004)"
        decimal quantity_grams
    }

    MATRIX_MEAL_SLOTS {
        uuid slot_id PK
        uuid plan_id FK
        uuid food_id FK
        enum meal_window "BREAKFAST | LUNCH | DINNER | SNACK"
        int option_rank "1 to 5 (5x5 Matrix)"
        decimal serving_multiplier
        boolean is_hidden_by_fasting "True during 16:8 Rebound Option B"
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
        timestamp expires_at "72-hour window"
        boolean debt_cleared
    }

    WORKOUT_SESSIONS {
        uuid session_id PK
        uuid user_id FK
        string split_name
        enum session_status "DRAFT_AUTOSAVED | COMPLETED"
        decimal total_volume_load_kg
        int estimated_met_burn_kcal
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

    JOURNAL_LOGS {
        uuid log_id PK
        uuid user_id FK
        uuid committed_slot_id FK "NULL if manual quick-entry"
        date log_date
        enum entry_mode "TICK_TO_COMMIT | MANUAL_FALLBACK"
        int logged_kcal
        decimal logged_protein_g
        int subjective_energy_1_to_5
        string sentiment_badge
        text training_notes
    }

    GAMIFICATION_LEDGER {
        uuid event_id PK
        uuid user_id FK
        string event_type "MEAL_COMMITTED | WORKOUT_DONE | REBOUND_ACCEPTED"
        int xp_awarded
        decimal streak_multiplier
        timestamp awarded_at
    }
```

---

## 3. Key Architectural Data Governance Rules

1. **Polymorphic Recipe Nesting (`RECIPE_INGREDIENTS`):** Both `parent_recipe_id` and `child_food_id` reference `FOOD_CATALOG.food_id`. Application-level validation (`L3-RMG-004`) enforces a maximum nesting depth of `3 levels` and blocks circular references (e.g., Recipe A referencing Recipe B while Recipe B references Recipe A).
2. **Idempotent Offline Synchronization (`TELEMETRY_BIOMETRICS.idempotency_key`):** When local SQLite queues flush to the cloud upon network restoration (`L3-SIG-005`), PostgreSQL `ON CONFLICT (idempotency_key) DO UPDATE` guarantees zero duplicate weigh-ins or double-counted step bursts.
3. **Immutable Historical Audit (`FOOD_CATALOG` vs. `JOURNAL_LOGS`):** Modifying a custom food's macros (`L3-CFM-002`) updates `FOOD_CATALOG` for future `MATRIX_MEAL_SLOTS`, while `JOURNAL_LOGS` stores a snapshot of `logged_kcal` and `logged_protein_g` at the moment of commit so historical weekly reports (`DM-9`) never distort retroactively.
4. **Trilingual Catalog Readiness (`NFR-LOC-003`):** `FOOD_CATALOG` stores native columns (`name_fr`, `name_nl`, `name_en`) alongside `belgian_retailer` tags so Brussels and Wallonia users receive accurate localized product names without runtime translation latency.

