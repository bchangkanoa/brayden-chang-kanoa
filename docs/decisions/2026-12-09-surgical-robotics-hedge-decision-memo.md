
# FX Hedging Decision Memo — Surgical Robotics

**To:** Chief Financial Officer (CFO)  
**From:** Treasury Analyst  
**Date:** December 9, 2026  
**Subject:** Recommended FX Hedging Strategy for €9.4 Million Receivable

## A. Exposure Summary

Our company, a U.S.-based surgical robotics manufacturer, expects to receive €9,400,000 from a German hospital group in 365 days. Because the company's functional currency is USD, changes in the EUR/USD exchange rate could significantly affect the dollar value of this receivable.

A depreciation of the euro would reduce the USD proceeds received at settlement, potentially affecting cash flow and financial planning. Conversely, an appreciation of the euro could increase the receivable's USD value.

The objective is to select a hedging strategy that protects the company's expected USD cash flows while considering the trade-offs between certainty, cost, and potential gains from favorable exchange-rate movements.

This recommendation is based on the FX hedging workbook populated with November 17, 2026 market observations and independently reviewed during Stage 5.


## B. Hedge Outcomes

The hedging model evaluated four strategies: a forward contract, a money-market hedge, a currency put option, and remaining unhedged. Each strategy offers a different balance of cash-flow protection, cost, and potential upside.

### Forward Contract

The forward contract guarantees USD proceeds of $11,098,580 at settlement using the assigned forward rate of 1.1807 USD/EUR. This eliminates uncertainty about the receivable's future dollar value and provides the highest proceeds across the model's tested exchange-rate scenarios.

The main disadvantage is that the company cannot benefit from additional euro appreciation beyond the contracted rate.

### Money-Market Hedge

The money-market hedge produces guaranteed proceeds of approximately $10,494,252 by borrowing euros today, converting them into dollars, and investing the USD proceeds until settlement.

Although this strategy eliminates exchange-rate uncertainty, it produces approximately $604,328 less than the forward contract. It also requires borrowing and investing funds, making it more operationally complex.

### Currency Put Option

The put option provides a minimum net USD value of approximately $10,088,619 after accounting for the premium's financing cost.

Unlike the forward contract, the put allows the company to benefit if the euro appreciates. However, this flexibility comes at a cost. The upfront premium is $230,300, increasing to approximately $241,041 when carried to settlement.

The put is therefore attractive when management places significant value on potential euro appreciation, but its guaranteed proceeds are lower than those of the forward contract.

### Unhedged Position

At the current model spot rate of 1.0989 USD/EUR, the unhedged receivable is valued at $10,329,660.

Remaining unhedged avoids direct hedging costs and preserves the full benefit of euro appreciation. However, it also exposes the company to potentially significant losses if the euro depreciates before settlement.

For a company seeking predictable USD cash flows, this uncertainty is a substantial disadvantage.

### Overall Comparison

The forward contract provides the strongest guaranteed USD outcome under the model's assumptions. The money-market hedge offers similar certainty but lower proceeds, while the put option sacrifices some guaranteed value in exchange for upside participation.

The unhedged position provides the greatest exposure to favorable currency movements but also carries the greatest downside exchange-rate risk.


## C. Sensitivity Interpretation

The sensitivity analysis evaluates how changes in the EUR/USD exchange rate affect the company's USD proceeds. The workbook examines 11 scenarios ranging from a 5% depreciation to a 5% appreciation of the euro relative to the November 17 spot rate of 1.0989 USD/EUR.

### EUR Depreciation

If the euro depreciates by 5%, the settlement exchange rate falls to approximately 1.043955 USD/EUR.

Under this scenario, the unhedged receivable declines to $9,813,177. In comparison, the forward contract continues to guarantee $11,098,580, while the money-market hedge provides $10,494,252.

The put option protects against further depreciation by establishing a minimum net value of approximately $10,088,619.

This scenario demonstrates the value of hedging when the company's primary objective is protecting USD cash flows from unfavorable currency movements.

### EUR Appreciation

If the euro appreciates by 5%, the settlement exchange rate increases to approximately 1.153845 USD/EUR.

The unhedged receivable increases to $10,846,143, while the put option produces approximately $10,605,102 after accounting for the premium's financing cost.

The forward and money-market hedges remain fixed at $11,098,580 and $10,494,252, respectively.

Although the put and unhedged strategies benefit from euro appreciation, neither exceeds the forward contract within the workbook's tested scenarios.

### Certainty Versus Flexibility

