# Kraken Adaptive Bot — Journal

## Status: REBUILD TESTED 2026-12-07 — better than hold, but FAILED its own bar (drawdown)

The old strategy (stacked-filter pullback, 3R target) is dead: ~0% in every regime.
The rebuild (daily 20/10 breakout trend-following, `backtest/trend_daily.py`) made +45%
over 3.1 years against +42% for buy-and-hold, with a smaller drawdown — but the drawdown
was still 55%, and it has LOST money in both 2025 and 2026. Not proven. Paper-only.
Do not tune the lookbacks on this data; the next honest step is older, unseen data.

## Todos
- [ ] NEXT: run the UNCHANGED rules on older data (2018–2023, at least BTC/ETH/LTC from Coinbase) — the only real out-of-sample test left
- [ ] Commit `backtest/trend_daily.py` + `tests/test_trend_daily.py` — written 2026-12-07, NOT yet committed (this journal went in alone; owner has not said to commit the code)
- [ ] Any drawdown fix (volatility sizing, BTC regime gate) is a NEW hypothesis: write it down first, test on data it was not designed on
- [ ] Confirm the real Kraken Pro fee tier — Kraken's own pages disagree (0.20% to 0.80% taker)
- [ ] Old live loop (`bot/main.py`, 5m, pullback strategy) no longer matches any tested strategy — do not run it
- [x] 2026-12-07 Rebuilt exits/entries as daily trend-following; rules written down before the run; tested
- [x] Downloaded 1h candles (9 assets, Coinbase — Binance geo-blocks us with HTTP 451)
- [x] Ran `run_matrix.py` and benchmarked the old strategy vs buy-and-hold across bear + bull regimes
- [x] Ported `DRY_RUN` credential gate into `bot/` (commit bbb49b1) — refuses live trading without keys

## Entries

### 2026-12-07 — REBUILD result: beats hold, fails the drawdown bar
Ran `python backtest/trend_daily.py` once, rules as written in the entry below. 9 assets,
2023-10-13 → 2026-11-29 (3.1 yr), fee 0.80% per side.

| | Total | Per year | Max drawdown | Trades | Win % | Time invested |
|---|---|---|---|---|---|---|
| Buy and hold (9 equal) | +42.0% | +11.9% | 73.8% | — | — | 100% |
| **Trend 20/10 (primary)** | **+45.3%** | +12.7% | **54.8%** | 149 | 36% | 38% |
| Trend 40/20 (check) | +117.6% | +28.2% | 47.4% | 77 | 48% | 41% |
| Trend 55/20 (check) | +112.2% | +27.2% | 45.9% | 65 | 46% | 35% |

| Window | Hold | 20/10 | 40/20 | 55/20 |
|---|---|---|---|---|
| Bull Oct'23–Mar'24 | +259.2% | +107.2% | +156.9% | +151.1% |
| Calendar 2024 | +66.6% | +20.5% | +53.9% | +46.3% |
| Calendar 2025 | −40.4% | −25.6% | −18.6% | −22.6% |
| Bear, last 12 months | −48.3% | −14.8% | −8.3% | −5.7% |

At 0.40% fee the primary makes +64.7% (40/20: +132.0%, 55/20: +124.2%).

**Against the bar set beforehand (primary, 0.80% fee):**
- Full-period return > 0: PASS (+45.3%)
- Bear year better than −15%: PASS, barely (−14.8%)
- At least 2 of 3 variants positive: PASS (3 of 3)
- Max drawdown under half of hold's (needed < 36.9%): **FAIL (54.8%)**. All three variants fail this.
- **Verdict: FAILED the bar.** Recorded as such; no parameter search.

**What the numbers hide:**
- All the profit came from 2023–2024. Trades entered in 2025 lost −589 and in 2026 −222
  (on a 1,000 start). From 2024-04-01 to the end the primary is −27.7% (hold −58.5%).
- The drawdown ran 20 months: peak 2024-12-08, trough 2026-08-01.
- The five best trades made more than the whole net profit (1,112 vs 453): DOGE Sep'24,
  ADA Nov'24, SOL Oct'23, AVAX Nov'23, DOGE Feb'24. Miss two of them and it is a loss.
- Longest losing streak: 24 trades in a row.
- One bull and one bear is ONE cycle. That is too little to call anything proven.
- Do NOT now switch the primary to 40/20 because it scored higher — that is choosing
  after seeing the answer.

**Prediction check:** bull capture 41% (predicted 30–60%: right); bear −14.8% (predicted
−15% to +5%: right, at the edge); "below hold if hold ends up": wrong, it finished 3 points above.

**Check:** `python tests/test_trend_daily.py` (fill timing, fee maths, no look-ahead) passes.

