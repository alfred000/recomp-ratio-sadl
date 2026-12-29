# Bounded Context ERD: Workouts, Habits, Bio-Analytics & Gamification (`DM-7` to `DM-10`)

## 1. Domain Scope & Purpose
Defines the relational persistence layer for **`DM-7: Workout Tracking`**, **`DM-8: Behavioral Tracking`**, **`DM-9: Progress & Bio-Analytics`**, and **`DM-10: Gamification Engine`** (`epic_05_workouts_habits_analytics.md` and `US-FRE-007`). Stores reusable workout split templates, crash-safe active workout drafts, progressive overload set logs, intermittent fasting windows, consecutive habit streaks, weekly digest snapshots, and asynchronous Gamification XP/achievement ledgers.

---

## 2. Sub-Domain Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ WORKOUT_TEMPLATES : "builds splits"
    WORKOUT_TEMPLATES ||--o{ TEMPLATE_EXERCISES : "orders exercises"
    EXERCISE_LIBRARY ||--o{ TEMPLATE_EXERCISES : "defines exercise"

    USERS ||--o{ WORKOUT_SESSIONS : "executes & auto-saves"
    WORKOUT_SESSIONS ||--o{ WORKOUT_SETS : "logs load, reps & RPE"
    EXERCISE_LIBRARY ||--o{ WORKOUT_SETS : "tracks PR history"

    USERS ||--o{ FASTING_WINDOWS : "runs 16:8 / OMAD timers"
    USERS ||--o{ DAILY_HABIT_LOGS : "checks off routines"
    USERS ||--o{ HABIT_STREAKS : "maintains streaks"

    USERS ||--o{ WEEKLY_DIGEST_REPORTS : "generates Sunday digest"
    USERS ||--o{ GAMIFICATION_LEDGER : "accumulates async XP"
    USERS ||--o{ USER_ACHIEVEMENTS : "unlocks badges"
    USERS ||--o{ DAILY_CHALLENGE_MATRIX : "resets at 00:00 CET"

    EXERCISE_LIBRARY {
        uuid exercise_id PK
        string exercise_code UK "e.g. BARBELL_BACK_SQUAT"
        string name_fr
        string name_nl
        string name_en
        enum primary_muscle_group "QUADS | GLUTES | CHEST | BACK | SHOULDERS | ARMS"
        decimal met_coefficient "Used with HR telemetry for active burn (L3-WLA-003)"
    }

    WORKOUT_TEMPLATES {
        uuid template_id PK
        uuid user_id FK
        string split_name "e.g. 'Lower Body Power Split' (L3-RUT-001)"
        enum scheduled_day_type "HEAVY_LIFTING | HYPERTROPHY | LISS_CARDIO"
        timestamp created_at
    }

    TEMPLATE_EXERCISES {
        uuid item_id PK
        uuid template_id FK
        uuid exercise_id FK
        int sort_order
        int target_sets
        int default_rest_seconds "Default: 90s (L3-EXE-002)"
    }

    WORKOUT_SESSIONS {
        uuid session_id PK
        uuid user_id FK
        uuid template_id FK "NULL if ad-hoc workout"
        string split_name
        enum session_status "DRAFT_AUTOSAVED | COMPLETED (L3-RUT-002)"
        decimal total_volume_load_kg "Sum(load_kg * reps) (L3-WLA-002)"
        int estimated_met_burn_kcal "Feeds DM-2 Earn-Back equation"
        jsonb muscle_fatigue_ratios "e.g. {'QUADS': 0.32, 'GLUTES': 0.28} (L3-WLA-004)"
        timestamp started_at
        timestamp completed_at
    }

    WORKOUT_SETS {
        uuid set_id PK
        uuid session_id FK
        uuid exercise_id FK
        int set_number
        decimal load_kg
        int reps_completed
        decimal rpe_score "Rate of Perceived Exertion 1.0–10.0 (L3-EXE-001)"
        boolean is_personal_record "Flagged by L3-WLA-001"
        timestamp logged_at
    }

    FASTING_WINDOWS {
        uuid fast_id PK
        uuid user_id FK
        enum protocol_type "16_8 | 18_6 | OMAD | CUSTOM (L3-FST-001)"
        timestamp started_at
        timestamp target_end_at
        timestamp actual_end_at
        boolean completed
    }

    DAILY_HABIT_LOGS {
        uuid habit_log_id PK
        uuid user_id FK
        date log_date
        string habit_code "WATER_3L | SLEEP_WINDOW | MEDITATE_10M"
        boolean is_completed "Quick-check toggle (L3-HAB-002)"
        timestamp completed_at
    }

    HABIT_STREAKS {
        uuid streak_id PK
        uuid user_id FK
        string habit_code
        int current_streak_days "Drives L3-XP-004 multiplier"
        int longest_streak_days
        date last_completed_date
    }

    WEEKLY_DIGEST_REPORTS {
        uuid digest_id PK
        uuid user_id FK
        date week_start_date
        int avg_daily_kcal
        int weekly_budget_delta_kcal
        jsonb top_5_frequent_foods "L3-BPR-001"
        jsonb hidden_culprits_json "Top sodium/sugar spike drivers (L3-BPR-002)"
        string infographic_share_token UK "Public masked export link (L3-BPR-003)"
        timestamp generated_at
    }

    GAMIFICATION_LEDGER {
        uuid event_id PK
        uuid user_id FK
        string source_event_id UK "Idempotency guard for async queue (L3-XP-001)"
        string event_type "MEAL_COMMITTED | WORKOUT_COMPLETED | REBOUND_ACCEPTED"
        int base_xp
        decimal streak_multiplier "e.g. 1.50x at 7-day streak (L3-XP-004)"
        int total_xp_awarded
        timestamp awarded_at
    }

    USER_ACHIEVEMENTS {
        uuid achievement_id PK
        uuid user_id FK
        string badge_code "NUTRITION_30D_STREAK | WATER_14D | LOWEST_BF_6M"
        timestamp unlocked_at
    }

    DAILY_CHALLENGE_MATRIX {
        uuid challenge_id PK
        uuid user_id FK
        date challenge_date "Refreshed daily at 00:00:01 CET (L3-ACH-002)"
        string challenge_code
        boolean completed
        boolean archived
    }
```

---

## 3. PostgreSQL Schema Constraints & Governance Rules
1. **Crash-Safe Set Persistence (`WORKOUT_SESSIONS` & `WORKOUT_SETS`):** Every completed set immediately commits to `WORKOUT_SETS` while keeping `WORKOUT_SESSIONS.session_status = 'DRAFT_AUTOSAVED'` until the user explicitly taps "Finish Workout" (`NFR-REL-002`).
2. **Asynchronous Event Deduplication (`GAMIFICATION_LEDGER.source_event_id`):** Because `DM-10` consumes events asynchronously from a background queue, `source_event_id` carries a `UNIQUE` index so event retries never double-award XP.
3. **Privacy-Safe Infographic Export (`WEEKLY_DIGEST_REPORTS.infographic_share_token`):** Shared infographics reference a random UUID token exposing only aggregated consistency percentages, step counts, and relative weight deltas—never raw email, address, or unmasked private biometrics (`L3-SEC-002`).


