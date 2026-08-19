# GOAL.md — Trade Card System ("the Program")

Product goal document. This is the durable specification. Implementation decisions may change; nothing in OWNER RULES changes without the owner's explicit confirmation.

---

## 1. What this is

A self-contained trading decision-support system for Binance USDT-M perpetual futures. It scans the full market, applies a fixed mechanical ruleset, and outputs **complete, ready-to-execute trade cards** — or nothing. The owner executes all trades manually. The program never touches the exchange account (read-only public data; no API keys in Phase 1–3).

The program's priority order, non-negotiable:
1. **Preserve capital** (the account balance is the only trading capital; there is no refill)
2. Enforce consistency (identical rules every scan, immune to mood, streaks, FOMO)
3. Find opportunities

A day with zero trade cards is a **valid and common output**, not a failure.

## 2. Owner context (drives design)

- Trading capital: **$2,000–3,000 USDT** (owner sets exact starting balance in-app; app tracks it thereafter)
- This balance is the entire capital — drawdown protection is a hard requirement
- Owner style being encoded: SMA-200 context + volume expansion + narrative/sector confirmation
- Execution: manual on Binance, phone or desktop
- Phase 4 (automation) is future scope — architecture must keep decision logic separate from any execution layer, but NO order execution code is in scope now

## 3. Capability questions the finished system must answer

1. Across all Binance USDT-M perps right now, which pairs are within striking distance of their 200-day SMA, with volume >2× their own 30-day average, in a sector that is moving as a group — and of those, which offer ≥2:1 reward-to-risk at current price?
2. For the best such setup: exactly what entry zone, stop price, target prices, position size in units and USDT margin (at what leverage), so the trade risks exactly the ruleset % of the CURRENT account balance?
3. What is my current balance, and how has it evolved trade by trade since inception?
4. Am I allowed to trade right now, or has a circuit breaker (daily loss limit, losing-streak pause, drawdown lockout) fired?
5. Which of my past 50 cards won, lost, or expired — and what is my actual win rate, average R, expectancy, and max drawdown?
6. Which signal conditions have historically been present on winning cards vs losing cards (per the journal)?
7. Which narrative sectors are hot this week (breadth: % of sector members flagged), and is a given card aligned with or against its sector?
8. If I had taken every card (including ones I skipped), what would the equity curve look like vs my actual curve?
9. Which cards are live right now, which are pending trigger, and which expired untouched?
10. What changed since the last scan — new cards, invalidated cards, triggered cards?

## 4. OWNER RULES (confirmed ruleset v1 — owner may veto/adjust any number before build)

### Setup definition (ALL conditions required for a card to print)
- **Context**: price within ±4% of the 200-day SMA, AND interacting with it in one of two patterns:
  - RECLAIM: closed above SMA-200 within the last 3 daily candles after trading below it ≥5 days → long bias
  - REJECT: closed below SMA-200 within the last 3 daily candles after trading above it ≥5 days → short bias
  - (Bounce off SMA-200 as support/resistance with a clear wick counts as reclaim/reject respectively)
- **Participation**: 24h volume ≥ 2.0× that pair's own 30-day average volume
- **Narrative confirmation**: the pair's sector shows breadth — ≥40% of sector members green (for longs) / red (for shorts) on the day, or the sector's aggregate 24h volume ≥1.5× its 30-day average
- **Quality filters**: pair must have ≥6 months of history (else no SMA-200), ≥$10M 24h volume (liquidity floor), and not be in the owner's exclusion list

