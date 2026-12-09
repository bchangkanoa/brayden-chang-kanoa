# Stage 5 — Independent FX Hedging Analysis and Decision Memo

**Project:** Surgical Robotics FX Hedging  
**Course:** FIN 321 — International Finance and Securities  
**Company:** U.S. Surgical Robotics Manufacturer  
**Exposure:** €9,400,000 Receivable  
**Settlement:** 365 Days  
**Sources:** Model Specification (Version 0.4) and Market Data Memo (November 18, 2026)

## 1. Executive Summary

Based on the model specification and market-data memo, I recommend using a forward contract to hedge the €9,400,000 receivable from the German hospital group.

The forward contract guarantees $11,098,580 at settlement, eliminating exchange-rate uncertainty. The forward also provides higher guaranteed proceeds than the money-market hedge and outperforms the other strategies across the three selected sensitivity scenarios.

Although the put option provides downside protection while preserving potential upside, its premium reduces net proceeds. The call option is not appropriate for the company's existing receivable because it is designed to protect a foreign-currency payable.

## 2. Inputs and Assumptions

The following inputs are taken from the November 6 model specification:

- Foreign currency receivable: €9,400,000
- Spot exchange rate: 1.1154 USD/EUR
- Forward exchange rate: 1.1807 USD/EUR
- USD annual interest rate: 3.890%
- EUR annual interest rate: 3.248%
- Settlement period: 365 days
- Day-count basis: 360 days
- Put strike price: 1.1154 USD/EUR
- Call strike price: 1.1154 USD/EUR
- Put premium: $0.0245/EUR
- Call premium: $0.0448/EUR

The analysis assumes simple interest, full-notional hedging, and a single settlement date. Option premiums are paid upfront and accumulated to maturity using the USD interest rate.

Transaction costs, taxes, counterparty risk, and bid–ask spreads are excluded.

The market-data memo reports results using November 17 market observations, while the specification contains November 6 inputs. Therefore, the independent calculations below use the specification inputs, with the memo's results identified separately.

## 3. Independent Hedging Calculations

### A. Forward Hedge

Formula:

USD Proceeds = EUR Receivable × Forward Rate

Calculation:

= €9,400,000 × 1.1807

**Forward Hedge Proceeds = $11,098,580**

The forward contract guarantees this amount regardless of the future EUR/USD exchange rate.

### B. Money-Market Hedge

The money-market hedge involves borrowing euros today, converting them into USD, and investing the USD proceeds until settlement.

Step 1: Calculate accumulation factors.

USD Accumulation Factor:

= 1 + (0.0389 × 365/360)

= 1.039440278

EUR Accumulation Factor:

= 1 + (0.03248 × 365/360)

= 1.032931111

Step 2: Calculate EUR borrowing.

= €9,400,000 / 1.032931111

= €9,100,316.47

Step 3: Convert borrowed euros into USD.

= €9,100,316.47 × 1.1154

= $10,150,492.99

Step 4: Invest USD until maturity.

= $10,150,492.99 × 1.039440278

**Money-Market Hedge Proceeds = $10,550,831.25**

The market-data memo reports $10,494,252 using the updated November 17 inputs.

### C. Put Option

The put option allows the company to sell euros at the strike price while benefiting from favorable exchange-rate movements.

Step 1: Calculate upfront premium.

= €9,400,000 × $0.0245

= $230,300

Step 2: Calculate premium accumulated to maturity.

= $230,300 × 1.039440278

= $239,383.10

Step 3: Calculate net proceeds.

Formula:

Net Put Proceeds = €9,400,000 × MAX(S_T, 1.1154) − $239,383.10

At S_T = 1.1154:

= €9,400,000 × 1.1154 − $239,383.10

**Put Option Net Proceeds = $10,245,376.90**

This is also the minimum net proceeds provided by the put under the stated assumptions.

The market-data memo reports $10,088,619.06 at its spot-rate scenario using the updated workbook inputs and an accumulated premium.

### D. Call Option

The call option gives the holder the right to purchase euros at the strike price.

Step 1: Calculate upfront premium.

= €9,400,000 × $0.0448

= $421,120

Step 2: Calculate premium accumulated to maturity.

= $421,120 × 1.039440278

= $437,729.09

Step 3: Calculate net call payoff.

Formula:

Net Call Payoff = €9,400,000 × MAX(S_T − 1.1154, 0) − $437,729.09

At S_T = 1.1154:

= $0 − $437,729.09

**Net Call Payoff = −$437,729.09**

This represents the call option's standalone net payoff rather than total receivable proceeds.

The call option is not an appropriate standalone hedge for the existing EUR receivable. The specification reserves it for a hypothetical foreign-currency payable.

### E. Unhedged Position

Without a hedge, the company converts the €9,400,000 receivable at the prevailing exchange rate at settlement.

Formula:

USD Proceeds = €9,400,000 × S_T

At S_T = 1.1154:

= €9,400,000 × 1.1154

**Unhedged Proceeds = $10,484,760**

Unlike the forward or money-market hedge, this amount is not guaranteed.

## 4. Sensitivity Analysis

Three terminal exchange-rate scenarios were selected from the specification's ±5% sensitivity range.

- Scenario 1: EUR depreciates 5%, S_T = 1.05963
- Scenario 2: EUR remains unchanged, S_T = 1.11540
- Scenario 3: EUR appreciates 5%, S_T = 1.17117

All amounts are rounded to the nearest dollar.

