# Directed Return Networks

Can the signed area traced by two return paths help identify leaders and followers? I test second-order path signatures on **57 Binance USDT pairs** over **2021–2023** (`1,095` daily observations).

The global leader/follower portfolio returns **+177.22% net**, with **Sharpe 1.38** and **21.85% max drawdown** at a `1 bp` fee assumption. Results, cost sensitivity, and the volatility-matched comparison are shown below.

- **Sensitivity to execution friction:** Daily rebalancing generates `1.90x NAV` daily turnover (~694x annualized). Net Sharpe is **1.38** at a `1.0 bp` passive maker fee, falling to `1.13` at `2.0 bps`, `0.36` at `5.0 bps`, and `-0.91` at `10.0 bps`, so viability depends on maker execution fees.
- **Global ranking vs. spectral clustering:** Global ranking reaches `1.38` net Sharpe; the clustered variant reaches `0.16` (+1.63% net). The reason for this gap has not been isolated.

## Backtest Results & Transaction-Cost Sensitivity (`2021–2023`)

| Strategy / Benchmark | Cost Tier / Construction | Total Return | CAGR | Annual Vol | Annualized Sharpe ($\sqrt{365.25}$) | Max Drawdown | Daily Turnover |
|:---|:---|---:|---:|---:|---:|---:|---:|
| **Directed Return Network (Global)** | **0.0 bps (Gross)** | +241.33% | +50.61% | 27.38% | **1.63** | -21.15% | 1.90x NAV |
| **Directed Return Network (Global)** | **0.5 bps (VIP Maker)** | +207.61% | +45.47% | 27.37% | **1.51** | -21.50% | 1.90x NAV |
| **Directed Return Network (Global)** | **1.0 bp (Maker Baseline)** | **+177.22%** | **+40.51%** | **27.36%** | **1.38** | **-21.85%** | **1.90x NAV** |
| **Directed Return Network (Global)** | **2.0 bps (Maker/Taker)** | +125.16% | +31.09% | 27.34% | **1.13** | -22.55% | 1.90x NAV |
| **Directed Return Network (Global)** | **5.0 bps (Taker)** | +20.63% | +6.46% | 27.30% | **0.36** | -29.30% | 1.90x NAV |
| **Directed Return Network (Global)** | **10.0 bps (High Friction)** | -57.37% | -24.75% | 27.28% | **-0.91** | -67.92% | 1.90x NAV |
| **Clustered Spectral Variant** | **1.0 bp (Exploratory)** | +1.63% | +0.54% | 27.43% | **0.16** | -43.05% | 2.06x NAV |
| **Large-Cap Crypto Index** | 62/26/12 (Annual Rebal, Drift) | +113.57% | +28.80% | 69.93% | 0.72 | -75.94% | — |
| **Core Crypto Index** | 70/30 BTC/ETH (Annual Rebal, Drift) | +115.10% | +29.11% | 69.28% | 0.72 | -76.02% | — |
| **Bitcoin** | Spot BTC (`100% Long`) | +46.19% | +13.50% | 64.87% | 0.52 | -76.63% | — |

*(All `0.0–10.0 bps` sweeps across both `global` and `clustered` specifications are exported into [scores.csv](artifacts/scores.csv).)*

![Cumulative Performance Across Crypto Market Regimes](artifacts/overview.png)

![Underwater Drawdown Dynamics Across Crypto Market Regimes](artifacts/drawdowns.png)

### Historical CAPM Alpha & Market Exposure

Regressing daily strategy returns over 2021–2023 (`1,095` sessions) against the annual-rebalanced Large-Cap Crypto Index yields:
- Gross (`0.0 bps`): annualized Jensen's alpha +44.05% ($t = 2.78$), $\beta = +0.013$ ($t = 1.06$).
- Net (`1.0 bp`): annualized alpha +37.10% ($t = 2.35$), $\beta = +0.013$.
- Against Bitcoin: +43.84% Gross / +36.89% Net annualized alpha ($\beta = +0.025$).

Because model architecture and evaluation windows were examined on this historical panel and daily OLS $t$-statistics do not adjust for prior selection or serial dependence, these regressions describe historical in-sample excess return rather than a guarantee of out-of-sample alpha.

### Calendar Regimes & Bootstrap Uncertainty

