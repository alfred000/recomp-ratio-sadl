# ⚡ RecompRatio — Athletic Body Composition Engine
### End-to-End Business Analysis & System Architecture Portfolio (Belgian Market Edition)

![Methodology](https://shields.io)
![Architecture](https://shields.io)
![Localization](https://shields.io)
![Compliance](https://shields.io)
![Diagrams](https://shields.io)

---

## 🎯 Executive Summary
**RecompRatio** is a high-energy, data-driven **Athletic Body Composition Engine** designed for hardcore athletes and competitive gym-goers in **Brussels, Wallonia, and Flanders** who want to strip body fat and preserve lean muscle power simultaneously within a strict timeline.

Instead of functioning as a passive digital calorie ledger like mainstream trackers, RecompRatio inverts the workflow—ingesting asynchronous telemetry streams (Renpho BIA smart scales, Apple HealthKit, Health Connect) and processing them through predictive behavioral algorithms to automate daily nutrition, training splits, and 72-hour tactical course corrections.

> **Portfolio Objective:** This repository demonstrates end-to-end **Junior Business / Functional Analyst** competencies—bridging commercial strategy, mathematical business rules, Domain-Driven Design (DDD), Gherkin BDD user stories, GDPR compliance, BPMN process modeling, relational database design (ERD), and REST/JSON API contracts.

---

## 🏗️ High-Level System Architecture

```text
[ EXTERNAL TELEMETRY ]          [ RECOMPRATIO CORE ENGINE ]            [ AUTOMATED EXECUTION ]
• Renpho BIA Smart Scales  ───► • DM-3: Telemetry & Signal Filter ───► • DM-2: Daily Hub Dashboard
• Apple Health / Wearables ───► • DM-4: Rebound & Guardrail Logic ───► • DM-5/6: 5x5 Belgian Food Matrix
• Offline SQLite Fail-Safe ───► • DM-10: Async Gamification XP    ───► • DM-7/11: Splits & Tick-to-Commit
```

### Core Architectural Innovations
1. **The Inverse Data Model & Centralized Daily Hub (`DM-2` & `DM-3`):** Aggregates multi-source biometrics, step counts, and macro balances onto a single low-latency screen (`< 800ms`), eliminating app fatigue.
2. **The 5x5 Curated Food Matrix & "Tick-to-Commit" (`DM-6` & `DM-11`):** Replaces chaotic crowdsourced food searches with 5 macro-matched meal profiles per slot built from verified Belgian supermarket staples (**Colruyt, Delhaize, Carrefour, Aldi**).
3. **Closed-Loop Training & Recovery Macro Cycling (`DM-5` & `DM-7`):** Automatically scales carbohydrate budgets (`+1.5x`) on heavy lifting days and shifts to high-satiety recovery profiles on rest days.
4. **The Weekend Shield & 72-Hour Rebound Protocol (`DM-4`):** Isolates transient water retention (`AMBER`) from true weekend caloric/NEAT deviations (`RED`), locking the UI on Monday morning until the athlete selects one of three muscle-preserving recovery levers (**Engine Burn**, **Time Shift 16:8**, or **Hybrid Split**).
5. **21-Day Pattern-Learning Habit Guardrails (`DM-4` & `DM-8`):** Predicts structural failure windows (e.g., Friday afternoon NEAT drops) at `>= 66%` confidence and intervenes *before* timeline drift occurs.
6. **Bulletproof Offline Fallback (`DM-3` & `DM-11`):** Detects hardware signal dropouts (`> 45s`) and deploys a 5-second, `<= 3-tap` manual override card backed by idempotent local SQLite caching.

---

## 🗺️ Repository Navigation (System Analysis & Design Lifecycle)

This portfolio is structured chronologically across four standard engineering phases:

### 📁 Phase 1: Initiation, Strategy & Algorithmic Logic
*Defines the commercial problem, Belgian Freemium monetization model, target user archetypes, and mathematical state rules.*
*   📄 **[01_business_case.md](./phase_01_initiation_strategy/01_business_case.md)** — Executive summary, core problem statement, 4 market failures, 6 product pillars, and Free vs. Premium tier strategy.
*   👥 **[02_stakeholders_personas.md](./phase_01_initiation_strategy/02_stakeholders_personas.md)** — Internal/external stakeholder matrix and **7 detailed Belgian athlete personas** across Brussels, Wallonia, and Flanders (spanning Free and Premium tiers).
*   🧮 **[03_rebound_algorithm_rules.md](./phase_01_initiation_strategy/03_rebound_algorithm_rules.md)** — Mathematical formulas separating fluid weight noise from caloric/NEAT debt and balancing 72-hour recovery options.
*   🧠 **[04_habit_guardrails_rules.md](./phase_01_initiation_strategy/04_habit_guardrails_rules.md)** — Rolling 21-day behavioral pattern recognition math (`>= 66%` confidence threshold) and proactive intervention limits.
*   🔄 **[05_engine_state_machine.md](./phase_01_initiation_strategy/05_engine_state_machine.md)** — Formal backend state transition matrix (`ST-01: NOMINAL`, `ST-02: TRANSIENT_NOISE`, `ST-03: DEVIATION_UNRESOLVED`, `ST-04: REBOUND_EXECUTION`).

### 📁 Phase 2: Requirements Architecture & Scope Modeling
*Translates business strategy into a modular 11-domain software inventory, behavior-driven user stories, and European regulatory constraints.*
*   🏛️ **[01_functional_capability_map.md](./phase_02_requirements_scope/01_functional_capability_map.md)** — L1-to-L3 functional decomposition across **11 isolated domains** (`DM-1` Identity through `DM-11` Journal).
*   ✅ **[02_user_stories_backlog.md](./phase_02_requirements_scope/02_user_stories_backlog.md)** — **7 multi-scenario Agile User Stories** written in strict **Gherkin (`Given-When-Then`)** format covering both Free and Premium workflows.
*   🛡️ **[03_non_functional_reqs.md](./phase_02_requirements_scope/03_non_functional_reqs.md)** — **GDPR Article 9** biometric encryption & EU residency rules, **trilingual (`fr-BE` / `nl-BE` / `en-BE`)** hot-swapping SLAs, and offline resilience metrics.

### 📁 Phase 3: Process & Structural Design
*Validates end-to-end data flows through numerical simulation, visual process diagrams, and normalized relational database modeling.*
*   📊 **[01_7day_user_journey_matrix.md](./phase_03_process_structural_design/01_7day_user_journey_matrix.md)** — Chronological 7-day data simulation for Thomas De Smet validating daily macros, Friday Habit Guardrails, and the Monday `850 kcal` Rebound trigger.
*   🔀 **[02_rebound_bpmn_flow.md](./phase_03_process_structural_design/02_rebound_bpmn_flow.md)** — Native **Mermaid.js UML Sequence Diagram** (Monday Rebound orchestration) and **BPMN 2.0 Flowchart** (45s sensor dropout & offline SQLite reconciliation).
*   🗄️ **[03_core_domain_erd.md](./phase_03_process_structural_design/03_core_domain_erd.md)** — Native **Mermaid.js Entity-Relationship Diagram (ERD)** detailing 12 normalized tables, PK/FK constraints, polymorphic recipe nesting, and idempotency keys.

### 📁 Phase 4: Interface & System Boundary Specification
*Specifies front-end behavioral wireframes and standardized REST/JSON API integration contracts.*
*   📱 **[01_rebound_ui_wireframes.md](./phase_04_interface_boundary_specs/01_rebound_ui_wireframes.md)** — Low-fidelity ASCII wireframes and state behavior rules for the Daily Hub Dashboard, Rebound Lockdown Modal, and 5-Second Fail-Safe Card.
*   🔌 **[02_api_data_payload_contracts.md](./phase_04_interface_boundary_specs/02_api_data_payload_contracts.md)** — RESTful JSON request/response payloads for biometric ingestion, Rebound state mutations, and standardized HTTP `401`/`422`/`423` governance contracts.

---

## 🛠️ Business Analysis Toolkit Demonstrated
*   **Requirements Engineering:** Business Case Formulation, Persona Mapping, Functional Decomposition (L1–L3), Agile Epics & User Stories (Gherkin BDD), NFR Specification.
*   **Process & Data Modeling:** BPMN 2.0 Exception Flows, UML Sequence Diagrams, State Machine Transition Matrices, Relational ERD Modeling, Idempotency & Data Governance.
*   **Technical & Regulatory Fluency:** REST API JSON Contracts, Offline-First Caching Architecture, GDPR Article 9 Health Data Compliance, Belgian Trilingual Localization (`fr-BE`, `nl-BE`, `en-BE`).

---

*Built as a comprehensive Business Analysis & System Architecture showcase targeting Junior Business Analyst / Functional Analyst roles in Belgium.*
