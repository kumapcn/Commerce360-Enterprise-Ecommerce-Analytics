
# 03 - Data Modelling

## Commerce360
### Enterprise E-Commerce Sales & Customer Intelligence

## 1. Data Modelling Overview

Commerce360 implements a multi-fact Tableau data model
to support enterprise sales, profitability, order
performance and digital session conversion analytics.

The architecture preserves the granularity of individual
fact and dimension tables while supporting dynamic
executive reporting.

## 2. Data Model Architecture

### Enterprise Data Model

| Table | Type | Records | Primary Key |
|---|---|---:|---|
| Fact_Orders | Fact | 100,000 | OrderID |
| Fact_OrderLines | Fact | 200,000 | OrderLineID |
| Fact_Sessions | Fact | 2,000,000 | SessionID |
| Dim_Customers | Dimension | 20,000 | CustomerID |
| Dim_Products | Dimension | 500 | ProductID |
| Dim_Date | Dimension | 1,450 | Date |

## 3. Logical Relationships

| Source | Target | Key | Cardinality |
|---|---|---|---|
| Fact_Orders | Fact_OrderLines | OrderID | 1:M |
| Fact_OrderLines | Dim_Products | ProductID | M:1 |
| Fact_Orders | Dim_Customers | CustomerID | M:1 |
| Fact_Orders | Dim_Date | OrderDate = Date | M:1 |
| Fact_Sessions | Dim_Date | SessionDate = Date | M:1 |

Dim_Date acts as a shared dimension connecting
the Orders and Sessions fact bases.

All relationships use Some Records Match pending
independent referential integrity validation.

## 4. Session Conversion Model

A separate analytical data source uses a physical
LEFT JOIN between Fact_Sessions and Fact_Orders
on SessionID.

This preserves both converted and non-converted
sessions.

### Preliminary Tableau Results

| Metric | Result |
|---|---:|
| Total Sessions | 2,000,000 |
| Converted Sessions | 100,000 |
| Non-Converted Sessions | 1,900,000 |
| Overall Conversion Rate | 5.00% |

Independent SQL reconciliation remains pending.

## 5. Dashboard Controls Data Source

A separate Excel helper table supports:

- WTD, MTD, QTD and YTD reporting buttons
- Parameter actions
- Dynamic button states
- Highlight actions
- Show/Hide reporting controls

The helper source is not joined to the fact tables.

## 6. Technical Documentation

Document ID: C360-DM-001

Version: 1.0

Status: Pending simulated approval

- [Data Modelling Documentation - PDF](Commerce360_Data_Modelling_v1.0.pdf)
- [Data Modelling Documentation - Word](Commerce360_Data_Modelling_v1.0.docx)

## 7. Technical Capabilities

- Multi-fact relationship modelling
- Shared dimensions
- Table granularity
- Primary and foreign keys
- Relationship cardinality
- Referential integrity
- Logical relationships
- Physical LEFT JOIN
- Session conversion attribution
- Prevention of duplicate aggregation

## 8. Implementation Evidence

Actual Tableau screenshots will be maintained in
the Screenshots directory.

## 9. Validation Status

Tableau data modelling has been implemented.

Independent SQL validation, KPI reconciliation,
conversion comparison investigation and formal
UAT remain pending.

## Document Owner

Pradeep Kumar | TableauExpertz
