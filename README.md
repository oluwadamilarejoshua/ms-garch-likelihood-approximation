# MS-GARCH Likelihood Approximation Study

Code and results for the MTech thesis *Impact of Likelihood Approximation Choices on the Performance of MS-GARCH Models* (Joshua Ogundairo, Federal University of Technology, Akure), presented as a virtual poster at [CFE-CMStatistics 2026](https://www.cmstatistics.org/RegistrationsV2/CFECMStatistics2026/viewSubmission.php?id=1267&token=349o84s752r633708359o160nr364n38).

The study fits a two-regime MS-GARCH(1,1) model to daily returns of 30 assets from five markets (September 2015 to August 2025) under four likelihood approximations, giving 220 estimation cases.

## Repository structure

```
├── code/
│   └── Likelihood_Approximation_for_MS_GARCH.ipynb   Full pipeline: data, engine, estimation, results
├── full_models/
│   ├── ms_garch_full_models.pdf                      Parameter estimates for all 220 models
│   ├── ms_garch_full_models.tex
│   └── references.bib
└── results/
    ├── comprehensive_results_220.csv                 All 220 cases in one file
    ├── <Market>_<Spec>_Parameters.csv                Parameter estimates by market
    ├── <Market>_<Spec>_Diagnostics.csv               Log-likelihood, AIC, BIC and convergence by market
    └── plots/
```

## The estimation engine (Cython / C++)

The likelihood is evaluated thousands of times per model, so the core recursion is written in Cython and compiled to C++. This cut a single run from about nine hours in pure Python to about fifteen minutes.

- **Where it is:** the `%%cython --cplus` cell of the notebook, function `cpp_log_likelihood`.
- **What it does:** one compiled function runs the regime filter, the variance recursion and the log-likelihood for all four methods, selected by a method code.
- **How it is used:** the Python class `MSGARCH_CPP_Engine` checks the inputs and parameter constraints, then passes the log-likelihood to SciPy's L-BFGS-B optimiser. Each model is started from three sets of initial values and the best result is kept.

| Code | Method | Implementation |
|---|---|---|
| 0 | Gray | Regime variances are collapsed into one at each step, using the predicted regime probabilities |
| 1 | Plug-in | Each regime carries its own variance recursion |
| 2 | Quadrature | Five-point Gauss-Hermite rule applied around the collapsed variance |
| 3 | Particle filter | 1,000 regime particles with systematic resampling |

## Experimental design

| Market | Target assets | Pivot asset |
|---|---|---|
| Equities | FTSE, N225, IXIC, EEM, VTV | GSPC |
| Bonds | IEI, TLT, BNDX, LQD, HYG | TNX |
| Cryptocurrencies | ETH, LTC, XRP, DOGE, NMC | BTC |
| Derivatives | ES=F, NQ=F, VIX, GC=F, CL=F | BTC=F |
| Foreign exchange | GBPUSD, JPY, AUDUSD, CHF, EURGBP | EURUSD |

- **Baseline:** no pivot (30 assets x 4 methods = 120 cases).
- **Exogenous:** the pivot's lagged return enters the conditional mean (25 assets x 4 methods = 100 cases).

## Running the notebook

You need Python 3 and a C++ compiler (on Windows, the Microsoft C++ Build Tools). The notebook also runs on Google Colab, which already has a compiler.

```bash
pip install numpy pandas scipy statsmodels yfinance matplotlib seaborn cython jupyter
jupyter notebook code/Likelihood_Approximation_for_MS_GARCH.ipynb
```

Run the cells in order. Prices are downloaded from Yahoo Finance through `yfinance`, so figures may differ slightly if Yahoo revises its data.

## Columns in `comprehensive_results_220.csv`

| Column | Meaning |
|---|---|
| `c1`, `c2` | Regime intercepts in the mean equation |
| `g1`, `g2` | Regime coefficients on the pivot return (zero in the baseline) |
| `w`, `a`, `b` (1, 2) | GARCH parameters (omega, alpha, beta) in each regime |
| `p11`, `p22` | Probabilities of staying in each regime |
| `LogLik`, `AIC`, `BIC`, `Converged` | Fit measures and the L-BFGS-B convergence flag |
| `Persist_S1`, `Persist_S2` | Volatility persistence in each regime (alpha + beta) |
| `Has_Exo`, `Pivot` | Whether the pivot is included, and which asset it is |

## Contact

Joshua Ogundairo, ogundairosta154470@futa.edu.ng