### Trade card contents (every card, no exceptions)
- Pair, direction, timestamp, signal conditions that fired (with actual values)
- Entry zone (limit level or zone, never "market buy now")
- Stop-loss price: at structure (beyond the SMA-200 by 0.5×ATR(14), or beyond the trigger candle's extreme — whichever gives the trade room) — never arbitrary %
- Target 1 at 2R (close 50%), Target 2 at 3.5R (close rest); move stop to breakeven after T1
- Position size: computed so that (entry − stop) × quantity = risk% × CURRENT balance. Card shows quantity, notional, required margin at 3× leverage (leverage capped at 5×, default 3×; leverage changes margin required, never risk taken)
- Time-based invalidation: entry not triggered within 48h → card expires
- Thesis invalidation: daily close beyond stop level before entry → card cancelled

### Risk rules (the capital-preservation core)
- Risk per trade: **1.0%** of current balance during proving phase (first 50 cards); owner may raise to max 2% only after journal shows positive expectancy over ≥50 cards
- Max **2 concurrent open positions**; max 1 per sector
- Max **3 new cards accepted per day**
- **Daily circuit breaker**: −3% balance in a day → program displays LOCKED until next day, prints no cards
- **Streak breaker**: 4 consecutive losing trades → 48h lockout + banner telling owner to review journal before resuming
- **Drawdown lockout**: balance −15% from equity high → program stops printing cards entirely and requires owner to explicitly acknowledge a "reduced risk restart" (risk drops to 0.5% until new equity high)
- Balance updates ONLY from journal entries (owner records each trade result); program compounds all sizing from current balance

### What the program must NEVER do
- Print a card that violates any rule above, even by rounding
- Suggest increasing size, leverage, or frequency after losses
- Hide or soften drawdown numbers
- Execute, place, modify, or cancel any real order (out of scope until Phase 4, which requires a separate owner decision)

## 4b. Backtest module (Gate 0 — runs before any money, ever)

- Runs the EXACT ruleset in section 4 (same code path as the live card engine — one rules engine, two callers) over the last 2–3 years of daily klines across all eligible USDT-M perps
- Simulates every card: entry at zone, stop, T1 (close 50%, stop to BE), T2, 48h expiry — including 0.05% taker fees per side and a 0.1% slippage assumption
- Outputs: total cards, win rate, avg R, expectancy per card, max drawdown of the simulated equity curve, cards per month, per-sector and per-direction breakdown, and the 20 best/worst simulated trades for owner inspection
- Also logs historical funding rate at each simulated entry (context data for future rule candidates; not a rule in v1)
- **Go/no-go gate**: positive expectancy after fees over the full period AND max drawdown < 25% simulated. Fail → owner and Claude adjust ONE threshold at a time, re-run, and if it can't pass honestly, the ruleset is rejected before a cent is risked. Curve-fitting warning: more than 3 rounds of threshold tuning = overfitting risk; stop and reconsider the approach instead.

## 4c. Four-gate capital protocol (replaces blind proving)

1. **Gate 0 — Backtest** ($0): ruleset must pass 4b
2. **Gate 1 — Paper** ($0, the next **6 printed cards** — card-count, not calendar weeks; amended 2026-08-19): live cards journaled, nothing taken; live results must resemble backtest (no regime break). Rationale: ruleset v2.1 prints ~0.6 cards/month, so a calendar-based paper phase would observe almost nothing; six cards is the unit of evidence, however long they take to arrive
3. **Gate 2 — Quarter-size** (0.25% risk ≈ $6/trade, 15–20 cards): proves execution, fills, slippage, and owner discipline
4. **Gate 3 — Full size** (1% risk): only after Gates 0–2 pass; circuit breakers active throughout
- Data for each pair displays funding rate and open interest on cards as CONTEXT (visible, not rule-bearing in v1)

## 4d. Ruleset v2 (2026-08-19) — v1 rejected, new hypothesis (owner-confirmed)

**Gate-0 record, ruleset v1: REJECTED per §4b on 2026-08-19.** Backtest: 3 years, 620 pairs including delisted (no survivorship bias), deterministic, costs included.
- v1 as specified in §4: expectancy −0.071R per filled card, max DD 20.6% → NO-GO (expectancy).
- Tuning round 1 (bounce patterns off, crosses only): −0.022R / 14.2% DD — improved, still negative.
- Tuning round 2 (BTC-regime alignment): −0.103R / 19.6% DD — **worse**. Lesson recorded: SMA-200 reclaims cluster at market turns when BTC is still below its own SMA-200; a cross-market "BTC above" filter removes exactly the trades that carried the edge and keeps the worst shorts.
- Per §4b the v1 line is concluded before any capital was risked. The v1 record and its tuning log are archived in the program.

**v2 hypothesis** (replaces §4's exit bracket and adds one entry condition; everything else in §4 stands):

1. **Exits — trailing instead of fixed targets.** Initial stop unchanged (structure stop per §4). Once price touches entry +1R, the stop trails, ratchet-only (never loosens), computed on completed daily candles and in force from the next day. Two candidate mechanizations, BOTH run through Gate 0; the survivor (if any) becomes v2's exit:
   - **Variant A — chandelier:** stop = highest high since fill − 3.0 × ATR(14).
   - **Variant B — higher lows:** each confirmed 3-day swing low (low[d−1] < low[d−2] and low[d−1] < low[d], confirmed on day d) that is higher than the current stop becomes the stop. Shorts mirrored with swing highs.
   No partial exits, no breakeven step (the trail passes breakeven naturally). Positions ride until the trail is hit.
2. **Entry adds weekly-trend alignment** — the pair's OWN higher timeframe (not BTC's; see the v1 round-2 lesson): RECLAIM longs require the signal-day close ≥ the pair's SMA-140 (20-week equivalent) AND SMA-140 rising versus 28 days earlier; REJECT shorts mirrored (close below, SMA-140 falling). Missing history for either test ⇒ no card (never guess).
3. Everything else inherits v1 exactly: RECLAIM/REJECT cross events only (bounce patterns stay off), ±4% proximity, relVol ≥ 2.0, narrative breadth, quality filters and exclusion list, 1% risk sizing with tick/step/margin/bracket guards, 2 concurrent / 1 per sector / 3 per day, circuit breakers, 0.05% taker fee per leg, 0.1% slippage on stop-type exits, 48h entry expiry.

**v2 pass bar (raised — ALL three required):**
- expectancy ≥ **+0.10R** per filled card after costs
- max drawdown **< 25%** (primary curve)
- expectancy **positive in ≥ 2 calendar years** of the simulated window

Tuning budget resets for v2: 3 rounds, one threshold at a time, same overfitting stop. Choosing between variants A and B from their Gate-0 results is part of defining v2, not a tuning round.

**v2.1 (2026-08-19, tuning round 1 of 3): long-only.** Shorts under v2 went 0-for-4 at −1.03R average in both exit variants; disabling them (shortsOn 1→0) is logged as v2's tuning round 1. **Config of record: variant A (3×ATR chandelier), long-only.** Variant B's headline expectancy is dominated by a single +50.3R outlier (median fill is a loss) and is kept only as an archived comparison.

**Regime character (owner-acknowledged, from the v2 Gate 0 record):** this system's profit concentrates in regime turns — in the 3-year window, effectively 2023 (n=1 long fill) and 2024 (n=4) carried nearly all of the R, while 2025 produced ten fills at ≈ 0R and a long losing drought (Dec 2024 → Sep 2025): maximum losing streak 10 consecutive cards in the v2 all-directions run, **9 in the v2.1 long-only config of record**. Bootstrap 90% CI on variant-A expectancy (all fills): [−0.18R, +2.07R] with P(≤0) ≈ 10%. The edge pays in rare bursts separated by long droughts; droughts are the expected state, not evidence of breakage. Circuit breakers WILL fire repeatedly during droughts — that is them working. No parameter may be loosened mid-drought in response to inactivity.

## 5. Journal (built in Phase 1, not later)

Every card gets a journal row, whether taken or not: card ID, all card fields, owner action (TAKEN / SKIPPED / EXPIRED), fill price, exit price, exit reason (amended 2026-08-19 for ruleset v2.1's trailing exit: TRAIL / STOP / MANUAL), result in R and USDT **net of exchange fees and funding** (the Gate-0 pass bar is after costs, so the journal must be too), balance after, and a free-text note. Journal view shows: win rate, avg win R, avg loss R, expectancy per card, max drawdown, equity curve chart, and the shadow curve (if every card had been taken). Data persists in localStorage with one-click JSON export/import for backup.

## 6. Interface

- Single self-contained HTML file (works offline once loaded except for API calls), mobile-first dark theme, hostable on GitHack like the owner's previous scanner
- Views: **Cards** (today's cards + live/pending ones), **Scanner** (full flagged-pairs table, sortable), **Sectors** (narrative heat map), **Journal** (log + stats + equity curve), **Settings** (balance, risk %, exclusion list, sector map editor)
- The Cards view displays the **current consecutive-loss streak from the journal next to the backtest maximum (9 for ruleset v2.1's Gate-0 record)** — e.g. "streak 4 of backtest-max 9" — so a live drought is read in its historical context rather than as novel failure (added 2026-08-19; see the regime-character note in §4d)
- Sector map: editable JSON in Settings tagging each symbol to a narrative (AI, RWA/tokenization, memes, L2, DeFi, gaming, exchange tokens, privacy, CLARITY-related, other); owner maintains it as narratives evolve
- Scan runs on page load + manual refresh button; shows scan timestamp and any API errors plainly
- Optional Telegram notifications (owner-added 2026-08-19): while the page is open it can run a scheduled check and message the owner's OWN bot when a card prints, a pending card triggers or expires, or a circuit-breaker state changes. Bot token and chat id live only in the browser's localStorage; the page talks only to api.telegram.org; notifications are strictly outbound — no inbound control, no execution (§8 boundaries unchanged). Mobile browsers throttle background tabs, so a desktop tab (or an open phone tab) is the reliable carrier

## 7. Data

- Binance public futures REST API only (fapi.binance.com, no keys): exchangeInfo, 24h tickers, daily klines (SMA-200/ATR/volume + full backtest history), premiumIndex (live funding rates), fundingRate (historical funding), openInterest (context display)
- No TradingView dependency of any kind
- Must handle 400+ pairs without hitting rate limits (batch requests, respect weight limits, cache klines for the session; backtest fetches run sequentially with throttling and cache to localStorage/IndexedDB so re-runs are instant)
- If data for a pair fails to load, that pair is excluded from cards this scan — never guess with partial data

## 8. Out of scope (hard boundaries)

- No order execution, no API keys, no withdrawal/transfer of anything
- No ML/AI prediction in v1
- No rule-bearing indicators beyond: SMA-200, volume averages, ATR(14), sector breadth — additions ONLY via the promotion protocol below
- No social-media/sentiment scraping in v1 (narrative = sector breadth, mechanically computed)
- No paid or unverifiable data sources (this excludes Coinglass-style estimated liquidation clusters: not reproducible from source data, therefore never rule-bearing)

## 8b. Signal candidates ledger (parked, not forgotten)

Ideas live here until they earn promotion. **Promotion protocol**: a candidate becomes a rule only if (a) it can be computed from free, verifiable source data, (b) adding it to the backtest improves expectancy without cutting card count below ~5/month, and (c) after going live, 30+ journaled cards confirm the improvement. One promotion at a time.

| Candidate | Data source | Status |
| --- | --- | --- |
| OI trend rising during setup | Binance openInterestHist (free) | Context on cards in v1; test for promotion after Gate 3 |
| Funding rate extremity (crowding fade) | Binance premiumIndex/fundingRate (free) | Context on cards in v1; historical funding logged by backtester |
| Liquidation spike events | Binance forceOrder websocket (free, partial) | Parked; context-only if ever added — cluster maps stay out permanently |
| Headline count per coin | CryptoPanic free API | v1.5 candidate, context-only display, never rule-bearing |
| Higher-timeframe confluence (weekly SMA) | Binance klines (free) | Parked; backtestable, eligible for promotion testing |


## 9. Build order (each step verified by owner before the next)

1. Data layer with built-in self-tests: fetch all perps + history; SMA-200, ATR, relative volume each computed two independent ways and cross-checked automatically; any mismatch is displayed as an error. Owner does ONE 10-minute spot-check of 3–5 pairs against Binance's own chart, once.
2. Rules engine (shared by backtest and live cards) + backtest module — run Gate 0, owner reviews results and best/worst trades
3. Only if Gate 0 passes: Scanner view + sector map + sector breadth
4. Card engine (same rules engine, live data): owner verifies sizing arithmetic on 3 sample cards (5-minute check)
5. Journal + balance tracking + stats + circuit breakers — owner tests lockouts by entering fake losing trades
6. Polish: mobile layout, export/import, GitHack deploy → Gate 1 (paper) begins

## 10. Acceptance evidence (the system is DONE when)

- Automated self-tests green: all indicators cross-check via two independent computations
- 3–5 randomly chosen pairs' SMA-200 and volume figures match Binance's own chart within rounding (one-time owner glance)
- Backtest module reproduces identical results on re-run (deterministic) and its fee/slippage math is visible per simulated trade
- A hand-computed position size matches the card's to the cent
- Entering fake trades in the journal moves the balance correctly and fires each circuit breaker at exactly its threshold
- The file runs from GitHack on the owner's phone with all views usable
- A full scan of all USDT-M perps completes without rate-limit errors

## 11. Capital commitment protocol (owner commitment)

No real money before Gates 0–2 pass, in order (see 4c). Every card journaled, including skips, from Gate 1 onward. Only after Gate 3's first 50 cards show positive expectancy does any parameter loosen — one parameter at a time. A circuit-breaker lockout is absolute: the owner does not trade around it.
