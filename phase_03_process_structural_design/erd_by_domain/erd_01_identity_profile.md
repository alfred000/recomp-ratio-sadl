# Bounded Context ERD: Identity, Keycloak IAM & Biological Profile (`DM-1`)

## 1. Domain Scope & Purpose
Defines the relational persistence layer for **`DM-1: Identity & Profile Domain`** (`epic_01_identity_onboarding.md`). Authentication credentials and session refresh chains are delegated to **Keycloak IAM** (`keycloak_sub`), while RecompRatio's EU-hosted PostgreSQL database stores biological baselines, GDPR Article 9 consent audit trails, wearable OAuth integration metadata, and notification routing matrices.

---

## 2. Sub-Domain Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--|| BIOLOGICAL_PROFILES : "configures baseline"
    USERS ||--|| USER_PREFERENCES : "manages UI & alerts"
    USERS ||--o{ EXTERNAL_INTEGRATIONS : "authorizes OAuth"
    USERS ||--o{ GDPR_CONSENT_AUDIT : "records explicit opt-in"

    USERS {
        uuid user_id PK
        uuid keycloak_sub UK "OIDC Subject Claim from Keycloak (L3-AUTH-003)"
        string email UK
        string display_name
        string avatar_url
        enum subscription_tier "FREE | PREMIUM"
        enum preferred_locale "fr-BE | nl-BE | en-BE"
        enum engine_state "ST01_NOMINAL | ST02_AMBER | ST03_RED_LOCK | ST04_REBOUND"
        int current_level "Default: 1"
        int total_xp "Default: 0"
        boolean onboarding_complete "Toggled true at ONB-10"
        timestamp created_at
        timestamp deleted_at "Soft-delete trigger for 72h GDPR purge (NFR-SEC-003)"
    }

    BIOLOGICAL_PROFILES {
        uuid profile_id PK
        uuid user_id FK
        enum biological_sex "M | F"
        date birth_date
        decimal height_cm
        decimal start_weight_kg
        decimal target_weight_kg
        decimal target_body_fat_pct
        date target_deadline
        enum activity_multiplier "SEDENTARY | LIGHT | MODERATE | HIGH"
        enum primary_goal "WEIGHT_LOSS | MUSCLE_GAIN | MAINTENANCE | EVENT_CUT"
        decimal weekly_velocity_kg "Validated <= 1.0 kg/wk (L3-ONB-005)"
        int baseline_tdee_kcal "Calculated via Mifflin-St Jeor (L3-ONB-004)"
        int macro_split_protein_pct "Must sum to 100% with C+F (L3-ONB-007)"
        int macro_split_carbs_pct
        int macro_split_fats_pct
        boolean athlete_mode_enabled
        jsonb dietary_exclusions "e.g. ['LACTOSE', 'GLUTEN']"
        int preferred_meal_frequency "Default: 4"
        timestamp updated_at
    }

    USER_PREFERENCES {
        uuid pref_id PK
        uuid user_id FK
        enum weight_unit "KG | LBS"
        enum fluid_unit "ML | OZ"
        enum distance_unit "KM | MILES"
        enum ui_theme "DARK | LIGHT"
        boolean push_rebound_enabled "L3-PRF-002"
        boolean push_habit_reminders_enabled
        boolean local_fasting_alarms_enabled
        boolean weekly_email_digest_enabled
    }

    EXTERNAL_INTEGRATIONS {
        uuid integration_id PK
        uuid user_id FK
        enum provider "APPLE_HEALTH | GOOGLE_HEALTH_CONNECT | RENPHO_CLOUD | MYFITNESSPAL"
        enum connection_status "CONNECTED | DROPPED | REVOKED"
        bytea encrypted_access_token "AES-256 encrypted (NFR-SEC-001)"
        bytea encrypted_refresh_token "AES-256 encrypted"
        timestamp token_expires_at
        timestamp last_successful_sync_at
    }

    GDPR_CONSENT_AUDIT {
        uuid consent_id PK
        uuid user_id FK
        string consent_scope "BIOMETRICS_BIA | APPLE_HEALTH_SYNC | RENPHO_CLOUD"
        boolean granted
        string policy_version "e.g. v1.2-EU-BE"
        string ip_hash
        timestamp recorded_at
    }
```

---

## 3. PostgreSQL Schema Constraints & Governance Rules
1. **Zero Local Passwords (`USERS.keycloak_sub`):** No password hashes or OTP secrets are stored in RecompRatio's database; `keycloak_sub` carries a `UNIQUE NOT NULL` B-Tree index for sub-millisecond JWT lookup.
2. **Thermodynamic Split Integrity (`BIOLOGICAL_PROFILES`):** Enforced via database check constraint:
   `CHECK (macro_split_protein_pct + macro_split_carbs_pct + macro_split_fats_pct = 100)`.
3. **Immutable GDPR Audit Trail (`GDPR_CONSENT_AUDIT`):** Append-only table (`INSERT` only; `UPDATE`/`DELETE` revoked at DB role level except during full account erasure per `NFR-SEC-003`) to prove unbundled Article 9 biometric consent (`L3-SEC-002`).
4. **Encrypted Token Storage (`EXTERNAL_INTEGRATIONS`):** OAuth tokens for Renpho Cloud or external trackers are stored as `BYTEA` encrypted via AES-256-GCM keys managed in EU KMS (`NFR-SEC-001`).
