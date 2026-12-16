# Re-estimation code

`run.py` reads `../data/panel_27_banks_2018_2023_clean.xlsx` and writes `results/nim_results.json` with: pooled OLS, FEM and REM (bank-clustered SE); F, Breusch–Pagan LM, Hausman and Mundlak tests; modified Wald, Wooldridge and Pesaran CD diagnostics; VIF; wild cluster bootstrap by year for INF, GDP and COVID; between-bank regressions; year fixed effects, winsorising and leave-one-bank-out checks; alternative COVID windows; rolling-origin forecast RMSE.

`make_figures.py` draws `results/figures/fig1_within_between.png` (between- vs within-bank coefficients).

`src/panelkit/` contains the panel diagnostics and robust-inference helpers.
