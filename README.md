# Netflix equity valuation

Team project, Seminar Corporate Finance, Erasmus University Rotterdam, 2026. **Software:** Excel.

**Question.** Is Netflix worth its share price? This project values Netflix, Inc. as of 1 March 2026 with a ten-year discounted cash flow (DCF) model and checks the result against trading multiples of comparable companies.

## Summary

- **Netflix looks mildly overvalued.** The DCF gives **$85.89** per share, 11% below the market price of $96.24 (27 February 2026).
- **Comparable companies agree.** Their median EV/EBIT multiple implies $89.16 per share.
- **The range is wide.** Full scenarios run from $56.88 to $117.76, so the gap to the market price is well within the uncertainty.

![Scenario and sensitivity slide](images/scenarios.png)

## Results

| | Bear | Base | Bull |
|---|---|---|---|
| WACC | 9.42% | 8.42% | 7.92% |
| Terminal growth | 3.0% | 3.5% | 4.0% |
| Revenue growth, 2026 | 12% | 13% | 14% |
| EBIT margin, 2036 | 34.9% | 39.4% | 41.9% |
| Equity value ($bn) | 241.7 | 364.9 | 500.4 |
| **Value per share** | **$56.88** | **$85.89** | **$117.76** |
| Against $96.24 | −41% | −11% | +22% |

With base-case operating drivers, changing only WACC and terminal growth gives $65.41 to $108.11. The rest of the range comes from the operating drivers.

## Methods

1. **Forecast.** Revenue growth, cost of revenue and EBIT margin start from 2026 management guidance and fade toward long-run values. Each year closes 35% of the remaining gap.
2. **Cash flow.** Content amortisation is added back and cash content spend is deducted, because the two can differ widely in a year.
3. **Discount rate.** WACC of 8.42%: CAPM with a 20-year Treasury yield, a beta of 0.80 with Karolyi (1992) shrinkage, and a bond-by-bond cost of debt.
4. **Cross-check.** Peers are chosen by SARD (Knudsen et al., 2017), which ranks companies by size, growth, profitability and leverage. The main multiple is the median EV/EBIT, 28.85x.

## Repository structure

| Path | Contents |
|---|---|
| [`model/netflix_valuation_model.xlsx`](model/netflix_valuation_model.xlsx) | Valuation model with live formulas |
| [`report/netflix_valuation_report.pdf`](report/netflix_valuation_report.pdf) | Full written report |
| [`presentation/netflix_valuation_pitch.pdf`](presentation/netflix_valuation_pitch.pdf) | Ten-slide pitch ([editable version](presentation/netflix_valuation_pitch.pptx)) |

To test your own view, change the blue cells in the `Assumptions` sheet. All three scenarios, the sensitivity table and the checks recalculate.

## Limitations

- The terminal value is 62% of enterprise value. A change of 0.5 percentage points in WACC or terminal growth moves the result by about $10 per share.
- The base case needs the EBIT margin to rise from 29.5% in 2025 to 39.4% in 2036.
- The WACC shifts in the bear (+1.0 point) and bull (-0.5 point) cases are judgements, and they are not symmetric.
- The peer result depends on the peer set. Media companies alone would give $28.80 on median EV/EBIT.

## Data

Netflix 10-K and shareholder letters, US Treasury, FRED, Deutsche Bundesbank and Kroll (equity risk premium). Bond yields come from FactSet and peer data from Compustat. Both are licensed, so the raw extracts are not in this repository. The model holds only aggregated inputs and ratios, and the report shows summary figures for each peer.

## About this version

This was a four-person team project for the Seminar Corporate Finance at Erasmus University Rotterdam (April 2026). It is published with the team's agreement. This revised edition from December 2026 differs from the submitted version:

- The model was rebuilt so that the report, the pitch and the workbook share one set of numbers.
- The bear and bull cases now include their own operating drivers. The submitted range of $65 to $108 changed only WACC and terminal growth.
- The marginal tax rate is 22.5% everywhere; the submitted workbook used 21%.
- The bull-case terminal EBIT margin is 42% everywhere; the submitted workbook used 44%.
- EBITDA, historical NOPAT and rounding were corrected in the report tables.
- The pitch was redesigned, and the membership figure was updated to 325M+ (Netflix Q4 2025 shareholder letter).

The base-case value of $85.89 and the conclusion did not change. The revision was prepared with AI assistance (Claude).

*Educational project, not investment advice.*
