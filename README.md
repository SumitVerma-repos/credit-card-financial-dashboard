# Credit Card Financial Dashboard 

## Project Objective
To develop a comprehensive credit card weekly dashboard that provides real-time insights into key performance metrics and trends, enabling stakeholders to monitor and analyze credit card operations effectively.

## Tech Stack Used
* **Business Intelligence Tool:** Power BI
* **Database:** PostgreSQL
* **Language:** DAX, SQL

## Project Walkthrough & Steps
1. **Data Extraction:** Connected Power BI directly to a PostgreSQL database to fetch real-time data. 
2. **Data Processing & DAX Queries:** * Created custom columns like `AgeGroup` and `IncomeGroup` using `SWITCH` functions.
   * Developed measures for calculating Current Week Revenue, Previous Week Revenue, and Week-on-Week (WoW) revenue changes using `CALCULATE` and `FILTER` functions.
3. **Dashboard Design:** * **Transaction Report:** Visualized metrics like Total Revenue, Interest Earned, and Transaction amounts categorized by card type (Blue, Silver, Gold, Platinum), expenditure type, and customer jobs.
   * **Customer Report:** Analyzed customer demographics, highlighting revenue distribution by age, income groups, marital status, and top contributing states (TX, NY, CA).
4. **Live Data Integration:** Demonstrated the dashboard's ability to seamlessly update visuals by inserting new weekly data (Week 53) into the SQL database and refreshing the Power BI connection.

## Key Insights (Week 53)
* **WoW Growth:** Overall revenue increased by **28.8%** in the latest week.
* **Demographic Highlights:** Male customers contributed to higher revenue compared to female customers.
* **Card Performance:** Blue and Silver credit cards account for roughly **93%** of overall transactions.
* **Top Regions:** Texas, New York, and California are the top 3 states, contributing to **68%** of the total revenue.
* **Risk Metric:** The overall delinquency rate (customers defaulting on payments) stands at **6.06%**.
* **Customer Acquisition:** The 30-day activation rate for newly issued credit cards is highly positive at **57%**.

## Getting Started

