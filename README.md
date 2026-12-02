# Heston Model and Volatility Surfaces

When an option quote is missing, how accurately can neighboring quotes recover its price, and how much does that accuracy matter for hedging? This project studies both questions using 2024–2025 Taiwan Futures Exchange (TAIFEX) closing bid and ask quotes. In the 2025 matched experiment, Surface SVI (SSVI) recovered 87.8% of hidden prices inside the quoted spread, compared with 85.1% for Heston. When both supplied implied volatility to the same Black delta, their five-session hedge errors differed by only NT$6 per written option.

## The three experiments

| Notebook | Design | Finding |
|---|---|---|
| [1. Reconstruct the volatility surface](taiex_volatility_surface.ipynb) | Mask blocks of strikes, an intermediate expiry, or one wing. Compare constrained SSVI with linear interpolation in total implied variance. Use linear programming to bound missing prices under static no-arbitrage constraints. | On the low-strike wing, SSVI put 41.0% of held-out prices inside the spread versus 18.6% for interpolation with flat extrapolation. On the high-strike wing, the same methods scored 42.4% and 47.7%. |
| [2. Measure the cost of a Heston hedge](taiex_heston_hedging.ipynb) | Compare daily and weekly Heston calibration with a Black delta that observes each contract’s own implied volatility (IV). Vary rebalancing frequency and the delta gap that triggers a trade. | Across 637 matched 2025 episodes with daily rebalancing, the daily-calibrated Heston partial delta and own-IV Black cost about NT$138 each per option. Gross hedge RMSE was NT$5,318 for Heston and NT$4,638 for Black. |
| [3. Price and hedge the same missing quote](taiex_missing_quote_hedging.ipynb) | At each decision close, remove both the call and the put at the target strike and expiry. Fit each model to the same remaining quotes, then hedge the same option over the next five sessions. | SSVI gave the lowest pricing error. Holding Heston prices fixed and varying the hedge ratio had a larger effect on hedge RMSE than switching the IV source between SSVI and Heston. |

SVI stands for *Stochastic Volatility Inspired*. SSVI links the smiles at different expiries in one parameterized surface. Here it fits total implied variance under static no-arbitrage constraints. Heston fits option prices with a stochastic variance process. Its fitted prices can be inverted to IV for a Black hedge, or differentiated to obtain a model-based hedge.

## Matched results with the target quote hidden

The 2025 evaluation covers **605 five-session hedging episodes across 199 formation dates**. The inventory includes monthly options near the forward and approximately 4% out of the money at selection. A short position in ten identical options is hedged with integer lots of same-expiry mini TAIEX futures (MTX). The full-size TX futures price proxies for the forward. A hedge computed at one close is executed at the next close.

| IV or price source | Daily hedge rule | Formation prices inside bid–ask | Mean absolute price error (index points) | Gross hedge RMSE (NT$/option) | Mean hedge cost (NT$/option) |
|---|---|---:|---:|---:|---:|
| Linear interpolation | Black delta | 75.7% | 17.30 | 5,407 | 146.49 |
| SSVI | Black delta | 87.8% | 14.98 | 5,403 | 146.83 |
| Heston | Black delta from fitted IV | 85.1% | 15.70 | 5,409 | 146.81 |
| Heston | Partial delta, variance held fixed | 85.1% | 15.70 | 6,008 | 144.30 |
| Heston | Local minimum-variance hedge | 85.1% | 15.70 | 5,689 | 143.06 |
| Target option’s own IV | Black delta (observable-quote benchmark) | — | — | 5,469 | 144.24 |

**Reading the columns.** A price counts as a hit when the estimate falls between the hidden option’s closing bid and ask. Mean absolute price error measures distance from the quoted midpoint. Gross hedge RMSE is the root mean square of five-session hedged P&L before trading costs, in Taiwan dollars per written option. The cost column reports the average cost of trading the futures hedge. The three Heston rows share identical price estimates.

**Why the hedge rule matters.** Using Heston’s fixed-variance partial delta instead of the Black delta implied by the same Heston prices increased RMSE by NT$599 per option (paired 95% block-bootstrap interval NT$363 to NT$836). Accounting for correlated price and variance shocks brought Heston’s RMSE down to NT$5,689. Its difference from SSVI/Black was NT$286, with a paired interval of −NT$25 to +NT$630. SSVI/Black and own-IV Black chose identical integer futures positions on 93.5% of holding intervals.

**The cost of trading less.** For SSVI/Black, trading only when the absolute delta gap reached 0.10 lowered mean cost from NT$146.83 to NT$131.52 per option. Gross RMSE rose from NT$5,403 to NT$5,563 on the same episodes.

## Scope of the evidence

- The matched study measures single-strike recovery in relatively liquid parts of the surface. The 70.0% SSVI hit rate for a missing expiry in Notebook 1 illustrates how the result changes when an entire maturity disappears.
- Notebook 1 also tests whether a pricing residual can be traded. A one-session-delayed SSVI pairs strategy closed 29 trades. Gross midpoint P&L was −NT$5,075, crossing quoted spreads cost NT$756,825, and net P&L was −NT$796,947 after fees, tax and funding. Closing quotes do not establish available depth for simultaneous fills.
- Model and policy development uses 2024. The studies reuse 2025 for chronological evaluation, and the final design was informed by the earlier experiments. Its within-study comparisons use identical contracts and dates. The 637 episodes in Notebook 2 and the 605 in Notebook 3 come from different selection rules.

## Reproduce the results

Keep the three notebooks next to this README. Each contains saved figures and tables and can run independently. Use Python 3.10+ and install the dependencies in the notebook environment.

```bash
python -m pip install jupyterlab numpy "pandas>=2,<3" scipy matplotlib ipython
python -m jupyterlab
```

Open a notebook and select **Run All Cells**. Notebook 1 downloads four annual TAIFEX archives on its first run and reuses the local cache. Notebooks 2 and 3 include a frozen market extract and run offline by default. Keep each original filename in the kernel’s working directory, or set `NOTEBOOK_PATH` in its setup cell. Set `DATA_SOURCE = "exchange"` to rebuild from the exchange archives. The source URLs and quote filters are specified in the notebooks.
