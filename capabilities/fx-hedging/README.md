
# FX Hedging

This project analyzes foreign exchange risk for a U.S. surgical robotics manufacturer expecting to receive €9,400,000 from a German hospital group in 365 days.

The project compares forward contracts, money-market hedges, currency put options, and an unhedged position to evaluate their effectiveness in managing exchange-rate risk.

## Stage 1 — Executive Brief

The executive brief introduces the foreign currency exposure, identifies potential hedging strategies, and establishes the initial financial decision.

- [Executive Brief](../../docs/briefs/2026-10-29-surgical-robotics-hedge-brief.md)

## Stage 2 — Model Specification

The technical specification outlines the model's inputs, assumptions, calculations, outputs, sensitivity analysis, and validation checks.

- [Technical Specification](spec.md)
- [AI Prompt Log](prompt-log.md)

## Stage 3 — AI-Assisted Build and Audit

The Excel hedging model was developed with ChatGPT assistance using the Stage 2 technical specification.

The workbook contains eight worksheets, named ranges, formula-driven hedge calculations, sensitivity analysis, and validation checks.

The initial audit identified an interest-rate parity deviation of approximately 4.94%, which was flagged for investigation.

- [Excel Hedging Model](model.xlsx)
- [Stage 3 Audit Report](../../analysis/2026-11-18-surgical-robotics-build-audit-analysis.md)

## Stage 4 — Market Data and Validation

Stage 4 documented the market observations, data sources, and updated interest-rate assumptions used in the financial model.

The analysis identified an interest-rate parity deviation of approximately 5.44509% using the updated inputs. The discrepancy remained flagged because the assigned forward quote differed materially from the covered interest parity implied rate.

- [Market Data Memo](../../data/2026-11-18-surgical-robotics-market-data-memo.md)

## Stage 5 — Independent Validation and CFO Recommendation

Stage 5 independently evaluated the hedging strategies using a separate ChatGPT analysis, compared the results against the Excel workbook, and performed manual calculation checks.

The final CFO decision memo recommends the forward contract because it provides predictable USD proceeds of $11,098,580, conditional on confirming that the quoted forward rate is executable.

- [Independent LLM Analysis](../../analysis/2026-12-09-surgical-robotics-independent-llm-output.md)
- [Validation Analysis](../../analysis/2026-12-09-surgical-robotics-validation-analysis.md)
- [CFO Decision Memo](../../docs/decisions/2026-12-09-surgical-robotics-hedge-decision-memo.md)

## Project Status

All five stages of the FX Hedging Project have been completed. The forward-rate parity discrepancy remains documented as an issue requiring verification before any real-world hedge execution.