### 2026-12-07 — REBUILD: rules written down BEFORE the first run
Owner asked for a rebuild. This is a different strategy, not a retune of the old one.
Everything below was fixed before any backtest of it was run. Results go in the next entry.

**Hypothesis:** slow trend-following with no profit cap. Winners run until the trend
breaks; most of a bear is spent in cash. Textbook parameters, chosen without looking at
this data.

**Rules (primary):**
- Daily bars (UTC), built from the 1h files in `data_bull/` (2023-08-19 → 2026-11-29). 9 assets.
- Buy: daily close above the highest high of the previous 20 days.
- Sell: daily close below the lowest low of the previous 10 days. This is the only exit —
  no target, no time limit, no other filters.
- Orders fill at the NEXT day's open (no look-ahead).
- Each position gets 1/9 of account equity at entry. No leverage. Unused money sits in cash.
- Fee: judged at **0.80% per side** (the worst Tier-1 taker rate Kraken lists; its pages
  disagree, 0.20%–0.80%). Also reported at 0.40%.
- Trading starts 2023-10-13 for every variant (55-day warm-up) so variants are comparable.

**Robustness check (reported, NOT used to pick a winner):** the same rules at 40/20 and 55/20.
If only one of the three works, that is luck, not edge.

**Benchmarks:** the same 9 assets bought equal-weight on day one and held; and cash (0%).

**Pass/fail, primary rules at 0.80% fee:**
- PASS needs all of: full-period return > 0; trailing-12-month (bear) return better than −15%;
  max drawdown under half of buy-and-hold's; at least 2 of the 3 variants positive.
- The old bar ("beat buy-and-hold in the bull window") is dropped on purpose: a long-only,
  unleveraged trend follower enters late and cannot beat holding through a straight-up run.
  The claim being tested is the full cycle, not the bull leg.

**Prediction (written before running):** captures roughly 30–60% of the Oct'23–Mar'24 bull;
bear year between −15% and +5%; full period positive, but BELOW buy-and-hold on raw return
if hold ended the period up, and above it if hold ended down.

**If it fails:** it is recorded as failed. No parameter search to rescue it.


### 2026-11-30 — Backtest run: the edge question is ANSWERED (no)
Downloaded 9 assets' 1h candles (Coinbase fallback) and ran `shared_baseline` across
two regimes with identical params. **The strategy makes ~0% in every regime:**

| Regime (window) | Strategy avg | Buy-and-hold avg | Beat hold | Notes |
|---|---|---|---|---|
| Bear — trailing 12mo (full) | **−0.4%** | −36% to −66% | 9/9 | "beats hold" only by sitting out; **loses to cash on 8/9** |
| Bull — Oct'23–Mar'24 run | **−0.4%** | **+238%** | **0/9** | captured ~none of the move (SOL hold +815%, AVAX +474%) |
| Bull — full-year 2024 | +0.6% | +92% | 1/9 | |

Only BTC was positive in the bear full-year (+4.2%) — 1 of 9 = noise.

**Root cause (design, not params):** (1) it barely participates — the stacked entry
filters (pullback+breakout+volume+slope+extension+prior-high) were tightened during the
git-history overfitting search until almost nothing qualifies; (2) it caps its own
winners — fixed 3R target + 20-bar max hold exits at 3× risk while assets ran 8×. A
long-only trend bot cannot make money while cutting every winner short. Fix = trailing
stop + looser entries = a different strategy, not a sweep.

Data in gitignored `data/` + `data_bull/`; result CSVs gitignored. Reproduce:
`python backtest/run_matrix.py --config configs/shared_baseline.json` (bear) and a
bull config over data_bull/ windows 2023-10-01..2024-03-31 and 2024.

### 2026-11-24 — Repo review: "can it make money?"

### 2026-11-24 — Repo review: "can it make money?"
Read the whole repo end to end (code, configs, notes, journal01.txt, git history). Verdict: **not as-is, and the gap is evidence not code.**
- Live loop (`bot/main.py`) is paper-only via `PaperTrader`; grep for `create_order`/`add_order` across repo = zero hits. Cannot touch real balance.
- `journal01.txt` (460KB) is entirely the EC2 service crash-looping on `status=217/USER` — never ran a successful iteration.
- No `data/`, no result CSVs; git history opens with "Failed first back test" then ~12 commits adding filters/gates = overfitting search. The walk-forward ranking the repo is built to produce has never been generated.
- Config/code smells: 5m-vs-1h timeframe mismatch; risk sizing in `risk.py` unused by live loop; live exit stop/target only; 0.52% round-trip fee is both a brutal hurdle and pessimistic vs real Kraken Pro fees.
- Strategy template (EMA-stack trend pullback breakout) is legitimate, just unproven.
- Offered to download candles + run the matrix as the free, highest-value next step. Awaiting user answer.
No code changes this session (review only).
