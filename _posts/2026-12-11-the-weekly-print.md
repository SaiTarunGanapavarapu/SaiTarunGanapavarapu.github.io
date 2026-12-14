---
layout: post
title: "The Weekly Print"
date: 2026-12-11
categories: [quant, weekly]
excerpt: "Auto-generated weekly quant memo: market regime, factor performance, macro signals, and research digest for the week of December 11, 2026."

---

## 1. Market Regime Snapshot

**VIX Term Structure**

| Tenor | Level | vs. Spot |
|-------|-------|----------|
| VIX Spot | 23.2 | — |
| VIX 3M | 24.2 | +1.0 (Contango) |

**Realized vs. Implied Vol:** SPY 20D RV = 27.7%, VIX = 23.2. Spread = +4.5pp (realized vol above implied — elevated realized fear).

**Cross-Asset Momentum (1-Month)**

| Asset | 1M Return | Signal |
|-------|-----------|--------|
| SPY (Equity) | -6.8% | 📉 Negative |
| TLT (Bonds) | +3.0% | 📈 Positive |
| GLD (Gold) | -4.0% | 📉 Negative |
| UUP (US Dollar) | +2.5% | 📈 Positive |

**Regime:** Mixed/transitional regime

*Last updated: 2026-12-14 11:00 UTC*


---

## 2. Factor Performance Dashboard

*Source: ETF Proxies (MTUM, VLUE, QUAL, USMV, IWM vs SPY)*

*Note: ETF proxy returns include market beta and are not directly comparable to factor-neutral French library returns.*

| Factor | Weekly | 1M | 3M | Mean (52W wkly) | Std (52W wkly) | Z |
|--------|--------|----|----|-----------------|----------------|---|
| Momentum | -4.78% | -7.71% | -14.52% | +0.09% | 3.96% | -1.23 |
| Value | -2.93% | -6.40% | -9.82% | +0.59% | 3.20% | -1.10 |
| Quality | -2.95% | -6.79% | -4.30% | +0.14% | 1.98% | -1.56 |
| Low Volatility | -3.13% | -3.92% | +0.32% | +0.16% | 1.67% | -1.97 |
| Size | -1.46% | +0.08% | -1.44% | +0.03% | 1.56% | -0.95 |

No factor stress signals this week (all within ±2σ).

*Last updated: 2026-12-14 11:00 UTC*


---

## 3. Macro Signal Tracker

| Indicator | Current | 1W Change | Signal |
|-----------|---------|-----------|--------|
| HY Spread (OAS) | 380bps | +25bps | ⚠️ Widening |
| IG Spread (OAS) | 99bps | +5bps | ⚠️ Widening |
| 2s10s Yield Curve | 0.14% | -0.08% | Flat |
| 3M10Y Yield Curve | 0.51% | -0.16% | Normal |
| Fed Funds Rate | 3.88% | N/A | → |
| HY − IG Spread | 281bps | — | Risk sentiment proxy |

**Macro Summary:** Neutral macro backdrop

*Last updated: 2026-12-14 11:00 UTC*


---

## 4. Quant Research Digest

Three papers I found worth reading this week:

>**Machine-Checked Proof Companions for a Quant Library: What Derived Limits Disclose, and What They Cost** — Ye Yang | [arXiv](https://arxiv.org/abs/2612.16166v1)  

This paper tests a workflow where updates to a quantitative finance pricing engine (specifically QuantLib) ship alongside a machine-checked Lean theorem verifying the claimed mathematical limits and bounds. It is a great software engineering angle for anyone building pricing or optimization codebases, showing how formal verification can catch silent numerical edge cases that standard unit tests miss.

>**Market Making and Informed Trading: Leakage of Information and Adverse Selection** — Álvaro Cartea et al. | [arXiv](https://arxiv.org/abs/2612.18365v1)  

The authors characterize the equilibrium between a monopolist market maker and an informed trader who holds a private drift signal and reacts optimally to posted quotes. It is a clean, first-principles look at adverse selection mechanics, making it a useful mathematical complement to textbook microstructure models when studying how quote placement leaks or absorbs information.

>**Robust Stochastic Optimization in Diffusion Markets** — Jaehyun Kim et al. | [arXiv](https://arxiv.org/abs/2612.16151v1)  

This work builds a unified framework for solving robust stochastic optimization problems under nondominated model uncertainty, covering regular controls, singular controls, and stopping decisions. It is a strong theoretical read for students studying stochastic control and optimization, offering a structured way to handle model misspecification rather than assuming a single known diffusion process.

*Last updated: 2026-12-14 11:01 UTC*


---

## 5. Stat of the Week

| Stat | Value | Context |
|------|-------|---------|
| Momentum / Low Vol 20D correlation | 0.70 | Crowded defensives signal |

The 20-day correlation between Momentum and Low Volatility held at 0.70 for a third straight week, right as all five factors sold off together and Low Volatility nearly tripped a 2-sigma stress threshold (z = -1.97). Combined with high-yield spreads widening 25bps to 380bps and realized SPY volatility (27.7%) still running above the VIX, it is a textbook look at how defensive crowding unwinds. In my own factor backtests, seeing Momentum and Low Vol stay locked together through a broad drawdown is a solid reminder that you can't treat factor diversification as a constant when market stress compresses correlations.

*Last updated: 2026-12-14 11:01 UTC*


---

*Generated: 2026-12-14 11:01 UTC*