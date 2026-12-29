# Epic 01 Backlog: Identity, Keycloak IAM Integration & Onboarding Funnel (`DM-1`)

## 1. Architectural Context & Build-vs-Buy Decision
To accelerate implementation and guarantee strict **GDPR Article 9 biometric data sovereignty** (`NFR-SEC-004`), RecompRatio delegates authentication and session lifecycle management to a self-hosted **Keycloak IAM** instance (OIDC / OAuth 2.0 + PKCE flow) deployed in an EU region, while retaining biological profiling, GDPR consent auditing, and the 10-step onboarding funnel inside RecompRatio's core backend.

*   **Domain Covered:** `DM-1: Identity & Profile Domain`
*   **Capabilities Mapped:** `L3-AUTH-001..008` (Keycloak OIDC), `L3-SEC-001..002` (GDPR & Wearable OAuth), `L3-ONB-001..010` (Onboarding Funnel), `L3-ATH-001..003` (Biometrics & Locale).
*   **Release Wave:** Wave 1 (MVP Core Foundation)

---

## 2. User Stories & Gherkin Acceptance Criteria

### 📋 US-IDM-001: Keycloak OIDC Registration, Email Verification & Account Provisioning
*   **Capabilities:** `L3-AUTH-001`, `L3-AUTH-002`, `L3-AUTH-003`
*   **Persona:** Mehdi Benali (Charleroi — Free Tier Entry)

**As a** new Belgian athlete signing up for RecompRatio,  
**I want** to register and authenticate securely via Keycloak's OIDC flow with trilingual support (`FR`/`NL`/`EN`),  
**So that** my credentials are protected by enterprise-grade security and my RecompRatio biological profile is automatically provisioned upon first login.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Successful OIDC Registration & Local Profile Provisioning**
    *   **Given** that Mehdi taps "Create Account" on the RecompRatio landing screen;
    *   **When** the mobile app opens the secure Keycloak OIDC Authorization Code + PKCE flow (rendered in his device locale `fr-BE`);
    *   **And** Mehdi submits a valid email, a password meeting complexity rules (`>= 10 chars`, 1 uppercase, 1 number, 1 symbol), and clicks the cryptographic email verification link dispatched by Keycloak;
    *   **Then** Keycloak issues a short-lived `JWT Access Token` (`15-min` TTL) and a rotating `Refresh Token`;
    *   **And** RecompRatio's backend validates the JWT `sub` claim, creates a linked row in `USERS` with `onboarding_complete = false` and `subscription_tier = FREE`, and routes Mehdi directly to Step 1 of the Onboarding Funnel (`ONB-01`).

---

### 📋 US-IDM-002: Silent JWT Refresh, HTTP 401 Lockdown & Remote Session Revocation
*   **Capabilities:** `L3-AUTH-004`, `L3-AUTH-006`, `L3-AUTH-007`, `L3-AUTH-008`, `NFR-SEC-005`
*   **Persona:** Alexandre "Alex" Dubois (Senior Consultant — Brussels)

**As a** busy corporate consultant using RecompRatio across my phone and tablet,  
**I want** my session to refresh silently in the background without interrupting my gym or meal logging, while allowing me to remotely revoke lost devices or immediately lock down on expired tokens,  
**So that** my sensitive body composition metrics remain protected against unauthorized access.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Background Silent Token Refresh (`< 5 Minutes` to Expiry)**
    *   **Given** that Alex is actively logging a workout and his Keycloak `JWT Access Token` has `< 5 minutes` remaining before expiration;
    *   **When** the mobile client's HTTP interceptor detects the impending expiry;
    *   **Then** it must silently exchange the `Refresh Token` against Keycloak's `/protocol/openid-connect/token` endpoint in the background without blocking UI interaction.
*   **Scenario 2: Immediate Session Lockdown on HTTP 401 Unauthorized**
    *   **Given** that Alex's refresh token has expired or been invalidated server-side;
    *   **When** any domain API call (`DM-2` through `DM-11`) returns `HTTP 401 Unauthorized`;
    *   **Then** the global interceptor (`L3-AUTH-007`) must lock the UI within `< 100ms`, purge all JWT strings and cached biometric payloads from volatile memory, and redirect to the Keycloak login gateway.
