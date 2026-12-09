# Stage 5 — FX Hedging Validation Analysis

**Scenario:** Surgical Robotics  
**Course:** FIN 321 — International Finance and Securities  
**Date:** December 9, 2026  
**Exposure:** €9,400,000 receivable due in 365 days

## 1. Independent LLM Execution

For Stage 5, I opened a fresh ChatGPT conversation and provided only my Stage 2 technical specification (Version 0.4) and Stage 4 market-data memo. I asked ChatGPT to independently calculate the hedging outcomes, perform a sensitivity analysis, identify ambiguities, and recommend a hedging strategy.

I did not provide my Excel workbook or correct the LLM during its analysis. The purpose was to determine whether my specification and market-data memo contained enough information for another LLM to reproduce the model independently.

The LLM recommended the forward hedge, estimating guaranteed proceeds of $11,098,580. However, its analysis relied on the November 6 inputs from my original specification rather than the updated November 17 market observations used in my Excel workbook.

The complete, unedited LLM response is preserved in:

`analysis/2026-12-09-surgical-robotics-independent-llm-output.md`

The exact prompt is recorded in `prompt-log.md`.


## 2. Independent LLM vs. Excel Workbook Comparison

The independent LLM used the November 6, 2026 inputs from my Stage 2 specification, while my Excel workbook used updated November 17, 2026 market observations.

### Comparison of Hedge Results

