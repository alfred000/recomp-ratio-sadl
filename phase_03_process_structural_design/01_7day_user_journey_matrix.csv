# 7-Day User Journey & Telemetry Simulation Matrix: Thomas De Smet

## 1. Simulation Baseline Parameters
* **Persona:** Thomas De Smet (29, Software Project Manager, Antwerp)
* **Goal:** 88.0 kg (20% BF) $\rightarrow$ 82.0 kg (15% BF) in 12 Weeks
* **Baseline Daily Targets (`DM-5`):**
  * **Rest Day Budget:** `2,150 kcal` (185g Protein | 175g Carbs | 78g Fats)
  * **Training Day Budget (`+1.5x` Carbs):** `2,400 kcal` (185g Protein | 238g Carbs | 78g Fats)
  * **Baseline Daily Step Target (`NEAT`):** `10,000 steps`
  * **Rolling 7-Day Weight Average (`W_7day_avg` at Week 3 Start):** `86.4 kg`

---

## 2. Chronological 7-Day Telemetry & Engine Execution Log

| Day | Training Split (`DM-7`) | Renpho Scale (`DM-3`) | Apple Health Steps (`DM-3`) | Nutrition Intake (`DM-6` / `DM-11`) | Net Daily Energy Delta | Active Engine State (`DM-4`) | System Action & User Touchpoint |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mon** | Upper Power (Basic-Fit) | `86.3 kg` (`19.3% BF`) | `10,850` (Target: 10k) | `2,390 kcal` (4/4 Matrix Ticked) | `-550 kcal` (On Track) | `ST-01: NOMINAL` (Green) | **Tick-to-Commit (`L3-TTC-001`):** Logs Colruyt chicken/rice matrix meals in 2 taps; `+50 XP` awarded (`DM-10`). |
| **Tue** | Lower Strength | `86.1 kg` (`19.2% BF`) | `11,200` (Target: 10k) | `2,405 kcal` (4/4 Matrix Ticked) | `-580 kcal` (On Track) | `ST-01: NOMINAL` (Green) | **Workout Overload (`L3-WLA-001`):** Logs +2.5 kg squat PR; rest timer auto-fires (`90s`). |
| **Wed** | Active Recovery | `86.2 kg` (`19.2% BF`) | `10,100` (Target: 10k) | `2,140 kcal` (Rest-Day Auto-Pivot) | `-490 kcal` (On Track) | `ST-01: NOMINAL` (Green) | **Macro Cycler (`L3-SCH-001`):** Auto-drops carbs to `175g`; sparkline renders steady downward trend (`DM-2`). |
| **Thu** | Upper Hypertrophy | `85.9 kg` (`19.0% BF`) | `10,600` (Target: 10k) | `2,380 kcal` (4/4 Matrix Ticked) | `-560 kcal` (On Track) | `ST-01: NOMINAL` (Green) | **Milestone Alert (`L3-PRG-004`):** Push alert: *"2.1 kg lost — 35% of your 12-week target achieved!"* |
| **Fri** | Lower Hypertrophy | `85.8 kg` (`18.9% BF`) | `9,400` (Target: 10k) | `2,410 kcal` (Weekend Shield Active) | `-470 kcal` (On Track) | `ST-01: NOMINAL` + **Guardrail** | **Habit Guardrail (`BR-GDR-001`):** At `14:00 CET`, pattern miner flags 2-week Saturday NEAT drop (`66%+` confidence). Swaps dinner to high-volume low-carb matrix & pre-loads Saturday morning step goal. |
| **Sat** | Rest Day | `85.8 kg` (`18.9% BF`) | `4,800` (**-5,200 drop**) | `2,750 kcal` (`+600 kcal` unlogged social dinner/beers in Antwerp) | **`+340 kcal` Surplus** | `ST-01: NOMINAL` (Pending Audit) | **Tracker Fatigue Bypassed (`L3-UFB-001`):** Thomas skips matrix dinner for client/friends outing; logs quick manual estimate in 5 seconds. |
| **Sun** | Rest Day | `86.4 kg` (`19.0% BF`) | `5,100` (**-4,900 drop**) | `2,160 kcal` (4/4 Matrix Ticked) | **`-235 kcal`** (Low NEAT) | `ST-01: NOMINAL` (Pending Audit) | **NEAT Deficit Erosion:** Even with compliant Sunday food, low step count (`5,100`) cuts expected daily burn by `~245 kcal`. |
| **Mon (W4)** | Upper Power | **`87.0 kg`** (`+1.2 kg` spike vs. Fri; `+1.0%` > `W_7day_avg`) | `7-Day Avg: 8,864` (`< 85%` target) | Weekend Surplus: `+600 kcal` | **Debt: `850 kcal`** | **`ST-03: DEVIATION_UNRESOLVED` (RED)** | **Rebound Trigger (`BR-ALG-003`):** Modal locks UI at `07:15 CET`. Thomas picks **Option C (Hybrid Split)** $\rightarrow$ shifts to `ST-04: REBOUND_EXECUTION` for 72h. |

---

## 3. Mathematical Audit of the Monday Morning Trigger (`BR-ALG-003`)

To verify the exact calculations executed by **`DM-4: Intelligence & Insights Domain`** on Monday morning of Week 4:

1. **Spike Verification Check:**
   * Rolling 7-Day Average (`W_7day_avg`): `86.07 kg`
   * Monday Morning Raw Scale Input (`W_current`): `87.00 kg` (`+1.08%` above 7-day average $\rightarrow$ exceeds `1.0%` noise threshold).
2. **Secondary Lever Validation:**
   * Weekend Caloric Surplus (`Cal_tracked - Cal_budget`): `+600 kcal`
   * Weekend NEAT Step Deficit (`10,100` missing steps across Sat/Sun $\div$ 20 steps/kcal): `+505 kcal` energy output loss (capped at `250 kcal` net adjustment after accounting for Friday/Sunday minor buffers).
   * **Total Verified Calorie Debt:** **`850 kcal`** (Timeline drift risk: `5.5 days`).
3. **Option C (Hybrid Split) 72-Hour Execution Plan (`Mon–Wed`):**
   * **Nutritional Shave (`DM-5`):** `-140 kcal/day` from Carbs/Fats (`420 kcal` cleared over 3 days; Protein locked at `185g`).
   * **Activity Injection (`DM-7` & `DM-8`):** `+15 mins` post-workout Stairmaster LISS (`~145 kcal/session` $\times$ 3 days = `435 kcal` cleared).
   * **Total Debt Erased by Thursday `07:15 CET`:** `855 kcal` $\rightarrow$ System returns automatically to `ST-01: NOMINAL`.

