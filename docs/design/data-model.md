# OwoPay Data Model Documentation

## 1. Overview

OwoPay uses a PostgreSQL-based analytical warehouse to transform operational transaction data into structured, tested and business-ready datasets.

The warehouse follows a dimensional modelling approach, using a star schema centred on the transaction fact table.

The data pipeline has four main layers:

1. **Raw:** Copies of the operational PostgreSQL tables.
2. **Staging:** Cleaned, renamed and typed views created with dbt.
3. **Snapshots:** Historical versions of customer records.
4. **Marts:** Dimension tables, the transaction fact table and analytical summary tables.

The warehouse is stored in the `dw` PostgreSQL database.

## Grain

The grain of the `fct_transactions` fact table is **one row per unique transaction (`txn_id`)**.

Each record represents a single transaction, not an individual transaction event or an aggregated group of transactions. The `txn_id` uniquely identifies each transaction and prevents duplicate transaction records in the fact table.

The fact table connects transactions to the relevant dimensions, including date, customer, merchant, and agent.

The `mart_daily_txn_summary` model has a different grain: **one row per business date and the grouping dimensions used in the daily summary**. It aggregates transaction counts and monetary values for reporting.

This distinction ensures that transaction-level analysis remains available while daily reporting can use pre-aggregated results.

## 2. Data flow

The overall data flow is:

```text
OwoPay OLTP Database
        |
        v
   Extraction
        |
        v
    dw.raw
        |
        v
   dbt Staging
        |
        +----------------------+
        |                      |
        v                      v
  Customer Snapshot       Other Staging Views
        |                      |
        v                      |
  dim_customer                |
        |                      |
        +----------+-----------+
                   |
                   v
             marts schema
                   |
          +--------+---------+
          |                  |
          v                  v
    fct_transactions    Dimension Tables
          |
          v
 mart_daily_txn_summary
```

The extraction process is implemented in:

`ingestion/batch/extract_to_dw.py`

dbt manages transformations, snapshots, models and data tests.

## 3. Entity Relationship Diagram (ERD)

The following diagram represents the analytical star schema.

```mermaid
erDiagram
    DIM_DATE ||--o{ FCT_TRANSACTIONS : dates
    DIM_CUSTOMER ||--o{ FCT_TRANSACTIONS : identifies
    DIM_MERCHANT ||--o{ FCT_TRANSACTIONS : receives
    DIM_AGENT ||--o{ FCT_TRANSACTIONS : processes

    DIM_DATE {
        integer date_key PK
        date date_day
        string day_name
        integer iso_day_of_week
        boolean is_weekend
        boolean is_salary_window
        date month_start
        integer year
    }

    DIM_CUSTOMER {
        string customer_key PK
        string customer_id
        integer version_number
        integer kyc_tier
        string state
        string signup_channel
        timestamp valid_from
        timestamp valid_to
        boolean is_current
    }

    DIM_MERCHANT {
        string merchant_key PK
        string merchant_id
        string business_name
        string category
        string state
        timestamp created_at
    }

    DIM_AGENT {
        string agent_key PK
        string agent_id
        string business_name
        string state
        timestamp created_at
    }

    FCT_TRANSACTIONS {
        uuid txn_id PK
        integer date_key FK
        string customer_key FK
        string merchant_key FK
        string agent_key FK
        string channel
        string status
        bigint amount_kobo
        timestamp created_at
        date wat_day
    }
```

The fact table is at the centre of the star schema. It connects transactions to the date, customer, merchant and agent dimensions.

Merchant and agent relationships are optional because not every transaction involves a merchant or an agent.

## 4. Fact table

### `marts.fct_transactions`

**Grain:** One row per unique transaction (`txn_id`), representing its latest available status.

The fact table is the central analytical table for transaction reporting.

