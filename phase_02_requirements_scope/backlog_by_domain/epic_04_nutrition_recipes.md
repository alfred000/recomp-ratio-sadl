# Epic 04 Backlog: Nutrition Database, Recipe Math & Journal Lifecycle (`DM-6` & `DM-11`)

## 1. Architectural Context
This epic specifies the full implementation requirements across two tightly coupled intake domains:
*   **`DM-6: Nutrition & Integrated Food Domain` (Wave 2)** — Governs the internal trilingual food catalog, custom user-created single foods, reusable meal packages, cooked-batch weight simulation math, polymorphic multi-level recipe nesting (max depth 3), recipe diary decompression shortcuts, and micronutrient guardrail monitoring.
*   **`DM-11: Journal Domain` (Wave 1 / Wave 2)** — Governs daily intake execution, cross-date meal cloning ("Copy To / Copy From"), qualitative context capture (1–5 sleep/energy sliders, sentiment badges, free-text training annotations), unfinished snippet auto-saving, single-day record purging, and the "Complete Journal" 5-week projection trigger.

*   **Capabilities Mapped:** `L3-DB-001..005`, `L3-CFM-001..002`, `L3-MMG-001..005`, `L3-RMG-001..005` (`DM-6`) and `L3-TTC-001..003`, `L3-UFB-001..003`, `L3-QLT-001..003`, `L3-JED-001..003` (`DM-11`).
*   **Cross-References:** Builds alongside `US-MTX-004` (5x5 Belgian Food Matrix) and `US-SYS-002` (5-Second Manual Fallback) in `02_user_stories_backlog.md`.

---

## 2. User Stories & Gherkin Acceptance Criteria

### 📋 US-NUT-001: Custom Single-Item Foods, Reusable Meal Packages & Non-Destructive Updates
*   **Capabilities:** `L3-DB-001`, `L3-DB-002`, `L3-CFM-001`, `L3-CFM-002`, `L3-MMG-002`, `L3-MMG-003`
*   **Persona:** Daan Martens (The "8-to-17" Student Athlete — Leuven)

**As a** student athlete prepping consistent meals from local Belgian supermarkets,  
**I want** to create custom unlisted food items, favorite frequently used staples, bundle diary slots into reusable meal shortcuts, and edit or delete those shortcuts without corrupting my past historical logs,  
**So that** my personal food library stays fast, accurate, and historically intact.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Custom Single-Item Food Creation & Non-Retroactive Profile Updates**
    *   **Given** that Daan creates a custom food item (`"Colruyt Boni Protein Pudding"`, `200g`, `155 kcal`, `20g P | 12g C | 2.5g F`) in `DM-6` (`L3-CFM-001`);
    *   **When** Daan later edits the macro values of that custom food (`L3-CFM-002`) after a recipe reformulation;
    *   **Then** `FOOD_CATALOG` must update the item for all future `MATRIX_MEAL_SLOTS` and diary entries;
    *   **And** leave all historical rows in `JOURNAL_LOGS` untouched (preserving the immutable macro snapshot recorded at the time of logging).
*   **Scenario 2: Reusable Meal Packaging & Non-Destructive Deletion (`L3-MMG-002` & `L3-MMG-003`)**
    *   **Given** that Daan has logged `3 Whole Eggs`, `2 Slices Wholegrain Bread`, and `10g Butter` in his Breakfast slot;
    *   **When** he taps **"Save Slot as Reusable Meal"** titled `"Exam Morning Fuel"` (`L3-MMG-002`), and later deletes `"Exam Morning Fuel"` from his saved library (`L3-MMG-003`);
    *   **Then** the shortcut template must be purged from his library menu without removing or altering any past calendar dates where those items were logged.
*   **Scenario 3: Personal Favorite Search Prioritization (`L3-DB-002`)**
    *   **Given** that Daan flags `"Alpro Skyr Natural"` as a Personal Favorite;
    *   **When** he performs any keyword search (`L3-DB-001`) matching `"Skyr"`;
    *   **Then** favorited items must sort strictly to the top of the result array ahead of general catalog entries.

---

### 📋 US-NUT-002: Polymorphic Nested Recipes, Cooked-Batch Math & Diary Decompression
*   **Capabilities:** `L3-RMG-001`, `L3-RMG-002`, `L3-RMG-003`, `L3-RMG-004`, `L3-RMG-005`, `L3-DB-004`, `L3-DB-005`
*   **Persona:** Sarah Peeters (Corporate Lawyer & Powerlifter — Ghent)

