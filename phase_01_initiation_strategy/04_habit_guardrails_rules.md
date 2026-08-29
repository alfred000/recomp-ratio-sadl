# Business Rules & Algorithmic Logic: Habit Guardrails Engine

## 1. Objective & Scope
The Habit Guardrails Engine is a proactive, pattern-learning subsystem within RecompRatio. Its primary function is to analyze historical data trends to detect an athlete’s structural vulnerabilities (e.g., specific days when NEAT collapses, protein drops, or weekend weight bounces). It triggers tactical coaching alerts *before* a protocol deviation occurs, protecting the 12-week timeline.

---

## 2. Core Data Inputs & Historical Windows
The engine processes a rolling **21-day chronological window** of user data to establish high-confidence behavioral patterns. 

*   `P_day[n]`: Protein logged on day `n` vs. Target Protein.
*   `N_day[n]`: Step count (NEAT) logged on day `n` vs. Target Steps.
*   `V_day[n]`: Variance between historical weight on a specific day of the week vs. weekly weight average.
*   `Confidence_Score`: The mathematical frequency of a repeated behavior over a 3-week evaluation phase.

---

## 3. Behavioral Pattern Recognition Logic

The algorithm continuously calculates probability scores for specific failure modes based on day-of-the-week tracking histories.

### 🧠 Mathematical Pattern Identification Formula
A behavioral vulnerability pattern is verified by the system when:

\[\text{Pattern Confirmed} = \frac{\text{Total Occurrences of Behavioral Failure on Day(X) over 21 Days}}{\text{3 (Total Available Days(X) in Window)}} \ge 0.66 \text{ (2 out of 3 weeks)}\]

---

## 4. Algorithmic Rule & Guardrail Trigger Matrix

When the engine confirms a pattern with a confidence level ≥ 66%, it registers a passive guardrail trigger state. The matrix below outlines how the system converts these verified behavioral patterns into proactive system interventions.

| Guardrail ID | Detected Pattern | Algorithmic Condition | System Action / Trigger Time | Proactive Localized Intervention (UI/Push) |
| :--- | :--- | :--- | :--- | :--- |
| **BR-GDR-001** | Weekend NEAT Collapse | Historical step count drops >30% below target on Saturday and/or Sunday for 2 consecutive weeks. | **Friday at 14:00 CET** | **Trigger "Pre-emptive NEAT Scaling":** Intercepts user before the weekend. Modifies Friday/Saturday UI to feature early activity targets. |
| **BR-GDR-002** | Late-Week Protein Churn | User misses target protein by >15% on Thursday or Friday night due to exhaustion/grocery depletion. | **Thursday at 11:30 CET** | **Trigger "Inventory Guardrail":** Fires a notification tracking Belgian grocery needs: *"Thomas, history shows protein drops tonight. Delhaize/Colruyt stop recommended. Pick up 1 pack of lean poultry."* |
| **BR-GDR-003** | Social Environment Fluid Overdrive | Sharp weight increase (>1.2% total mass) occurring consistently every Sunday morning due to unlogged sodium/alcohol. | **Saturday at 16:00 CET** | **Trigger "The Weekend Shield":** Systematically locks the standard 5x5 Matrix and loads high-satiety, high-hydration prep choices for dinner. |

---

## 5. Proactive Content Delivery Execution (Thomas De Smet Example)

To avoid user desensitization, the system enforces a strict operational rule: **No more than 2 proactive guardrail interventions can fire within a single calendar week.**

### 📱 Applied Scenario: The Friday Afternoon Intercept
*   **The Data:** Thomas has missed his Saturday step count by an average of 4,500 steps for the past two weekends.
*   **The System Evaluation:** `Confidence_Score` = 100%. Pattern **BR-GDR-001** is active.
*   **The Action (Friday 14:00 CET):** Thomas receives a high-priority push notification. 

```text
┌──────────────────────────────────────────────────────────┐
│ ⚡ RECOMPRATIO | TIMELINE GUARDRAIL ACTIVATED            │
├──────────────────────────────────────────────────────────┤
│ Thomas, our algorithm shows a 100% historical pattern    │
│ of NEAT collapse on Saturdays (-45% active energy).      │
│                                                          │
│ To safeguard your 15% Body Fat timeline, your Friday     │
│ evening 5x5 selection has been optimized for low-carb    │
│ satiety, and a 5,000-step pre-load target is set for     │
│ tomorrow morning before 10:00 AM. Defend the plan.       │
└──────────────────────────────────────────────────────────┘
```

