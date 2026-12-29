# Bounded Context ERD: Nutrition, Polymorphic Recipes & Journal (`DM-6` & `DM-11`)

## 1. Domain Scope & Purpose
Defines the relational persistence layer for **`DM-6: Nutrition & Integrated Food Domain`** and **`DM-11: Journal Domain`** (`epic_04_nutrition_recipes.md`, `US-MTX-004`, and `US-SYS-002`). Stores the trilingual Belgian food catalog, custom single-item foods, polymorphic multi-level recipes (`max depth = 3`) with raw-to-cooked batch weights, reusable meal templates, 5x5 Matrix daily slots, and immutable `JOURNAL_LOGS` with qualitative recovery context.

---

## 2. Sub-Domain Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ FOOD_CATALOG : "creates custom foods"
    USERS ||--o{ USER_FAVORITE_FOODS : "pins favorites"
    FOOD_CATALOG ||--o{ USER_FAVORITE_FOODS : "prioritized in search"

    FOOD_CATALOG ||--o{ RECIPE_INGREDIENTS : "parent recipe"
    FOOD_CATALOG ||--o{ RECIPE_INGREDIENTS : "child item / nested recipe"

    USERS ||--o{ REUSABLE_MEAL_TEMPLATES : "packages meal shortcuts"
    REUSABLE_MEAL_TEMPLATES ||--o{ REUSABLE_MEAL_ITEMS : "contains"
    FOOD_CATALOG ||--o{ REUSABLE_MEAL_ITEMS : "references"

    DAILY_EXECUTION_PLANS ||--o{ MATRIX_MEAL_SLOTS : "generates 5x5 options"
    FOOD_CATALOG ||--o{ MATRIX_MEAL_SLOTS : "populates slot"

    USERS ||--o{ JOURNAL_LOGS : "commits daily intake"
    MATRIX_MEAL_SLOTS |o--o{ JOURNAL_LOGS : "ticked via 1-tap"
    FOOD_CATALOG |o--o{ JOURNAL_LOGS : "logged via search/unpack"

    FOOD_CATALOG {
        uuid food_id PK
        uuid owner_user_id FK "NULL = System-Verified Belgian Staple"
        string name_fr "Trilingual Catalog (NFR-LOC-003)"
        string name_nl
        string name_en
        enum belgian_retailer "COLRUYT | DELHAIZE | CARREFOUR | ALDI | INTERMARCHE | CUSTOM"
        enum item_type "ATOMIC_FOOD | COMPOSITE_RECIPE"
        decimal raw_batch_weight_g "Total raw ingredient sum (L3-RMG-002)"
        decimal cooked_batch_weight_g "Post-cooking batch mass for kcal/g math"
        decimal total_servings "Fractional servings supported (L3-RMG-001)"
        decimal serving_size_g
        int kcal_per_serving
        decimal protein_g
        decimal carbs_g
        decimal fats_g
        decimal sodium_mg "Checked against guardrail ceiling (L3-DB-005)"
        decimal sugar_g
        boolean is_budget_friendly "True for Student/Budget filter (US-MTX-004)"
        jsonb allergen_tags "e.g. ['LACTOSE', 'GLUTEN', 'NUTS']"
        timestamp updated_at
    }

    RECIPE_INGREDIENTS {
        uuid link_id PK
        uuid parent_recipe_id FK
        uuid child_food_id FK "Supports polymorphic recipe nesting <= 3 levels (L3-RMG-004)"
        decimal quantity_grams
    }

    USER_FAVORITE_FOODS {
        uuid user_id PK, FK
        uuid food_id PK, FK
        timestamp favorited_at
    }

    REUSABLE_MEAL_TEMPLATES {
        uuid template_id PK
        uuid user_id FK
        string template_name "e.g. 'Exam Morning Fuel' (L3-MMG-002)"
        timestamp created_at
    }

    REUSABLE_MEAL_ITEMS {
        uuid item_id PK
        uuid template_id FK
        uuid food_id FK
        decimal serving_multiplier
    }

    MATRIX_MEAL_SLOTS {
        uuid slot_id PK
        uuid plan_id FK
        uuid food_id FK
        enum meal_window "BREAKFAST | LUNCH | DINNER | SNACK"
        int option_rank "1 to 5 (5x5 Curated Food Matrix)"
        decimal serving_multiplier
        boolean is_hidden_by_fasting "True during 16:8 Rebound Option B"
    }

    JOURNAL_LOGS {
        uuid log_id PK
        uuid user_id FK
        string idempotency_key UK "Prevents duplicate offline SQLite syncs"
        uuid committed_slot_id FK "Populated on Tick-to-Commit (L3-TTC-001)"
        uuid food_id FK "NULL on Quick-Calorie Manual Override"
        date log_date
        enum meal_window "BREAKFAST | LUNCH | DINNER | SNACK | QUICK_OVERRIDE"
        enum entry_mode "TICK_TO_COMMIT | RECIPE_UNPACKED | MANUAL_FALLBACK"
        int snapshot_kcal "Immutable value at commit time (L3-CFM-002)"
        decimal snapshot_protein_g
        decimal snapshot_carbs_g
        decimal snapshot_fats_g
        decimal snapshot_sodium_mg
        int subjective_sleep_1_to_5 "L3-QLT-001"
        int subjective_energy_1_to_5
        string sentiment_badge "ENERGIZED | STRESSED | ANXIOUS | RESTED (L3-QLT-002)"
        text training_notes "Auto-saved locally every 1,000ms (L3-UFB-003)"
        boolean journal_day_completed "Triggers 5-week forecast slide (L3-TTC-003)"
        timestamp logged_at
    }
```

---

## 3. PostgreSQL Schema Constraints & Governance Rules
1. **Immutable Historical Macro Snapshots (`JOURNAL_LOGS.snapshot_*`):** Editing a custom food or active recipe (`L3-CFM-002`, `L3-RMG-003`) updates `FOOD_CATALOG` for future `MATRIX_MEAL_SLOTS` only. Because `JOURNAL_LOGS` stores `snapshot_kcal` and `snapshot_protein_g` at commit time, historical weekly reports never drift retroactively.
2. **Non-Destructive Reusable Meal Deletion (`REUSABLE_MEAL_TEMPLATES`):** Deleting a saved meal template (`L3-MMG-003`) cascades only to `REUSABLE_MEAL_ITEMS`; `JOURNAL_LOGS` stores expanded item rows with no foreign key dependency on `REUSABLE_MEAL_TEMPLATES`.
3. **Polymorphic Nesting Depth & Cycle Prevention (`RECIPE_INGREDIENTS`):** Application service layer runs a recursive CTE (`WITH RECURSIVE`) before inserting into `RECIPE_INGREDIENTS` to reject any nesting depth `> 3` or circular ancestor reference (`HTTP 422`).
4. **Rebound `HTTP 423` Write Guard:** All `INSERT`/`UPDATE`/`DELETE` mutations on `JOURNAL_LOGS` check `USERS.engine_state != 'ST03_RED_LOCK'` before committing.

