# Dynamic Process Modeling: BPMN & Sequence Flows

## 1. Document Purpose
This document visualizes the end-to-end orchestration across RecompRatio's 11 domains for our two most critical operational workflows:
1. **Monday Morning Telemetry Ingestion & Rebound Protocol Flow** (Cross-Domain Sequence Diagram)
2. **Wearable Signal Dropout & Offline Fallback Process** (BPMN Decision Flow)

*Note: All diagrams are written in native Mermaid.js syntax for automatic visual rendering on GitHub.*

---

## 2. Sequence Diagram: Monday Morning Rebound Protocol Execution
**Actors & Domains:** User (`Thomas De Smet`), `DM-3 (Telemetry Background Services)`, `DM-4 (Intelligence & Insights)`, `DM-2 (Daily Hub Dashboard)`, `DM-5 (Objectives & Execution)`, and `DM-10 (Gamification Engine)`.

```mermaid
sequenceDiagram
    autonumber
    actor Athlete as Thomas (Athlete)
    participant DM3 as DM-3: Telemetry Service
    participant DM4 as DM-4: Intelligence Engine
    participant DM2 as DM-2: Daily Hub UI
    participant DM5 as DM-5: Objectives & Plans
    participant DM10 as DM-10: Gamification Engine

    Note over Athlete, DM3: Monday 07:15 CET Weigh-In
    Athlete->>DM3: Steps on Renpho Smart Scale (87.0 kg)
    DM3->>DM3: Parse BIA Payload & Filter Sensor Noise (L3-SIG-001/003)
    DM3->>DM4: Push Normalized Biometric Payload (Weight, BF%, Muscle Mass)

    Note over DM4: Rule Evaluation (BR-ALG-001 to 003)
    DM4->>DM4: Compare W_current (87.0 kg) vs W_7day_avg (86.07 kg)
    alt Spike <= 1.0% (Normal Noise)
        DM4->>DM2: Set State ST-01: NOMINAL (Green)
    else Spike > 1.0% AND Macros/NEAT Compliant
        DM4->>DM2: Set State ST-02: TRANSIENT_NOISE (Amber Hydration Banner)
    else Spike > 1.0% AND Surplus/NEAT Drop Verified
        DM4->>DM4: Calculate Calorie_Debt = 850 kcal (L3-RBD-002)
        DM4->>DM2: Force State ST-03: DEVIATION_UNRESOLVED (RED UI Lock)
    end

    Athlete->>DM2: Opens RecompRatio App
    DM2-->>Athlete: Renders Non-Dismissible Rebound Selector Modal (Options A, B, C)
    Athlete->>DM2: Selects Option C (Hybrid Split) & Confirms
    DM2->>DM4: Commit Recovery Lever Selection
    DM4->>DM5: Cascade 72h Adjustment (-140 kcal/day + 15m LISS Cardio)
    DM4->>DM2: Transition State to ST-04: REBOUND_EXECUTION (72h Countdown)
    DM4-->>DM10: Emit Asynchronous Event: REBOUND_PROTOCOL_ACCEPTED (+50 XP)
```

---

## 3. BPMN Process Flow: Telemetry Heartbeat & Universal Manual Fallback
**Domains Involved:** `DM-3 (Telemetry Background Services)`, `DM-11 (Journal Domain)`, `DM-2 (Daily Hub Dashboard)`.
**Business Purpose:** Ensures zero data loss when Bluetooth/API streams drop out or the athlete trains in an offline basement gym (`NFR-PRF-002`).

```mermaid
flowchart TD
    Start([Start: 15-Min Background Sync Cycle]) --> Poll[DM-3: Poll Apple Health / Renpho Cloud API]
    Poll --> CheckConn{Heartbeat Response <br/> within 45s?}

    %% Happy Path
    CheckConn -- Yes (Healthy) --> NoiseFilter[L3-SIG-003: Apply Rolling Median Noise Filter]
    NoiseFilter --> NetCheck{Device Online?}
    NetCheck -- Yes --> CloudWrite[(Write to EU Cloud DB)]
    CloudWrite --> DashUpdate[DM-2: Hydrate Daily Hub Dashboard < 800ms]
    DashUpdate --> EndHappy([End: Sync Complete])

    %% Exception / Fallback Path
    CheckConn -- No (Timeout > 45s) --> MarkDrop[L3-SIG-002: Flag Connection Status = DROPPED]
    MarkDrop --> TriggerFB[L3-SIG-004: Invoke Core Fallback Engine Trigger]
    TriggerFB --> PushAlert[Dispatch Local Push: 'Sync Interrupted - Manual Card Ready']
    PushAlert --> OpenJournal[DM-11: Render 5-Second Fail-Safe Manual Entry Card]
    OpenJournal --> UserInput[/Athlete Enters Weight, Steps, Macros <= 3 Taps/]
    UserInput --> OfflineCheck{Device Online?}

    %% Offline Local Cache Loop
    OfflineCheck -- No (Airplane Mode / Basement Gym) --> LocalCache[(L3-MAN-002: Write to Encrypted Local SQLite Cache)]
    LocalCache --> BadgeOffline[DM-2: Display 'Offline Guard Active' Tag]
    BadgeOffline --> WaitNet([Background Listener Awaits Network Restoration])
    WaitNet --> BatchSync[L3-SIG-005: Batch Reconcile & Deduplicate to Cloud DB]
    BatchSync --> DashUpdate

    OfflineCheck -- Yes --> CloudWrite
```

---

## 4. Process Governance & Exception Rules
1. **Idempotency Guarantee (`L3-SIG-005`):** Every manual fallback record and background telemetry payload carries a composite unique key (`user_id + metric_type + timestamp_bucket`) so offline batch reconciliation never creates duplicate scale or step entries.
2. **State Lock Integrity (`ST-03`):** While in `ST-03: DEVIATION_UNRESOLVED`, API write endpoints for `DM-11: Journal Domain` return `HTTP 423 Locked` until a valid Rebound Protocol choice (`A`, `B`, or `C`) is committed.


