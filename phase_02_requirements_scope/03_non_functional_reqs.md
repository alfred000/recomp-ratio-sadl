# Non-Functional Requirements (NFRs): RecompRatio

## 1. Document Purpose
This document defines the systemic quality attributes, European regulatory compliance constraints, localization standards, and architectural resilience thresholds governing RecompRatio across all 11 functional domains.

---

## 2. Security, Privacy & Belgian/EU Regulatory Compliance (GDPR)
Because RecompRatio ingests sensitive physiological and bioelectrical impedance (BIA) metrics, it falls under **GDPR Article 9 (Processing of Special Categories of Personal Data)**.

| NFR ID | Category | Requirement Specification | Target Metric / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-SEC-001** | **Data Encryption (Transit & Rest)** | All biometric payloads (Weight, Body Fat %, Visceral Fat) and OAuth tokens (`DM-1`, `DM-3`) must be encrypted in transit via TLS 1.3 and at rest using AES-256 encryption. | 100% encrypted endpoints; zero plaintext PII/health metrics in logs. |
| **NFR-SEC-002** | **Granular GDPR Consent (`L3-SEC-002`)** | Users must grant explicit, unbundled opt-in consent per external data stream (Apple Health, Renpho, Health Connect) before any polling worker executes. | Separate boolean consent timestamps stored per integration in `DM-1`. |
| **NFR-SEC-003** | **Right to Erasure ("Forget Me")** | Users must be able to trigger permanent account and biometric history deletion from `DM-1` settings without contacting support. | Complete cryptographic purge of user rows across cloud DBs within **72 hours** (well inside the 30-day GDPR limit). |
| **NFR-SEC-004** | **EU Data Residency** | All primary cloud databases and analytical processing engines must be hosted strictly within European Union data centers (e.g., `eu-west-1` or `eu-central-1`). | 0% biometric data transferred outside EEA jurisdictions. |
| **NFR-SEC-005** | **Session Hijack Protection (`L3-AUTH-007`)** | Short-lived JWT access tokens (`15-minute` TTL) paired with rotating refresh tokens; any `HTTP 401` response immediately locks the UI and clears volatile memory. | `< 100ms` UI lockdown upon unauthorized token detection. |

---

## 3. Localization & Belgian Market Adaptability
To serve **Brussels (Bilingual)** and **Wallonia (French-speaking)**—as well as Flemish users like Thomas, Sarah, and Daan—the system must handle regional nuances natively.

| NFR ID | Category | Requirement Specification | Target Metric / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-LOC-001** | **Seamless Trilingual Switching** | Full UI, algorithmic coaching templates (`DM-4`), and Rebound Protocol alerts must support instant hot-swapping between **French (`fr-BE`)**, **Dutch (`nl-BE`)**, and **English (`en-BE`)** without requiring app reinstallation. | `< 300ms` UI re-render upon language switch; 0% hardcoded strings. |
| **NFR-LOC-002** | **Regional Unit & Timezone Standardization** | Default to European metric units (`kg`, `cm`, `kcal`, `ml`, `km/h`) and `Europe/Brussels` (`CET/CEST`) timezone for midnight cron jobs (`00:00:01 CET` macro cycling and Monday morning Rebound triggers). | 100% alignment with `Europe/Brussels` DST transitions. |
| **NFR-LOC-003** | **Localized Retail Food Taxonomy** | The `5x5 Curated Food Catalog` (`DM-6`) must store bilingual product titles and retailer tags (**Delhaize, Carrefour, Colruyt, Intermarché, Aldi**) to prevent mistranslations of regional staples. | `>= 95%` verified Belgian supermarket staple coverage at launch. |

---

## 4. Performance, Latency & Offline Resilience
Hardcore athletes train in basement gyms (e.g., Basic-Fit locations with poor cellular reception) and log meals rapidly between meetings.

| NFR ID | Category | Requirement Specification | Target Metric / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-PRF-001** | **5-Second Fail-Safe Logging Speed** | The `DM-11` Universal Manual Fallback screen must load and commit a manual entry (Weight, Steps, Macros) with minimal interaction friction. | UI load `< 250ms`; end-to-end user logging flow `<= 5.0 seconds` (`<= 3 taps`). |
| **NFR-PRF-002** | **Offline-First Local Caching (`L3-SIG-005`)** | All workout logs (`DM-7`), "Tick-to-Commit" meals (`DM-11`), and manual scale entries must write first to an encrypted local SQLite/Realm database, syncing asynchronously when connectivity returns. | 100% core logging functionality available in Airplane Mode; zero duplicate records on batch reconciliation. |
| **NFR-PRF-003** | **Dashboard Aggregation Latency (`DM-2`)** | When bringing the app to the foreground (`L3-INT-001`), the Daily Hub Dashboard must compute remaining calorie balances and render 7-day sparklines seamlessly. | Full dashboard hydration `< 800ms` on 4G/5G networks. |
| **NFR-PRF-004** | **Third-Party API Rate-Limit & Retry Policy** | Background polling workers (`DM-3`) must implement exponential backoff with jitter when external APIs (Renpho Cloud, HealthKit) fail or throttle requests, preventing battery drain. | Max 3 automated retries before triggering `L3-SIG-004` manual fallback prompt. |

---

## 5. Availability & Reliability

| NFR ID | Category | Requirement Specification | Target Metric / Verification |
| :--- | :--- | :--- | :--- |
| **NFR-REL-001** | **Core Backend Uptime** | Cloud ingestion APIs, authentication endpoints, and weekly analytics batch jobs must maintain high availability. | `99.9%` monthly uptime (`< 43.8 minutes` unscheduled downtime/month). |
| **NFR-REL-002** | **Crash-Free Workout Session Recovery** | Active workout state drafts (`L3-RUT-002`) must persist on every set completion so an OS force-close never wipes an in-progress gym session. | `0%` set data loss upon unexpected app termination. |

