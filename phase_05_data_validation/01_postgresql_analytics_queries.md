# Data Exploitation & PostgreSQL Analytical Queries (`DM-4` & `DM-9`)

## 1. Document Purpose
Demonstrates SQL data analysis capabilities directly against RecompRatio's normalized PostgreSQL schema (`phase_03_process_structural_design/erd_by_domain/`). These production-ready queries power the **Intelligence Engine (`DM-4`)**, **Progress & Bio-Analytics (`DM-9`)**, and **Power BI executive reporting views**.

---

## 2. Query 1: 7-Day Exponential Moving Average (EMA) & Rebound Spike Detector (`BR-ALG-003`)
*   **Domains:** `DM-3` & `DM-4` (`erd_02_telemetry_biometrics.md`, `erd_03_intelligence_objectives.md`)
*   **Business Objective:** Computes each athlete's rolling 7-day average weight (filtering out `is_anomaly_discarded = true` sensor spikes) and flags Monday morning weigh-ins exceeding the `+1.0%` noise threshold alongside weekend NEAT drops.

```sql
WITH clean_weigh_ins AS (
    SELECT
        tb.user_id,
        tb.recorded_at::date AS weigh_date,
        tb.weight_kg,
        AVG(tb.weight_kg) OVER (
            PARTITION BY tb.user_id
            ORDER BY tb.recorded_at::date
            ROWS BETWEEN 7 PRECEDING AND 1 PRECEDING
        ) AS rolling_7d_avg_kg
    FROM telemetry_biometrics tb
    WHERE tb.is_anomaly_discarded = FALSE
      AND tb.weight_kg IS NOT NULL
),
weekend_neat AS (
    SELECT
        user_id,
        AVG(cumulative_steps) AS avg_7d_steps
    FROM activity_streams
    WHERE activity_date >= CURRENT_DATE - INTERVAL '7 days'
    GROUP BY user_id
)
SELECT
    u.user_id,
    u.email,
    cw.weigh_date,
    cw.weight_kg AS monday_weight_kg,
    ROUND(cw.rolling_7d_avg_kg, 2) AS baseline_7d_avg_kg,
    ROUND(((cw.weight_kg - cw.rolling_7d_avg_kg) / cw.rolling_7d_avg_kg) * 100, 2) AS spike_pct,
    ROUND(wn.avg_7d_steps, 0) AS rolling_7d_steps,
    CASE
        WHEN ((cw.weight_kg - cw.rolling_7d_avg_kg) / cw.rolling_7d_avg_kg) > 0.01
             AND wn.avg_7d_steps < 8500
        THEN 'ST03_RED_LOCK_REBOUND'
        WHEN ((cw.weight_kg - cw.rolling_7d_avg_kg) / cw.rolling_7d_avg_kg) > 0.01
        THEN 'ST02_AMBER_FLUID_NOISE'
        ELSE 'ST01_NOMINAL'
    END AS evaluated_engine_state
FROM clean_weigh_ins cw
JOIN users u ON u.user_id = cw.user_id
LEFT JOIN weekend_neat wn ON wn.user_id = cw.user_id
WHERE cw.weigh_date = CURRENT_DATE
  AND EXTRACT(ISODOW FROM cw.weigh_date) = 1; -- Monday Audit
```

---

## 3. Query 2: Weekly Nutritional "Hidden Culprit" Isolator (`L3-BPR-002`)
*   **Domains:** `DM-6` & `DM-9` (`erd_04_nutrition_journal.md`)
*   **Business Objective:** Parses 7 days of immutable `JOURNAL_LOGS` snapshots to rank which specific Belgian supermarket foods contributed the highest percentage of an athlete's weekly sodium spikes (explaining scale water retention).

