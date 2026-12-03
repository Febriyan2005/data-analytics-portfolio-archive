# Data Analytics Portfolio Archive

## Overview
An academic and self-directed data analytics portfolio archive documenting exploratory data cleansing and interactive geospatial visualization in **Tableau Desktop (Public Edition)**.

## Project Objectives
- Clean and structure multi-year US airline arrival delay records into an analysis-ready relational table.
- Visualize delay severity by US state, airport location, airline carrier, and delay cause category (carrier, late aircraft, NAS, security, and weather).
- Preserve a reproducible workbook-and-dataset snapshot with static dashboard screenshots for quick inspection without requiring Tableau Desktop.

## Technologies Used
- **Tableau Desktop (Public Edition)** — Geospatial map plotting, carrier ranking bar charts, monthly trend lines, and interactive dashboard assembly (`.twb`).
- **Microsoft Excel / Power Query** — Column pruning, `DATE(year, month, 1)` date synthesis, and splitting airport `city` / `state` fields (`.xlsx`).

## Project Structure
```text
data-analytics-portfolio-archive/
├── .gitignore
├── README.md
└── us-airline-delay-analysis/
    ├── data/
    │   └── Airline_Delay_Cause.xlsx              # Cleaned 15-column dataset table (101,315 records)
    ├── workbook/
    │   └── Map Airport in Amerika Serikat.twb    # Tableau workbook linked to ../data/Airline_Delay_Cause.xlsx
    └── images/
        ├── Screenshot 2025-12-07 125413.png      # Full US Flight Delay Dashboard
        ├── Screenshot 2025-12-07 130634.png      # Map Airport in Amerika Serikat view
        ├── Screenshot 2025-12-07 130642.png      # Delay by Carrier bar chart
        ├── Screenshot 2025-12-07 130649.png      # Carrier Delay Percentage trend line
        └── Screenshot 2025-12-07 130710.png      # Total Delay KPI summary cards
```

## Official Dataset Source & Excluded Duplicates
- **Official Source:** U.S. Department of Transportation — Bureau of Transportation Statistics (BTS), *Airline Service Quality Performance / Airline Delay Cause* (aggregated monthly carrier & airport metrics, no personal passenger data).
- **Dataset Consolidation:** The original local folder also contained the raw 21-column CSV export (`Airline_Delay_Cause.csv`), an intermediate Tableau `.hyper` cache extract, and temporary lock/recovery files (`4D12B910`, `~*.twbr`), as well as an unrelated `amazon.csv` file. Only the cleaned 15-column `Airline_Delay_Cause.xlsx` table actively required by the Tableau workbook's `excel-direct` connection is archived here to avoid duplicate formats and unrelated third-party datasets.

## Installation / Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/Febriyan2005/data-analytics-portfolio-archive.git
   ```
2. Install **Tableau Desktop** or **Tableau Public Desktop Edition** (free).

## How to Run
1. Navigate to `us-airline-delay-analysis/workbook/`.
2. Open `Map Airport in Amerika Serikat.twb` in Tableau Desktop / Tableau Public.
3. If Tableau prompts for the Excel source file, point the `Airline_Delay_Cause` connection to `us-airline-delay-analysis/data/Airline_Delay_Cause.xlsx`.
4. Alternatively, browse `us-airline-delay-analysis/images/` directly to review the rendered dashboard and charts.

## Learning Outcomes
- Transforming raw comma-separated operational logs into cleaned Excel tables with derived date and location columns via Power Query.
- Designing multi-view dashboards combining choropleth/symbol maps, sorted rankings, KPI summaries, and time-series percentages.

## Notes and Limitations
- The Tableau workbook path was normalized from an absolute Windows path to `../data/Airline_Delay_Cause.xlsx`; opening in Tableau Desktop may prompt once to confirm the relative data source location depending on Tableau version.
- Chart labels retain the original Indonesian/student draft titles (e.g., *"US Fligth Delay"*, *"Carrier Delay Precentage"*) to preserve historical accuracy.
