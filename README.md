# Determinants of Net Interest Margin in Vietnamese Commercial Banks, 2018–2023

Panel study of the net interest margin (NIM) of **27 listed Vietnamese joint-stock commercial banks, 2018–2023 (162 bank-years)**, with a PGBank case. Part of my [quant portfolio](https://github.com/lenguyenquocthang/quant-portfolio); a related study is [nim-determinants-vietnam-banks](https://github.com/lenguyenquocthang/nim-determinants-vietnam-banks).

**Pages:** [Landing](https://lenguyenquocthang.github.io/nim-determinants-vietnam-banks-2018-2023/) · [Scroll presentation](https://lenguyenquocthang.github.io/nim-determinants-vietnam-banks-2018-2023/presentation/) · [Research report](https://lenguyenquocthang.github.io/nim-determinants-vietnam-banks-2018-2023/report/)

## Specification

$$\mathrm{NIM}_{it}=\alpha_i+\beta_1\mathrm{CAP}_{it}+\beta_2\mathrm{SIZE}_{it}+\beta_3\mathrm{NPL}_{it}+\beta_4\mathrm{INF}_t+\beta_5\mathrm{GDP}_t+\beta_6\mathrm{COVID}_t+\varepsilon_{it}$$

CAP = equity / total assets (%), SIZE = $\log_2$ total assets (one unit = a doubling of assets), NPL = non-performing loan ratio (%), INF and GDP are annual macro series, COVID = 1 for 2020–2022.

## Method
Pooled OLS, fixed effects (FEM) and random effects (REM). The F test ($F=24.07$) and Breusch–Pagan LM ($LM=192.3$) reject pooled OLS; Hausman ($H=22.72$, $p<0.001$) favours FEM, which is the main model (a cluster-robust Mundlak test does not reject REM, $p=0.52$, so REM is reported alongside). Residuals are heteroskedastic (modified Wald $p<0.001$) and autocorrelated (Wooldridge $F=13.0$, $p=0.001$) with no cross-sectional dependence (Pesaran CD $p=0.66$): inference uses **bank-clustered standard errors**. Year-level variables are also tested with a **wild cluster bootstrap by year** (6 clusters, Webb weights).

## Results (FEM, bank-clustered SE)
| Variable | Expected | Coef. | p | Bootstrap p | Reading |
|---|---|---|---|---|---|
| NPL | − | −0.055 | <0.001 | – | supported; robust in every specification with bank effects |
| SIZE | + | +0.207 | 0.072 | – | supported at 10%; between banks +0.454 (p = 0.001) |
| CAP | + | +0.038 | 0.720 | – | partly supported: between-bank +0.317 (p = 0.001), not within |
| INF | ± | −0.105 | 0.019 | 0.103 | inconclusive |
| GDP | − | +0.063 | <0.001 | 0.084 | opposite sign |
| COVID | − | +0.209 | 0.007 | 0.014 | opposite sign: NIM 3.36% in 2020–2022 vs 3.16% |

Within $R^2$ = 0.20. A typical within-bank NPL movement (SD 2.15 pp) corresponds to about 0.12 pp lower NIM. Out of sample (expanding window, 2021–2023) the FEM RMSE is 0.72 versus 0.55 for last year's NIM: the model is explanatory, not predictive.

**PGBank:** mean NIM 2.73% vs 3.26% (rank 18/27), second-smallest balance sheet, equity ratio rank 6, NPL rank 3; below the sector mean in all six years.

**Relation to the 2013–2023 study.** The [companion study](https://github.com/lenguyenquocthang/nim-determinants-vietnam-banks) covers the same banks over 11 years. There equity is also significant within banks, and the COVID coefficient is not significant under year-level inference (p = 0.316), so the six-year COVID result should not be read as a pandemic effect.

## Limitations
27 banks, six years; macro variables take six values each, so their effects are weakly identified; COVID is a single dummy; associations, not causal effects.

## Repository
| Path | Content |
|---|---|
| `presentation/` | Scroll presentation (VI/EN, light/dark) |
| `report/` | Research report (VI/EN) with a data appendix |
| `data/` | Cleaned 27 × 6 panel and variable notes |
| `code/` | Python code reproducing every table and figure |
| `SUMMARY.md` | One-page summary |

```bash
cd code && pip install -r requirements.txt
python run.py            # reads ../data/panel_27_banks_2018_2023_clean.xlsx, writes results/nim_results.json
python make_figures.py
```

Academic analysis; not investment advice.
