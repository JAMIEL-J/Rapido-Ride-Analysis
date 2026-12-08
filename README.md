<div align="center">

# 🛵 Rapido Ride-Hailing Operations & Unit-Economics Analysis (July 2025)

**End-to-End Exploratory, Operational & GMV Leakage Investigation across 30,000 Ride Bookings**

[![Dataset](https://img.shields.io/badge/Dataset-30%2C000%20Bookings%20(July%202025)-F9C935?style=for-the-badge&logo=pandas&logoColor=141416)](./rapido_july2025_cleaned.csv.gz)
[![Notebooks](https://img.shields.io/badge/Notebooks-2%20Executed%20%26%20Verified-141416?style=for-the-badge&logo=jupyter&logoColor=F9C935)](./02_exploratory_and_operational_analysis.ipynb)
[![Dashboard](https://img.shields.io/badge/BI%20Dashboard-3--Page%20Interactive%20HTML-0077BB?style=for-the-badge&logo=html5&logoColor=white)](./rapido_july2025_dashboard.html)
[![Workflow](https://img.shields.io/badge/Built%20On-100%25%20Mobile%20Workflow-009988?style=for-the-badge)](#)

</div>

---

## 1. What This Project Is

This repository is a complete, reproducible **Business Intelligence and Operational Analytics case study** examining **30,000 Rapido ride-hailing bookings** from **July 1–31, 2025** (`Bike` and `Auto` modes across 5 major Indian metro hubs: *Pune, Hyderabad, Delhi, Chennai, and Bengaluru*).

Built from raw data audit through interactive executive reporting—and executed end-to-end via a mobile-first Python & HTML/CSS analytics workflow—the project diagnoses why **17.86% of ride demand fails to complete**, quantifies the resulting **Gross Merchandise Value (GMV) leakage**, and models concrete, non-pricing operational interventions to recover lost volume.

### Repository Architecture

| Artifact | Role in Pipeline | Key Highlights |
| :--- | :--- | :--- |
| **[`01_data_audit_and_cleaning.ipynb`](./01_data_audit_and_cleaning.ipynb)** | **Data Governance & Engineering** | Schema standardization, status-flag reconciliation, quarantine of pre-aggregated columns, statistical outlier flagging, and memory optimization (`60.7%` compression). |
| **[`rapido_july2025_cleaned.csv.gz`](./rapido_july2025_cleaned.csv.gz)** | **Audited Analytical Dataset** | `30,000 rows × 37 columns` with engineered temporal features (`week_of_july`, `time_bucket`), `fare_per_km`, `implied_speed_kmh`, and non-destructive anomaly flags. |
| **[`data_audit_report.json`](./data_audit_report.json)** | **Machine-Readable Audit Log** | Reproducible verification summary of row counts, null handling, duplicate checks, and outlier thresholds. |
| **[`02_exploratory_and_operational_analysis.ipynb`](./02_exploratory_and_operational_analysis.ipynb)** | **Core Statistical & GMV Analysis** | Executed 3-batch analysis answering all 7 leadership questions with multi-panel Matplotlib figures and a 2-point executive synthesis. |
| **[`rapido_july2025_dashboard.html`](./rapido_july2025_dashboard.html)** | **Interactive 3-Page BI Dashboard** | Standalone HTML/CSS/Chart.js executive scorecard with cross-filtering (`Mode` & `Hub`), a `15%–35%` GMV recovery simulator, and inline audit guardrails. |

---

## 2. The Business Problem & 7 Leadership Questions

Leadership flagged an elevated **~12% cancellation rate** alongside **6% mid-trip incomplete rides**, creating direct Gross Merchandise Value (GMV) leakage and rider/captain churn. Rather than jumping straight to surge pricing or broad driver incentives, this investigation answers **seven structured business questions**:

1. **Funnel Scale & Weekly Stability:** How large is the cancellation and incomplete-ride problem, and is it drifting across weeks, weekdays vs. weekends, or intraday windows?
2. **Actor Attribution & Rebooking Intent:** What share of cancellations comes from **Customers** vs. **Drivers**, how does it split across **Bike** vs. **Auto**, and do cancelled riders rapidly rebook within 5 minutes?
3. **Geographic, Temporal & Payment Hotspots:** Are failures concentrated in specific pickup hubs, peak commute hours, or payment channels (`UPI`, `Wallet`, `Cash`, `Card`)?
4. **Turnaround Time (`V_TAT` / `C_TAT`) & Incomplete Root Causes:** How do vehicle and customer turnaround times behave across outcomes, and what drives the `1,800` mid-trip incomplete drops?
5. **Lost & Recoverable GMV Modeling:** How much GMV is lost across each failure bucket, and how much can be recovered under **Conservative (15%)**, **Moderate (25%)**, and **Stretch (35%)** operational scenarios?
6. **Supply & Demand Concentration (Pareto):** Are cancellations evenly spread across all `900` drivers and `8,676` customers, or driven by repeat-offender cohorts?
7. **Pricing Consistency & Speed Unit Economics:** How consistent is `fare_per_km` across distance bands once short-trip base-fare floors are separated, and do speed anomalies correlate with trip failure?

---

## 3. How It Was Approached (4-Workstream Methodology)

To prevent common analytical traps—such as treating partial Week 5 as a demand drop, confusing GMV with net revenue, or deleting valid short-trip fare floors—the analysis followed four strict stages:

```text
[1. Raw Data Audit] ──► [2. Quarantine & Feature Eng.] ──► [3. 3-Batch Statistical Analysis] ──► [4. Executive BI Delivery]
  • 0 duplicates          • Isolated pre-agg columns         • Batch 1: Funnel & Attribution      • 3-page HTML/CSS dashboard
  • 0 negative values     • Flagged 1,457 fare/km floors     • Batch 2: Hubs, TAT & Drop Causes   • Live Mode/Hub cross-filters
  • Status vs flag check  • Normalized W5 (3d vs 7d)         • Batch 3: GMV, Pareto & Unit Econ   • 15/25/35% recovery simulator
```

* **Non-Destructive Outlier Handling:** All `30,000` records passed hard physical validity checks (`distance > 0`, `fare > 0`, `time > 0`). Statistical extremes—`1,457` short-trip `fare_per_km` outliers and `1,423` high-speed anomalies—were **retained and explicitly flagged** rather than dropped so total GMV accounting remains 100% intact.
* **Run-Rate Normalization:** Because July 2025 contains four 7-day weeks (`Weeks 1–4`) and one 3-day partial week (`Week 5: July 29–31`), weekly volume was evaluated on a **bookings-per-active-day** basis.

---

## 4. Key Findings & Executive Synthesis

### Headline Funnel & GMV Scorecard

| Booking Outcome | Trips | Share of Bookings | Total GMV (`INR`) | Mean Fare | Operational Takeaway |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Completed Rides** | `24,641` | **82.14%** | **₹34,47,119.61** | ₹139.89 | Realized gross marketplace value (`82.13%` of GMV) |
| **Customer Cancelled** | `2,113` | **7.04%** | **₹2,96,453.85** | ₹140.30 | `59.37%` of all cancellations; only `0.05%` rebook within 5 mins |
| **Driver Cancelled** | `1,446` | **4.82%** | **₹2,01,709.43** | ₹139.49 | `40.63%` of all cancellations; concentrated in repeat-cancelling drivers |
| **Incomplete Trips** | `1,800` | **6.00%** | **₹2,51,905.66** | ₹139.95 | `61.00%` (`1,098` trips) stem from controllable tech/dispatch issues |
| **Total / Gross Demand** | **`30,000`** | **100.00%** | **₹41,97,188.55** | **₹139.91** | **₹7,50,068.94 (`₹7.50L`) total monthly GMV leakage** |

### Core Analytical Insights

1. **Systemic, Platform-Wide Friction (Not a Localized Outage):**
   * Non-completion (`17.86%`) stays tightly banded across every operational slice: **Weeks 1–4** (`17.91%–18.21%`), **Bike vs. Auto** (`17.74%` vs. `18.15%`), **Pickup Hubs** (`17.42%` in Bengaluru to `18.27%` in Pune—a `0.85 pp` spread), **Intraday Windows** (`17.55%–18.03%`), and **Payment Methods** (`17.08%` Cash to `18.41%` Wallet).
   * Turnaround times (`V_TAT` mean `16.96 min`, P90 `27.0 min`; `C_TAT` mean `22.04 min`, P90 `36.0 min`) are virtually identical across completed and cancelled trips, showing that cancellations happen across the entire wait distribution rather than only extreme tail delays.
2. **Severe Cohort Concentration (Pareto Leverage):**
   * **Supply Side (`900` drivers):** `18.1%` had zero cancellations, while the **top 10% (`90` drivers)** generated **25.59%** (`370`) and the **top 20% (`180` drivers)** generated **43.85%** (`634`) of all driver cancellations.
   * **Demand Side (`8,676` customers):** `78.1%` never cancelled; the **top 10% (`868` riders)** accounted for **51.16%** (`1,081`) and the **top 20% (`1,736` riders)** accounted for **92.24%** (`1,949`) of customer cancellations.
3. **61% of Mid-Trip Incomplete Drops Are Directly Preventable:**
   * Across the `1,800` incomplete rides, **Network issues (`380` / `21.11%`)**, **Driver delays (`362` / `20.11%`)**, and **Customer not found (`356` / `19.78%`)** account for **1,098 trips (`₹1,54,986.74` GMV)**—outnumbering external weather disruptions (`335` / `18.61%`) and early rider exits (`367` / `20.39%`).
4. **Recoverable GMV Upside (`₹75.7K–₹176.7K / Month`):**
   * Targeting an **Addressable Operational GMV Pool of `₹5,04,923.09/month`** (`100%` Driver Cancels + `100%` Preventable Incomplete Trips + `50%` of Customer Cancels) yields:
     * **Conservative (`15%` recovery):** **₹75,738 / month** (**₹9.09L / year**)
     * **Moderate (`25%` recovery):** **₹1,26,231 / month** (**₹15.15L / year**)
     * **Stretch (`35%` recovery):** **₹1,76,723 / month** (**₹21.21L / year**)
5. **Unit-Economics Pricing Consistency:**
   * Core non-outlier trips (`n = 28,543`) maintain a tight median fare of **₹10.25/km (Bike)** and **₹10.06/km (Auto)**. All `1,457` flagged `fare_per_km` outliers occur in short **0–2 km (`~68%`)** and **2–5 km (`~26%`)** trips due to minimum base-fare floors, settling cleanly to `₹6.84–₹11.40/km` beyond `10 km`.

### Prioritized Action Roadmap

| Priority | Target Cohort | Lost GMV | Recommended Intervention |
| :---: | :--- | :---: | :--- |
| **P1** | **Top-Quintile Cancelling Drivers** (`1,446` rides) | ₹2,01,709 | Introduce acceptance-to-pickup commitment scoring, upfront drop/earnings previews, and automated reassignment when `V_TAT` stalls. |
| **P2** | **High-Intent Customer Abandonment** (`2,113` rides) | ₹2,96,454 | Deploy live captain-approach telemetry, ETA confidence badges, and dynamic grace-window nudges before session cancellation. |
| **P3** | **Technical & Handoff Incomplete Drops** (`1,098` rides) | ₹1,54,987 | Add offline trip-state caching (`380` network drops), mandatory arrival OTP/PIN verification (`356` no-shows), and late-arrival auto-escalation (`362`). |

---

## 5. Constraints, Assumptions & Limitations

To ensure transparent executive decision-making, the following dataset boundaries and methodological constraints govern all conclusions in this repository:

* **Static Public Dataset (Not Live Production Telemetry):** This analysis uses a public static CSV (`30,000` records) rather than a live warehouse connection; real-time GPS pings, driver acceptance logs, and dispatch queue depth are not observed.
* **Single-Month Time Horizon (`July 2025`):** Because the data covers **July 1–31, 2025 only**, seasonal monsoon effects, holiday spikes, and month-over-month retention trends cannot be established.
* **GMV Basis vs. Net Platform Revenue:** `Booking_Value` represents gross customer trip fare (**GMV**). Commission take-rates, captain incentives, and payment gateway fees are absent, so recovered figures measure top-line GMV rather than net contribution margin.
* **Quarantined Pre-Aggregated Columns & Image Mismatches:** The raw file contained row-level pre-aggregated booking/cancellation columns (`quarantine_agg_*`) and mismatched `Vehicle_Image` URLs; these were quarantined in `01_data_audit_and_cleaning.ipynb` to prevent double-counting.
* **Synthetic Inter-City Origin–Destination Pairs:** While `Pickup_Location` and `Drop_Location` carry inter-city labels (e.g., *Pune → Hyderabad*), `Ride_Distance(km)` reflects standard intra-city trip lengths (`~8–14 km`). Geographic slicing is therefore anchored strictly on **Pickup Hub** performance.
* **Missing Granular Cancellation Sub-Reasons:** Unlike `Incomplete` rides (which include 5 structured reason codes), `Cancelled` rides identify the initiating actor (`Customer` vs. `Driver`) without free-text reason tags or exact cancellation timestamps.

---

## 6. How to View or Run Locally

1. **Interactive Dashboard:** Open [`rapido_july2025_dashboard.html`](./rapido_july2025_dashboard.html) directly in any desktop or mobile browser (zero backend or API keys required).
2. **Reproducible Notebooks:**
   ```bash
   git clone https://github.com/JAMIEL-J/Rapido-Ride-Analysis.git
   cd Rapido-Ride-Analysis
   pip install pandas numpy matplotlib jupyter
   jupyter notebook 02_exploratory_and_operational_analysis.ipynb
   ```