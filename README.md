# TATA Data Visualisation: Executive Power BI Storyboard

## Project Overview
This project was completed as part of the **TATA Data Visualisation: Empowering Business with Insights** Virtual Experience Program on Forage. 
The goal is to provide executive-level visual analytics and strategic recommendations for the CEO and CMO to support global expansion and customer retention strategies.

---

## Business Questions & Insights Summary

### 1. 2011 Monthly Revenue Trend (CEO View)
* **Finding:** Monthly revenue remained consistent between $680K and $770K from January to August, followed by a sharp surge starting in September ($1.05M) and peaking in November ($1.51M).
* **Recommendation:** Scale up supply chain and inventory operations by 80% to 100% starting in August to capture peak Quarter 4's holiday demand without fulfillment bottlenecks.

### 2. Top 10 International Markets excluding UK (CMO View)
* **Finding:** The **Netherlands** ($285.4K) and **EIRE/Ireland** ($283.5K) are the top revenue-generating markets outside the UK, followed by **Germany** ($228.9K) and **France** ($209.7K).
* **Recommendation:** Focus international marketing budgets and localized support programs on Western Europe to maximize ROI.

### 3. Top 10 Customers by Revenue (CMO View)
* **Finding:** Revenue is highly concentrated: the top two customers (IDs **14646** and **18102**) generate over 37% of the entire top-10 group's total revenue.
* **Recommendation:** Implement a VIP Key Account Program offering dedicated account support, stock priority, and volume discounts to prevent churn among high-value enterprise clients.

### 4. Global Product Demand & Expansion Opportunities (CEO View)
* **Finding:** **Netherlands** (200.3K units), **EIRE / Ireland** (147.2K units), **Germany** (119.3K units), and **France** (112.1K units) represent over 70% of total non-UK unit volume. **Australia** also shows strong demand (83.9K units).
* **Recommendation:** Establish localized regional distribution hubs in Western Europe to reduce international freight costs and shipping times.

---

## Data Cleaning & Modeling Rules
* **Filters Applied:** Excluded records where `Quantity < 1` and `UnitPrice <= 0`.
* **Calculated Column:** Created `Revenue = Quantity * UnitPrice`.
* **Data Formatting:** Configured `CustomerID` as Text and formatted revenue metrics cleanly in USD.

---

## Author
* **Preethy S**