| Strategy | EUR −5% | Unchanged | EUR +5% |
|---|---:|---:|---:|
| Forward | $11,098,580 | $11,098,580 | $11,098,580 |
| Money Market | $10,550,831 | $10,550,831 | $10,550,831 |
| Put Option | $10,245,377 | $10,245,377 | $10,769,615 |
| Unhedged | $9,960,522 | $10,484,760 | $11,008,998 |
| Call Net Payoff Only | −$437,729 | −$437,729 | $86,509 |

The forward contract provides the highest USD proceeds across all three scenarios.

The money-market hedge also provides fixed proceeds, but its guaranteed amount is lower.

The put option protects the company from euro depreciation while allowing additional proceeds if the euro appreciates.

The unhedged position benefits fully from euro appreciation but exposes the company to unfavorable currency movements.

The call option provides a positive net payoff only when euro appreciation is sufficient to offset the premium. However, it is not an appropriate standalone hedge for this receivable.

Under the specification's inputs, the put option only exceeds the forward contract when the terminal exchange rate rises above approximately 1.206166 USD/EUR.

## 5. Covered Interest Parity Validation

Covered interest parity provides a theoretical forward exchange rate based on the current spot rate and interest rates.

Formula:

Implied Forward = Spot Rate × (USD Accumulation Factor / EUR Accumulation Factor)

Calculation:

= 1.1154 × (1.039440278 / 1.032931111)

**Implied Forward Rate = 1.122429 USD/EUR**

The assigned forward exchange rate is 1.1807 USD/EUR.

Parity Deviation:

= [(1.1807 − 1.122429) / 1.122429] × 100

**Parity Deviation = 5.19152%**

The market-data memo reports a CIP-implied forward rate of 1.116410 and a parity deviation of 5.44509% using the updated November 17 inputs.

Both calculations indicate that the assigned forward quote is above the theoretical forward rate.

However, the specification explains that the USD and EUR interest rates are benchmark proxies with different market characteristics and maturities. Therefore, the deviation should be investigated rather than automatically classified as an arbitrage opportunity or calculation error.

The workbook's INVESTIGATE flag should remain until comparable executable financing rates can be obtained.

## 6. Missing Information and Ambiguities

Several issues were identified during the independent validation.

**1. Different Market Reference Dates**

The specification contains November 6, 2026 inputs, while the market-data memo reports November 17, 2026 observations. This creates differences between independently calculated and workbook-reported results.

**2. Missing Updated Input Values**

The market-data memo reports updated workbook results but does not provide a complete table of November 17 market inputs. Therefore, the updated results cannot be fully reproduced independently from the two documents alone.

**3. Interest Rate Limitations**

The USD and EUR rates are benchmark proxies rather than executable borrowing and lending quotes. Actual money-market hedge proceeds could differ.

**4. Put Premium Treatment**

The market-data memo identifies a $10,740.94 difference between the Excel workbook and the professor's FX Hedging Lab. The difference results from the workbook accumulating the upfront premium to maturity, while the lab deducts the original premium.

The workbook's method is consistent with the model specification.

**5. Call Option Applicability**

The call option is included in the specification for a hypothetical payable rather than the company's actual EUR receivable. Therefore, it should not be treated as an equivalent receivable-hedging alternative.

**6. Missing Probability Assumptions**

The documents do not provide probabilities for future exchange-rate scenarios. Consequently, expected proceeds cannot be calculated without additional assumptions.

**7. Excluded Transaction Costs and Risks**

The model excludes transaction fees, bid–ask spreads, taxes, and counterparty risk. These factors could influence the final decision in an actual treasury environment.

## 7. Recommendation to the CFO

I recommend using the 365-day forward contract to hedge the €9,400,000 receivable.

The forward contract guarantees $11,098,580 at settlement and eliminates uncertainty surrounding the future EUR/USD exchange rate.

The market-data memo reports that the forward produces $604,328 more than the money-market hedge. Additionally, the independent sensitivity analysis demonstrates that the forward provides the highest proceeds across all three selected terminal exchange-rate scenarios.

Although the put option allows the company to benefit from euro appreciation, its premium reduces the net proceeds. The euro would need to appreciate substantially before the put option could outperform the forward contract.

The unhedged position exposes the manufacturer to unnecessary exchange-rate uncertainty, while the call option does not provide appropriate protection for the existing receivable.

The main disadvantage of the forward contract is that the company sacrifices potential gains if the euro appreciates significantly. However, the certainty of receiving $11,098,580 outweighs this disadvantage when prioritizing stable USD cash flows.

Before executing the hedge, treasury should confirm the availability of the assigned forward rate and investigate the outstanding covered interest parity deviation.

## 8. Conclusion

Based on the independent calculations, the forward contract is the preferred strategy for managing the manufacturer's €9,400,000 foreign-currency receivable.

It provides guaranteed proceeds of $11,098,580, eliminates adverse exchange-rate exposure, and produces the highest USD proceeds across the three selected sensitivity scenarios.

The analysis also identified differences between the specification and market-data memo, primarily involving observation dates and updated market inputs. These inconsistencies should be reconciled before final implementation.

Overall, the forward hedge offers the strongest combination of cash-flow certainty, favorable proceeds, and simplicity for the manufacturer's foreign-currency exposure.

**Sources Used:**
- Surgical Robotics — FX Transaction Hedge Model, Technical Specification, Version 0.4.
- Surgical Robotics — Market Data Memo, November 18, 2026.

No external information was used. Independent calculations were based on the specification's November 6 inputs, and updated workbook results were identified separately where reported in the market-data memo.