**As a** batch-cooking hybrid athlete preparing multi-ingredient meals on Sundays,  
**I want** to build recipes with fractional servings, nest existing custom recipes inside larger recipes, compute exact cooked-batch macros per gram, and unpack recipes into individual diary items when tweaking portions on the fly,  
**So that** my meal-prep math is exact and micronutrient spikes (sodium/sugar) are flagged immediately.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Polymorphic Multi-Level Recipe Nesting & Circular Loop Guard (`L3-RMG-004`)**
    *   **Given** that Sarah has saved a custom recipe `"Homemade Sugar-Free Marinara"` (`parent_recipe_id = R1`);
    *   **When** she builds a new recipe `"Lean Turkey Lasagna"` (`R2`) and selects `R1` (`250g`) as a nested child ingredient inside `RECIPE_INGREDIENTS`;
    *   **Then** `DM-6` must inherit `R1`'s exact macro proportions into `R2`'s batch calculation;
    *   **And** enforce a hard nesting depth ceiling of **`<= 3 levels`** while blocking circular self-references (`R1 -> R2 -> R1`) with `HTTP 422 Unprocessable Entity`.
*   **Scenario 2: Dynamic Cooked-Batch Weight Simulation (`L3-RMG-002`)**
    *   **Given** that Sarah enters raw ingredient weights totaling `1,800g` (`2,200 kcal`) into a recipe;
    *   **When** she inputs the final post-cooking total batch weight (`1,420g` after moisture loss) into the Cooked-Batch Simulator;
    *   **Then** `DM-4 Simulation Engine` must compute the exact cooked energy density (`1.55 kcal/g`) so weighing `355g` onto her plate logs precisely `550 kcal`.
*   **Scenario 3: Recipe Diary Decompression Shortcut (`L3-RMG-005`)**
    *   **Given** that Sarah selects `"Lean Turkey Lasagna"` for Dinner but skipped the mozzarella topping today;
    *   **When** she taps **"Unpack Recipe to Diary"** (`L3-RMG-005`);
    *   **Then** `DM-11` must explode the recipe into its atomic line items inside today's Dinner slot, allowing her to swipe-delete the cheese line item on the fly without modifying the master recipe.
*   **Scenario 4: Meal Slot Proportion & Micronutrient Threshold Alert (`L3-DB-004` & `L3-DB-005`)**
    *   **Given** that Sarah configures Dinner to represent `35%` of daily calories (`L3-DB-004`) and sets a sodium ceiling of `2,300 mg/day`;
    *   **When** a logged meal pushes her daily sodium intake past `2,300 mg`;
    *   **Then** `L3-DB-005` must trigger a non-blocking micronutrient warning banner alerting her to potential sodium-driven fluid retention ahead of tomorrow's weigh-in.

---

### 📋 US-JRN-003: Cross-Date Meal Cloning, Qualitative Context, Auto-Drafts & Day Finalizer
*   **Capabilities:** `L3-TTC-002`, `L3-TTC-003`, `L3-UFB-003`, `L3-QLT-001..003`, `L3-JED-001..003`
*   **Persona:** Thomas De Smet (Software Project Manager — Antwerp)

**As an** athlete tracking both quantitative macros and qualitative recovery signals,  
**I want** to clone past meals onto today's log, record subjective sleep/energy sliders, mood badges, and auto-saved training notes, edit or purge historical dates, and finalize my day to preview a 5-week weight forecast,  
**So that** my journal captures full physiological context without ever losing draft notes.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Cross-Date Meal History Cloning (`L3-TTC-002`)**
    *   **Given** that Thomas opens a past date (`Last Tuesday`) in `DM-11` (`L3-JED-003` calendar preview grid);
    *   **When** he taps **"Copy Meal To -> Today (Lunch)"**;
    *   **Then** `DM-11` must clone all food items and serving multipliers from that slot directly into today's Lunch slot and recalculate `DM-2` remaining balances immediately.
*   **Scenario 2: Qualitative Sliders, Sentiment Badges & Unfinished Snippet Auto-Save (`L3-QLT-001..003`, `L3-UFB-003`)**
    *   **Given** that Thomas logs his subjective Sleep Quality (`4/5`), Energy Level (`3/5`), selects sentiment badge `"Stressed"`, and begins typing a training note (`"Lower back tight after heavy deadlifts..."`);
    *   **When** the mobile OS suddenly force-closes the app before he taps Save;
    *   **Then** `L3-UFB-003` (debounced every `1,000ms` to local encrypted storage) must restore his exact draft text and slider selections upon relaunch.
*   **Scenario 3: Historical Record Editing, Single-Day Purge & "Complete Journal" 5-Week Forecast (`L3-JED-001..002`, `L3-TTC-003`)**
    *   **Given** that Thomas finishes logging his day (`>= 1,000 kcal` minimum completeness check) and taps **"Complete Journal"** (`L3-TTC-003`);
    *   **Then** `DM-4 Simulation Engine` must render a predictive **5-Week Body Weight Forecast Slide** projecting his trajectory if he repeats today's energy balance;
    *   **And** if Thomas later selects **"Purge Day Record"** (`L3-JED-002`) on an erroneous test date, the system must delete all `JOURNAL_LOGS` rows for that date and reset qualitative indicators to baseline.



