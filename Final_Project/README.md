# Is New York Riding Again? — MTA Ridership Recovery & Forecasting

Graduation project for the **ITC** program (**2026 / 2027**) analyzing and forecasting public-transport ridership across **7 New York MTA transit modes** after COVID-19.

- **Team 3:** Basma, Rahma, Aya, Nourhan, Pola
- **Supervisor:** Eng. Ahmed Ayman
- **Dataset Scope:** **1,706 days** (56 months) of daily ridership and recovery records from **March 2020 to October 2024**

---

## Executive Summary & Key Findings

- **Total Ridership (Mar 2020 – Oct 2024):** ~**8 billion** trips across all modes (rebounded to a **2.05B** peak in 2023; 2020 and 2024 are partial 10-month windows).
- **Overall Average Recovery:** **62.53%** of pre-pandemic baselines.
- **Mode Recovery & Share:**
  - **Bridges & Tunnels:** **93.38%** recovery (**18.4%** ridership share), reaching **101%** in the latest 3 months.
  - **Access-A-Ride:** **86.2%** recovery.
  - **LIRR:** **59.1%** recovery, with stronger weekend recovery (**73–75%**) than weekdays (**52–55%**).
  - **Subway:** **55.5%** recovery while carrying **54.0%** of total ridership (reaching **72%** in the latest 3 months).
  - **Bus:** **54.7%** recovery with **21.7%** ridership share (reaching **62%** in the latest 3 months).
  - **Metro-North:** **51.1%** recovery.
  - **Staten Island Railway:** **37.81%** recovery (lowest-performing mode).
- **Temporal & Seasonal Patterns:** Commuter rail lags on weekdays compared to weekends (consistent with remote/hybrid work patterns), while subway and bus recovery consistently dips in **April** and peaks around **October–November**.
- **6-Month Forecast (Nov 2024 – Apr 2025):** The Python seasonal time-series model projects ~**182.9M** trips in **November 2024**, a seasonal dip in **January–February 2025** (**164.4M** and **162.6M**), and a rebound in **March 2025** (**192.8M**), with an uncertainty band that widens over longer horizons.

---

## Architecture & Tech Stack

1. **Data Preparation (`Power Query`):**
   - Verified data types and checked for missing or duplicate records across all 1,706 daily records (**0 missing** and **0 duplicates** found).
   - Added a `DayType` calculated column (`Weekday` vs. `Weekend`).
   - Built two core data tables: `MTA_Daily_Ridership` (one row per day) and `Modes_Long` (reshaped into one row per day per mode).
2. **Data Modeling & Visualization (`Power BI` & `DAX`):**
   - Built an interactive **4-page dashboard**:
     1. *Executive Summary* (headline KPI cards, mode recovery comparison, subway & bus recovery by year, total ridership by year, and day-type/year slicers)
     2. *Transport Modes Deep-Dive* (mode recovery, ridership share, day-of-week matrix, and monthly recovery trends)
     3. *Advanced Insights & Forecasting* (Key Influencers visual for subway recovery)
     4. *Details*
   - Centralized calculations in DAX measures (`Total_Ridership`, `Avg_Recovery_Pct`, `Avg Recovery %`, `Total Ridership (Modes)`, `Avg Recovery % (Modes)`, `Ridership Share %`, `PY_Ridership`, `YoY_Growth_Pct`, and dynamic top/lowest performer measures), using `DIVIDE` to handle blanks safely.
3. **Forecasting (`Python`):**
   - Modeled seasonal time-series forecasts per mode (and summed total ridership with approximate uncertainty intervals) for **November 2024 – April 2025**.

---

## Recommendations & Limitations

- **Recommendations:** Differentiate weekday vs. weekend service planning, support lagging transit modes (starting with Subway given its 54% share), and align staffing, maintenance, and budgets with predictable seasonal dips and peaks.
- **Limitations:** **2020** (Mar–Dec) and **2024** (Jan–Oct) are partial years, and forecast values carry uncertainty that should be interpreted as a range rather than a point estimate.

---

## Project Deliverables

- **Presentation:** [View on Google Drive](https://drive.google.com/file/d/15qH1DIMhaj5sS2LYK6XpByTbprfqauKB/view?usp=sharing)
- **Infographic:** [View on Google Drive](https://drive.google.com/file/d/16rJ9Q835yD24T8K8xG8fJ6lC7T4bK21Y/view?usp=drivesdk)
- **Three-Minute Video:** [View Folder on Google Drive](https://drive.google.com/drive/folders/1c3bQ9i6o7J143oJ0-a52X1h-B83eLbb7)
