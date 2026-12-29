# Dynamic Process Modeling: BPMN & Sequence Flows

## 1. Document Purpose
This document visualizes end-to-end orchestration across RecompRatio's 11 domains and external **Keycloak IAM** boundary:
1. **Keycloak OIDC Authentication & Silent JWT Refresh Flow** (`DM-1` / `US-IDM-001..002`)
2. **Monday Morning Telemetry Ingestion & Rebound Protocol Flow** (`DM-3` $\rightarrow$ `DM-4` $\rightarrow$ `DM-2` $\rightarrow$ `DM-5` $\rightarrow$ `DM-10`)
3. **Wearable Signal Dropout & Offline Fallback Process** (`DM-3` $\rightarrow$ `DM-11` $\rightarrow$ `DM-2`)

---

## 2. Sequence Diagram: Keycloak OIDC Login & Silent Token Refresh (`DM-1`)

```mermaid
sequenceDiagram
    autonumber
    actor Athlete as Athlete (FR/NL/EN)
    participant App as RecompRatio Mobile Client
    participant KC as Keycloak IAM (EU-West)
    participant API as RecompRatio Core Backend (DM-1)

    Athlete->>App: Taps "Sign In / Register"
    App->>KC: Redirects via OAuth 2.0 Authorization Code + PKCE (locale=fr-BE)
    KC-->>Athlete: Renders Localized Login / Registration Gateway
    Athlete->>KC: Submits Credentials & Verifies Email
    KC-->>App: Returns Authorization Code
    App->>KC: Exchanges Code + PKCE Verifier for Tokens
    KC-->>App: Issues JWT Access Token (15m TTL) + Rotating Refresh Token
    App->>API: GET /users/me (Bearer JWT)
    API->>API: Validates JWT Signature & Extracts keycloak_sub UUID
    alt First Login (New keycloak_sub)
        API-->>App: Provisioned User (onboarding_complete = false) -> Route to ONB-01
    else Existing User
        API-->>App: Returns Profile & Engine State -> Hydrate DM-2 Hub
    end

    Note over App, KC: Silent Refresh Loop (< 5m before JWT expiry)
    App->>KC: POST /protocol/openid-connect/token (grant_type=refresh_token)
    alt Refresh Valid
        KC-->>App: New JWT Access Token + Rotated Refresh Token
    else Refresh Expired / Revoked Remotely (US-IDM-002)
        KC-->>App: HTTP 401 Unauthorized
        App->>App: Purge Volatile Memory & Lock UI (< 100ms) -> Login Screen
    end
```

---

## 3. Sequence Diagram: Monday Morning Rebound Protocol Execution (`DM-3` $\rightarrow$ `DM-10`)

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
    Athlete->>DM3: Steps on Renpho Smart Scale (87.0 kg, 482.5 Ω)
    DM3->>DM3: Parse BIA Payload & Filter Sensor Noise (L3-SIG-001/003)
    DM3->>DM4: Push Normalized Biometric Payload (13 BIA Metrics Computed)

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
    DM4-->>DM10: Emit Asynchronous Event: REBOUND_PROTOCOL_ACCEPTED (+50 XP * Streak)
```

---

## 4. BPMN Process Flow: Telemetry Heartbeat & Universal Manual Fallback

```mermaid
flowchart TD
    Start([Start: 15-Min Background Sync Cycle]) --> Poll[DM-3: Poll Apple Health / Renpho Cloud API]
    Poll --> CheckConn{Heartbeat Response <br/> within 45s?}

    CheckConn -- Yes (Healthy) --> NoiseFilter[L3-SIG-003: Apply Rolling Median Noise Filter]
    NoiseFilter --> NetCheck{Device Online?}
    NetCheck -- Yes --> CloudWrite[(Write to EU Cloud DB)]
    CloudWrite --> DashUpdate[DM-2: Hydrate Daily Hub Dashboard < 800ms]
    DashUpdate --> EndHappy([End: Sync Complete])

    CheckConn -- No (Timeout > 45s) --> MarkDrop[L3-SIG-002: Flag Connection Status = DROPPED]
    MarkDrop --> TriggerFB[L3-SIG-004: Invoke Core Fallback Engine Trigger]
    TriggerFB --> PushAlert[Dispatch Local Push: 'Sync Interrupted - Manual Card Ready']
    PushAlert --> OpenJournal[DM-11: Render 5-Second Fail-Safe Manual Entry Card]
    OpenJournal --> UserInput[/Athlete Enters Weight, Steps, Macros <= 3 Taps/]
    UserInput --> OfflineCheck{Device Online?}

    OfflineCheck -- No (Airplane Mode / Basement Gym) --> LocalCache[(L3-MAN-002: Write to Encrypted Local SQLite Cache)]
    LocalCache --> BadgeOffline[DM-2: Display 'Offline Guard Active' Tag]
    BadgeOffline --> WaitNet([Background Listener Awaits Network Restoration])
    WaitNet --> BatchSync[L3-SIG-005: Batch Reconcile & Deduplicate to Cloud DB]
    BatchSync --> DashUpdate

    OfflineCheck -- Yes --> CloudWrite
```

