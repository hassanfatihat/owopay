# ADR-002: Fact Transactions Table Grain

- **Status:** Accepted
- **Date:** 2026-11-29
- **Decision makers:** OwoPay data engineering project team
- **Decision:** One row per transaction, representing its latest status.

## Context

OwoPay needs a reliable analytical warehouse that supports transaction reporting, financial reconciliation, customer analysis and operational monitoring.

The central fact table, `marts.fct_transactions`, is designed to store transaction-level information and connect transactions to the relevant customer, merchant, agent and date dimensions.

A key design decision is determining the grain of this fact table. Grain defines exactly what one row in a fact table represents.

The transaction source contains one current record per transaction. Transaction statuses include `settled`, `failed` and `pending`. The warehouse must preserve transaction-level detail while supporting accurate counts and financial aggregations.

Three possible approaches were considered.

## Options considered

### Option 1: One row per transaction, in its latest status (Selected)

Each row in `fct_transactions` represents one unique transaction, with its latest available status.

The transaction ID (`txn_id`) identifies each row. The table stores the transaction amount, channel, status, creation timestamp, Lagos business day and foreign keys to the relevant dimensions.

**Advantages:**
- Maintains transaction-level detail.
- Prevents transaction counts from being inflated by multiple status events.
- Supports financial reconciliation against the raw transaction records.
- Supports analysis by customer, merchant, agent, date, channel and status.
- Makes it possible to investigate individual transactions.
- Keeps the fact table straightforward to query.

**Disadvantages:**
- Does not preserve every intermediate transaction status change.
- Historical status-event analysis requires a separate event-level model.

### Option 2: One row per transaction status event

Each row represents an individual status event, such as `initiated`, `authorised`, `settled` or `failed`.

A single transaction can therefore produce multiple rows.

**Advantages:**
- Preserves the complete transaction lifecycle.
- Supports analysis of status transitions.
- Makes it possible to measure processing delays and identify failed stages.

**Disadvantages:**
- A transaction appears multiple times.
- Counting rows would overstate the number of transactions.
- Financial amounts could be double-counted when aggregated without additional logic.
- Requires more complex queries to determine the latest status and calculate transaction-level metrics.

This option is useful for event analytics but is not suitable as the primary transaction fact table for the current Week 5 reporting requirements.

### Option 3: One row per day, channel and status

Each row represents an aggregate of transactions grouped by Lagos business day, channel and status.

**Advantages:**
- Produces a smaller dataset.
- Supports fast daily financial reporting.
- Reduces the amount of data scanned by dashboards.

**Disadvantages:**
- Removes individual transaction details.
- Makes transaction-level investigation difficult.
- Limits analysis by customer, merchant and agent.
- Requires access to another detailed table for reconciliation and drill-down.

This option is useful as a reporting mart but should not replace the central transaction fact table.

## Decision

We selected **Option 1: One row per transaction, in its latest status**.

The grain of `marts.fct_transactions` is:

> One row per unique transaction (`txn_id`), representing the transaction's latest available status.

This decision is implemented in:

`dbt/models/marts/core/fct_transactions.sql`

The model reads from `staging.stg_transactions` and joins the transaction records to the warehouse dimensions.

The joins use the following keys:

- `date_key` → `dim_date.date_key`
- `customer_key` → `dim_customer.customer_key`
- `merchant_key` → `dim_merchant.merchant_key`
- `agent_key` → `dim_agent.agent_key`

Customer matching is time-aware. The transaction is linked to the customer version whose validity period contains the transaction's `created_at` timestamp.

Left joins are used to retain transaction records even when optional merchant or agent information is absent. Customer matching is required and validated through data tests.

## Consequences

### Positive consequences

- Transaction counts remain accurate because each transaction is represented once.
- Financial totals can be reconciled against the raw transaction table.
- Analysts can drill down from daily summaries to individual transactions.
- The fact table supports multiple analytical dimensions.
- The model is easier to understand and maintain.

### Trade-offs

- Intermediate transaction status changes are not stored in this fact table.
- Event-level analysis will require a separate fact or event model.
- Daily reporting requires aggregation from the transaction fact or use of a precomputed mart.

## Validation

The decision is validated through dbt tests and the Week 5 project checks.

The following checks support this design:

1. `unique` and `not_null` tests on `fct_transactions.txn_id`.
2. Relationship tests between the fact table and its dimensions.
3. `assert_fct_reconciles_to_raw`, which checks transaction counts and total kobo amounts against the raw data.
4. `make check-w5`, which verifies that the fact table reconciles with the raw transaction records.

The daily summary mart, `marts.mart_daily_txn_summary`, provides aggregated reporting at the grain of one Lagos business day, channel and status.

## Future considerations

If OwoPay needs to analyse transaction processing time, status transitions, duplicate events or the full transaction lifecycle, an additional event-level model can be introduced.

The existing transaction fact table will remain the authoritative source for transaction-level financial reporting.