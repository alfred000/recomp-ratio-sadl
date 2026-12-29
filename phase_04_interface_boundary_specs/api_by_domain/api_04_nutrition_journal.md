# Interface Contracts & API Specs: Nutrition, Recipes & Journal (`DM-6` & `DM-11`)

## 1. Domain Scope & Boundary Governance
Defines the REST endpoints for the trilingual Belgian food search index, polymorphic recipe creation with cooked-batch math, 1-tap "Tick-to-Commit" meal logging, cross-date meal cloning, qualitative journal updates, and day completion forecasting (`epic_04_nutrition_recipes.md`, `erd_04_nutrition_journal.md`, and `ui_04_matrix_recipes_journal.md`).

*   **Base URL (EU-West):** `https://recompratio.be`
*   **Authorization Header:** `Authorization: Bearer <KEYCLOAK_OIDC_JWT>`

---

## 2. Endpoint 1: One-Tap "Tick-to-Commit" Matrix Meal (`POST /journal/tick-to-commit`)
*   **Capabilities:** `L3-TTC-001`, `L3-DB-005`, `L3-XP-001`
*   **Latency SLA:** `< 200ms` (`US-MTX-004`).
*   **Description:** Commits a selected 5x5 Matrix meal slot into `JOURNAL_LOGS` as an immutable macro snapshot, checks daily sodium/sugar ceilings, and emits an asynchronous `MEAL_COMMITTED` event to `DM-10`.

### 📥 Request Payload
```json
{
  "idempotency_key": "usr_daan01_TICK_slot_8821_2026-12-29",
  "log_date": "2026-12-29",
  "committed_slot_id": "slot_8821c0a4-19f2-4b11-8801-aa92f1003d12"
}
```

### 📤 Response Payload (`201 Created`)
```json
{
  "log_id": "log_4410b9e1-8812-4c90-91a2-77412b90ef11",
  "entry_mode": "TICK_TO_COMMIT",
  "snapshot_committed": {
    "kcal": 650,
    "protein_g": 55.0,
    "carbs_g": 70.0,
    "fats_g": 12.0,
    "sodium_mg": 680
  },
  "micronutrient_guardrail": {
    "sodium_threshold_exceeded": false,
    "daily_sodium_total_mg": 1640,
    "daily_sodium_limit_mg": 2300
  },
  "gamification_event": {
    "emitted": true,
    "event_type": "MEAL_COMMITTED",
    "base_xp": 25
  }
}
```

---

## 3. Endpoint 2: Create Polymorphic Cooked-Batch Recipe (`POST /nutrition/recipes`)
*   **Capabilities:** `L3-RMG-001`, `L3-RMG-002`, `L3-RMG-004`
*   **Description:** Creates a composite recipe in `FOOD_CATALOG` supporting nested sub-recipes (up to depth 3) and calculates cooked energy density (`kcal/g`).

### 📥 Request Payload
```json
{
  "name_fr": "Lasagne Maigre à la Dinde",
  "name_nl": "Magere Kalkoenlasagne",
  "name_en": "Lean Turkey Lasagna",
  "total_servings": 4.0,
  "cooked_batch_weight_g": 1420.0,
  "allergen_tags": [],
  "ingredients": [
    { "child_food_id": "food_colruyt_turkey_mince_5pct", "quantity_grams": 800.0 },
    { "child_food_id": "rcp_marinara_subrecipe_01", "quantity_grams": 450.0 },
    { "child_food_id": "food_wholegrain_lasagna_sheets", "quantity_grams": 300.0 },
    { "child_food_id": "food_lactose_free_cheese", "quantity_grams": 120.0 }
  ]
}
```

### 📤 Response Payload (`201 Created`)
```json
{
  "food_id": "rcp_turkey_lasagna_02",
  "item_type": "COMPOSITE_RECIPE",
  "nesting_depth": 2,
  "batch_metrics": {
    "raw_batch_weight_g": 1670.0,
    "cooked_batch_weight_g": 1420.0,
    "cooked_kcal_per_gram": 1.55,
    "serving_size_g": 355.0,
    "kcal_per_serving": 550,
    "protein_g": 54.0,
    "carbs_g": 46.0,
    "fats_g": 15.0
  }
}
```

---

## 4. Additional Nutrition & Journal Routes (`DM-6` & `DM-11`)

| Method & Route | Capability | Request / Query | Response & System Side-Effect |
| :--- | :--- | :--- | :--- |
| **`GET /nutrition/foods/search`** | `L3-DB-001`, `L3-DB-002` | `?q=skyr&locale=nl-BE&budget=true` | `200 OK` — Returns matching foods sorted with `USER_FAVORITE_FOODS` pinned strictly at top of array. |
| **`POST /journal/recipes/{food_id}/unpack`** | `L3-RMG-005` | `{"log_date": "2026-12-29", "meal_window": "DINNER"}` | `201 Created` — Explodes composite recipe into individual atomic rows in `JOURNAL_LOGS` for on-the-fly editing. |
| **`POST /journal/copy-meal`** | `L3-TTC-002` | `{"source_date": "2026-12-22", "source_window": "LUNCH", "target_date": "2026-12-29", "target_window": "LUNCH"}` | `201 Created` — Clones historical meal entries onto target date and updates `DM-2` balances. |
| **`POST /journal/complete-day`** | `L3-TTC-003` | `{"log_date": "2026-12-29"}` | `200 OK` — Validates logging completeness and returns predictive 5-week body weight projection curve. |
| **`DELETE /journal/days/{log_date}`** | `L3-JED-002` | Path: `YYYY-MM-DD` | `204 No Content` — Purges all `JOURNAL_LOGS` entries and qualitative ratings for the specified date. |



