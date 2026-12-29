# Epic 02 Backlog: Daily Hub Dashboard & Telemetry Ingestion (`DM-2` & `DM-3`)

## 1. Architectural Context
This epic specifies the full implementation requirements for **Wave 1 (MVP Core)** across two tightly coupled domains:
*   **`DM-3: Telemetry Background Services Domain`** — Low-level background workers polling native OS health vaults (`Apple HealthKit`, `Google Health Connect`), parsing raw Bluetooth BIA impedance payloads, filtering spurious sensor spikes, and reconciling offline SQLite caches.
*   **`DM-2: Inverse Data Ingestion Domain (The Centralized Daily Hub Dashboard)`** — The reactive, single-screen presentation engine aggregating remaining calorie balances ("Earn Back" math), live fasting countdowns, 7-day weight sparklines, and WHO color-coded composition cards in `< 800ms`.

*   **Capabilities Mapped:** `L3-BAL-001..004`, `L3-VNB-001..003`, `L3-DSY-001..003`, `L3-INT-001..004` (`DM-2`) and `L3-API-001..004`, `L3-SIG-001..005` (`DM-3`).
*   **Release Wave:** Wave 1 (MVP Core Foundation)

---

## 2. User Stories & Gherkin Acceptance Criteria

### 📋 US-HUB-001: Reactive "Earn Back" Calorie Balance & Macro Gauges
*   **Capabilities:** `L3-BAL-001`, `L3-BAL-002`, `L3-BAL-003`, `L3-BAL-004`
*   **Persona:** Sarah Peeters (Corporate Lawyer — Ghent)

**As a** data-driven hybrid athlete checking my Daily Hub Dashboard,  
**I want** my remaining daily calorie allowance to dynamically recalculate using the live "Earn Back" equation (`Goal - Food Consumed + Exercise Burn`) alongside real-time macronutrient gauges that I can toggle between grams, percentages, or Carb-Conscious views,  
**So that** I immediately know my exact remaining energy budget after intense workouts without doing mental math.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Real-Time "Earn Back" Equation Recalculation**
    *   **Given** that Sarah's active daily target in `DM-5` is `2,100 kcal` (`150g P | 225g C | 66g F`);
    *   **And** she has committed `1,450 kcal` of meals in `DM-11` (`110g P | 160g C | 41g F`);
    *   **When** `DM-3` ingests a completed `340 kcal` active workout burn from her Garmin/Apple Watch;
    *   **Then** `DM-2` must immediately execute `Calories Remaining = 2,100 - 1,450 + 340` and render **`990 kcal LEFT`** on the primary gauge within `< 200ms`;
    *   **And** render live progress bars showing `40g P`, `65g C`, and `25g F` remaining against her target limits.
*   **Scenario 2: Premium Nutrient View Mode Switching (`UC-03`)**
    *   **Given** that Sarah holds an active `PREMIUM` subscription;
    *   **When** she taps the nutrient display mode toggle (`L3-BAL-004`) and switches from `Absolute Grams` to `Relative Percentages` or `Carb Conscious`;
    *   **Then** the macro gauge cards must dynamically re-format to display percentage splits (e.g., `30% P / 42% C / 28% F`) or highlight net carbohydrate limits without altering underlying database records.

---

### 📋 US-HUB-002: Biometric Sparkline, WHO Color-Coding & Foreground Auto-Refresh
*   **Capabilities:** `L3-VNB-001`, `L3-VNB-002`, `L3-VNB-003`, `L3-DSY-001..003`, `L3-INT-001`, `NFR-PRF-003`
*   **Persona:** Maxime "Max" Laurent (Data-Driven Bodybuilder — Liège)

**As an** athlete monitoring daily weight fluctuations and fasting windows between sets,  
**I want** the dashboard to auto-refresh upon returning to the foreground, showing a 7-day weight sparkline, a baseline delta badge, WHO health-indexed card colors, live device sync badges, and my active fasting countdown,  
**So that** I have a single, clutter-free source of truth every time I unlock my phone.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Foreground App Hydration & Live Widget Rendering**
    *   **Given** that Max brings RecompRatio from background suspension into the active OS foreground;
    *   **When** the `L3-INT-001: Foreground Auto-Refresh Controller` triggers parallel read queries across `DM-3`, `DM-4`, and `DM-8`;
    *   **Then** the dashboard must hydrate in `< 800ms` (`NFR-PRF-003`) and display:
        *   Top-ranked `Coach Insight` banner (`L3-DSY-003`) at the top of the feed;
        *   A non-interactive 7-day weight sparkline (`L3-VNB-001`) paired with a `-3.2 kg vs Start` delta indicator (`L3-VNB-002`);
        *   Live hardware sync badges (`"Apple Watch: Connected"`, `"Renpho: Synced 07:12"`) (`L3-DSY-001`);
        *   A live read-only countdown clock (`03h 18m remaining in 16:8 Fast`) (`L3-DSY-002`).