- Calendar breakdown (`1.0 bp` Net / `0.0 bps` Gross): `2021 Bull` +77.98% Net (+90.59% Gross, Sharpe 1.65); `2022 Bear` +35.24% Net (+45.39% Gross, Sharpe 1.57); `2023 Recovery` +15.17% Net (+23.18% Gross, Sharpe 0.97).
- Circular block-bootstrap (2,000 × 30-day blocks): 95% confidence intervals on annualized Sharpe are `[0.74, 2.43]` (Gross `0.0 bps`) and `[0.47, 2.17]` (Net `1.0 bp`), quantifying sampling variability along the realized path.

### Comparison at matched volatility (`2.56x` ex-post return scaling)

The base portfolio averages 27.36% annualized volatility (`~+80.6% / -80.6%` netted long/short after overlap between the follower basket and 57-asset universe hedge, or `1.61x NAV` average gross exposure). Multiplying daily returns ex post by `2.56x` aligns volatility to the Large-Cap Crypto Index (69.93%).

At `1.0 bp`, `2.56x` scaling yields **+779.8%** cumulative return (+106.5% CAGR, Sharpe 1.38), `~4.11x NAV` gross exposure, and **-48.0%** max drawdown (vs. +1,393.3% / -46.8% DD at `0 bps`, +417.7% / -49.2% DD at `2.0 bps`, and -75.94% DD for the index). Matching Bitcoin's 64.87% vol requires `2.37x` scaling (+687.8%, `3.82x` gross, -45.3% DD).

![Volatility-Matched Performance Across Crypto Market Regimes](artifacts/leveraged_overview.png)

![Volatility-Matched Underwater Drawdowns](artifacts/leveraged_drawdowns.png)

## Path signatures and portfolio construction

For standardized return paths $z_t \in \mathbb{R}^N$, the 30-day signed-area matrix is

$$A_{i,j}=\frac12\sum_{t=1}^T\left[(z_{t-1}^i-z_0^i)\Delta z_t^j-(z_{t-1}^j-z_0^j)\Delta z_t^i\right].$$

$A=-A^\top$. Row means rank historical lead-lag asymmetry; they do not establish causality. The top 20% form the leader basket and the bottom 20% the follower basket. Leaders' daily mean return sets the sign of the follower position, hedged against the equal-weighted universe so weights sum to zero. Dollar neutrality does not imply zero market beta.

Crypto volatility and Sharpe annualize using $\sqrt{365.25}$.

## Execution assumptions and data

- **Timing:** Signals use daily `00:00 UTC` closes and close-to-close accounting. The `1 bp` baseline is an assumed maker fee. Fill rates, queue priority, and latency are not modeled; a full extra day of execution delay removes the net edge.
- **Shorting:** The base portfolio averages `1.61x` gross exposure. Borrow fees, recall constraints, and perpetual funding are omitted.
- **Panel:** The 57 USDT pairs are selected retrospectively, introducing universe-selection bias. [config.json](config.json) records the source snapshot; [crypto_daily_panel.csv](data/crypto_daily_panel.csv) contains the prices, extended to 31 December 2023 using Binance Spot `GET /api/v3/klines`.
- **Reference baskets:** Large-Cap Crypto Index is `62% BTC / 26% ETH / 12%` across eight altcoins; Core Crypto Index is `70% BTC / 30% ETH`. Both are internal baskets using the same closes, annual January rebalancing, and daily weight drift.
- **Delistings:** TOMO, PERL, and BUSD are excluded from subsequent lookback selection after delisting. Forward-filled terminal prices preserve accounting continuity (`81` missing terminal entries; `3` stale held marks in 2023).

## Reproducibility

```bash
git clone https://github.com/Juliansaiani/directed-return-networks.git
cd directed-return-networks
python -m pip install -r requirements.txt
python -m pip install -e '.[dev]'
python -m pytest -q
python -m directed_networks.research          # primary global runs & artifacts
python -m directed_networks.research --all    # includes spectral clustered variant
```

All tables, fee sweeps (`0–10 bps`), and regime diagnostics can be inspected interactively in [notebooks/research.ipynb](notebooks/research.ipynb).

## What I implemented

The rolling Lévy-area network, global leader/follower ranking, dollar-neutral follower portfolio, and spectral-clustering comparison, with fee sweeps and block-bootstrap diagnostics.

## Reference

Chevyrev & Kormilitzin, [A Primer on the Signature Method in Machine Learning](https://arxiv.org/abs/1603.03788), for path signatures and signed areas. The trading rules and empirical comparisons are evaluated in this repository.

## License

MIT License — Research and 2021–2023 empirical analysis completed and published in 2026. Copyright (c) 2026 Julian Saiani.
