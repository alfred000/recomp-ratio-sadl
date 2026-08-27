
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