*   **Scenario 2: Dynamic WHO Threshold Color-Coding (`L3-VNB-003`)**
    *   **Given** that the `DM-4 Simulation Engine` computes updated BMI and visceral fat indices from a new weigh-in;
    *   **When** `DM-2` renders the biometric summary card;
    *   **Then** the card border and status badge must color-code dynamically against WHO classifications (`Green` = Normal/Optimal range, `Yellow` = Elevated/Overweight threshold, `Red` = High Risk/Severe threshold).

---

### 📋 US-TEL-003: Background Health Vault Polling, Heart Rate Streaming & Sleep Waveform Ingestion
*   **Capabilities:** `L3-API-001`, `L3-API-002`, `L3-API-003`, `L3-API-004`, `L3-INT-004`
*   **Persona:** Alexandre "Alex" Dubois (Senior Consultant — Brussels)

**As a** wearable-equipped athlete using Apple Watch and Oura/Garmin,  
**I want** RecompRatio to automatically poll my cumulative steps every 15 minutes, ingest my morning sleep stages, stream real-time heart rate during workouts, and optionally import external macro summaries,  
**So that** my "Healthy Habits" cluster stays accurate without manual data entry.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: 15-Minute Step Polling & Morning Sleep Waveform Sync**
    *   **Given** that Alex has granted OAuth/HealthKit permissions in `DM-1`;
    *   **When** the `L3-API-001: Background Step Poller` runs on its 15-minute schedule or detects a morning wearable wake-up sync (`L3-API-003`);
    *   **Then** `DM-3` must extract cumulative step counts alongside sleep duration and stage boundaries (`REM`, `Deep`, `Light`), normalizing timestamps to `Europe/Brussels` (`NFR-LOC-002`) and updating the dashboard's "Healthy Habits" cluster (`L3-INT-004`).
*   **Scenario 2: Real-Time Smartwatch Heart Rate Array Streaming**
    *   **Given** that Alex starts an active lifting or LISS cardio session in `DM-7`;
    *   **When** his connected smartwatch streams continuous heart rate frequencies (`BPM`) via native API bridges (`L3-API-002`);
    *   **Then** `DM-3` must forward the live `BPM` array to `DM-7` (`L3-WLA-003`) to calculate real-time Metabolic Equivalent (`MET`) caloric burn.

---

### 📋 US-TEL-004: Raw BIA Impedance Parsing, Median Noise Filtering & Offline Batch Reconciliation
*   **Capabilities:** `L3-SIG-001`, `L3-SIG-002`, `L3-SIG-003`, `L3-SIG-005`, `NFR-PRF-002`
*   **Persona:** Julien Fontaine (Physiotherapist — Namur)

**As an** athlete relying on accurate biometric telemetry across varying network conditions,  
**I want** raw Bluetooth scale resistance payloads to be filtered for spurious sensor spikes and offline cached logs to synchronize automatically without duplicates once connectivity returns,  
**So that** erratic hardware readings or basement gym dead zones never corrupt my long-term body composition trend lines.

#### ⚙️ Acceptance Criteria (Gherkin Format)
*   **Scenario 1: Raw BIA Resistance Parsing & Spurious Sensor Noise Filtering**
    *   **Given** that Julien steps on his Bluetooth BIA scale and `DM-3` receives a raw impedance payload (`L3-SIG-001`);
    *   **When** the `L3-SIG-003: Spurious Sensor Noise Filter` passes the incoming stream through a rolling median filter;
    *   **Then** any physically impossible sensor anomaly (e.g., a sudden `+8.0%` body fat jump in 24 hours or `240 BPM` resting heart rate spike) must be flagged as `ANOMALY_DISCARDED` and excluded from persistent storage while logging a diagnostic warning.
*   **Scenario 2: Offline-to-Online Asynchronous Batch Reconciliation (`L3-SIG-005`)**
    *   **Given** that Julien logged manual weights and step counts into his encrypted local SQLite cache while offline (`NFR-PRF-002`);
    *   **When** the mobile OS transitions from `OFFLINE` to `ONLINE` connectivity;
    *   **Then** the `Asynchronous Sync Reconciliation Engine` must execute a background batch upload using each record's unique `idempotency_key` (`user_id + source + timestamp_bucket`), merging all records cleanly into the EU cloud database with zero duplicate entries.

