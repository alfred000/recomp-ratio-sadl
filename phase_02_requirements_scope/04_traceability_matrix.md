# Requirements Traceability Matrix (RTM) & Implementation Roadmap

## 1. Purpose
Maps all 11 architectural domains from `01_functional_capability_map.md` to their implementation release phase (MoSCoW), target persona, backlog file, and database/API artifacts—ensuring 100% functional coverage for engineering implementation.

---

## 2. Full-Project Domain Coverage Matrix

| Domain | Core Capabilities Covered | Release Wave | Backlog File | Current Status |
| :--- | :--- | :--- | :--- | :--- |
| **DM-1: Identity & Profile** | Onboarding funnel (`ONB-01..10`), JWT auth, 401 interceptor, GDPR consent | **Wave 1 (MVP Core)** | `epic_01_identity_onboarding.md` | 🟡 Needs full Gherkin expansion |
| **DM-2: Daily Hub Dashboard** | Earn-back calorie equation, 7d sparkline, trilingual switch, WHO color cards | **Wave 1 (MVP Core)** | `epic_02_dashboard_telemetry.md` | 🟢 Partially covered (`US-FRE-006`) |
| **DM-3: Telemetry Services** | 15m step poller, BIA parser, 45s heartbeat drop, SQLite offline sync | **Wave 1 (MVP Core)** | `epic_02_dashboard_telemetry.md` | 🟢 Covered (`US-SYS-002`, `US-FRE-006`) |
| **DM-4: Intelligence & Insights** | Rebound engine (`BR-ALG`), 21d Guardrails (`BR-GDR`), 13 BIA metrics, EMA | **Wave 2 (Core Engine)** | `epic_03_intelligence_objectives.md` | 🟢 Covered (`US-ALG-003`, `US-BIO-005`) |
| **DM-5: Objectives & Execution** | TDEE/Mifflin-St Jeor, 1200/1500 kcal safety floors, Training/Rest macro cycler | **Wave 2 (Core Engine)** | `epic_03_intelligence_objectives.md` | 🟢 Partially covered (`US-AUT-001`) |
| **DM-6: Nutrition & Food DB** | 5x5 Belgian catalog, custom foods, polymorphic nested recipes, batch math | **Wave 2 (Core Engine)** | `epic_04_nutrition_recipes.md` | 🟢 Partially covered (`US-MTX-004`) |
| **DM-7: Workout Tracking** | Custom splits, Set/Rep/RPE logger, rest timer, auto-save drafts, volume load | **Wave 1 (MVP Core)** | `epic_05_workouts_habits_analytics.md` | 🟢 Partially covered (`US-FRE-007`) |
| **DM-8: Behavioral Tracking** | Daily habit toggles, 16:8 / OMAD fasting timers, sleep window tracking | **Wave 2 (Core Engine)** | `epic_05_workouts_habits_analytics.md` | 🟡 Needs Gherkin expansion |
| **DM-9: Progress & Reporting** | Dual-axis overlays, 13-metric comparison sheet, hidden culprits, infographics | **Wave 3 (Analytics+)** | `epic_05_workouts_habits_analytics.md` | 🟢 Partially covered (`US-BIO-005`) |
| **DM-10: Gamification Engine** | Async XP event listener, level-up thresholds, streak multipliers, midnight reset | **Wave 3 (Retention)** | `epic_05_workouts_habits_analytics.md` | 🟡 Needs Gherkin expansion |
| **DM-11: Journal & Fallback** | Tick-to-Commit 1-tap log, 5s fail-safe override, mood/energy sliders, auto-draft | **Wave 1 (MVP Core)** | `epic_04_nutrition_recipes.md` | 🟢 Covered (`US-SYS-002`, `US-MTX-004`) |