| Column | Description |
|---|---|
| `txn_id` | Unique transaction identifier |
| `date_key` | Foreign key to the date dimension |
| `customer_key` | Foreign key to the customer dimension |
| `merchant_key` | Foreign key to the merchant dimension; nullable |
| `agent_key` | Foreign key to the agent dimension; nullable |
| `channel` | Transaction channel |
| `status` | Latest available transaction status |
| `amount_kobo` | Transaction amount in whole kobo |
| `created_at` | Transaction creation timestamp in UTC |
| `wat_day` | Lagos business date |

The transaction fact is built from `staging.stg_transactions`.

It uses left joins to connect transactions to their dimensions. Customer matching is based on the transaction timestamp and the validity period of the customer dimension record.

The fact table also has an index on `date_key` to support date-based analytical queries.

## 5. Dimension tables

### 5.1 `marts.dim_customer`

**Grain:** One row per customer per historical version.

This dimension uses Slowly Changing Dimension Type 2 (SCD Type 2).

Customer information can change over time, particularly:

- KYC tier.
- State of residence.

The dbt snapshot `snap_customers` captures changes using the timestamp strategy on `updated_at`.

Each customer version contains:

| Column | Description |
|---|---|
| `customer_key` | Surrogate key for each customer version |
| `customer_id` | Original customer identifier |
| `version_number` | Sequential version number |
| `kyc_tier` | Customer's KYC level |
| `state` | Customer's state |
| `signup_channel` | Original signup channel |
| `valid_from` | Beginning of the version's validity |
| `valid_to` | End of the version's validity |
| `is_current` | Indicates whether the version is current |

The first available customer version is backdated to `1900-01-01` so that older transactions can still match a customer version.

A transaction is associated with the customer version valid when the transaction occurred.

This preserves historical customer attributes for analytical reporting.

Personal information such as full name, phone number and BVN is excluded from this dimension.

### 5.2 `marts.dim_merchant`

**Grain:** One row per merchant.

This dimension uses Slowly Changing Dimension Type 1 (SCD Type 1).

Merchant attributes include:

- Merchant ID.
- Business name.
- Business category.
- State.
- Creation timestamp.

Changes overwrite the existing merchant attributes rather than creating historical versions.

A surrogate key, `merchant_key`, is generated using `dbt_utils.generate_surrogate_key`.

### 5.3 `marts.dim_agent`

**Grain:** One row per agent banking point.

This dimension also uses Slowly Changing Dimension Type 1 (SCD Type 1).

Attributes include:

- Agent ID.
- Business name.
- State.
- Creation timestamp.

The `agent_key` is generated using `dbt_utils.generate_surrogate_key`.

Transactions that do not involve agents have an empty agent key.

### 5.4 `marts.dim_date`

**Grain:** One row per calendar day.

This is a generated dimension covering 1 January 2025 through 31 December 2027.

It provides useful calendar attributes:

- Date key.
- Calendar date.
- Day name.
- ISO day of week.
- Weekend indicator.
- Salary-window indicator.
- Month start.
- Year.

The salary-window indicator is true when the calendar day is 25 or later.

The date dimension supports reporting by business day, weekday, month and salary period.

## 6. Analytical mart

### `marts.mart_daily_txn_summary`

**Grain:** One row per Lagos business day, transaction channel and transaction status.

This model provides pre-aggregated transaction information for financial reporting and dashboard queries.

| Column | Description |
|---|---|
| `wat_day` | Lagos business date |
| `day_name` | Name of the day |
| `is_weekend` | Indicates whether the day is a weekend |
| `is_salary_window` | Indicates whether the day is within the salary window |
| `channel` | Transaction channel |
| `status` | Transaction status |
| `txns` | Number of transactions |
| `amount_kobo` | Total transaction amount in kobo |
| `amount_naira` | Total transaction amount converted to naira |

The model aggregates data from `fct_transactions` and joins to `dim_date`.

It reduces the amount of data scanned when answering common daily reporting questions.

## 7. Source and staging layer

The raw layer contains copies of four operational tables:

| Raw table | Description |
|---|---|
| `raw.transactions` | Transaction records, including Lagos business day and extraction timestamp |
| `raw.customers` | Customer records |
| `raw.merchants` | Merchant records |
| `raw.agents` | Agent records |

The staging layer contains the corresponding dbt views:

