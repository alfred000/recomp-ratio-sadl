# User Acceptance Testing (UAT) & QA Validation Plan

## 1. Document Purpose
Defines the formal UAT strategy, entry/exit criteria, and test execution matrix used by the Business Analyst and pilot Belgian athletes to validate RecompRatio against functional specs (`phase_02`), algorithmic rules (`phase_01`), and GDPR/latency NFRs (`03_non_functional_reqs.md`) prior to release.

---

## 2. UAT Governance: Entry & Exit Criteria
*   **Entry Criteria:**
    1. All Wave 1 & Wave 2 Gherkin scenarios pass automated CI/CD unit & integration tests.
    2. Keycloak IAM test realm (`auth.staging.recompratio.be`) is deployed in `eu-west-1` with trilingual (`fr-BE`, `nl-BE`, `en-BE`) themes enabled.
    3. Seed database populated with 200+ verified Belgian supermarket items (**Colruyt, Delhaize, Carrefour, Aldi**) and synthetic 21-day telemetry histories.
*   **Exit Criteria (Sign-Off Gate):**
    1. `100%` pass rate on **Critical (P1)** test cases (Security/HTTP 401, GDPR Article 9 consent, Biological calorie safety floors, Offline data survival).
    2. `>= 95%` pass rate on **High (P2)** test cases with zero unresolved Severity-1 or Severity-2 defects.
    3. Verified SLA compliance (`< 800ms` dashboard hydration; `<= 5.0s` manual fallback logging).

---

## 3. Master UAT Test Execution Matrix

| Test ID | Traceability Link | Test Scenario & Preconditions | Execution Steps | Expected Result (Pass Criteria) | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **UAT-001** | `US-IDM-001` / `NFR-SEC-002` | **Keycloak OIDC Registration & Granular GDPR Consent** (`fr-BE`) | 1. Tap "Create Account" in `fr-BE`.<br>2. Complete Keycloak PKCE registration.<br>3. Complete `ONB-01..08` enabling Apple Health but leaving Renpho unchecked. | `USERS` row created with `keycloak_sub`; `GDPR_CONSENT_AUDIT` logs two separate rows (`APPLE_HEALTH=true`, `RENPHO=false`). | **P1 (Critical)** |
| **UAT-002** | `US-IDM-002` / `NFR-SEC-005` | **HTTP 401 Session Hijack Lockdown** | 1. Log in as Alex.<br>2. Revoke active session via Keycloak Admin/API.<br>3. Tap any tab in mobile app. | UI locks within `< 100ms`, volatile JWT/biometric cache purged, user routed to login screen with `Session Expired` banner. | **P1 (Critical)** |
| **UAT-003** | `US-OBJ-001` / `L3-TDE-003` | **Physiological Calorie Floor Guardrail (`HTTP 422`)** | 1. Open `DM-5` Goal Settings as Sarah (`Female`).<br>2. Attempt to set daily target to `1,150 kcal` (`< 1,200 kcal` floor). | API rejects with `HTTP 422` (`BIOLOGICAL_SAFETY_FLOOR`); UI blocks save and displays safe deficit guidance modal. | **P1 (Critical)** |
| **UAT-004** | `US-ALG-003` / `BR-ALG-003` | **Monday Morning Rebound Lockdown & Lever Cascade** | 1. Seed `W_7day_avg = 86.07 kg` & weekend surplus (`+850 kcal`).<br>2. Ingest Monday weight `87.0 kg` (`+1.08%`).<br>3. Launch app and select **Option C (Hybrid)**. | `ST03_RED_LOCK` modal blocks navigation (`HTTP 423`); selecting Option C transitions to `ST04`, shaves `140 kcal/d` (`Mon–Wed`), adds `15m` Stairmaster, & awards `+75 XP`. | **P1 (Critical)** |
| **UAT-005** | `US-SYS-002` / `NFR-PRF-002` | **45s Sensor Dropout & Offline SQLite Batch Deduplication** | 1. Enable Airplane Mode (simulating basement Basic-Fit).<br>2. Log weight + steps via `5s Fail-Safe` card (`<= 3 taps`).<br>3. Re-enable network & trigger batch sync twice. | Entry saved locally in `<= 5.0s` (`Offline Guard Active`); upon reconnect, cloud DB inserts exactly 1 row (`0` duplicates via `idempotency_key`). | **P1 (Critical)** |
| **UAT-006** | `US-NUT-002` / `L3-RMG-004` | **Polymorphic Recipe Nesting Depth & Cooked-Batch Math** | 1. Nest Recipe R1 inside R2, R2 inside R3, then attempt R3 inside R4.<br>2. Set raw weight `1,670g` & cooked weight `1,420g` (`4` servings). | Depth 4 rejected with `HTTP 422` (`RECIPE_NESTING_LIMIT`); cooked density computed accurately at `1.55 kcal/g` (`550 kcal/serving`). | **P2 (High)** |
| **UAT-007** | `US-AUT-001` / `L3-SCH-001` | **Training vs. Rest Day Macro Cycling** | 1. Configure Thursday as `Heavy Lifting` (`+1.5x` Carbs) and Friday as `Rest`.<br>2. Advance system clock across midnight CET. | Thursday target displays `225g Carbs` (`2,100 kcal`); Friday auto-reverts to `150g Carbs` (`1,800 kcal`) and swaps 5x5 Matrix options. | **P2 (High)** |
| **UAT-008** | `US-FRE-006` / `US-FRE-007` | **Free Tier Feature Gating & Basic Workout Logger** | 1. Log in as Mehdi (`FREE_TIER`).<br>2. Sync Apple Health steps/weight.<br>3. Log Bench Press set (`85kg x 8`) and tap `Athlete Mode`. | Steps, weight, & `90s` rest timer work seamlessly; `Athlete Mode` & `Visceral Fat` display `🔒 PRO` and return `HTTP 403` without crashing. | **P2 (High)** |