The forward and money-market hedges provide certainty because their USD proceeds do not depend on the settlement exchange rate.

The put option offers a different trade-off: it establishes a minimum USD value while preserving the ability to benefit from favorable exchange-rate movements. However, the premium reduces net proceeds.

Remaining unhedged offers maximum participation in euro appreciation but provides no protection against depreciation.

For a company prioritizing stable cash flows and predictable financial planning, the forward contract offers the most favorable combination of certainty and modeled proceeds across the tested scenarios.


## D. Recommendation

I recommend that the company use a 365-day forward contract to hedge its €9,400,000 receivable, subject to confirming the availability of the assigned forward rate with the bank.

At the assigned forward rate of 1.1807 USD/EUR, the company would lock in $11,098,580 at settlement. This is approximately $604,328 more than the money-market hedge and $1,009,961 more than the put option's minimum net proceeds.

The forward contract is particularly appropriate because the company's primary objective is protecting its future USD cash flows rather than speculating on exchange-rate movements. Although the put option provides flexibility, the forward offers greater guaranteed proceeds without requiring an upfront option premium.

### Covered Interest Parity Discrepancy

An important consideration is the difference between the assigned bank forward quote and the covered interest parity (CIP) implied forward rate.

| Measure | Value |
|---|---:|
| Assigned bank forward rate | 1.180700 USD/EUR |
| CIP-implied forward rate | 1.116410 USD/EUR |
| Forward-rate difference | 0.064290 USD/EUR |
| Difference on €9,400,000 receivable | $604,326 |
| Parity deviation | 5.44509% |

The assigned forward rate is substantially higher than the theoretical rate implied by the model's interest-rate inputs.

One possible explanation is that the USD and EUR interest rates used in the model are benchmark proxies rather than actual bank borrowing and lending rates. These benchmarks have different market characteristics and maturities, making them imperfect inputs for a covered interest parity comparison.

Additionally, the assigned forward rate was provided as part of the original scenario rather than obtained as a newly verified executable market quote.

The deviation therefore remains classified as INVESTIGATE rather than being treated as an automatic arbitrage opportunity or calculation error.

### Effect on the Recommendation

The parity discrepancy does not change my preferred strategy under the model's assigned inputs. The forward contract still provides the highest guaranteed USD proceeds and the strongest budget certainty.

However, it does affect the conditions under which I would execute the hedge.

Before entering the contract, I would request a current executable forward quote from the bank and verify comparable borrowing and lending rates. If the bank's actual forward quote differs materially from 1.1807, I would recalculate the hedge comparison before making the final execution decision.

Therefore, the recommendation is to pursue the forward hedge while resolving the outstanding parity discrepancy before committing to the transaction.


## E. Executive Justification

The forward contract is the recommended hedging strategy because it provides the strongest combination of cash-flow stability, budget certainty, and financial simplicity under the model's assumptions.

### Cash-Flow Stability and Budget Certainty

The company's primary financial concern is the uncertainty surrounding the USD value of its €9,400,000 receivable. By locking in $11,098,580, the forward contract eliminates the impact of future EUR/USD exchange-rate movements on this transaction.

This certainty allows management to plan future expenditures, operating budgets, and cash requirements without depending on favorable currency movements.

### Liquidity and Financing Considerations

The forward contract does not require the upfront option premium associated with the put hedge. It also avoids the borrowing and investing transactions required by the money-market hedge.

The money-market hedge would produce approximately $604,328 less in guaranteed proceeds under the model's inputs while introducing additional financing and operational requirements.

Therefore, the forward contract offers a relatively straightforward approach to managing the company's currency exposure.

### Optionality and Premium Cost

The primary disadvantage of the forward contract is the loss of potential gains if the euro appreciates substantially before settlement.

A put option would preserve this upside, but the company would pay an upfront premium of $230,300, with an estimated settlement-date financing cost of $241,040.94.

Under the model's tested exchange-rate scenarios, the potential benefit of this flexibility does not justify the lower guaranteed proceeds.

### Final Executive Decision

Based on the November 17, 2026 market observations and the company's assumed preference for predictable USD cash flows, I recommend pursuing a forward contract for the full €9,400,000 receivable.

The assigned forward rate would secure $11,098,580, outperforming the other strategies across the tested scenarios while providing the greatest budget certainty.

However, the recommendation remains conditional on verifying an executable bank forward quote and investigating the material difference between the assigned forward rate and the CIP-implied rate.

If the assigned rate cannot be obtained, treasury should update the model with executable market quotes and reassess the alternatives before entering the hedge.
