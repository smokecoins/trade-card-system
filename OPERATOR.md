# OPERATOR.md — the human half of the Trade Card System

Ruleset **v2.1 · long-only · variant A (3×ATR chandelier trail)** — Gate-0 record: +1.20R expectancy, 9.8% max DD, ~0.6 cards/month, max losing streak 9.
The program decides; **you execute and journal**. It never touches the exchange. Zero-card days are the normal state — most days this manual ends at step 2.

## Daily 30-second routine (once, any time after 00:05 UTC)

1. Open the page. It auto-runs "Check for cards" (or press it on the **Cards** tab).
2. Read the two banners: **breaker status** and **streak N of backtest-max 9**. If LOCKED — you're done; do nothing, change nothing.
3. If a new card printed → "Placing a card" below. If a pending card shows **TRIGGERED / EXPIRED** → "Journaling" below.
4. If you hold an open position → read its **model trail state** line (Journal tab, under the table) and move your stop if it says to.

## When a Telegram ping arrives

| Ping | What you do |
|---|---|
| `NEW CARD …` | Open the app, read the full card, place the orders (below). Not from memory — from the card. |
| `TOUCH (intraday, provisional)` | Check Binance: did your limit fill? If yes, place the stop NOW, journal TAKEN after. The official trigger is still judged on the daily candle. |
| `TRIGGERED …` | Confirm your actual fill on Binance, journal it (below). |
| `EXPIRED / CANCELLED …` | **Cancel the resting limit order on Binance.** The app auto-journals the card. |
| `BREAKER …` | Nothing to execute. Read "Breakers" below. Never trade around a lock. |

Pings require the page to be open somewhere (a desktop tab is reliable; mobile tabs get throttled). No ping ≠ no card — the daily routine is the backstop.

## Placing a card on Binance (USDT-M Futures)

1. **Margin mode ISOLATED, leverage exactly as the card says** (default 3×; the card says 5× only when margin required it).
2. **Entry — LIMIT BUY** at the card's *working limit* (the zone edge, shown bold), **quantity exactly the card's qty**, GTC. Never market-buy, never chase.
3. **The card expires at the close of the date it shows (48h).** Untriggered by then → cancel the limit order. No exceptions, no "one more day".
4. **On fill — immediately place STOP-MARKET SELL** (Close-Position / reduce-only) at the card's stop **S**. This is the full-risk stop; it stays put until the trail arms.
5. **Trail (the v2.1 exit):** the card shows the arming price (entry +1R). Once price has touched it, check the app **once per day after the UTC close**: the Journal tab's *model trail state* line prints the exact stop level — move your stop-market **up to that number, never down**. Repeat daily until stopped out. If the line says the model already exited, close the position at market and journal it.
6. Never: add size, widen a stop, re-enter an expired card, or take a short (v2.1 is long-only — the scanner shows shorts only as suppressed).

## Journaling (every card gets a row — §5)

- **Filled** → Journal tab → the card sits under "awaiting a decision" → enter your **actual** fill price → **Journal TAKEN**. The row stays *open* and counts against the 2-position/1-per-sector limits.
- **Stopped/exited** → find the open row → enter exit price + reason (**TRAIL / STOP / MANUAL**) → **Close**. R and balance update automatically. Balance changes *only* this way.
- **Didn't take it** → **Journal SKIPPED** (during Gate 1 paper, journal *every* card SKIPPED with note "paper").
- Expired/cancelled cards journal themselves.

## Breakers — what the banner means and what you must do (§4, §11: absolute)

| Banner | Meaning | Your required behavior |
|---|---|---|
| `DAILY LOCK` | Realized −3% today | No new entries until the next UTC day. Manage existing stops per the trail. Do not close the app angry. |
| `STREAK LOCK` | 4 consecutive losing trades | 48h without new entries. **Sit down with the journal and re-read the losers before resuming.** |
| `DD LOCK` | Balance −15% from the equity high | No cards at all until you press **Acknowledge reduced-risk restart** — press it only when you are genuinely ready to continue at **0.5% risk**. Risk returns to 1% automatically at a new equity high. |
| `REDUCED RISK 0.5%` | The restart is active | Trade the cards it prints at their (half-size) printed quantities. Nothing else changes. |

Locks apply **only to new cards** — existing positions keep their stops and trail. A lock firing during a drought is the system working (the backtest contains a 9-loss drought). **No parameter gets loosened mid-drought — that is an owner rule (§4d).**

## Weekly ritual (2 minutes, same day each week)

1. Journal tab → **Export everything (JSON)** → store the file off-device (it contains your Telegram bot token — treat it as private).
2. Glance at: expectancy vs the +1.20R reference, streak vs 9, drawdown vs 15%.
3. Optionally press **Compute shadow curve** — the gap between it and your realized curve is the cost of your skips.

## Hosting & updating (GitHack)

- Push this folder to a GitHub repo → open `https://raw.githack.com/<user>/<repo>/main/index.html` on your phone/desktop.
- **Data lives per-origin** (browser localStorage): before switching origin or device, Export; after, Import. Keep exactly **one** origin as the book of record.
- After any update of index.html: hard-refresh, check the self-test pills are green (engine fixtures, breaker thresholds, card lifecycle) before trusting anything else.

## Current phase

**Gate 1 — paper:** journal the next **6 printed cards** as SKIPPED("paper"), take none. Compare their shadow results to the Gate-0 record, then decide Gate 2 (quarter-size, 0.25% ≈ $6/trade) per GOAL §4c.
