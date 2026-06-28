✈️ U.S. Airline Performance & Delay Analysis (2015)

Analyzed 5.8 million U.S. domestic flight records to uncover patterns in delays, cancellations, and airline performance — using MySQL for data engineering and Power BI for interactive visualization.


📌 Project Overview

Dataset2015 Flight Delays and Cancellations (U.S. DOT)Records5,819,080 flights · 14 airlines · 322 airportsToolsMySQL Workbench, Power BI DesktopDomainAviation Analytics / Transportation Management


🎯 Problem Statement

Flight delays and cancellations cost the U.S. economy $28B+ annually. This project analyzes historical flight data to answer:


Which airlines have the best/worst on-time performance?
What are the root causes of delays?
Which airports experience the most delays?
When is the best/worst time to fly?



🔧 Methodology


Data Ingestion — Imported 3 CSV files (flights, airlines, airports) into MySQL using LOAD DATA INFILE.
Data Cleaning — Handled NULLs, parsed date/time strings, enriched cancellation reason codes.
Data Integration — Built a unified view vw_flight_cleaned joining flights with airlines & airports (origin + destination).
KPI Definition — Calculated OTP Rate, Avg Delay, Cancellation Rate, and Delay Type breakdown via SQL.
Dashboard Development — Built a 4-page interactive Power BI dashboard connected live to MySQL.
Insights & Recommendations — Derived 3 actionable recommendations for airlines, airports, and regulators.



📊 Key Findings

KPIValueOn-Time Performance Rate80.61%Average Arrival Delay4.33 minutesCancellation Rate1.54%Delays that are airline-controllable68%Best performing airlineHawaiian Airlines (89.2% OTP)Worst performing airlineSpirit Airlines (69.9% OTP)

Biggest Insight: Late Aircraft delays (~40%) and Airline/Carrier delays (~28%) together account for 68% of all delay minutes — meaning most delays are within an airline's own control, not weather or air traffic.


📈 Dashboard Pages


Overview — KPI cards, OTP by airline, delay type breakdown, monthly trend
Airline Performance — Full comparison table, delay & cancellation bar charts
Airport Performance — Interactive map, busiest & most-delayed airports
Trends — Monthly, day-of-week, and hourly delay patterns



💡 Recommendations


For Airlines — Add buffer time to high-frequency routes and shift maintenance to off-peak hours to reduce cascading "late aircraft" delays.
For Airports — Implement dynamic slot allocation at congested hubs (e.g., Chicago O'Hare) during peak hours.
For Regulators — Use seasonal/hourly delay data to mandate winter-readiness plans and incentivize early-morning scheduling.



📁 Repository Contents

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


🛠️ Tech Stack

MySQL Workbench Power BI Desktop SQL DAX Data Cleaning Business Intelligence


👩‍💻 Author

Akanksha Kumari
📧 akan2004.12@gmail.com
🔗 GitHub
