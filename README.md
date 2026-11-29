# Conformal Bishop Frame: Distribution-Free Tail-Risk Control for Market Phase Trajectories

An empirical quantitative research framework that merges **Differential Geometry (Bishop Parallel Transport Frames)** with **Adaptive Conformal Inference (ACI)** to detect momentum inflections and filter tail risk in non-stationary financial markets.

## 1. Mathematical Framework

* **3D Phase Space & Bishop Frame:** Price trajectories are mapped onto a 3D space using volatility-normalized log-returns across multi-day horizons. A Bishop Parallel Transport Frame is constructed via Rodrigues' rotation formula to extract coordinate-invariant features, including orthogonal rotation angles and cross-horizon trend alignment.
* **Curvature-Weighted ACI:** Adapts traditional conformal prediction to financial data by modulating nonconformity scores with geometric uncertainty heuristics and dynamic miscoverage updates (Gibbs & Candès, 2021).
* **Tail-Risk Guard:** Long entries triggered by geometric inflections execute only when the lower bound of the conformal prediction interval clears a predefined Value-at-Risk floor.

## 2. Empirical Validation

<img width="781" height="129" alt="image" src="https://github.com/user-attachments/assets/f35d52e7-53ce-4af5-bc41-d286c61a7b5b" />


* **NASDAQ Composite (`^IXIC`, 2017–2026):** Achieved an empirical ACI coverage of `80.5%` against an 80% target across out-of-sample periods, adapting effectively during volatile regimes like the 2022 bear market.
* 
 <img width="722" height="140" alt="image" src="https://github.com/user-attachments/assets/bc64aa5f-1536-4687-bfc7-a4f7aafb6339" />

 <img width="1025" height="397" alt="image" src="https://github.com/user-attachments/assets/0e4bc585-07e6-4fd8-a0e8-323ea4cc5850" />

 
* **Survivorship-Bias-Free S&P 100 Portfolio (2016–2026):** Backtested across a frozen 2016 universe ($N=91$). Incorporating the conformal tail-risk filter (`Strategy 3`) filtered out 928 high-risk entries, boosting Sharpe ratios (`0.45` to `0.53`) and reducing maximum drawdown by 35% (`-20.66%` to `-13.47%`) compared to raw signals.
* 
<img width="781" height="129" alt="image" src="https://github.com/user-attachments/assets/f35d52e7-53ce-4af5-bc41-d286c61a7b5b" />

<img width="1043" height="357" alt="image" src="https://github.com/user-attachments/assets/ad709fee-2664-48e5-aecf-d3affd0e5502" />

## 3. Repository Structure & Quick Start

The repository contains Jupyter notebooks for diagnostics and walk-forward backtests, core Python modules for the Bishop frame and ACI engines, and dependency specifications.

```bash
git clone https://github.com
cd conformal-bishop-frame
pip install -r requirements.txt
```

## References
* Bishop, R. L. (1975). *There is More than One Way to Frame a Curve*. The American Mathematical Monthly.
* Gibbs, I., & Candès, E. (2021). *Adaptive Conformal Inference Under Distribution Shift*. NeurIPS.
* Angelopoulos, A. N., & Bates, S. (2023). *Conformal Prediction: A Gentle Introduction*. Foundations and Trends in Machine Learning.

## Disclaimer
*This repository is strictly for educational and quantitative research purposes. Historical simulations do not guarantee future performance.*