| Strategy | Independent LLM | Excel Workbook | Difference | Diagnosis |
|---|---:|---:|---:|---|
| Forward | $11,098,580 | $11,098,580 | $0 | Match; assigned forward quote remained unchanged. |
| Money Market | $10,550,831 | $10,494,252 | $56,579 | Different market inputs; documentation ambiguity. |
| Put Option (at each model's spot) | $10,245,377 | $10,088,619 | $156,758 | Different spot rates and interest-rate inputs. |
| Unhedged (at each model's spot) | $10,484,760 | $10,329,660 | $155,100 | Different starting spot rates. |
| Call Option (net payoff at spot) | -$437,729 | Not included | N/A | Call reserved for hypothetical payable. |

### Sensitivity Analysis

The independent LLM evaluated terminal exchange rates of 1.05963, 1.11540, and 1.17117 USD/EUR, based on its starting spot rate of 1.1154.

My workbook used a starting spot rate of 1.0989, resulting in the following scenarios:

| Scenario | Workbook S_T | Unhedged | Forward | Money Market | Put |
|---|---:|---:|---:|---:|---:|
| EUR depreciates 5% | 1.043955 | $9,813,177 | $11,098,580 | $10,494,252 | $10,088,619 |
| EUR unchanged | 1.098900 | $10,329,660 | $11,098,580 | $10,494,252 | $10,088,619 |
| EUR appreciates 5% | 1.153845 | $10,846,143 | $11,098,580 | $10,494,252 | $10,605,102 |

The forward hedge produced the highest USD proceeds across all three workbook scenarios.

The primary discrepancy arose because the Stage 2 specification retained the original market inputs, while the Stage 4 memo documented updated results without providing a complete replacement input table.

These tables provide an initial comparison. A further reconciliation at identical terminal exchange rates is required to isolate differences caused by market inputs from potential calculation errors.


## 3. Independent Hand Verification

I independently recalculated three hedge outcomes using the November 17, 2026 market inputs. The calculations below use the named ranges from my technical specification rather than Excel formulas.

### Hand-Verification Table

| Strategy | Calculation | Hand Result | Workbook Result | Status |
|---|---|---:|---:|---|
| Forward | 9,400,000 × 1.1807 | $11,098,580 | $11,098,580 | PASS |
| Money Market | EUR borrowing, USD conversion, and USD investment | $10,494,252 | $10,494,252 | PASS |
| Put Option | EUR proceeds at strike less financed premium | $10,088,619 | $10,088,619 | PASS |

### A. Forward Hedge

Formula: FC_AMT × F0_in

= 9,400,000 × 1.1807

= **$11,098,580**

The forward contract guarantees $11,098,580 regardless of the settlement exchange rate.

### B. Money-Market Hedge

**Step 1: Borrow the present value of the EUR receivable.**

Formula: FC_BORROW = FC_AMT / DF_FC

DF_FC = 1 + R_FC × T_DAYS / BASIS

= 1 + 0.02980937 × 365 / 360

= 1.030223389

FC_BORROW = 9,400,000 / 1.030223389

= **€9,124,234.70**

**Step 2: Convert the borrowed euros into USD.**

Formula: USD_NOW = FC_BORROW × S0_in

= 9,124,234.704932 × 1.0989

= **$10,026,621.52**

**Step 3: Invest the USD proceeds until settlement.**

Formula: USD_NOW × DF_USD

DF_USD = 1 + R_USD × T_DAYS / BASIS

= 1 + 0.046 × 365 / 360

= 1.046638889

USD proceeds = 10,026,621.517250 × 1.046638889

= **$10,494,252.00**

The money-market hedge produces fixed proceeds of $10,494,252, matching my Excel workbook.

### C. Put Option Hedge

Assume settlement exchange rate S_T = 1.0989 USD/EUR.

**Step 1: Calculate the upfront premium.**

Formula: FC_AMT × PREM_PUT

= 9,400,000 × 0.0245

= **$230,300.00**

**Step 2: Calculate the premium's future cost.**

Formula: FV_PREM_PUT = -FC_AMT × PREM_PUT × DF_USD

= -230,300 × 1.046638889

= **-$241,040.94**

**Step 3: Calculate net put proceeds.**

Formula: FC_AMT × MAX(S_T, K_PUT) + FV_PREM_PUT

= 9,400,000 × MAX(1.0989, 1.0989) - 241,040.936111

= 10,329,660 - 241,040.936111

= **$10,088,619.06**

The put option guarantees a minimum of approximately $10,088,619 while allowing participation in favorable EUR appreciation.

### Verification Conclusion

All three hand calculations match the Excel workbook within rounding precision. The differences between the independent LLM and workbook primarily reflect different market-data inputs rather than errors in these three workbook calculations.

Full precision was retained during intermediate calculations, with final USD amounts rounded to the nearest dollar unless otherwise indicated.


## 4. Sensitivity Reconciliation at Identical Exchange Rates

To make a fair comparison, I recalculated my workbook's hedge outcomes using the same three terminal exchange rates selected by the independent LLM.

This separates differences caused by market-data inputs from potential calculation errors.

### Independent LLM Results

| Strategy | S_T = 1.05963 | S_T = 1.11540 | S_T = 1.17117 |
|---|---:|---:|---:|
| Forward | $11,098,580 | $11,098,580 | $11,098,580 |
| Money Market | $10,550,831 | $10,550,831 | $10,550,831 |
| Put Option | $10,245,377 | $10,245,377 | $10,769,615 |
| Unhedged | $9,960,522 | $10,484,760 | $11,008,998 |
| Call Net Payoff | -$437,729 | -$437,729 | $86,509 |

### Excel Workbook Results at the Same Exchange Rates

| Strategy | S_T = 1.05963 | S_T = 1.11540 | S_T = 1.17117 |
|---|---:|---:|---:|
| Forward | $11,098,580 | $11,098,580 | $11,098,580 |
| Money Market | $10,494,252 | $10,494,252 | $10,494,252 |
| Put Option | $10,088,619 | $10,243,719 | $10,767,957 |
| Unhedged | $9,960,522 | $10,484,760 | $11,008,998 |
| Call Net Payoff | -$440,761 | -$285,661 | $238,577 |

The call figures represent standalone option payoffs, not total receivable proceeds. The call is included for completeness but is not a suitable hedge for the company's EUR receivable.

### Discrepancy Diagnosis

**Forward Hedge:** Both models produced $11,098,580 across all scenarios. No discrepancy exists because the assigned forward rate remained unchanged.

**Money-Market Hedge:** The independent LLM calculated $10,550,831 compared with the workbook's $10,494,252, a difference of $56,579. The LLM used the original November 6 market inputs rather than the updated November 17 observations.

**Put Option:** The LLM calculated higher proceeds because its original specification used a different spot rate, put strike, and USD interest rate. The difference was $156,758 in the depreciation scenario and approximately $1,658 in the appreciation scenario. This reflects input differences rather than an established workbook formula error.

**Unhedged Position:** Both models produced identical results when evaluated at the same settlement exchange rates. This confirms that the earlier differences arose from the selection of different sensitivity scenarios.

**Call Option:** The models used different strike prices and premium financing rates. This explains the different standalone call payoffs. The call is not included in the receivable-hedging recommendation.

### Overall Finding

The main issue was a documentation ambiguity between the Stage 2 specification and Stage 4 market-data memo. The specification retained November 6 inputs, while the workbook contained updated November 17 observations.

The independent LLM selected the original inputs rather than reconstructing the updated model. This demonstrates that the two documents were not fully self-contained for reproducing the final live-data analysis.

The forward hedge remained the preferred strategy under both sets of calculations, although the input discrepancies must be acknowledged before making a final recommendation.


## 5. Specification Retrospective

### What the Independent LLM Revealed

The independent LLM execution showed that my technical specification was detailed enough to explain the hedging formulas, but it was not completely clear about which market inputs should be used for the final analysis.

The most significant issue was the difference between the November 6, 2026 inputs in my Stage 2 specification and the updated November 17, 2026 market observations used in my Excel workbook. The LLM relied on the original specification inputs instead of reproducing the updated workbook results.

For example, the LLM calculated money-market proceeds of $10,550,831, while my workbook produced $10,494,252. The difference of $56,579 was primarily caused by the different exchange-rate and interest-rate inputs.

The LLM also calculated different put-option proceeds because the put strike was linked to the starting spot rate. When the spot rate changed, the strike changed as well. This was consistent with the specification's formulas, but the two documents did not clearly establish which market-data date should control the final calculations.

### What I Would Improve in Version 2

If I revised my specification, I would make the following improvements:

1. **Market-data priority:** Explicitly state that the most recent approved market-data memo overrides the original specification's numerical inputs while preserving the formulas and modeling conventions.

2. **Complete updated input table:** Require every market-data memo to include the full set of current input values, named ranges, observation dates, and sources. This would allow another analyst or LLM to reproduce the model without accessing the workbook.

3. **Strike-price clarification:** Explain that the put and call strikes are linked to the current model spot rate rather than permanently fixed at the original November 6 rate.

4. **Interest-rate documentation:** Identify the rate type, maturity, day-count convention, and intended use directly beside each interest-rate input. This would reduce confusion when using benchmark rates that are not executable borrowing or lending quotes.

5. **Validation expectations:** Include a requirement to compare the assigned bank forward rate against the CIP-implied forward and investigate material deviations without automatically treating them as arbitrage opportunities.

### Lessons Learned

The most important lesson was that correct formulas do not guarantee reproducible results. A specification must also establish which inputs are authoritative and how updated market data should be incorporated.

The independent LLM produced a reasonable recommendation, but its calculations did not fully reproduce my live-data workbook. This revealed a documentation weakness rather than proving that either model was automatically correct.

In a professional treasury environment, I would resolve these ambiguities before relying on the model for a financial decision. A stronger Version 2 specification would make the analysis easier to reproduce, audit, and update when market conditions change.


## 6. Covered Interest Parity (CIP) Validation

### Forward Rate Comparison

The assigned bank forward quote was compared with the covered interest parity (CIP) implied forward rate calculated using the November 17, 2026 market observations.

| Item | Value |
|---|---:|
| Assigned bank forward rate | 1.180700 USD/EUR |
| CIP-implied forward rate | 1.116410 USD/EUR |
| Forward-rate gap | 0.064290 USD/EUR |
| USD difference on €9,400,000 | $604,326 |
| Parity deviation | 5.44509% |
| Workbook validation status | INVESTIGATE |

The assigned forward quote is approximately 5.45% higher than the CIP-implied forward rate.

### Explanation of the Difference

The forward-rate difference does not automatically indicate a calculation error or an arbitrage opportunity.

My model uses benchmark interest rates rather than executable bank borrowing and lending rates. The USD and EUR benchmarks also have different market characteristics and maturities, which limits their direct comparability.

Additionally, the assigned forward rate of 1.1807 was provided as part of the original scenario and was not replaced with a newly obtained executable forward quote.

Because of these limitations, the parity deviation remains classified as INVESTIGATE rather than PASS or FAIL.

### Effect on the Recommendation

The forward contract produces guaranteed proceeds of $11,098,580, compared with $10,494,252 from the money-market hedge.

The difference of approximately $604,328 favors the forward contract under the model's assumptions.

However, the unusually large parity deviation raises questions about whether the assigned forward quote would actually be available in the market.

Therefore, I would recommend the forward hedge conditionally, subject to confirming an executable bank quote and obtaining comparable financing rates.

If the bank cannot offer the assigned forward rate, the hedge comparison should be recalculated before executing the transaction.

### Validation Conclusion

The forward-rate parity difference is a material issue that requires investigation, but it does not invalidate the workbook's arithmetic.

The model's forward calculation is correct using the assigned quote. The remaining concern is whether that quote is economically realistic and executable under current market conditions.
