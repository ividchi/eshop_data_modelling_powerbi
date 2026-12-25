# E-Shop Data Modelling & Dashboard (Power BI)

An end-to-end Power BI project for a multi-store e-commerce business. It combines a relational **data model** (sales, website sessions, customers, products, stores, dates and geographies) with a **nine-page interactive report** that ends in a one-page **CEO Dashboard**.

<!-- If this was a course or guided project, add one line here crediting the source. -->

![CEO Dashboard](docs/ceo_dashboard.jpg)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Business Questions](#business-questions)
3. [Tools & Technologies](#tools--technologies)
4. [Data Model](#data-model)
5. [Key Measures](#key-measures)
6. [Report Pages](#report-pages)
7. [Insights](#insights)
8. [Repository Structure](#repository-structure)
9. [How to Open the Project](#how-to-open-the-project)
10. [Skills Demonstrated](#skills-demonstrated)
11. [Contact](#contact)

---

## Project Overview

**Objective:** model the data of an online and retail business so that decision makers can explore sales, customers, products, stores and website behaviour from a single report.

**What the project covers:**

- Designing a relational data model with fact and dimension tables
- Connecting the tables with one-to-many relationships so filters flow correctly
- Creating measures for revenue, units sold, average customer age, session quality and more
- Building nine report pages, each focused on one area of the business
- Summarising the results for executives in a CEO Dashboard with date and region slicers

---

## Business Questions

The report is built to answer questions such as:

- How much revenue and how many units do we sell, and how does this change over time?
- Which product categories and brands drive sales?
- Which days of the week bring in the most revenue?
- How do customers pay, and what is their average age?
- Which devices do visitors use, and how long do they stay on the site?
- How do retail and online sales compare?
- Where are our customers located?
- How well do our website sessions perform against a quality target?

---

## Tools & Technologies

- **Power BI Desktop:** data modelling, relationships, measures and report design
- **DAX:** measures and calculations
- **Power BI Project (.pbip) format:** a version-control-friendly project structure
- **Git & GitHub:** version control

---

## Data Model

The model has **seven tables** linked by one-to-many relationships.

| Table | Role | Main fields |
|-------|------|-------------|
| `sales` | Fact | customer_id, product_id, date_id, price, discounted_price, order_size, bulk_order, sale quantity and sale discount |
| `website_sessions` | Fact | session_id, customer_id, session_date, session_duration_minutes, session_pages_visited, device_type, browser, os, os_on_device |
| `customers` | Dimension | customer_id, customer_name, customer_age, customer_region, customer_payment_type, customer_signup_date |
| `products` | Dimension | product_id, product_name, product_brand, product_category, product_model, product_list_price, product_standard_cost, product_is_active |
| `stores` | Dimension | store_id, store_name, store_type (Retail or Online), store_location, store_open_date |
| `dates` | Dimension | date, date_id, date_day, date_week, date_month, date_weekday |
| `geographies` | Dimension | geography_city, geography_state, geography_country, geography_population |

**Relationships**

- `dates`, `products`, `customers` and `stores` each connect to `sales` (one to many).
- `customers` and `stores` also connect to `website_sessions` (one to many).

![Data Model](files/data_model.jpg)

---

## Key Measures

Measures used across the report include:

| Measure | Purpose |
|---------|---------|
| `total_revenue` | Total sales revenue |
| `total_units_sold` | Total quantity sold |
| `customer_avg_age` | Average customer age |
| `revenue_in_feb` | Revenue for February |
| `oldest_store_open_date` | Opening date of the oldest store |
| `session_quality_score` | Website session quality, with average (scaled), maximum and target values for the gauge |

---



###  CEO Dashboard
A one-page summary for executives:

- **KPI cards:** total revenue and total units sold
- **Filters:** a date range slider (January 2024 to December 2025) and a customer region selector (Midwest, South, West, Northeast and Southeast)
- **Revenue Trend by Product Category:** revenue by year, quarter and month
- **Sales by Brand:** quantity sold per product brand
- **Session Durations by Store:** total session time by nearest store
- **Population Drilldown:** population by country (Canada, USA and Mexico)

![CEO Dashboard](files/ceo_dashboard.jpg)

---

## Insights

Findings visible in the report:

- **Appliances drive revenue.** They account for about 60% of total revenue, followed by Electronics at about a third. Health and Toys together make up under 10%.
- **Weekends are the strongest days.** Saturday has the highest revenue, then Sunday. Monday and Thursday are the weakest.
- **Desktop dominates browsing.** Desktop visitors view far more pages than mobile or tablet users.
- **Retail leads online in volume.** Retail stores sell roughly 60% of units against about 40% for Online.
- **Visa is the most common payment type** among customers, ahead of Mastercard and ACH.
- **Session quality is below target.** The score of 32 is below the target of 50.

---

## Repository Structure

```
eshop_data_modelling_powerbi/
â”‚
â”œâ”€â”€ eshop_data_modelling.pbip            # Power BI project file (open this)
â”œâ”€â”€ eshop_data_modelling.Report/         # Report pages and visuals
â”œâ”€â”€ eshop_data_modelling.SemanticModel/  # Tables, relationships and measures
â”œâ”€â”€ docs/                                # Screenshots used in this README
â”‚   â”œâ”€â”€ data_model.jpg
â”‚   â”œâ”€â”€ customers.jpg
â”‚   â”œâ”€â”€ sessions.jpg
â”‚   â”œâ”€â”€ cards.jpg
â”‚   â”œâ”€â”€ kpis.jpg
â”‚   â”œâ”€â”€ trends.jpg
â”‚   â”œâ”€â”€ analysis.jpg
â”‚   â”œâ”€â”€ rankings.jpg
â”‚   â”œâ”€â”€ geo.jpg
â”‚   â””â”€â”€ ceo_dashboard.jpg
â””â”€â”€ README.md
```

---

## How to Open the Project

1. Install **Power BI Desktop** (Windows).
2. Turn on the project format: **File**, then **Options and settings**, then **Options**, then **Preview features**, and tick **Power BI Project (.pbip) save option**. Restart Power BI Desktop.
3. Clone or download this repository.
4. In Power BI Desktop, choose **File**, then **Open report**, and select `eshop_data_modelling.pbip`.

---

## Skills Demonstrated

- Data modelling with fact and dimension tables and one-to-many relationships
- DAX measures for revenue, units, averages and KPIs
- A wide range of visuals: bar, line, area, combo, scatter, waterfall, ribbon, gauge, donut and pie charts
- Interactive design with slicers, drilldowns and KPI cards
- Dashboard design for an executive audience
- Business analysis and storytelling
- Version control with Git and GitHub

---

## Contact

**Chi I-Vid Soft Ndeh**, Junior Data Analyst | Douala, Cameroon

- Email: ividchi@gmail.com
- LinkedIn: [chi-i-vid-soft-ndeh](https://www.linkedin.com/in/chi-i-vid-soft-ndeh-536065181)
- GitHub: [ividchi](https://github.com/ividchi)

