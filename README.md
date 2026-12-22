
# Commerce360
### Enterprise E-Commerce Sales & Customer Intelligence

![Tableau](https://img.shields.io/badge/Tableau-Business_Intelligence-173B57)
![SQL Server](https://img.shields.io/badge/SQL_Server-Reconciliation-CC2927)
![Figma](https://img.shields.io/badge/Figma-UI%2FUX_Design-159788)
![GitHub](https://img.shields.io/badge/GitHub-Version_Control-181717)
![Status](https://img.shields.io/badge/Status-Dashboard_Developed-orange)
![Data](https://img.shields.io/badge/Data-Synthetic-blue)

---

## 1. Project Overview

Commerce360 is an end-to-end enterprise Business
Intelligence portfolio project designed to provide
executive-level visibility into e-commerce sales,
profitability, order performance and customer conversion.

The solution follows a simulated real-world enterprise
BI delivery lifecycle, covering business requirements,
functional specifications, technical architecture,
data modelling, dashboard development, data quality,
SQL reconciliation, testing and deployment.

The project transforms transactional data into actionable
business intelligence through an interactive Tableau
Executive Dashboard.

---

## 2. Business Problem

E-commerce organisations generate large volumes of
transactional and digital engagement data across
multiple business functions.

Without a centralised analytical solution, decision-makers
may face challenges in:

- Monitoring revenue and profitability.
- Understanding sales performance across product categories.
- Identifying high-performing and underperforming regions.
- Monitoring order volumes and average order value.
- Evaluating website session conversion.
- Comparing performance across equivalent reporting periods.
- Ensuring consistent and reliable KPI definitions.

Commerce360 addresses these challenges through a
centralised executive analytics solution.

---

## 3. Business Objectives

- Establish a consistent executive reporting framework.
- Monitor key financial and operational performance indicators.
- Enable dynamic WTD, MTD, QTD and YTD reporting.
- Compare performance against previous equivalent periods.
- Analyse revenue and profitability trends.
- Identify product category and regional performance.
- Provide intuitive and interactive dashboard navigation.
- Establish independent SQL-based KPI validation.
- Maintain traceability from business requirements to testing.

---

## 4. Executive Dashboard

The Executive Dashboard provides a consolidated view of
six business-critical KPIs and three analytical charts.

### Key Performance Indicators

| KPI | Business Definition |
|---|---|
| Total Revenue | Net merchandise revenue from delivered orders after discounts |
| Gross Profit | Total Revenue minus Cost of Goods Sold |
| Gross Profit Margin | Gross Profit as a percentage of Total Revenue |
| Total Orders | Distinct orders placed across all order statuses |
| Average Order Value | Revenue divided by distinct delivered orders |
| Conversion Rate | Sessions associated with a placed order divided by total sessions |

### Analytical Visualisations

- Revenue and Gross Profit Trend
- Revenue by Product Category
- Revenue by Region

### Interactive Dashboard Features

- Dynamic reporting period selection
- Previous equivalent period comparison
- Dynamic KPI growth indicators
- Percentage point change for rate-based KPIs
- Dynamic chart granularity
- Custom reporting period buttons
- Parameter and highlight actions
- Show/Hide reporting period controls
- Professional Figma-designed dashboard background
- Custom icons and rounded KPI cards

Dashboard screenshots and Tableau Public links will be
added during the deployment phase.

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Tableau Desktop | Data modelling, calculations and dashboard development |
| Tableau Public | Planned dashboard publishing and portfolio deployment |
| Microsoft SQL Server | Planned independent data validation and reconciliation |
| T-SQL | Planned data quality checks and KPI validation |
| Figma | Dashboard UI/UX design and custom visual assets |
| Microsoft Excel | Dashboard controls and testing documentation |
| GitHub | Version control and project documentation |

---

## 6. Dataset Overview

The project uses a synthetic e-commerce dataset designed
to simulate enterprise-scale transactional analytics.

| Source Table | Record Count | Granularity |
|---|---:|---|
| Fact_Orders | 100,000 | One row per order |
| Fact_OrderLines | 200,000 | One row per order line |
| Fact_Sessions | 2,000,000 | One row per session |
| Dim_Customers | 20,000 | One row per customer |
| Dim_Products | 500 | One row per product |
| Dim_Date | 1,450 | One row per calendar date |
| Total | 2,321,950 | Combined source records |

### Dataset Characteristics

- Data coverage: 01 January 2023 to 20 December 2026
- Reporting currency: INR
- Multiple product categories and geographical regions
- Customer registration and segmentation information
- Order-level and order-line-level transactions
- Digital session and conversion information
- Delivered, Returned, Cancelled and Processing order statuses

All records are synthetic and intended for educational
and portfolio demonstration purposes.

---

## 7. Data Modelling Architecture

Commerce360 uses two primary analytical data sources.

### Enterprise Data Model

A multi-fact logical relationship model connecting:

- Fact_Orders
- Fact_OrderLines
- Fact_Sessions
- Dim_Customers
- Dim_Products
- Dim_Date

The model uses relationship cardinality, shared dimensions
and appropriate table granularity to support analytical
requirements while minimising data duplication risks.

### Session Conversion Model

A dedicated session-level analytical data source preserves
converted and non-converted sessions using a LEFT JOIN
between Fact_Sessions and Fact_Orders.

The model supports accurate session-based conversion
analysis, subject to final reconciliation and testing.

A separate helper data source supports custom dashboard
reporting period controls.

---

## 8. Dynamic Time Intelligence Framework

The dashboard supports the following reporting periods:

| Current Period | Comparison Period |
|---|---|
| WTD - Week to Date | PWTD - Previous Week to Date |
| MTD - Month to Date | PMTD - Previous Month to Date |
| QTD - Quarter to Date | PQTD - Previous Quarter to Date |
| YTD - Year to Date | PYTD - Previous Year to Date |

The framework incorporates:

- Parameter-driven reporting date and period selection.
- Dynamic current and previous period boundaries.
- Equivalent elapsed-day comparisons.
- Monday-based reporting weeks.
- Shorter month and leap-year boundary handling.
- Historical data coverage checks.
- NULL and zero-denominator handling.
- Dynamic growth arrows and colour indicators.
- Dynamic reporting titles and comparison labels.

### Dynamic Trend Granularity

| Reporting Period | Chart Granularity |
|---|---|
| WTD | Daily |
| MTD | Daily |
| QTD | Weekly |
| YTD | Monthly |

---

## 9. Advanced Tableau Capabilities

This project demonstrates practical implementation of:

- Multi-fact relationship modelling
- Relationship cardinality and referential integrity
- Logical relationships and physical joins
- FIXED Level of Detail expressions
- Dynamic date calculations
- Conditional aggregation
- COUNTD and distinct entity calculations
- Dual-axis KPI cards
- Parameter-driven calculations
- Parameter actions
- Highlight actions
- Custom shapes
- Show/Hide dashboard containers
- Dynamic titles and tooltips
- Figma-to-Tableau integration
- Floating and tiled dashboard layouts

---

## 10. Project Delivery Methodology

The project follows a simulated enterprise BI
development lifecycle.

| Phase | Status |
|---|---|
| Business Requirements | Prepared |
| Functional Requirements | Prepared |
| Technical Requirements | Prepared |
| Dataset Preparation | Completed |
| Tableau Data Modelling | Completed |
| Dynamic Time Intelligence | Implemented |
| KPI Development | Implemented |
| Figma UI/UX Design | Completed |
| Executive Dashboard | Developed |
| Independent Data Quality Validation | Pending |
| SQL Server Reconciliation | Pending |
| User Acceptance Testing | Pending |
| Performance Optimisation | Pending |
| Business Insights Documentation | Pending |
| Tableau Public Deployment | Pending |
| Final Portfolio Release | Pending |

Formal validation and simulated stakeholder acceptance
will be documented before the final project release.

---

## 11. Planned Repository Structure

    Commerce360-Enterprise-Ecommerce-Analytics/
    |
    |-- 01-Business-Documentation/
    |-- 02-Datasets/
    |-- 03-Data-Modelling/
    |-- 04-SQL-Server/
    |-- 05-Tableau/
    |-- 06-Testing-and-UAT/
    |-- 07-Dashboard-Screenshots/
    |-- 08-Business-Insights/
    |-- 09-Deployment/
    |
    |-- README.md
    |-- CHANGELOG.md
    |-- .gitignore

---

## 12. Project Scope

The initial release focuses on executive sales,
profitability, order and session conversion analytics.

### Future Enhancements

- Customer acquisition and retention analytics
- Customer churn analysis
- Cohort analysis
- RFM customer segmentation
- Product performance analytics
- Sales return analytics
- Delivery cost and return impact analysis

Future enhancements may require additional source data
and separate business requirements.

---

## 13. Developer Profile

**Pradeep Kumar**

Business Intelligence & Data Analytics Professional

- Tableau Development
- SQL Server and T-SQL
- Business Intelligence and Data Visualisation
- Data Modelling
- Business Requirements Analysis
- KPI Development and Reporting
- Dashboard UI/UX Design

**Portfolio Brand:** TableauExpertz

[Tableau Public Portfolio](https://public.tableau.com/app/profile/pradeep.kumar2399/vizzes)

---

## 14. Disclaimer

Commerce360 is an independent portfolio project built
using synthetic data to demonstrate enterprise Business
Intelligence development capabilities.

Business requirements, stakeholder roles and approval
processes are simulated for demonstration purposes.

This project does not represent an actual client
implementation or production-certified solution.

---

**Developed by Pradeep Kumar | TableauExpertz**
