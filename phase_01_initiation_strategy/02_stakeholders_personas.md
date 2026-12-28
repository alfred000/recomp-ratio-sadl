# Stakeholder Analysis & User Personas: RecompRatio

## 1. Internal & External Stakeholder Matrix
To successfully build RecompRatio, requirements must be elicited from and validated against a diverse group of stakeholders.

| Stakeholder Role | Type | Interest / Expectations | Impact on Project |
| :--- | :--- | :--- | :--- |
| **Data Engineer / Architect** | Internal | Needs clean, structured API schemas from third-party aggregators (Apple HealthKit, Renpho Bluetooth/Cloud). Concerned with data normalization and token validation stability. | **High** - Responsible for the success of the Inverse Data Model. |
| **Full-Stack Developer** | Internal | Demands clear, unambiguous User Stories, functional requirements, and precise mathematical rules for the Rebound Engine state machine and closed-loop macro-shifting logic. | **High** - Converts functional specifications into the final production app. |
| **Product Manager (PM)** | Internal | Focuses on timeline, premium conversion rates, user churn metrics, and competitive differentiation in the Belgian market. | **High** - Signs off on Scope and MVP prioritization boundaries. |
| **The Hardcore Athlete** | External | Demands zero friction, extreme precision, rapid data entry, and proactive, non-generic coaching insights. | **Critical** - The ultimate target user whose adoption dictates market success. |

---

## 2. End-User Personas (The Athletic Ecosystem)

### 🏋️‍♂️ Persona 1: The "Stuck Athlete" (Antwerp)
*   **Name:** Thomas De Smet | **Age:** 29 | **Location:** Antwerp, Belgium
*   **Occupation:** Software Project Manager
*   **Athletic Archetype:** Experienced Functional Fitness / Strength Athlete (5+ years lifting)
*   **Current Metrics:** 88 kg | 20% Body Fat | 178 cm
*   **Target Metric:** 82 kg | 15% Body Fat
*   **Target Timeline:** 12 Weeks (Strict Competition / Summer Deadline)
*   **Core Friction:** **Friction 2.1 (Weekend NEAT Collapse & Consistency Whiplash).** Perfect from Monday to Thursday, but weekend social habits and collapse of job-related movement erase his net calorie deficit.
*   **RecompRatio Intervention:** The **Weekend Shield & Rebound Protocol** enforces a mathematical recovery plan (e.g., LISS injections or Calorie Shaving) within 72 hours of a Monday morning spike.

---

### 🏃‍♀️ Persona 2: The "Overwhelmed Optimizer" (Ghent)
*   **Name:** Sarah Peeters | **Age:** 31 | **Location:** Ghent, Belgium
*   **Occupation:** Corporate Lawyer
*   **Athletic Archetype:** Competitive Hybrid Athlete / Powerlifter (4+ years serious training)
*   **Current Metrics:** 67 kg | 24% Body Fat | 165 cm
*   **Target Metric:** 62 kg | 19% Body Fat
*   **Target Timeline:** 10 Weeks (Summer Powerlifting Meet / Weight Class Cut)
*   **Core Friction:** **Friction 2.3 (Siloed Workout Planning & Fueling).** Massive cognitive overhead trying to manually adjust macro swings between high-intensity squat days and absolute rest days using spreadsheets.
*   **RecompRatio Intervention:** The **Closed-Loop Nutrition & Performance Automation** engine automatically cycles her 5x5 Matrix options (high carb vs. high fat) based on her registered workout calendar while respecting her lactose intolerance.

---

### 👔 Persona 3: The Corporate Competitor (Brussels)
*   **Name:** Alexandre "Alex" Dubois | **Age:** 34 | **Location:** Ixelles, Brussels
*   **Occupation:** Senior Strategy Consultant (High Income, 60+ hour work weeks)
*   **Athletic Archetype:** Competitive Men's Physique Amateur
*   **Current Metrics:** 84 kg | 14% Body Fat | 182 cm
*   **Target Metric:** 80 kg | 9% Body Fat (Stage Ready)
*   **Target Timeline:** 12 Weeks (NCOBB Belgium Championship)
*   **Core Friction:** **Friction 2.2 (Tracker Fatigue & Chaotic Business Dining).** Alex is constantly traveling between client sites and attending high-end business dinners in Brussels. He suffers from acute tracker exhaustion; he does not have the time to scan items, weigh catered food, or hunt through unverified crowd-sourced databases.
*   **RecompRatio Intervention:** The **5x5 Curated Food Matrix** eliminates tracking entirely. Alex selects pre-vetted, high-protein meal templates that fit premium business-lunch profiles. If a corporate dinner causes an unlogged surplus, the engine activates the **Strategic Intermittent Fasting (16:8) Window** the next day to compress his eating schedule seamlessly.

---

