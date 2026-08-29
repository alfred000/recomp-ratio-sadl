# Functional Capability Map (FCM): RecompRatio Enterprise Architecture

## 1. Document Purpose
This document establishes the definitive, domain-driven capability architecture for RecompRatio. It enforces clear segregation of duties between low-level telemetry streams, background event listeners, strategic planning engines, and interactive entry layers. The architecture is explicitly designed to govern the three levers of physical transformation: Energy Intake, Energy Output, and Performance/Muscle Preservation.

---

## 2. Enterprise Domain Landscape

```text
[RecompRatio Enterprise System Architecture]
   ├── DM-1: IDENTITY & PROFILE DOMAIN (Access, Privacy, Onboarding & Biological Baselines)
   ├── DM-2: TELEMETRY INGESTION DOMAIN (Low-Level Hardware Streams & Background API Workers)
   ├── DM-3: INVERSE DATA HUB DOMAIN (The Centralized Daily Dashboard Aggregation Layer)
   ├── DM-4: INTELLIGENCE & INSIGHTS DOMAIN (Algorithmic Logic, Rebound & Predictive Guardrails)
   ├── DM-5: OBJECTIVES & EXECUTION DOMAIN (Calorie/Macro Settings, Meal Planning & Timelines)
   ├── DM-6: NUTRITION & INTEGRATED FOOD DOMAIN (Internal Database, Recipes & Ingredient Math)
   ├── DM-7: WORKOUT TRACKING DOMAIN (Training Splits, Progressive Overload & Gym Session Logs)
   ├── DM-8: BEHAVIORAL TRACKING DOMAIN (Sleep, Intermittent Fasting Timers, & Active Output)
   ├── DM-9: PROGRESS & BIO-ANALYTICS DOMAIN (Moving Averages, Composition Ratios & Anthropometrics)
   ├── DM-10: GAMIFICATION ENGINE DOMAIN (Asynchronous Event Listeners, Progression & Achievements)
   └── DM-11: JOURNAL DOMAIN (Universal Manual Fallback & "Tick-to-Commit" Verification)
```

---

## 3. Detailed Capability & Service Mapping

### 🔐 DM-1: Identity & Profile Domain
**Domain Focus:** Security verification, OAuth credential management, biological identity mapping, and localized multi-step onboarding diagnostics.

#### L2-ONB: Interactive Onboarding & Diagnostic Funnel
*   **L3-ONB-001 (Anthropometric Assessment Guide):** Conducts a step-by-step questionnaire capturing biological sex, height, date of birth, and regional measurement system preferences.
*   **L3-ONB-002 (Lifestyle Activity Modifier Recorder):** Prompts the user to select their non-exercise daily activity level (Sedentary, Lightly Active, Moderately Active, Highly Active) to initialize metabolic variables.
*   **L3-ONB-003 (Objective Alignment Capture):** Presents mutually exclusive primary targets (Weight Loss, Muscle Gain, Health Maintenance, Event Training) to structure downstream algorithmic suggestions.
*   **L3-ONB-004 (Metabolic Profile Initialization):** Pipes collected anthropometric metrics into isolated metabolic equation scripts to calculate the user's initial Total Daily Energy Expenditure (TDEE).
*   **L3-ONB-005 (Velocity Parameter Validator):** Prompts the user to define their preferred weekly progress speed (e.g., lose 0.25kg, 0.5kg, or 1kg per week) and validates that the goal sits within safe metabolic parameters.
*   **L3-ONB-006 (Global Telemetry Consent Requestor):** Presents system dialog prompts requesting user authorization to hook into native phone health data stores (Apple Health, Google Health Connect) and smart scale devices/APIs.
*   **L3-ONB-007 (Initial Macronutrient Split Proposer):** Recommends an initial daily distribution of Carbs, Fats, and Proteins based on the onboarding goal, allowing the user to accept or tweak percentages on a slider.
*   **L3-ONB-008 (Onboarding State Serializer):** Serializes the collected onboarding questionnaire array and writes it through a Data Access Object (DAO) to secure local encrypted storage before compiling the final profile.
*   **L3-ONB-009 (Virtual App Tutorial Overlay):** Overlays a guided interactive tour highlighting key functional zones (Journal, Progress, Goals) upon first landing on the main screen.
*   **L3-ONB-010 (Onboarding State Toggle):** Toggles a boolean database flag marking the user account as fully onboarded, permanently closing the diagnostic routing funnel for subsequent app launches.

#### L2-ATH: Athlete Biometrics & Customization
*   **L3-ATH-001 (Multipoint Anthropometric Circumference Tracker):** Provides clear entry fields to manually track physical measurements for the neck, chest, waist, hips, biceps, and thighs.
*   **L3-ATH-002 (Dynamic Caloric Multiplier Realignment):** Modifies basic biological flags (such as sex or base metrics), automatically forcing the background engine to re-run TDEE and BMR equations for current active goals.
*   **L3-ATH-003 (Localized Display Preference Handler):** Updates application-wide display parameters for language, weight scales (lbs/kg), fluid scales (oz/ml), and distance variables (miles/km).

#### L2-AUTH: Secure Authentication & Session Management
*   **L3-AUTH-001 (New User Registration Handler):** Captures basic registration fields, verifies password complexity rules, checks for email uniqueness in the local cache, and passes a creation request to the Core Network layer.
*   **L3-AUTH-002 (Cryptographic Email Verification Dispatcher):** Generates a unique cryptographic registration token, bundles it into an email template, and routes it via the system router to confirm user email ownership.
*   **L3-AUTH-003 (Secure Protocol User Authenticator):** Validates user-input email and password against encrypted database hashes, generating a short-lived JSON Web Token (JWT) upon success.
*   **L3-AUTH-004 (Background Session Token Refresh Loop):** Detect when an active JWT session token is within 5 minutes of expiring, securely broadcasts the refresh token in the background, and seamlessly extends the user session without interface interruption.
*   **L3-AUTH-005 (Password Reset Sequence Controller):** Accepts a requested email address, invalidates all currently active remote sessions, and issues a time-limited tokenized web link to input a replacement password.
*   **L3-AUTH-006 (Session Invalidator & Volatile Purger):** Terminates the current user session, purges token strings from active memory, flashes temporary application caches, and returns the view state to the landing login card.
*   **L3-AUTH-007 (Unauthenticated API Request Interceptor):** Captures HTTP 401 unauthorized errors across all domains or modules, locks the user interface down, and routes the user back to the login gateway to prevent local data exposure.
*   **L3-AUTH-008 (Remote Concurrent Session Terminator):** Fetches a list of active hardware device fingerprints tied to the user profile, allowing the user to select and manually revoke tokens for external devices.

#### L2-PRF: Account Profile & Preferences
*   **L3-PRF-001 (Account Schema Modifier):** Allows editing of account name, primary email address, and profile picture, checking network rules before committing modifications.
*   **L3-PRF-002 (Granular Notification Routing Matrix):** Provides an interactive checklist allowing the user to toggle push notifications, local alarms, and weekly email roundups on or off independently via the Notification Service.
*   **L3-PRF-003 (UI Theme Display Switcher):** Switches active UI stylesheets between light and dark typography scales across the entire application shell.

---

### 📡 DM-2: Telemetry Ingestion Domain
*(Rest of DM-2 remains unchanged as per previous layout, waiting for your next injection...)*

