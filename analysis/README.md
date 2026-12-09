
# Analysis

This directory contains financial analysis, model validation, audit findings, and supporting evidence for my accounting and finance projects.

## FX Hedging Project — Surgical Robotics

The FX Hedging Project evaluates strategies for managing a €9,400,000 foreign currency receivable due in 365 days.

### Stage 3 — Model Build and Audit

- [Build and Audit Analysis](2026-11-18-surgical-robotics-build-audit-analysis.md) — Documents the Excel model review, calculation checks, and identified issues.

### Stage 5 — Independent Validation

- [Independent LLM Output](2026-12-09-surgical-robotics-independent-llm-output.md) — Preserves the independent AI-generated hedging calculations.
- [Validation Analysis](2026-12-09-surgical-robotics-validation-analysis.md) — Compares the independent LLM results against the Excel model, documents hand calculations, and explains discrepancies.

### Key Findings

- The forward hedge produces $11,098,580 using the assigned forward rate.
- The money-market hedge produces approximately $10,494,252 using the updated workbook inputs.
- The currency put option establishes a minimum net value of approximately $10,088,619.
- Differences between the independent LLM output and workbook were traced to inconsistent input assumptions.
- The updated analysis identified a covered interest parity deviation of approximately 5.44509%, requiring verification of the forward quote before execution.

## Project Documentation

- [Technical Specification](../capabilities/fx-hedging/spec.md)
- [Excel Hedging Model](../capabilities/fx-hedging/model.xlsx)
- [Market Data Memo](../data/2026-11-18-surgical-robotics-market-data-memo.md)
- [CFO Decision Memo](../docs/decisions/2026-12-09-surgical-robotics-hedge-decision-memo.md)
