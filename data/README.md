
# Data

This directory contains sourced financial data, market observations, and documentation of data provenance used in my accounting and finance projects.

## FX Hedging Project — Surgical Robotics

### Stage 4 — Market Data Memo

The market data memo documents the exchange rates, interest rates, observation dates, and sources used to evaluate foreign exchange hedging strategies for a €9,400,000 receivable.

- [Market Data Memo](2026-11-18-surgical-robotics-market-data-memo.md)

### Data Sources

- European Central Bank (ECB) — EUR/USD exchange rate and euro interest-rate data.
- Federal Reserve Economic Data (FRED) — U.S. Treasury interest-rate data.
- Assigned forward exchange rate — Provided as part of the project scenario.

### Data Validation

The market observations were incorporated into the Excel hedging model and reviewed for consistency with the documented assumptions.

The updated model identified a covered interest parity deviation of approximately 5.44509%, indicating that the assigned forward rate differs materially from the parity-implied rate.

This discrepancy remains documented for investigation before any real-world hedge execution.

## Related Project Files

- [Technical Specification](../capabilities/fx-hedging/spec.md)
- [Excel Hedging Model](../capabilities/fx-hedging/model.xlsx)
- [Validation Analysis](../analysis/2026-12-09-surgical-robotics-validation-analysis.md)
- [CFO Decision Memo](../docs/decisions/2026-12-09-surgical-robotics-hedge-decision-memo.md)
