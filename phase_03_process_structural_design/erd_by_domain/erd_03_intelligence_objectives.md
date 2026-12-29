# Bounded Context ERD: Intelligence Engine, Rebound & Objectives (`DM-4` & `DM-5`)

## 1. Domain Scope & Purpose
Defines the relational persistence layer for **`DM-4: Intelligence & Insights Domain`** and **`DM-5: Objectives & Execution Domain`** (`epic_03_intelligence_objectives.md`, `US-AUT-001`, and `US-ALG-003`). Stores goal roadmaps, baseline re-anchoring history, multi-variant daily macro schedules (`Training vs. Recovery` cycling), 2-free-meal weekly buffers, 72-hour Rebound Protocol executions, 21-day Habit Guardrail patterns, and cache-invalidatable coaching insights.

---

## 2. Sub-Domain Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ GOAL_ROADMAPS : "defines timeline"
    GOAL_ROADMAPS ||--o{ DAILY_EXECUTION_PLANS : "generates 7d cycle"
    USERS ||--o{ REBOUND_PROTOCOLS : "executes 72h reset"
    USERS ||--o{ HABIT_GUARDRAIL_PATTERNS : "mines 21d patterns"
    USERS ||--o{ COACHING_INSIGHTS : "receives alerts"

    USERS {
        uuid user_id PK
        enum engine_state "ST01_NOMINAL | ST02_AMBER | ST03_RED_LOCK | ST04_REBOUND"
    }

    GOAL_ROADMAPS {
        uuid roadmap_id PK
        uuid user_id FK
        enum status "ACTIVE | ACHIEVED_ARCHIVED | MAINTENANCE_MODE | RESET_PURGED"
        decimal anchor_start_weight_kg "Updated on Baseline Re-Anchor (L3-PRG-003)"
        date anchor_start_date
        decimal target_weight_kg
        decimal target_body_fat_pct
        date target_deadline
        decimal weekly_velocity_kg "Validated against safety floors (L3-TDE-003)"
        int base_rest_kcal
        int base_rest_protein_g
        int base_rest_carbs_g
        int base_rest_fats_g
        decimal training_carb_multiplier "Default: 1.50x on Heavy Lifting Days (US-AUT-001)"
        boolean two_free_meals_enabled "L3-SCH-002"
        int last_milestone_pct_notified "e.g. 20, 40, 60, 80 (L3-PRG-004)"
        timestamp created_at
        timestamp achieved_at
    }

    DAILY_EXECUTION_PLANS {
        uuid plan_id PK
        uuid user_id FK
        uuid roadmap_id FK
        date calendar_date
        enum day_type "HEAVY_LIFTING | HYPERTROPHY | ACTIVE_RECOVERY | REST"
        int target_kcal
        int target_protein_g
        int target_carbs_g
        int target_fats_g
        int target_steps
        int free_meal_buffer_kcal "Allocated to 2 weekly social slots (L3-SCH-002)"
        boolean rebound_modifier_applied
        boolean weekend_shield_active
    }

    REBOUND_PROTOCOLS {
        uuid rebound_id PK
        uuid user_id FK
        decimal trigger_weight_kg
        decimal baseline_7d_ema_kg
        int calculated_debt_kcal "Surplus + NEAT deficit (BR-ALG-003)"
        decimal estimated_drift_days
        enum selected_lever "OPT_A_ENGINE_BURN | OPT_B_TIME_SHIFT | OPT_C_HYBRID"
        int daily_kcal_shave "Max cap 250 kcal/day to prevent catabolism"
        int daily_step_override
        int daily_liss_minutes
        enum liss_modality "INCLINE_TREADMILL | STAIRMASTER"
        boolean enforce_16_8_fasting "True only for OPT_B_TIME_SHIFT"
        timestamp starts_at
        timestamp expires_at "starts_at + 72 hours"
        boolean debt_cleared
    }

    HABIT_GUARDRAIL_PATTERNS {
        uuid pattern_id PK
        uuid user_id FK
        enum rule_code "BR_GDR_001_NEAT | BR_GDR_002_PROTEIN | BR_GDR_003_FLUID"
        int target_day_of_week "1=Mon .. 7=Sun"
        decimal confidence_score "Triggered when >= 0.66 over 21d window"
        timestamp last_triggered_at "Max 2 interventions per calendar week"
    }

    COACHING_INSIGHTS {
        uuid insight_id PK
        uuid user_id FK
        enum category "RECOVERY_DELOAD | DEFICIENCY | RECOMPOSITION | MILESTONE"
        enum urgency "INFO | HIGH | CRITICAL"
        string message_fr
        string message_nl
        string message_en
        boolean is_valid "Set false by L3-COA-005 on goal/baseline reconfiguration"
        timestamp created_at
    }
```

---

## 3. PostgreSQL Schema Constraints & Governance Rules
1. **Single Active Roadmap Invariant (`GOAL_ROADMAPS`):** Partial unique index `CREATE UNIQUE INDEX idx_one_active_roadmap ON goal_roadmaps(user_id) WHERE status IN ('ACTIVE', 'MAINTENANCE_MODE');` guarantees an athlete never has conflicting calorie budgets running concurrently.
2. **Stale Coaching Cache Invalidation (`COACHING_INSIGHTS.is_valid`):** Any `UPDATE` to `GOAL_ROADMAPS` (`anchor_start_weight_kg`, `weekly_velocity_kg`, or `status`) executes an atomic trigger setting `is_valid = false` across all pre-existing insights (`L3-COA-005`).
3. **Weekly Guardrail Rate Limiter (`HABIT_GUARDRAIL_PATTERNS`):** Before dispatching a proactive push alert, `DM-4` verifies `COUNT(*) < 2` for `last_triggered_at` within the current ISO week (`Europe/Brussels`).

