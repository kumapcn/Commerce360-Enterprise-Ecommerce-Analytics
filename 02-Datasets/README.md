
# 02 - Datasets

## Commerce360
### Enterprise E-Commerce Sales & Customer Intelligence

## 1. Dataset Overview

Commerce360 uses a synthetic e-commerce dataset
designed to simulate enterprise-scale transactional
and digital engagement analytics.

- Data classification: Synthetic
- Reporting currency: INR
- Start date: 01 January 2023
- Snapshot date: 20 December 2026
- Total source tables: 6
- Total source records: 2,321,950
- Total source fields: 34

## 2. Source Table Inventory

| Table | Type | Records | Granularity |
|---|---|---:|---|
| Fact_Orders | Fact | 100,000 | One row per order |
| Fact_OrderLines | Fact | 200,000 | One row per order line |
| Fact_Sessions | Fact | 2,000,000 | One row per session |
| Dim_Customers | Dimension | 20,000 | One row per customer |
| Dim_Products | Dimension | 500 | One row per product |
| Dim_Date | Dimension | 1,450 | One row per calendar date |
| **Total** | | **2,321,950** | |

## 3. Data Dictionary

Document ID: C360-DD-001

Version: 1.0

Status: Pending simulated approval

The Data Dictionary documents all 34 source fields
across the six source tables.

It includes:

- Table granularity
- Business field definitions
- Logical data types
- Proposed SQL Server data types
- Primary and foreign key specifications
- Target nullability
- Observed blank counts
- Actual sample values
- Validation rules
- Relationship specifications

[Download Data Dictionary - Excel](Commerce360_Data_Dictionary_v1.0.xlsx)

## 4. Source Dataset

The original dataset is distributed as a compressed
ZIP archive containing six CSV files.

[Download Commerce360 Source Dataset](Commerce360_Data_2026-12-20.zip)

## 5. Data Quality Status

The source CSV headers, record counts, sample values,
blank counts and categorical domains have been inspected.

The following independent checks remain pending:

- Primary key uniqueness
- Foreign key integrity
- Complete date coverage
- Transaction eligibility
- Data type and range validation
- Session attribution validation
- SQL Server KPI reconciliation

## 6. Data Limitations

- All records are synthetic.
- Order statuses represent the latest snapshot.
- Historical order status changes are unavailable.
- DeliveryCharge represents a customer-facing charge,
  not the actual carrier delivery cost.
- Detailed return reasons and return event dates
  are not available.
- Sessions do not contain customer identifiers.

## 7. Data Governance

The dataset is intended for educational and portfolio
demonstration purposes.

SQL Server data types and constraints documented in
the Data Dictionary are proposed technical specifications.

Formal SQL validation and UAT remain pending.

## Document Owner

Pradeep Kumar | TableauExpertz
