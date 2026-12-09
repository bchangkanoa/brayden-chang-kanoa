# Prompt Log

## 2026-10-06

**What I asked:**  
Set up the required structure and AI convention files for my public GitHub portfolio repository.

**What was produced:**  
Created the portfolio folder structure, AGENTS.md, CLAUDE.md, .gitignore, and prompt-log.md. AGENTS.md was tailored to my accounting, finance, international business, and data analytics background.

**What was wrong and how it was caught:**  
No errors identified during review.

## Stage 5 — Independent LLM Execution (2026-12-09)

**Tool Used:** ChatGPT (fresh conversation)

**Documents Provided:**
- Stage 2: `spec.md` (Version 0.4)
- Stage 4: `2026-11-18-surgical-robotics-market-data-memo.md`

**Prompt Used:**

> Using only the two attached documents (the model specification and market-data memo), independently compute the complete FX hedging analysis for the scenario.
>
> Calculate the outcomes for all strategies specified in the documents, including the forward hedge, money-market hedge, put option, call option, and unhedged position.
>
> Show all calculations, formulas, assumptions, and numerical results. Include a sensitivity analysis using 3 different terminal exchange rates (S_T).
>
> Identify any missing information or ambiguities in the documents. Based on your calculations, recommend one hedging strategy and explain your reasoning.
>
> Do not use outside information or assume missing inputs without explicitly identifying those assumptions.

**AI Output:** `analysis/2026-12-09-surgical-robotics-independent-llm-output.md`

**Purpose:** Independently execute the hedge analysis using only the specification and market-data memo, without supplying workbook results or correcting the LLM during execution.

**Validation Status:** Pending comparison with the Excel workbook and independent hand calculations.