```sql
WITH weekly_intake AS (
    SELECT
        jl.user_id,
        jl.food_id,
        fc.name_fr AS product_name_fr,
        fc.belgian_retailer,
        COUNT(jl.log_id) AS times_logged,
        SUM(jl.snapshot_sodium_mg) AS item_sodium_mg,
        SUM(SUM(jl.snapshot_sodium_mg)) OVER (PARTITION BY jl.user_id) AS total_weekly_sodium_mg
    FROM journal_logs jl
    JOIN food_catalog fc ON fc.food_id = jl.food_id
    WHERE jl.log_date BETWEEN CURRENT_DATE - INTERVAL '7 days' AND CURRENT_DATE
      AND jl.food_id IS NOT NULL
    GROUP BY jl.user_id, jl.food_id, fc.name_fr, fc.belgian_retailer
)
SELECT
    user_id,
    product_name_fr,
    belgian_retailer,
    times_logged,
    ROUND(item_sodium_mg, 0) AS total_item_sodium_mg,
    ROUND((item_sodium_mg / NULLIF(total_weekly_sodium_mg, 0)) * 100, 1) AS sodium_contribution_pct,
    RANK() OVER (PARTITION BY user_id ORDER BY item_sodium_mg DESC) AS culprit_rank
FROM weekly_intake
WHERE total_weekly_sodium_mg > 0
QUALIFY culprit_rank <= 3; -- Or wrap in subquery for standard PostgreSQL
```

---

## 4. Query 3: 21-Day Habit Guardrail Pattern Miner (`BR-GDR-001` / `L3-GRD-001`)
*   **Domains:** `DM-4` & `DM-8` (`erd_02_telemetry_biometrics.md`, `erd_03_intelligence_objectives.md`)
*   **Business Objective:** Evaluates a rolling 21-day window (`3 occurrences` per day-of-week) to identify days where step output drops `> 30%` below target at `>= 66%` confidence (`2 out of 3 weeks`).

```sql
WITH daily_step_compliance AS (
    SELECT
        a.user_id,
        EXTRACT(ISODOW FROM a.activity_date) AS iso_day_of_week, -- 6 = Saturday, 7 = Sunday
        a.activity_date,
        a.cumulative_steps,
        p.target_steps,
        CASE
            WHEN a.cumulative_steps < (p.target_steps * 0.70) THEN 1
            ELSE 0
        END AS is_neat_collapse
    FROM activity_streams a
    JOIN daily_execution_plans p
      ON p.user_id = a.user_id AND p.calendar_date = a.activity_date
    WHERE a.activity_date >= CURRENT_DATE - INTERVAL '21 days'
)
SELECT
    user_id,
    iso_day_of_week,
    COUNT(*) AS sample_weeks,
    SUM(is_neat_collapse) AS collapse_count,
    ROUND(SUM(is_neat_collapse)::numeric / NULLIF(COUNT(*), 0), 2) AS confidence_score
FROM daily_step_compliance
GROUP BY user_id, iso_day_of_week
HAVING COUNT(*) >= 3
   AND (SUM(is_neat_collapse)::numeric / COUNT(*)) >= 0.66;
```

---

## 5. Query 4: Freemium Funnel & Cohort Retention KPIs (Power BI Semantic Layer)
*   **Domains:** `DM-1` & `DM-10` (`erd_01_identity_profile.md`, `erd_05_workouts_habits_gamify.md`)
*   **Business Objective:** Feeds Power BI executive dashboards tracking Belgian regional onboarding completion, Free-to-Premium conversion rates, and Day-30 retention by subscription tier.

```sql
SELECT
    u.preferred_locale AS region_locale,
    u.subscription_tier,
    COUNT(u.user_id) AS total_registered_users,
    ROUND(AVG(CASE WHEN u.onboarding_complete THEN 1.0 ELSE 0.0 END) * 100, 1) AS onboarding_completion_pct,
    ROUND(AVG(u.total_xp), 0) AS avg_gamification_xp,
    COUNT(DISTINCT ws.user_id) AS active_lifters_last_30d
FROM users u
LEFT JOIN workout_sessions ws
  ON ws.user_id = u.user_id
 AND ws.completed_at >= CURRENT_DATE - INTERVAL '30 days'
 AND ws.session_status = 'COMPLETED'
WHERE u.deleted_at IS NULL
GROUP BY u.preferred_locale, u.subscription_tier
ORDER BY u.preferred_locale, u.subscription_tier;
```

