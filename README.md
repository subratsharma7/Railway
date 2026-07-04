Rational Railways UK: Q1 2024 Performance Analysis — README
Overview
A 3-page Power BI dashboard analyzing Q1 2024 ticketing revenue and operational reliability for UK National Railways. Overall On-Time Rate: 86.82% | Total Revenue: 742K.

Data Source: Modeled from raw CSV transaction exports mapped against railway_data_dictionary.csv.

Data Prep: Cleaned text string anomalies in geography fields, handled missing values in delay logs, and engineered DAX metrics for multi-level percentage tracking (Cancelled %, On Time %).

Report Structure
Page 1: Executive Overview
Objective: Analyzes high-level financial health and transaction trends over time.

Key Insights: Total revenue experienced a sharp dip in February before recovering in March. "Anytime" tickets drive the highest revenue share (41.69%), while Online and Station purchases represent a nearly even split (51.59% vs 48.41%).

Page 2: Revenue Deep-Dive
Objective: Breaks down revenue drivers by specific routes, ticket classes, and customer demographics (Railcards).

Key Insights: The London Kings Cross to York route is the single highest-grossing route at 183K. Standard class tickets generate the vast majority of revenue each month compared to First Class, and 77.33% of total revenue comes from passengers not utilizing any Railcard discount.

Page 3: Operational Performance
Objective: Diagnoses delays, cancellations, and infrastructure bottlenecks.

Key Insights: 5.94% of all journeys were cancelled and 7.24% were delayed. Weather (995 tickets affected) and Signal Failures (970 tickets affected) are the primary drivers of service disruption. Route reliability is highly volatile; Liverpool to London Euston has the lowest on-time percentage, while York to Doncaster operates at near 100% reliability.
