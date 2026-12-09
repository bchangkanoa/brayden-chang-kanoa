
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

**Validation Status:** Completed. The independent LLM results were compared against the Excel workbook and hand calculations. Differences were documented in the Stage 5 validation analysis.

**What was wrong and how it was caught:**  
The independent LLM used older specification inputs rather than the updated market observations reflected in the workbook. This produced differences in the money-market hedge, put option, and sensitivity results. The discrepancies were identified by comparing the calculations against the workbook and reviewing the input assumptions.

## Stage 5 — Validation Analysis Assistance (2026-12-09)

**Tool Used:** ChatGPT (existing project conversation)

**What I asked:**  
Help compare the independent LLM calculations against my Excel workbook, identify differences, perform hand verification of hedge outcomes, and organize the results into a Stage 5 validation analysis.

**What was produced:**  
A validation analysis documenting the forward hedge, money-market hedge, put option, call option, and unhedged position. The analysis included calculation checks, sensitivity comparisons, identified discrepancies, and a retrospective review of the model specification.

**What was wrong and how it was caught:**  
Differences between the independent LLM output and workbook were identified through comparison of the underlying exchange rates, interest rates, option assumptions, and calculation methods. The assigned forward rate also remained inconsistent with the covered interest parity implied rate.

**Output:** `analysis/2026-12-09-surgical-robotics-validation-analysis.md`

## Stage 5 — CFO Decision Memo Assistance (2026-12-09)

**Tool Used:** ChatGPT

**What I asked:**  
Help organize the validated hedging results into a professional CFO decision memo explaining the exposure, strategy outcomes, sensitivity analysis, recommendation, and executive justification.

**What was produced:**  
A CFO decision memo recommending the forward hedge, subject to verifying the executable forward quote. The memo discussed the financial outcomes, risk considerations, and covered interest parity discrepancy.

**What was wrong and how it was caught:**  
The forward quote was materially different from the parity-implied rate. Rather than treating the assigned quote as automatically executable, the recommendation was made conditional on obtaining confirmation from the bank.

**Output:** `docs/decisions/2026-12-09-surgical-robotics-hedge-decision-memo.md`

## Stage 5 — Repository Documentation Assistance (2026-12-09)

**Tool Used:** ChatGPT

**What I asked:**  
Help update my GitHub portfolio README, verify project file locations, correct links to Stage 1–5 deliverables, and update the FX Hedging README and AI prompt log.

**What was produced:**  
Updated project descriptions, links to project deliverables, AI disclosures, and documentation reflecting the completion of all five project stages.

**What was wrong and how it was caught:**  
The initial README linked to folders instead of individual project files. I checked the actual GitHub directory structure and filenames, then updated the links. The FX Hedging README also contained outdated next steps, which were revised.

**Outputs:**
- `README.md`
- `capabilities/fx-hedging/README.md`
- `prompt-log.md`
