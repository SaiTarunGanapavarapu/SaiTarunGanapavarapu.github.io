---
layout: post
title: "The Weekly Print"
date: 2026-11-27
categories: [quant, weekly]
excerpt: "Auto-generated weekly quant memo: market regime, factor performance, macro signals, and research digest for the week of November 27, 2026."

---

## 1. Market Regime Snapshot

**VIX Term Structure**

| Tenor | Level | vs. Spot |
|-------|-------|----------|
| VIX Spot | 23.8 | — |
| VIX 3M | 23.8 | +0.0 (Contango) |

**Realized vs. Implied Vol:** SPY 20D RV = 32.4%, VIX = 23.8. Spread = +8.6pp (realized vol above implied — elevated realized fear).

**Cross-Asset Momentum (1-Month)**

| Asset | 1M Return | Signal |
|-------|-----------|--------|
| SPY (Equity) | -5.3% | 📉 Negative |
| TLT (Bonds) | +0.1% | 📈 Positive |
| GLD (Gold) | -9.3% | 📉 Negative |
| UUP (US Dollar) | +2.3% | 📈 Positive |

**Regime:** Mixed/transitional regime

*Last updated: 2026-12-02 11:01 UTC*


---

## 2. Factor Performance Dashboard

*Source: ETF Proxies (MTUM, VLUE, QUAL, USMV, IWM vs SPY)*

*Note: ETF proxy returns include market beta and are not directly comparable to factor-neutral French library returns.*

| Factor | Weekly | 1M | 3M | Mean (52W wkly) | Std (52W wkly) | Z |
|--------|--------|----|----|-----------------|----------------|---|
| Momentum | -0.81% | -16.47% | -15.24% | +0.16% | 3.82% | -0.25 |
| Value | +2.13% | -8.64% | -9.43% | +0.70% | 3.15% | +0.45 |
| Quality | +2.55% | -1.99% | -2.00% | +0.24% | 1.93% | +1.20 |
| Low Volatility | +2.82% | -0.36% | +1.12% | +0.19% | 1.61% | +1.63 |
| Size | +1.76% | +3.15% | -2.27% | +0.08% | 1.57% | +1.08 |

No factor stress signals this week (all within ±2σ).

*Last updated: 2026-12-02 11:01 UTC*


---

## 3. Macro Signal Tracker

| Indicator | Current | 1W Change | Signal |
|-----------|---------|-----------|--------|
| HY Spread (OAS) | 368bps | -8bps | ✅ Tightening |
| IG Spread (OAS) | 97bps | -1bps | ✅ Tightening |
| 2s10s Yield Curve | 0.25% | -0.03% | Flat |
| 3M10Y Yield Curve | 0.59% | -0.11% | Normal |
| Fed Funds Rate | 3.88% | N/A | → |
| HY − IG Spread | 271bps | — | Risk sentiment proxy |

**Macro Summary:** Risk-on macro backdrop

*Last updated: 2026-12-02 11:01 UTC*


---

## 4. Quant Research Digest

Three papers I found worth reading this week:

>**Does End-to-End Portfolio Optimization Always Need Constrained Decision-Focused Learning?** — Christian Abou Hamad et al. | [arXiv](https://arxiv.org/abs/2612.02021v1)  

This paper examines whether end-to-end portfolio learning actually needs to differentiate through a constrained long-only optimizer during training to minimize realized portfolio risk. As I explore differentiable optimization for my own portfolio projects, this is a very practical question—skipping heavy constrained solver layers in the training loop could save massive compute time if unconstrained surrogates work just as well.

>**The construction premium** — Christoph Scheuch et al. | [arXiv](https://arxiv.org/abs/2612.01559v1)  

The authors run a Bayesian hierarchical model across 23,040 different portfolio construction specifications for 170 characteristics to separate a signal's true alpha from the noise of implementation choices. It is a great reality check for anyone writing factor backtests from scratch, showing how much of a strategy's reported edge can come down to arbitrary sorting, weighting, or rebalancing decisions rather than the underlying signal itself.

>**The critical transaction cost in market impact games: a proof for convex decay kernels, and counterexamples** — Akash Deep et al. | [arXiv](https://arxiv.org/abs/2612.01403v1)  

This paper analyzes discrete-time market impact games with transient price impact, showing how equilibrium trading strategies decompose into common and differential inventory vectors that can flip signs when quadratic transaction costs are too small. It offers a clean mathematical lens for understanding why naive optimal-execution models can produce unstable, oscillatory trades if friction terms aren't properly calibrated.

*Last updated: 2026-12-02 11:01 UTC*


---

## 5. Stat of the Week

| Stat | Value | Context |
|------|-------|---------|
| Momentum / Low Vol 20D correlation | 0.70 | Crowded defensives signal |

The 20-day correlation between Momentum and Low Volatility climbed even higher this week to 0.70, while SPY 20-day realized volatility surged to 32.4%—sitting 8.6 percentage points above the VIX. As I work through factor diversification in my backtesting code, watching Momentum and Low Vol lock together after a sharp selloff is a clear reminder that factor exposures are not static. When trailing winners rotate into defensive names, combining these two factors stops providing genuine diversification right when realized volatility is at its highest.

*Last updated: 2026-12-02 11:01 UTC*


---

*Generated: 2026-12-02 11:01 UTC*