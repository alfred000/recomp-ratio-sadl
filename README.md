# ⚡ RecompRatio — Athletic Body Composition Engine
### End-to-End Business Analysis & Domain-Driven System Architecture (Belgian Market Edition)

![Methodology](https://shields.io)
![Architecture](https://shields.io)
![IAM](https://shields.io)
![Localization](https://shields.io)
![Compliance](https://shields.io)
![Modeling](https://shields.io)

---

## 🎯 Executive Summary
**RecompRatio** is a high-energy, data-driven **Athletic Body Composition Engine** designed for hardcore athletes and competitive gym-goers across **Brussels, Wallonia, and Flanders** who want to strip body fat and preserve lean muscle power simultaneously within a strict, user-defined timeline.

Instead of functioning as a passive digital calorie ledger like mainstream trackers, RecompRatio inverts the workflow—ingesting asynchronous telemetry streams (Renpho BIA smart scales, Apple HealthKit, Health Connect, wearables) and processing them through predictive behavioral algorithms to automate daily nutrition, training splits, and 72-hour tactical course corrections.

> **Portfolio & Engineering Design:** This repository is structured in a **Two-Tier Architecture**:
> 1. **Executive Hero Slices** at the root of each phase folder for rapid 5-minute review by Belgian Business Analyst / Functional Analyst recruiters.
> 2. **Bounded-Context Implementation Modules (`*_by_domain/`)** delivering **100% end-to-end engineering traceability** across all **11 architectural domains** (Backlog -> ERD -> UI Wireframes -> REST/OIDC API Contracts).

---

## 🏗️ High-Level System Architecture

    [ EXTERNAL BOUNDARIES ]         [ RECOMPRATIO CORE ENGINE ]            [ AUTOMATED EXECUTION ]
    • Keycloak IAM (OIDC/PKCE) ───► • DM-1: Identity & GDPR Audit     ───► • DM-2: Daily Hub Dashboard
    • Renpho BIA Smart Scales  ───► • DM-3: Telemetry & Signal Filter ───► • DM-5/6: 5x5 Belgian Food Matrix
    • Apple Health / Wearables ───► • DM-4: Rebound & Guardrail Logic ───► • DM-7/8: Splits & Fasting Timers
    • Offline SQLite Fail-Safe ───► • DM-10: Async Gamification XP    ───► • DM-9/11: 13-BIA & Tick-to-Commit

### Core Architectural Innovations
1. **The Inverse Data Model & Centralized Daily Hub (`DM-2` & `DM-3`):** Aggregates multi-source biometrics, step counts, fasting countdowns, and live `"Earn Back"` calorie balances onto a single low-latency screen (`< 800ms`), eliminating app fatigue.
2. **The 5x5 Curated Food Matrix & "Tick-to-Commit" (`DM-6` & `DM-11`):** Replaces chaotic crowdsourced food searches with 5 macro-matched meal profiles per slot built from verified Belgian supermarket staples (**Colruyt, Delhaize, Carrefour, Intermarché, Aldi**) alongside polymorphic multi-level recipes and cooked-batch weight math.
3. **Closed-Loop Training & Recovery Macro Cycling (`DM-5` & `DM-7`):** Automatically scales carbohydrate budgets (`+1.5x`) on heavy lifting days and shifts to high-satiety recovery profiles on rest days.
4. **The Weekend Shield & 72-Hour Rebound Protocol (`DM-4`):** Isolates transient water retention (`AMBER`) from true weekend caloric/NEAT deviations (`RED`), locking the UI on Monday morning (`HTTP 423`) until the athlete selects one of three muscle-preserving recovery levers (**Engine Burn**, **Time Shift 16:8**, or **Hybrid Split**).
5. **21-Day Pattern-Learning Habit Guardrails (`DM-4` & `DM-8`):** Predicts structural failure windows (e.g., Friday afternoon NEAT drops) at `>= 66%` confidence and intervenes *before* timeline drift occurs.
6. **Bulletproof Offline Fallback & Sovereign IAM (`DM-1`, `DM-3` & `DM-11`):** Delegates authentication to self-hosted **Keycloak IAM** in EU data centers (`GDPR Art. 9`), detects hardware signal dropouts (`> 45s`), and deploys a 5-second, `<= 3-tap` manual override card backed by idempotent local SQLite caching.

---

## 🗺️ Repository Navigation (System Analysis & Design Lifecycle)

### 📁 Phase 1: Initiation, Strategy & Algorithmic Logic
*Defines the commercial problem, Belgian Freemium monetization model, target user archetypes, and mathematical state rules.*
* 📄 **[01_business_case.md](./phase_01_initiation_strategy/01_business_case.md)** — Executive summary, core problem statement, 4 market failures, 6 product pillars, and Free vs. Premium tier strategy.
* 👥 **[02_stakeholders_personas.md](./phase_01_initiation_strategy/02_stakeholders_personas.md)** — Internal/external stakeholder matrix and **7 detailed Belgian athlete personas** across Brussels, Wallonia, and Flanders (spanning Free and Premium tiers).
* 🧮 **[03_rebound_algorithm_rules.md](./phase_01_initiation_strategy/03_rebound_algorithm_rules.md)** — Mathematical formulas separating fluid weight noise from caloric/NEAT debt and balancing 72-hour recovery options.
* 🧠 **[04_habit_guardrails_rules.md](./phase_01_initiation_strategy/04_habit_guardrails_rules.md)** — Rolling 21-day behavioral pattern recognition math (`>= 66%` confidence threshold) and proactive intervention limits.
* 🔄 **[05_engine_state_machine.md](./phase_01_initiation_strategy/05_engine_state_machine.md)** — Formal backend state transition matrix (`ST-01: NOMINAL`, `ST-02: TRANSIENT_NOISE`, `ST-03: DEVIATION_UNRESOLVED`, `ST-04: REBOUND_EXECUTION`).

---

### 📁 Phase 2: Requirements Architecture & Scope Modeling
*Translates business strategy into an 11-domain software inventory, behavior-driven user stories (Gherkin BDD), regulatory NFRs, and full domain backlogs.*
* 🏛️ **[01_functional_capability_map.md](./phase_02_requirements_scope/01_functional_capability_map.md)** — L1-to-L3 functional decomposition across **11 isolated domains** (`DM-1` Identity through `DM-11` Journal).
* ✅ **[02_user_stories_backlog.md](./phase_02_requirements_scope/02_user_stories_backlog.md)** — *Executive Hero Slice:* **7 multi-scenario Agile User Stories** in Gherkin (`Given-When-Then`) format covering flagship Free and Premium workflows.
* 🛡️ **[03_non_functional_reqs.md](./phase_02_requirements_scope/03_non_functional_reqs.md)** — **GDPR Article 9** biometric encryption & EU residency rules, **trilingual (`fr-BE` / `nl-BE` / `en-BE`)** hot-swapping SLAs, and offline resilience metrics.
* 📊 **[04_traceability_matrix.md](./phase_02_requirements_scope/04_traceability_matrix.md)** — Master Requirements Traceability Matrix (RTM) mapping all 11 domains across Wave 1–3 implementation releases.
* 📂 **Bounded-Context Domain Backlogs (`backlog_by_domain/` — 19 Full-Coverage User Stories):**
  * **[epic_01_identity_onboarding.md](./phase_02_requirements_scope/backlog_by_domain/epic_01_identity_onboarding.md)** — `DM-1`: Keycloak OIDC/PKCE auth, silent JWT refresh, HTTP 401 lockdown, GDPR audit, & 10-step onboarding funnel.
  * **[epic_02_dashboard_telemetry.md](./phase_02_requirements_scope/backlog_by_domain/epic_02_dashboard_telemetry.md)** — `DM-2` & `DM-3`: Reactive `"Earn Back"` math, WHO color cards, 15m step poller, BIA noise filter, & offline batch reconciliation.
  * **[epic_03_intelligence_objectives.md](./phase_02_requirements_scope/backlog_by_domain/epic_03_intelligence_objectives.md)** — `DM-4` & `DM-5`: Physiological calorie floors, 2-free-meals allocator, 13 BIA metrics, trajectory sliders, & Maintenance Mode transition.
  * **[epic_04_nutrition_recipes.md](./phase_02_requirements_scope/backlog_by_domain/epic_04_nutrition_recipes.md)** — `DM-6` & `DM-11`: Polymorphic nested recipes (depth `<= 3`), cooked-batch weight math, recipe unpacking, & 1,000ms auto-saved journal notes.
  * **[epic_05_workouts_habits_analytics.md](./phase_02_requirements_scope/backlog_by_domain/epic_05_workouts_habits_analytics.md)** — `DM-7` to `DM-10`: Crash-safe set drafts, muscle fatigue ratios, 16:8/OMAD fasting timers, `"Hidden Culprit"` digests, & async Gamification XP.

---

### 📁 Phase 3: Process & Structural Design
*Validates end-to-end data flows through numerical simulation, visual BPMN/UML diagrams, and normalized PostgreSQL relational schemas.*
* 📈 **[01_7day_user_journey_matrix.md](./phase_03_process_structural_design/01_7day_user_journey_matrix.md)** — Chronological 7-day data simulation for Thomas De Smet validating daily macros, Friday Habit Guardrails, and the Monday `850 kcal` Rebound trigger.
* 🔀 **[02_rebound_bpmn_flow.md](./phase_03_process_structural_design/02_rebound_bpmn_flow.md)** — Native **Mermaid.js UML Sequence Diagrams** (Keycloak OIDC PKCE & Monday Rebound orchestration) and **BPMN 2.0 Flowchart** (45s sensor dropout & offline SQLite reconciliation).
* 🗄️ **[03_core_domain_erd.md](./phase_03_process_structural_design/03_core_domain_erd.md)** — *Master Overview ERD:* High-level relational architecture connecting core entities across domains.
* 📂 **Bounded-Context Database Schemas (`erd_by_domain/` — Normalized PostgreSQL ERDs):**
  * **[erd_01_identity_profile.md](./phase_03_process_structural_design/erd_by_domain/erd_01_identity_profile.md)** — `DM-1`: `USERS` (`keycloak_sub`), `BIOLOGICAL_PROFILES`, `USER_PREFERENCES`, `EXTERNAL_INTEGRATIONS`, & `GDPR_CONSENT_AUDIT`.
  * **[erd_02_telemetry_biometrics.md](./phase_03_process_structural_design/erd_by_domain/erd_02_telemetry_biometrics.md)** — `DM-2` & `DM-3`: `TELEMETRY_BIOMETRICS` (13 BIA metrics), `ACTIVITY_STREAMS`, `SLEEP_WAVEFORMS`, & `TELEMETRY_HEARTBEAT_LOGS`.
  * **[erd_03_intelligence_objectives.md](./phase_03_process_structural_design/erd_by_domain/erd_03_intelligence_objectives.md)** — `DM-4` & `DM-5`: `GOAL_ROADMAPS`, `DAILY_EXECUTION_PLANS`, `REBOUND_PROTOCOLS`, `HABIT_GUARDRAIL_PATTERNS`, & `COACHING_INSIGHTS`.
  * **[erd_04_nutrition_journal.md](./phase_03_process_structural_design/erd_by_domain/erd_04_nutrition_journal.md)** — `DM-6` & `DM-11`: Trilingual `FOOD_CATALOG`, polymorphic `RECIPE_INGREDIENTS`, `MATRIX_MEAL_SLOTS`, & immutable `JOURNAL_LOGS`.
  * **[erd_05_workouts_habits_gamify.md](./phase_03_process_structural_design/erd_by_domain/erd_05_workouts_habits_gamify.md)** — `DM-7` to `DM-10`: `WORKOUT_SESSIONS`, `WORKOUT_SETS`, `FASTING_WINDOWS`, `HABIT_STREAKS`, `WEEKLY_DIGEST_REPORTS`, & `GAMIFICATION_LEDGER`.

---

### 📁 Phase 4: Interface & System Boundary Specification
*Specifies front-end behavioral wireframes and standardized REST/JSON API integration contracts.*
* 📱 **[01_rebound_ui_wireframes.md](./phase_04_interface_boundary_specs/01_rebound_ui_wireframes.md)** — *Flagship Screen States:* Wireframes for the Daily Hub Dashboard, Rebound Lockdown Modal, and 5-Second Fail-Safe Card.
* 🔌 **[02_api_data_payload_contracts.md](./phase_04_interface_boundary_specs/02_api_data_payload_contracts.md)** — *Core Integration Overview:* Primary biometric webhook, Rebound state mutation, and HTTP `401`/`422`/`423` governance contracts.
* 📂 **Bounded-Context UI Wireframes (`wireframes_by_domain/`):**
  * **[ui_01_onboarding_security.md](./phase_04_interface_boundary_specs/wireframes_by_domain/ui_01_onboarding_security.md)** — Keycloak OIDC gateway, 401 lock overlay, 10-step diagnostic setup, & device session revocation.
  * **[ui_02_daily_hub_dashboard.md](./phase_04_interface_boundary_specs/wireframes_by_domain/ui_02_daily_hub_dashboard.md)** — `"Earn Back"` gauge, WHO color-coded sparkline card, live fasting clock, & Free/Pro visual gating.
  * **[ui_03_rebound_coach_forecaster.md](./phase_04_interface_boundary_specs/wireframes_by_domain/ui_03_rebound_coach_forecaster.md)** — Monday Morning Rebound modal (`ST-03`) & interactive what-if trajectory forecaster sliders.
  * **[ui_04_matrix_recipes_journal.md](./phase_04_interface_boundary_specs/wireframes_by_domain/ui_04_matrix_recipes_journal.md)** — 5x5 Matrix `"Tick-to-Commit"` checklist, polymorphic cooked-batch recipe builder, & 5s offline card.
  * **[ui_05_workouts_fasting_analytics.md](./phase_04_interface_boundary_specs/wireframes_by_domain/ui_05_workouts_fasting_analytics.md)** — Set/RPE logger with auto-rest timer, 13-parameter BIA sheet, `"Hidden Culprit"` digest, & XP overlay.
* 📂 **Bounded-Context API Contracts (`api_by_domain/`):**
  * **[api_01_identity_onboarding.md](./phase_04_interface_boundary_specs/api_by_domain/api_01_identity_onboarding.md)** — Post-Keycloak user bootstrap, 10-step TDEE initialization, remote session revocation, & 72h GDPR erasure.
  * **[api_02_dashboard_telemetry.md](./phase_04_interface_boundary_specs/api_by_domain/api_02_dashboard_telemetry.md)** — `< 800ms` daily hub aggregation payload, idempotent offline batch sync, & Athlete Mode switches.
  * **[api_03_intelligence_objectives.md](./phase_04_interface_boundary_specs/api_by_domain/api_03_intelligence_objectives.md)** — Rebound lever commit mutation, `< 150ms` trajectory simulator, baseline re-anchor, & Maintenance transition.
  * **[api_04_nutrition_journal.md](./phase_04_interface_boundary_specs/api_by_domain/api_04_nutrition_journal.md)** — 1-tap Tick-to-Commit endpoint, polymorphic cooked-batch recipe builder, recipe unpacking, & day completion.
  * **[api_05_workouts_habits_gamify.md](./phase_04_interface_boundary_specs/api_by_domain/api_05_workouts_habits_gamify.md)** — Crash-safe set autosave, workout completion MET/XP emitter, fasting/habit controllers, & weekly digest export.

---

## 🛠️ Business Analysis & System Architecture Toolkit Demonstrated
* **Requirements Engineering:** Business Case Formulation, Persona Mapping, Functional Decomposition (L1–L3), Agile Epics & User Stories (Gherkin BDD), NFR Specification, Requirements Traceability Matrix (RTM).
* **Process & Data Modeling:** BPMN 2.0 Exception Flows, UML Sequence Diagrams, State Machine Transition Matrices, Bounded-Context Relational ERD Modeling, Idempotency & Data Governance.
* **Technical & Regulatory Fluency:** Keycloak OIDC/PKCE IAM Architecture, REST API JSON Contracts, Offline-First Caching, GDPR Article 9 Health Data Sovereignty, Belgian Trilingual Localization (`fr-BE`, `nl-BE`, `en-BE`).

---

*Built as a comprehensive Business Analysis & System Architecture showcase targeting Junior Business Analyst / Functional Analyst roles in Belgium—and engineered as a complete blueprint for full-stack implementation.*

