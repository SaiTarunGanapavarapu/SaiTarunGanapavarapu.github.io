---
layout: post
title: "The Weekly Print"
date: 2026-12-04
categories: [quant, weekly]
excerpt: "Auto-generated weekly quant memo: market regime, factor performance, macro signals, and research digest for the week of December 4, 2026."

---

## 1. Market Regime Snapshot

**VIX Term Structure**

| Tenor | Level | vs. Spot |
|-------|-------|----------|
| VIX Spot | 21.7 | — |
| VIX 3M | 22.5 | +0.9 (Contango) |

**Realized vs. Implied Vol:** SPY 20D RV = 27.8%, VIX = 21.7. Spread = +6.1pp (realized vol above implied — elevated realized fear).

**Cross-Asset Momentum (1-Month)**

| Asset | 1M Return | Signal |
|-------|-----------|--------|
| SPY (Equity) | -0.7% | 📉 Negative |
| TLT (Bonds) | -1.7% | 📉 Negative |
| GLD (Gold) | -7.6% | 📉 Negative |
| UUP (US Dollar) | +3.8% | 📈 Positive |

**Regime:** Mixed/transitional regime

*Last updated: 2026-12-06 19:00 UTC*


---

## 2. Factor Performance Dashboard

*Source: ETF Proxies (MTUM, VLUE, QUAL, USMV, IWM vs SPY)*

*Note: ETF proxy returns include market beta and are not directly comparable to factor-neutral French library returns.*

| Factor | Weekly | 1M | 3M | Mean (52W wkly) | Std (52W wkly) | Z |
|--------|--------|----|----|-----------------|----------------|---|
| Momentum | +5.92% | -1.59% | -11.74% | +0.22% | 3.89% | +1.46 |
| Value | +2.24% | -3.89% | -9.30% | +0.68% | 3.15% | +0.50 |
| Quality | -0.93% | -4.57% | -2.46% | +0.19% | 1.93% | -0.58 |
| Low Volatility | +0.87% | -1.02% | +2.95% | +0.21% | 1.61% | +0.41 |
| Size | +0.74% | +2.19% | -1.52% | +0.08% | 1.57% | +0.42 |

No factor stress signals this week (all within ±2σ).

*Last updated: 2026-12-06 19:00 UTC*


---

## 3. Macro Signal Tracker

| Indicator | Current | 1W Change | Signal |
|-----------|---------|-----------|--------|
| HY Spread (OAS) | 348bps | -29bps | ✅ Tightening |
| IG Spread (OAS) | 93bps | -6bps | ✅ Tightening |
| 2s10s Yield Curve | 0.22% | -0.03% | Flat |
| 3M10Y Yield Curve | 0.67% | +0.08% | Normal |
| Fed Funds Rate | 3.88% | N/A | → |
| HY − IG Spread | 255bps | — | Risk sentiment proxy |

**Macro Summary:** Risk-on macro backdrop

*Last updated: 2026-12-06 19:01 UTC*


---

## 4. Quant Research Digest

Three papers I found worth reading this week:

>**Diffusion of the correlation matrix of stock returns: empirical patterns and a model driven by the volatility of risk factors** — Sebastien Valeyre | [arXiv](https://arxiv.org/abs/2612.04096v1)  

This paper uses 5-minute returns to project a 500-stock correlation matrix onto 23 market-neutral risk factors, stripping out measurement noise to directly track how the true correlation matrix evolves over time. As I work on covariance estimation in my portfolio optimization scripts, this is a great reminder that correlation matrices aren't just noisy—they actively diffuse with factor volatility, which static rolling windows completely miss.

>**Reinforcement Learning of Active Weights for Portfolio Optimization** — Joshua Rosaler et al. | [arXiv](https://arxiv.org/abs/2612.04137v1)  

Instead of forcing an RL agent to output full next-step portfolio weights from scratch, the authors reframe the action space to learn only active tilts relative to a baseline benchmark. It is a clean problem-formulation trick for anyone experimenting with RL in finance, as shrinking the search space around a known prior makes convergence much more realistic in noisy return environments.

>**Mean-Reverting Neural Controlled Stochastic Differential Equations for Financial Volatility Forecasting** — Sayan Dhan et al. | [arXiv](https://arxiv.org/abs/2612.05357v1)  

The authors model financial volatility using neural controlled SDEs that let changes in the observed path directly drive the latent mean-reverting dynamics, rather than passing observations through generic learned transformations. It is a neat bridge between classical stochastic calculus and deep learning, especially relevant when trying to capture volatility persistence and sudden jumps without relying solely on rigid parametric GARCH setups.

*Last updated: 2026-12-06 19:01 UTC*


---

## 5. Stat of the Week

| Stat | Value | Context |
|------|-------|---------|
| Momentum / Low Vol 20D correlation | 0.71 | Crowded defensives signal |

The 20-day correlation between Momentum and Low Volatility edged up again to 0.71 this week, staying well above the 0.60 crowding threshold even as Momentum bounced +5.92% and high-yield spreads tightened 29bps. Seeing this correlation stay sticky while SPY 20-day realized volatility (27.8%) still sits 6.1 percentage points above VIX spot is a good reminder for my backtesting work: factor regimes don't reset overnight. Relying on long-term average correlations to size multi-factor portfolios will quietly leave you overexposed to the exact same defensive names right when realized volatility is still elevated.

*Last updated: 2026-12-06 19:01 UTC*


---

*Generated: 2026-12-06 19:01 UTC*