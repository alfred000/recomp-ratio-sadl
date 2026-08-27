
# Stakeholder Analysis & User Personas: RecompRatio

## 1. Internal & External Stakeholder Matrix
To successfully build RecompRatio, requirements must be elicited from and validated against a diverse group of stakeholders.

| Stakeholder Role | Type | Interest / Expectations | Impact on Project |
| :--- | :--- | :--- | :--- |
| **Data Engineer / Architect** | Internal | Needs clean, structured API schemas from third-party aggregators (Apple HealthKit, Renpho Bluetooth/Cloud). Concerned with data normalization. | **High** - Responsible for the success of the Inverse Data Model. |
| **Full-Stack Developer** | Internal | Demands clear, unambiguous User Stories, functional requirements, and precise state acceptance criteria. | **High** - Converts functional specifications into the final production app. |
| **Product Manager (PM)** | Internal | Focuses on timeline, premium conversion rates, user churn metrics, and competitive differentiation in the Belgian market. | **High** - Signs off on Scope and MVP prioritization boundaries. |
| **The Hardcore Athlete** | External | Demands zero friction, extreme precision, rapid data entry, and proactive, non-generic coaching insights. | **Critical** - The ultimate target user whose adoption dictates market success. |

---

## 2. End-User Personas
To ensure product features directly solve real user pain points, the following personas represent the core athletic target market in Brussels and Wallonia.

### 🏋️‍♂️ Persona 1: The Corporate Competitor (Brussels)
*   **Name:** Alexandre "Alex" Dubois
*   **Age:** 31 | **Location:** Ixelles, Brussels (Bilingual Context)
*   **Occupation:** Senior Management Consultant (High Stress, High Income)
*   **Profile:** Competitive Men's Physique amateur athlete. Trains 5-6 times a week at a premium gym in Brussels. 
*   **Frustrations & Pain Points:**
    *   **Decision Fatigue:** Spends 4 hours every Sunday trying to map out his macros and meals against an erratic corporate travel schedule.
    *   **App Fatigue:** Uses a spreadsheet to cross-reference his daily weight from his Renpho scale with historical logs from MyFitnessPal.
    *   **Social/Business Dining:** Struggles to adjust his fueling plan when corporate lunches require him to eat out in Brussels without destroying his competition timeline.
*   **How RecompRatio Solves It:** The **5x5 Curated Food Matrix** automatically plans his meals ahead of time, adjusting his carb targets dynamically based on whether he has an intense evening leg session or a rest day.

### 🏃‍♀️ Persona 2: The Data-Driven Powerlifter (Wallonia)
*   **Name:** Chloé Mertens
*   **Age:** 27 | **Location:** Liège, Wallonia
*   **Occupation:** Medical Lab Technician (Shift Work)
*   **Profile:** Competitive Powerlifter aiming to drop a weight class (from -76kg to -69kg) while preserving maximum skeletal muscle mass and explosive power.
*   **Frustrations & Pain Points:**
    *   **Scale Obsession Panic:** Traditional apps tell her she is failing when her weight plateaus, ignoring the fact that her lean mass is increasing.
    *   **Local Food Friction:** Standard tracking apps lack accurate data for everyday Belgian supermarket products from **Colruyt** or **Delhaize**, leading to manual logging errors during night shifts.
    *   **NEAT Crashes:** Due to exhausting shift patterns, her spontaneous activity (NEAT) drops drastically on certain days, which standard apps completely fail to catch.
*   **How RecompRatio Solves It:** The **Inverse Data Engine** tracks her raw Skeletal Muscle Mass trends via her smart scale, keeping her motivated through scale plateaus. The **Habit Guardrails** warn her via proactive alerts when her activity levels drop during shift changes.

### 🏋️‍♂️ Featured Persona: The "Stuck Athlete"
*   **Name:** Thomas De Smet
*   **Age:** 29 | **Location:** Antwerp, Belgium
*   **Occupation:** Software Project Manager
*   **Profile:** Experienced Functional Fitness / Strength Athlete (5+ years lifting)
*   **Current Metrics:** 88 kg | 20% Body Fat | 178 cm
*   **Target Metric:** 82 kg | 15% Body Fat
*   **Target Timeline:** 12 Weeks (Strict Competition / Summer Deadline)
*   **Psychographic Profile & Mindset**
    *  Thomas is highly disciplined, data-driven, and intense. He trains 4–5 times a week at Basic-Fit, tracks his steps religiously, and monitors his weight daily on his Renpho scale. Despite this effort, he has been stuck at 20% body fat for months. He feels like he is doing everything right, leading to immense psychological burnout and the creeping belief that his metabolism is "broken."

*   **Blind Spots & Frictions**
    *   **Hidden Caloric Surplus:** While Thomas logs his main meals in MyFitnessPal, he falls victim to "tracker fatigue." He neglects to log weekend sauces, cooking oils, corporate snacks, or liquid calories during social outings. He eats in a caloric surplus without realizing it.
    *   **Consistency Whiplash (The Weekend Reset):** He executes his plan perfectly from Monday to Thursday. However, due to mid-week dietary restrictions and massive weekend lifestyle shifts (Belgian social/beer culture, eating out, and family gatherings), he overreaches.
    *   **The Weekend NEAT Collapse:** When Thomas isn't commuting or pacing at his project management job, his active movement (NEAT) completely collapses. He sits more, moves less, but consumes denser, unlogged calories—effectively erasing his entire Monday-to-Thursday deficit in less than 48 hours.
    *   **Data Fragmentation:** His step count is in Apple Health, his weight is in Renpho, and his estimated calories are in MyFitnessPal. Because nothing connects these into a single dashboard, he cannot see that his weekend activity drops drastically while his calories spike. He is forced to act as his own data scientist.

*   **Core Pain Points (The "Why" He Needs RecompRatio)**
    *  **Log Exhaustion:** He is tired of scanning barcodes, searching massive crowd-sourced databases, and guessing macro entries for every meal.
    *  **Mainstream App Panic:** His current tracking app tells him to eat fewer calories every time his scale weight plateaus, ignoring the fact that he is trying to retain his hard-earned skeletal muscle mass.
    *  **The Friday Pivot:** He lacks a structured, automated plan for the weekend that accounts for lower gym activity and higher social temptation.
    *  **No Accountability for Deviations:** When he slips up on a Saturday night, mainstream apps offer no tactical guidance on how to fix it, leading to a "screw it, I'll start over next Monday" spiral.

*   **How RecompRatio Solves Thomas's Problem**
    *   **Eliminating the Hidden Surplus:** Instead of logging food reactively, the **5x5 Curated Meal Matrix** provides 5 pre-calculated choices per slot. He simply picks a meal profile, dropping the tracking margin for error to zero.
    *   **Automated Correction:** Instead of telling him to starve himself after a weekend surplus, the app activates the **Weekend Shield & Rebound Protocol**. It presents him with 3 algorithmic, muscle-preserving choices (Calorie Banking, LISS cardio injections, or Intermittent Fasting window shifts) to erase the calorie debt within a 72-hour window.
    *   **Unified Dashboard:** Aggregates Renpho data and Apple Health steps to visually highlight exactly where his NEAT collapses relative to his weight fluctuations.
