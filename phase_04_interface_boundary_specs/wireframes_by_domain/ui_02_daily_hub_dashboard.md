# UI/UX Behavioral Wireframes: Centralized Daily Hub Dashboard (`DM-2` & `DM-3`)

## 1. Domain Scope & Purpose
Defines the single-screen Daily Hub layout, reactive "Earn Back" energy gauge, WHO color-coded biometric cards, hardware status indicators, and Free vs. Premium visual gating for **`DM-2`** and **`DM-3`** (`US-HUB-001` through `US-TEL-004`).

---

## 2. Screen 1: Centralized Daily Hub Dashboard (`ST-01: NOMINAL` / `ST-04: REBOUND`)
*   **Capabilities:** `L3-BAL-001..004`, `L3-VNB-001..003`, `L3-DSY-001..003`, `L3-INT-001..004`
*   **Hydration SLA:** Full parallel read hydration `< 800ms` upon app foreground shift (`NFR-PRF-003`).

```text
┌──────────────────────────────────────────────────────────┐
│ [FR | NL | EN]     RECOMPRATIO            [⚡ 5s LOG] ⚙️ │ ◄── L3-INT-002 Quick Fallback
├──────────────────────────────────────────────────────────┤
│ 🧠 COACH INSIGHT (DM-4 / L3-DSY-003)                     │
│ "Heavy Squat Day (+1.5x Carbs). Hit 225g Carbs to fuel   │
│  top sets. 12-Week Timeline: 86% on track."              │
├──────────────────────────────────────────────────────────┤
│ DAILY ENERGY BALANCE ("Earn Back" Math - L3-BAL-002)     │
│   2,100 Goal  -  1,450 Food  +  340 Burn  =  990 LEFT    │
│                                     [View: Grams ▾]      │ ◄── UC-03 Premium Toggle
│   Protein: [██████████████░░] 110g / 150g (40g left)     │
│   Carbs:   [███████████░░░░░] 160g / 225g (65g left)     │
│   Fats:    [████████████░░░░]  41g /  66g (25g left)     │
├──────────────────────────────────────────────────────────┤
│ BIOMETRIC SPARKLINE (L3-VNB-001..003)      [ATHLETE: ON] │ ◄── L3-INT-003 BIA Switch
│   Current: 85.9 kg (-2.1 kg vs Start)   7-Day EMA: 86.0  │
│   Trend:   ▁▂▃▂▄▅▆   [Card Accent: 🟢 GREEN - WHO Normal]│
│   Body Fat: 19.0% (-1.0%)  |  Muscle Mass: 66.2 kg (+0.3)│ ◄── Locked 🔒 on Free Tier
├──────────────────────────────────────────────────────────┤
│ HEALTHY HABITS & TELEMETRY CLUSTER (L3-DSY-001..002)     │
│   ⏱️ Fasting (16:8): 03h 18m left  | 👟 Steps: 8,420/10k │
│   😴 Sleep: 7h 15m (REM 1h 40m)    | 💧 Water: 2.5 / 3.0L│
│   📡 Sync: Apple Watch [● LIVE] | Renpho Scale [● 07:12] │ ◄── Turns [⚠️ DROPPED] > 45s
├──────────────────────────────────────────────────────────┤
│ [ 🏠 Hub ]    [ 📓 Journal ]    [ 🏋️ Train ]   [ 📊 Stats ] │
└──────────────────────────────────────────────────────────┘
```

### ⚙️ Behavioral Rules & Interactive States
1.  **Foreground Auto-Refresh (`L3-INT-001`):** Whenever `AppState` transitions from `background` to `active`, the client fires `GET /hub/daily-summary` and refreshes all 4 widget clusters in `< 800ms`.
2.  **WHO Color-Code Accent Engine (`L3-VNB-003`):** The Biometric Sparkline card border and status pill dynamically render:
    *   `GREEN_NORMAL` (`#10B981`): Normal BMI / healthy visceral fat index (`1–9`).
    *   `YELLOW_ELEVATED` (`#F59E0B`): Elevated BMI or visceral fat (`10–14`).
    *   `RED_HIGH_RISK` (`#EF4444`): High-risk threshold (`>= 15` visceral fat).
3.  **45-Second Heartbeat Dropout Banner (`L3-SIG-002` & `L3-SIG-004`):** If `TELEMETRY_HEARTBEAT_LOGS` flags `DROPPED_TIMEOUT_45S` during an active tracking window, the sync badge turns amber (`[⚠️ Scale Sync Dropped — Tap for 5s Manual Card]`) and opens `DM-11` manual entry in 1 tap.
4.  **Free-Tier Visual Gating (`US-FRE-006`):** For `FREE_TIER` users (Mehdi Benali), `[View: Grams ▾]`, `[ATHLETE: ON]`, `Body Fat %`, and `Muscle Mass` render with a `🔒 PRO` badge; tapping any locked control triggers a non-intrusive Freemium upgrade sheet without blocking core step/weight/calorie tracking.


