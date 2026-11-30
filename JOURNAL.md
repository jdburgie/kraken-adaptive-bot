# Kraken Adaptive Bot — Journal

## Status: SHELVED 2026-11-30 — no edge (evidence below)

The strategy as built returns ~0% in **every** regime tested. It does not make money.
Not a tuning problem — a design problem (see the 2026-11-30 entry). Shelved by the
owner's decision. Re-open only to REBUILD the exit/entry mechanics, not to tweak knobs.

## Todos
- [ ] IF reviving: replace fixed `reward_risk:3` target + `max_hold_bars:20` exit with a TRAILING stop so winners can run (the #1 reason it captured 0% of a +238% bull run)
- [ ] IF reviving: loosen the stacked entry filters — it took 6–16 trades in a 6-month screaming bull, i.e. it barely participates
- [ ] IF reviving: re-run the two-regime test below as the pass/fail bar (must beat buy-and-hold in the bull window AND beat cash in the bear window)
- [ ] Fix timeframe mismatch: `bot/config.py` hardcodes `TIMEFRAME="5m"` but all research is 1h (only matters if revived)
- [x] Downloaded 1h candles (9 assets, Coinbase — Binance geo-blocks us with HTTP 451)
- [x] Ran `run_matrix.py` and benchmarked vs buy-and-hold across bear + bull regimes
- [x] Ported `DRY_RUN` credential gate into `bot/` (commit bbb49b1) — refuses live trading without keys

## Entries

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
