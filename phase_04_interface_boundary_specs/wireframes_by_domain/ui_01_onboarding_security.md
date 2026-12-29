# UI/UX Behavioral Wireframes: Identity, Keycloak & Onboarding (`DM-1`)

## 1. Domain Scope & Purpose
Defines the front-end layouts, routing guards, and interactive state behaviors for **`DM-1: Identity & Profile Domain`** (`US-IDM-001` through `US-IDM-004`).

---

## 2. Screen 1: Keycloak OIDC Gateway & HTTP 401 Lockdown Overlay
*   **Capabilities:** `L3-AUTH-001..003`, `L3-AUTH-007`, `NFR-SEC-005`, `NFR-LOC-001`
*   **Routing Rule:** Any unauthenticated launch or `HTTP 401` interceptor event purges volatile RAM and mounts this view within `< 100ms`.

```text
┌──────────────────────────────────────────────────────────┐
│ [FR | NL | EN]                                           │ ◄── Trilingual Hot-Swap
│                                                          │
│                  ⚡ RECOMPRATIO                          │
│         Athletic Body Composition Engine                 │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │  🔒 Session Expired / Sign In Required             │  │ ◄── Shown only on HTTP 401
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│        [  CONTINUE WITH RECOMPRATIO ID (OIDC)  ]         │ ◄── Launches Keycloak PKCE
│                                                          │
│        [  CREATE NEW ATHLETE ACCOUNT           ]         │ ◄── Opens Keycloak Register
│                                                          │
│  🛡️ EU-Hosted Data (GDPR Art. 9 Compliant) • Belgium     │
└──────────────────────────────────────────────────────────┘
```

### ⚙️ Behavioral Rules
*   **PKCE Browser Sheet (`US-IDM-001`):** Tapping either primary button opens an in-app secure system browser (`ASWebAuthenticationSession` / `Chrome Custom Tabs`) pointed at Keycloak's `/auth` endpoint passing `ui_locales=fr-BE|nl-BE|en-BE`.
*   **Post-Auth Routing Gate:** Upon token exchange, the client checks `USERS.onboarding_complete`:
    *   `false` → Routes immediately to **Onboarding Step 1 (`ONB-01`)** (cannot bypass to Hub).
    *   `true` → Routes directly to **Daily Hub Dashboard (`DM-2`)**.

---

## 3. Screen 2: 10-Step Diagnostic Onboarding Funnel (`ONB-04` to `ONB-07`)
*   **Capabilities:** `L3-ONB-004..008`, `L3-TDE-001..004`, `L3-SEC-002`
*   **Primary User:** Sarah Peeters (Ghent)

```text
┌──────────────────────────────────────────────────────────┐
│ [← Back]        DIAGNOSTIC SETUP (Step 6 / 10)           │
│ [██████████████████░░░░░░░░░░░░] 60%                     │
├──────────────────────────────────────────────────────────┤
│ METABOLIC TARGET & MACRO SPLIT (Mifflin-St Jeor)         │
│   Baseline TDEE: 2,180 kcal  |  Velocity: -0.5 kg/wk     │
│   Active Target: 1,680 kcal/day  [✓ Safe Floor Verified] │
│                                                          │
│   Protein (35%): [████████░░░░░░░░]  147g (588 kcal)     │
│   Carbs   (40%): [█████████░░░░░░░]  168g (672 kcal)     │
│   Fats    (25%): [██████░░░░░░░░░░]   47g (420 kcal)     │
│   Total Split:   100%  [✓ Validated]                     │
├──────────────────────────────────────────────────────────┤
│ GRANULAR TELEMETRY CONSENT (GDPR Art. 9 - L3-SEC-002)    │
│   [✓] Sync Steps & Sleep via Apple HealthKit             │
│   [✓] Sync BIA Body Composition via Renpho Cloud         │
│   [ ] Import Historical Macros from MyFitnessPal         │
├──────────────────────────────────────────────────────────┤
│           [  ENCRYPT & INITIALIZE PROFILE  ]             │ ◄── Disabled if Split != 100%
└──────────────────────────────────────────────────────────┘
```

### ⚙️ Behavioral Rules
1.  **100% Macro Lock (`L3-TDE-004`):** Moving any slider dynamically updates gram and kcal equivalents in `< 50ms`. If `Protein % + Carbs % + Fats % != 100%`, the total indicator turns red (`e.g., 105% — Adjust -5%`) and disables the bottom CTA button.
2.  **Safety Floor Exception Banner (`L3-TDE-003`):** If the user's selected velocity pushes daily calories below `1,200 kcal` (Female) or `1,500 kcal` (Male), the badge turns red (`⚠️ Below Safe Physiological Floor`) and blocks progression until velocity is moderated.
3.  **Encrypted Local Serialization (`ONB-08`):** Tapping `[ENCRYPT & INITIALIZE PROFILE]` writes unbundled consent timestamps to `GDPR_CONSENT_AUDIT`, saves encrypted local state, sets `onboarding_complete = true`, and launches the 3-card interactive UI tour (`ONB-09`).

---

## 4. Screen 3: Profile, Security & Active Device Sessions (`US-IDM-002` & `US-IDM-004`)
*   **Capabilities:** `L3-AUTH-008`, `L3-ATH-001..003`, `L3-PRF-001..003`

```text
┌──────────────────────────────────────────────────────────┐
│ [← Hub]          PROFILE & SECURITY SETTINGS             │
├──────────────────────────────────────────────────────────┤
│ DISPLAY & UNITS (L3-ATH-003 / L3-PRF-003)                │
│   Language: [FR] [NL] [●EN]   Theme: [●Dark] [Light]     │
│   Units:    [●Metric (kg/cm/ml)]   [Imperial (lbs/in)]   │
├──────────────────────────────────────────────────────────┤
│ NOTIFICATION ROUTING MATRIX (L3-PRF-002)                 │
│   [✓] Rebound Protocol & Habit Guardrail Push Alerts     │
│   [✓] Local Intermittent Fasting Countdown Alarms        │
│   [ ] Weekly Sunday Nutrition Digest Email               │
├──────────────────────────────────────────────────────────┤
│ ACTIVE KEYCLOAK DEVICE SESSIONS (L3-AUTH-008)            │
│   📱 iPhone 15 Pro (Brussels • Current)      [ ACTIVE ]  │
│   💻 iPad Air (Antwerp • 2h ago)             [ REVOKE ]  │ ◄── Calls KC /sessions DELETE
├──────────────────────────────────────────────────────────┤
│ [📏 Log Tape Measurements]   [🗑️ Delete Account (GDPR)]  │ ◄── Triggers 72h Purge
└──────────────────────────────────────────────────────────┘
```

