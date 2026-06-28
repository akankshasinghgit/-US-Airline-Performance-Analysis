# ✈️ U.S. Airline Performance & Delay Analysis (2015)

Analyzed **5.8 million U.S. domestic flight records** to uncover patterns in delays, cancellations, and airline performance — using **MySQL** for data engineering and **Power BI** for interactive visualization.

---

## 📌 Project Overview

| | |
|---|---|
| **Dataset** | 2015 Flight Delays and Cancellations (U.S. DOT) |
| **Records** | 5,819,080 flights · 14 airlines · 322 airports |
| **Tools** | MySQL Workbench, Power BI Desktop |
| **Domain** | Aviation Analytics / Transportation Management |

---

## 🎯 Problem Statement

Flight delays and cancellations cost the U.S. economy **$28B+ annually**. This project analyzes historical flight data to answer:
- Which airlines have the best/worst on-time performance?
- What are the root causes of delays?
- Which airports experience the most delays?
- When is the best/worst time to fly?

---

## 🔧 Methodology

1. **Data Ingestion** — Imported 3 CSV files (flights, airlines, airports) into MySQL using `LOAD DATA INFILE`.
2. **Data Cleaning** — Handled NULLs, parsed date/time strings, enriched cancellation reason codes.
3. **Data Integration** — Built a unified view `vw_flight_cleaned` joining flights with airlines & airports (origin + destination).
4. **KPI Definition** — Calculated OTP Rate, Avg Delay, Cancellation Rate, and Delay Type breakdown via SQL.
5. **Dashboard Development** — Built a 4-page interactive Power BI dashboard connected live to MySQL.
6. **Insights & Recommendations** — Derived 3 actionable recommendations for airlines, airports, and regulators.

---

## 📊 Key Findings

| KPI | Value |
|---|---|
| On-Time Performance Rate | **80.61%** |
| Average Arrival Delay | **4.33 minutes** |
| Cancellation Rate | **1.54%** |
| Delays that are airline-controllable | **68%** |
| Best performing airline | Hawaiian Airlines (89.2% OTP) |
| Worst performing airline | Spirit Airlines (69.9% OTP) |

**Biggest Insight:** Late Aircraft delays (~40%) and Airline/Carrier delays (~28%) together account for **68% of all delay minutes** — meaning most delays are within an airline's own control, not weather or air traffic.

---

## 📊 Power BI Dashboard File

The full `.pbix` dashboard file (78 MB) is hosted on Google Drive due to GitHub's file size limits:

🔗 **[Download Dashboard (.pbix)](https://drive.google.com/file/d/1oyEK2UvaQvwDlYG5kgooOG3TJWDPQ24g/view?usp=drive_link)**

---

## 📈 Dashboard Pages

1. **Overview** — KPI cards, OTP by airline, delay type breakdown, monthly trend
2. **Airline Performance** — Full comparison table, delay & cancellation bar charts
3. **Airport Performance** — Interactive map, busiest & most-delayed airports
4. **Trends** — Monthly, day-of-week, and hourly delay patterns

---

## 💡 Recommendations

1. **For Airlines** — Add buffer time to high-frequency routes and shift maintenance to off-peak hours to reduce cascading "late aircraft" delays.
2. **For Airports** — Implement dynamic slot allocation at congested hubs (e.g., Chicago O'Hare) during peak hours.
3. **For Regulators** — Use seasonal/hourly delay data to mandate winter-readiness plans and incentivize early-morning scheduling.

---

## 📁 Repository Contents

```
├── sql/
│   ├── day1_setup_and_import.sql       # Database & table creation, CSV import
│   ├── day2_data_cleaning.sql          # NULL handling, date/time parsing
│   ├── day3_unified_view.sql           # vw_flight_cleaned creation
│   ├── day4_kpi_queries.sql            # All KPI & EDA queries
│   └── fix_cancellation_view.sql       # Cancellation reason breakdown view
├── dashboard/
│   └── screenshots/                    # Power BI dashboard page screenshots
├── report/
│   └── Airline_Performance_Report.pdf  # Full project report
└── README.md
```

---

## 🛠️ Tech Stack

`MySQL Workbench` `Power BI Desktop` `SQL` `DAX` `Data Cleaning` `Business Intelligence`

---

## 👩‍💻 Author

**Akanksha Kumari**
📧 akan2004.12@gmail.com
🔗 [GitHub](https://github.com/Akanksha_kumari)