| Staging model | Source |
|---|---|
| `staging.stg_transactions` | `raw.transactions` |
| `staging.stg_customers` | `raw.customers` |
| `staging.stg_merchants` | `raw.merchants` |
| `staging.stg_agents` | `raw.agents` |

Staging models rename and type fields where necessary.

They do not perform joins or filter out source records.

Customer personal information, including full name, phone number and BVN, is deliberately excluded from `stg_customers` and all downstream analytical models.

## 8. Dimension modelling decisions

| Dimension | Modelling strategy | Reason |
|---|---|---|
| Customer | Type 2 | Preserve historical KYC tier and state changes |
| Merchant | Type 1 | Current merchant attributes are sufficient for the current reporting requirements |
| Agent | Type 1 | Current agent attributes are sufficient for the current reporting requirements |
| Date | Generated dimension | Provides consistent calendar attributes for reporting |

The transaction fact table uses surrogate dimension keys rather than relying exclusively on operational identifiers.

This supports consistent joins and historical customer analysis.

## 9. Data conventions and standards

### 9.1 Financial values

All monetary amounts are stored as whole-number kobo using `BIGINT`.

The conversion rule is:

`₦1 = 100 kobo`

Amounts remain in kobo throughout staging and fact modelling.

Conversion to naira happens in the final analytical summary using the `kobo_to_naira` dbt macro.

Floating-point types are avoided for stored monetary amounts to prevent precision issues.

### 9.2 Time and business dates

Timestamps are stored in UTC using PostgreSQL `timestamptz`.

The business day is based on Lagos time (WAT, UTC+1).

The `wat_day` field identifies the Lagos business date assigned during extraction.

This ensures that daily reporting follows Nigerian business dates rather than UTC calendar dates.

### 9.3 Identifiers

Operational identifiers are retained for traceability.

Warehouse surrogate keys are generated for dimension records.

The transaction UUID, `txn_id`, uniquely identifies each transaction in the fact table.

### 9.4 Personal data protection

Customer full names, phone numbers and BVNs are considered personal data.

They are retained in the operational and raw customer records but excluded from the staging and analytical models.

The warehouse therefore exposes only the customer attributes required for analysis.

## 10. Data quality and validation

The dbt project implements data quality checks to maintain the reliability of the warehouse.

Key validations include:

- Unique and non-null transaction identifiers.
- Non-null customer identifiers.
- Valid transaction channels.
- Valid transaction statuses.
- Positive transaction amounts.
- Valid transaction timestamps.
- Unique dimension surrogate keys.
- Referential integrity between facts and dimensions.
- Reconciliation of transaction counts and monetary totals between raw and fact tables.
- Unique combinations of date, channel and status in the daily summary mart.

The reconciliation test is implemented in:

`dbt/tests/assert_fct_reconciles_to_raw.sql`

The project also validates historical customer versions through the customer snapshot and Type 2 customer dimension.

## 11. Model lineage and execution

The main transformation sequence is:

```text
raw.transactions
       |
       v
staging.stg_transactions
       |
       v
marts.fct_transactions
       |
       v
marts.mart_daily_txn_summary
```

Customer history follows:

```text
raw.customers
       |
       v
staging.stg_customers
       |
       v
snapshots.snap_customers
       |
       v
marts.dim_customer
       |
       v
marts.fct_transactions
```

Merchant, agent and date dimensions also feed into the transaction fact table.

The models and tests are executed through dbt:

```powershell
make dbt ARGS="deps"
make dbt ARGS="build"
```

Airflow provides orchestration and scheduling for the pipeline through the OwoPay DAGs.

## 12. Conclusion

The OwoPay warehouse uses a dimensional model centred on a transaction-level fact table.

The design preserves transaction detail, captures customer history, supports financial reconciliation and provides pre-aggregated reporting through the daily transaction summary mart.

The separation of raw, staging, snapshots and marts provides a structured approach to data ingestion, transformation, historical tracking and analytical reporting.

The resulting warehouse is designed to support reliable and consistent business intelligence for OwoPay.