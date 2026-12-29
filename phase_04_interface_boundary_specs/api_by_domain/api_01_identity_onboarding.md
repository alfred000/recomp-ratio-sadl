# Interface Contracts & API Specs: Identity, Keycloak IAM & Onboarding (`DM-1`)

## 1. Domain Scope & Boundary Governance
Defines the REST endpoints, **Keycloak OIDC/PKCE** token exchange contracts, onboarding initialization payloads, GDPR Article 9 consent auditing, and remote session revocation routes supporting **`DM-1: Identity & Profile Domain`** (`epic_01_identity_onboarding.md`, `erd_01_identity_profile.md`, and `ui_01_onboarding_security.md`).

*   **Core API Base URL (EU-West):** `https://recompratio.be`
*   **Keycloak IAM Base URL (EU-West):** `https://recompratio.be`
*   **Authorization Header:** `Authorization: Bearer <KEYCLOAK_OIDC_JWT>` (`15-min` TTL per `NFR-SEC-005`)

---

## 2. Endpoint 1: Post-Keycloak User Provisioning & Bootstrap (`GET /users/me`)
*   **Capabilities:** `L3-AUTH-003`, `L3-ONB-010`, `NFR-LOC-001`
*   **Description:** Called immediately after Keycloak OIDC token exchange. Validates the `keycloak_sub` claim, auto-provisions a new `USERS` row on first login, and returns the routing flag (`onboarding_complete`) to direct the client either to `ONB-01` or `DM-2`.

### 📤 Response Payload (`200 OK`)
```json
{
  "user_id": "9f82a1c4-7b12-4e89-9a10-33d8e1b04c21",
  "keycloak_sub": "kc_sub_88102a9b-31f0-4c11-90e2-7712ab90cd12",
  "email": "sarah.peeters@lawfirm-ghent.be",
  "subscription_tier": "PREMIUM",
  "preferred_locale": "nl-BE",
  "engine_state": "ST01_NOMINAL",
  "onboarding_complete": false,
  "next_route": "ONBOARDING_STEP_01"
}
```

---

## 3. Endpoint 2: Complete 10-Step Onboarding & TDEE Initialization (`POST /identity/onboarding/initialize`)
*   **Capabilities:** `L3-ONB-001..010`, `L3-TDE-001..004`, `L3-SEC-002`
*   **Description:** Commits the serialized onboarding questionnaire (`ONB-01..08`), validates the `100%` macronutrient split rule and physiological calorie floor, records unbundled GDPR Article 9 consents (`GDPR_CONSENT_AUDIT`), and flips `onboarding_complete = true`.

### 📥 Request Payload
```json
{
  "biological_profile": {
    "biological_sex": "F",
    "birth_date": "1995-04-18",
    "height_cm": 165.0,
    "start_weight_kg": 67.0,
    "target_weight_kg": 62.0,
    "target_body_fat_pct": 19.0,
    "target_deadline": "2027-03-10",
    "activity_multiplier": "MODERATE",
    "primary_goal": "EVENT_CUT",
    "weekly_velocity_kg": -0.5,
    "macro_split": {
      "protein_pct": 35,
      "carbs_pct": 40,
      "fats_pct": 25
    },
    "dietary_exclusions": ["LACTOSE"],
    "preferred_meal_frequency": 4
  },
  "gdpr_consents": [
    { "consent_scope": "BIOMETRICS_BIA", "granted": true, "policy_version": "v1.2-EU-BE" },
    { "consent_scope": "APPLE_HEALTH_SYNC", "granted": true, "policy_version": "v1.2-EU-BE" },
    { "consent_scope": "RENPHO_CLOUD", "granted": true, "policy_version": "v1.2-EU-BE" },
    { "consent_scope": "MYFITNESSPAL", "granted": false, "policy_version": "v1.2-EU-BE" }
  ]
}
```

### 📤 Response Payload (`201 Created`)
```json
{
  "status": "ONBOARDING_INITIALIZED",
  "onboarding_complete": true,
  "computed_metabolic_baseline": {
    "bmr_kcal": 1406,
    "baseline_tdee_kcal": 2180,
    "daily_target_kcal": 1680,
    "safety_floor_verified": true,
    "daily_macros_g": {
      "protein_g": 147,
      "carbs_g": 168,
      "fats_g": 47
    }
  },
  "ui_action": "LAUNCH_VIRTUAL_TUTORIAL_OVERLAY"
}
```

---

## 4. Endpoint 3: Remote Device Session Revocation & GDPR Erasure (`DM-1`)
*   **Capabilities:** `L3-AUTH-008`, `NFR-SEC-003`

| Method & Route | Capability | Request / Query | Response & System Side-Effect |
| :--- | :--- | :--- | :--- |
| **`GET /identity/sessions`** | `L3-AUTH-008` | `Bearer <JWT>` | Proxies Keycloak `/account/sessions`, returning array of active devices (`session_id`, `device_name`, `city`, `last_access`). |
| **`DELETE /identity/sessions/{session_id}`** | `L3-AUTH-008` | Path: `session_id` | `204 No Content` — Revokes target refresh token in Keycloak; next request from target device triggers `HTTP 401` lockdown (`< 100ms`). |
| **`DELETE /identity/account/gdpr-purge`** | `NFR-SEC-003` | `{"confirm_email": "..."}` | `202 Accepted` — Sets `USERS.deleted_at`, revokes all Keycloak sessions, and schedules cryptographic erasure across all EU tables within `72 hours`. |

---

## 5. Domain-Specific HTTP Error Contracts (`DM-1`)

| HTTP Status | Error Code | Trigger Condition | Client UI Action (`ui_01_onboarding_security.md`) |
| :--- | :--- | :--- | :--- |
| **`401 Unauthorized`** | `KEYCLOAK_TOKEN_EXPIRED` | Expired/revoked JWT (`L3-AUTH-007`) | Purge volatile RAM `< 100ms` and mount Keycloak OIDC Gateway with `Session Expired` banner. |
| **`422 Unprocessable`** | `MACRO_SPLIT_NOT_100_PCT` | `P% + C% + F% != 100` (`L3-TDE-004`) | Highlight total split indicator in red and disable `[ENCRYPT & INITIALIZE PROFILE]`. |
| **`422 Unprocessable`** | `BIOLOGICAL_SAFETY_FLOOR` | Net budget `< 1,200 kcal (F)` or `< 1,500 kcal (M)` (`L3-TDE-003`) | Display physiological floor warning and block onboarding save until velocity is adjusted. |


