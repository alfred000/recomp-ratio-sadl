# UI/UX Behavioral Wireframes: 5x5 Matrix, Recipe Builder & Journal (`DM-6` & `DM-11`)

## 1. Domain Scope & Purpose
Defines the interactive layouts, 1-tap "Tick-to-Commit" checklists, polymorphic recipe builder screens, and 5-second manual fallback interfaces for **`DM-6`** and **`DM-11`** (`US-MTX-004`, `US-SYS-002`, and `US-NUT-001` through `US-JRN-003`).

---

## 2. Screen 1: Journal & 5x5 Curated Food Matrix (`DM-11` & `DM-6`)
*   **Capabilities:** `L3-TTC-001..003`, `L3-MMG-004`, `L3-RMG-005`, `L3-QLT-001..003`, `L3-JED-001..003`
*   **Primary Users:** Daan Martens (Leuven) & Thomas De Smet (Antwerp)

```text
┌──────────────────────────────────────────────────────────┐
│ [← Hub]       ◄ Tue, 29 Dec 2026 [📅] ►      [+ Recipe]  │ ◄── L3-JED-003 Calendar Grid
├──────────────────────────────────────────────────────────┤
│ ⚠️ SODIUM GUARDRAIL (L3-DB-005): 2,410 / 2,300 mg limit  │ ◄── Non-blocking retention alert
├──────────────────────────────────────────────────────────┤
│ BREAKFAST (Target: 520 kcal | 42g P)   [Hidden: 16:8 ⏳] │ ◄── Hidden in Rebound Opt B
├──────────────────────────────────────────────────────────┤
│ LUNCH (Target: 650 kcal | 55g P)        [Copy Meal To ▾] │ ◄── L3-TTC-002 Cross-Date Clone
│   ( ) Opt 1: Colruyt Skyr & Oats Bowl (640 kcal | 52g P) │
│   [✓] Opt 2: Colruyt Chicken, Basmati & Broccoli (650)   │ ◄── 1-Tap Tick-to-Commit (+25 XP)
│   ( ) Opt 3: Delhaize Lean Beef & Sweet Potato (655)     │
│   ( ) Opt 4: Turkey Lasagna [Custom Recipe]   [Unpack ▾] │ ◄── L3-RMG-005 Unpacks to items
│   ( ) Opt 5: Aldi Tuna & Quinoa Salad (645 kcal | 54g P) │
├──────────────────────────────────────────────────────────┤
│ QUALITATIVE RECOVERY & AUTO-SAVED NOTES (L3-QLT-001..03) │
│   Sleep Quality: (1)─(2)─(3)─(●4)─(5)  Energy: (●4)/5    │
│   Mood: [●Energized] [Stressed] [Anxious] [Rested]       │
│   Notes: "Squats felt explosive today..." [Saved ✓ 1s]   │ ◄── Auto-cached every 1,000ms
├──────────────────────────────────────────────────────────┤
│      [  COMPLETE JOURNAL & VIEW 5-WEEK FORECAST  ]       │ ◄── Triggers L3-TTC-003 Slide
└──────────────────────────────────────────────────────────┘
```

### ⚙️ Behavioral Rules
1.  **Zero-Modal Tick-to-Commit (`L3-TTC-001`):** Tapping `[✓]` next to `Opt 2` immediately persists the meal snapshot (`< 200ms`), updates remaining dashboard macros, and dispatches `MEAL_COMMITTED` (`+25 XP`) to `DM-10` without opening a confirmation popup.
2.  **Unpack Recipe Shortcut (`L3-RMG-005`):** Tapping `[Unpack ▾]` on `Opt 4 (Turkey Lasagna)` expands its constituent ingredients (`Turkey Mince`, `Marinara Sub-Recipe`, `Mozzarella`) as individual editable diary lines so the user can swipe-delete or adjust a single ingredient on the fly.
3.  **1,000ms Local Snippet Auto-Save (`L3-UFB-003`):** Every keystroke in `Notes` triggers a `1,000ms` debounced write to encrypted local storage, displaying `[Saved ✓]` so OS force-closes never wipe training notes.

---

## 3. Screen 2: Polymorphic Recipe & Cooked-Batch Builder (`DM-6`)
*   **Capabilities:** `L3-RMG-001..004`, `L3-DB-001..002`
*   **Primary User:** Sarah Peeters (Ghent)

```text
┌──────────────────────────────────────────────────────────┐
│ [← Journal]      POLYMORPHIC RECIPE BUILDER              │
├──────────────────────────────────────────────────────────┤
│ Recipe Name: [ Lean Turkey Lasagna                     ] │
│ Total Servings: [ 4.0 ]  |  Cooked Batch Weight: [1420]g │ ◄── L3-RMG-002 Moisture Math
├──────────────────────────────────────────────────────────┤
│ INGREDIENTS & NESTED RECIPES (Depth: 2 / 3 Max)          │
│   ★ Colruyt Lean Turkey Mince (5%)          [ 800 g ]    │ ◄── ★ Favorite pinned at top
│   🔗 Homemade Sugar-Free Marinara [Recipe]  [ 450 g ]    │ ◄── Nested sub-recipe (L3-RMG-004)
│   •  Wholegrain Lasagna Sheets              [ 300 g ]    │
│   •  Lactose-Free Grated Cheese             [ 120 g ]    │
│                                  [ + Add Food / Recipe ] │
├──────────────────────────────────────────────────────────┤
│ CALCULATED NUTRITION (Raw: 1,670g -> Cooked: 1,420g)     │
│   Per Serving (355g): 550 kcal | 54g P | 46g C | 15g F   │
│   Energy Density:     1.55 kcal / gram cooked            │
├──────────────────────────────────────────────────────────┤
│                [  SAVE TO PRIVATE LIBRARY  ]             │
└──────────────────────────────────────────────────────────┘
```

---

## 4. Screen 3: 5-Second Universal Manual Fallback Card (`DM-11`)
*   **Capabilities:** `L3-UFB-001..002`, `L3-MMG-005`, `NFR-PRF-001`, `NFR-PRF-002`
*   **Trigger:** Tapping `[⚡ 5s LOG]` on `DM-2` or automatic `L3-SIG-004` (`DROPPED` sensor signal).

```text
┌──────────────────────────────────────────────────────────┐
│ [✕ Close]      ⚡ 5-SECOND FAIL-SAFE LOG   [OFFLINE 🛡️]  │ ◄── Active in Airplane Mode
├──────────────────────────────────────────────────────────┤
│  Body Weight (kg):  [ 86.30 ]   Steps Today: [ 10,450 ]  │ ◄── Numeric Keypad Auto-Focus
│  Quick Calories:    [   650 ]   Quick Protein: [   55 ]g │
│                                                          │
│           [  COMMIT ENTRY (<= 3 TAPS TOTAL)  ]           │
└──────────────────────────────────────────────────────────┘
```