*   **Scenario 3: Remote Device Session Termination**
    *   **Given** that Alex opens `Account Security` in `DM-1`;
    *   **When** the app queries Keycloak's Account Management API (`/sessions`) to display active device fingerprints (e.g., "iPhone 15 Pro - Brussels", "iPad Air");
    *   **And** Alex taps "Revoke Session" on the secondary device;
    *   **Then** Keycloak must immediately invalidate that device's refresh token chain, forcing an `HTTP 401` lockdown on its next API call.

---

### 📋 US-IDM-003: 10-Step Anthropometric Onboarding Funnel & TDEE Initialization
*   **Capabilities:** `L3-ONB-001` through `L3-ONB-010`, `L3-TDE-001` through `L3-TDE-004`
*   **Persona:** Sarah Peeters (Corporate Lawyer — Ghent)

**As a** newly registered athlete completing onboarding (`onboarding_complete = false`),  
**I want** to walk through a structured diagnostic assessment capturing my biometrics, activity modifier, target velocity, dietary exclusions, and hardware permissions,  
**So that** the engine calculates my safe baseline TDEE and macro split before unlocking the main dashboard.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Diagnostic Input, TDEE Calculation & Safety Floor Validation**
    *   **Given** that Sarah enters her biological profile (`Female`, `31 yrs`, `165 cm`, `67.0 kg`, `Moderately Active`, Goal: `Weight Loss -> 62.0 kg`, Velocity: `-0.5 kg/week`) and dietary exclusion (`Lactose Intolerance`);
    *   **When** she advances to the metabolic initialization step (`ONB-04`);
    *   **Then** the `DM-4 Simulation Engine` must execute the Mifflin-St Jeor equation to compute her baseline TDEE (`~2,180 kcal`) and apply the `-500 kcal/day` velocity modifier (`1,680 kcal` target);
    *   **And** verify that `1,680 kcal` sits safely above the `1,200 kcal/day` female physiological floor (`L3-TDE-003`).
*   **Scenario 2: Interdependent 100% Macro Slider & Local Encrypted Save**
    *   **Given** that the engine proposes an initial split (`35% Protein / 40% Carbs / 25% Fats`);
    *   **When** Sarah adjusts the sliders and taps "Confirm Split";
    *   **Then** the system must verify `Protein % + Carbs % + Fats % == 100%` (blocking confirmation if `!= 100%`), request explicit GDPR consent toggles (`L3-SEC-002`) for Apple Health and Renpho Cloud (`ONB-06`), serialize her profile to encrypted local storage (`ONB-08`), set `onboarding_complete = true` (`ONB-010`), and launch the interactive 3-card UI tutorial overlay (`ONB-09`).

---

### 📋 US-IDM-004: Mid-Plan Biological Update & Dynamic TDEE Recalculation
*   **Capabilities:** `L3-ATH-001`, `L3-ATH-002`, `L3-ATH-003`, `L3-PRF-002`, `L3-PRF-003`
*   **Persona:** Maxime "Max" Laurent (Bodybuilder — Liège)

**As an** active athlete updating my profile settings or anthropometric measurements,  
**I want** changes to my core biological metrics, units, theme, or notification matrix to apply immediately across connected domains,  
**So that** my calorie targets, tape measurements, and UI preferences stay accurate throughout my cut.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Multipoint Circumference Logging & Dynamic TDEE Cascade**
    *   **Given** that Max logs updated tape measurements (`Waist: 79.5 cm`, `Chest: 112 cm`, `Biceps: 42.5 cm`) (`L3-ATH-001`) or updates his baseline activity multiplier (`L3-ATH-002`);
    *   **When** he saves his profile modifications;
    *   **Then** `DM-1` must immediately trigger a background TDEE/BMR recalculation in `DM-5`, invalidate stale coaching cards in `DM-4` (`L3-COA-005`), and store the timestamped circumference row for `DM-9` chronological comparison (`L3-BIO-004`).
*   **Scenario 2: Granular Notification Matrix & Dark/Light Theme Hot-Swap**
    *   **Given** that Max opens `Preferences` in `DM-1`;
    *   **When** he toggles Dark Mode (`L3-PRF-003`) and disables `Weekly Email Roundups` while keeping `Rebound Protocol Push Alerts` enabled (`L3-PRF-002`);
    *   **Then** the UI stylesheet must switch immediately and persist his notification routing flags to his profile record.