### 🧪 Persona 4: The Data-Driven Bodybuilder (Liège)
*   **Name:** Maxime "Max" Laurent | **Age:** 26 | **Location:** Liège, Wallonia
*   **Occupation:** Biopharmaceutical Data Analyst
*   **Athletic Archetype:** Hardcore Natural Bodybuilder / Hypertrophy Purist
*   **Current Metrics:** 92 kg | 16% Body Fat | 180 cm
*   **Target Metric:** 88 kg | 11% Body Fat
*   **Target Timeline:** 8 Weeks (Photo Shoot Deadline)
*   **Core Friction:** **Friction 2.4 (Surface-Level Metric Blindness).** Max despises traditional fitness apps because they treat weight loss linearly. When his scale weight plateaus, mainstream apps automatically command him to drop calories, which starves his lean tissue. He needs a system that isolates fluid shifts from true tissue degradation.
*   **RecompRatio Intervention:** Max utilizes the **Inverse Data Engine** to pull deep bio-impedance data metrics (Skeletal Muscle Mass, Visceral Fat, Body Fat %) directly from his Renpho scale. The app maps his 7-day moving tissue trend line instead of raw weight, proving his composition is changing even when the scale is flat, preserving his lifting performance.

---

### 🎓 Persona 5: The "8-to-17" Shredded Student (Leuven)
*   **Name:** Daan Martens | **Age:** 21 | **Location:** Leuven, Flanders
*   **Occupation:** University Student (Engineering Faculty, KU Leuven)
*   **Athletic Archetype:** Budget-Constrained Aesthetic/Shredded Athlete
*   **Current Metrics:** 75 kg | 15% Body Fat | 175 cm
*   **Target Metric:** 71 kg | 10% Body Fat (Summer Festival Season Target)
*   **Target Timeline:** 10 Weeks (Strict Deadline matching end-of-exams)
*   **Core Friction:** **Friction 2.2 & 2.1 (Budgetary Food Choices & Erratic Study Routine NEAT).** Daan lives on a strict student budget shopping entirely at **Colruyt or Aldi**. Traditional apps suggest expensive meal plans. Additionally, during exam blocks, his active movement (NEAT) plummets to near zero as he sits in the library for 9 hours straight, completely destroying his deficit.
*   **RecompRatio Intervention:** The **Performance Automation Engine** builds his 5x5 Food Matrix utilizing hyper-localized, cost-effective Belgian grocery staples (e.g., skyr, frozen lean proteins, oats). When his exam schedule causes a NEAT collapse, the **Habit Guardrails** algorithm (Rule **BR-GDR-001**) triggers a Friday warning: *"Daan, library sitting detected. Your step baseline is adjusted to 13,000 steps tonight to maintain your deficit window without requiring you to cut food budget."*

---

### 🛡️ Persona 6: The Post-Meet Preserver (Namur)
*   **Name:** Julien Fontaine | **Age:** 33 | **Location:** Namur, Wallonia
*   **Occupation:** Physiotherapist
*   **Athletic Archetype:** Elite Powerlifter / Physique Competitor in Maintenance Phase
*   **Current Metrics:** 83 kg | 10% Body Fat | 176 cm (Fresh off Competition Completion)
*   **Target Metric:** 84 kg | 11% Body Fat (Strict Physique/Strength Maintenance)
*   **Target Timeline:** Open-ended (Long-Term Behavioral Holding Pattern)
*   **Core Friction:** **Friction 2.4 & 2.2 (The Post-Competition Rebound Spiral).** After achieving a peak physical milestone, Julien faces massive psychological burnout from intense tracking. Mainstream apps have no holding mechanics—they either push for constant weight loss or force an aggressive bulk. Without structured guardrails, he faces the classic post-meet binge spiral, gaining 5kg of pure fat in weeks due to uncalculated fluid and lifestyle reversals.
*   **RecompRatio Intervention:** RecompRatio switches its algorithmic state machine from Deficit Mode to **The Preservation Engine**. It anchors his 5x5 Matrix to dynamic maintenance calories. If his Renpho scale detects an exponential rise in fat mass (>1.5% in 48 hours), the **Rebound Protocol** intercepts him passively, scaling up his baseline Apple Health NEAT targets to dissipate the post-competition metabolic surplus while allowing him to step away from strict food tracking.

---

### 📱 Persona 7: The "Skeptical Gym Regular" (Charleroi, Wallonia — Free Tier Funnel)
*   **Name:** Mehdi Benali | **Age:** 24 | **Location:** Charleroi, Wallonia (French-speaking)
*   **Occupation:** Junior Supply Chain Coordinator
*   **Athletic Archetype:** Dedicated Recreational Lifter / Hypertrophy Enthusiast (2.5 years training at Basic-Fit)
*   **Current Metrics:** 81 kg | 18% Body Fat | 179 cm
*   **Target Metric:** 76 kg | 13% Body Fat
*   **Target Timeline:** 14 Weeks (Summer Cut)
*   **Core Frictions & Pain Points:**
    *   **Subscription Fatigue:** Refuses to pay €15/month upfront for a fitness app until he proves it actually saves him time over his free setup.
    *   **Scattered Free Tools:** Logs his Basic-Fit bench press and squat numbers in his iPhone Notes app, checks his daily steps in Apple Health, and manually types his morning weight into a basic spreadsheet.
    *   **Sync Dropouts:** Uses an entry-level Bluetooth scale whose app frequently fails to push weight updates when his phone battery is low, leaving gaps in his weekly tracking.
*   **How RecompRatio Solves Mehdi's Problem (Free Tier Entry):**
    *   Enters via the **Free Tier (Data Ingestion Engine)** (`US-FRE-006` & `US-FRE-007`), automatically syncing his Apple Health steps and basic scale weight onto one unified hub while logging his Basic-Fit sets/reps in the integrated workout tracker—positioning him as a prime conversion candidate for Premium closed-loop macro cycling once he hits his first plateau.
