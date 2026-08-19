# OPERATOR.md — the human half of the Trade Card System

Ruleset **v2.1 · long-only · variant A (3×ATR chandelier trail)** — Gate-0 record: +1.20R expectancy, 9.8% max DD, ~0.6 cards/month, max losing streak 9.
The program decides; **you execute and journal**. It never touches the exchange. v2.1 long-only is baked into the file itself — a fresh browser runs the config of record. Zero-card days are the normal state — most days this manual ends at step 2.

## Daily 30-second routine (once, any time after 00:05 UTC)

1. Open the page. It auto-runs "Check for cards" (or press it on the **Cards** tab). If the page was already open, press it anyway — it refreshes market data when a new UTC day has closed.
2. Read the two banners: **breaker status** and **streak N of backtest-max 9**.
3. **If LOCKED: print nothing, place no new entries — but still do step 4.** Locks stop new cards only; existing positions keep their stops and trail.
4. If you hold an open position → read its **model trail state** line (Journal tab, under the table) and move your stop if it says to.
5. If a new card printed → "Placing a card" below. If a pending card shows **TRIGGERED / EXPIRED** → "Journaling" below.

## When a Telegram ping arrives

| Ping | What you do |
|---|---|
| `NEW CARD …` | Open the app, read the full card, place the orders (below). Not from memory — from the card. |
| `TOUCH (intraday, provisional)` | Check Binance: did your limit fill? If yes: place the stop NOW, then Journal tab → the card now offers **Journal TAKEN** (available after an intraday touch) — enter your actual fill. The official trigger is still judged on the daily candle. |
| `TRIGGERED …` | The daily candle touched the zone. If your limit actually filled → journal TAKEN with the real fill. If it did **not** fill (bare touch) → journal **SKIPPED** — the shadow curve keeps score of the miss. |
| `EXPIRED / CANCELLED …` | **Cancel the resting limit order on Binance.** The app journals the card automatically. If you were actually filled earlier (rare mark/candle divergence), do NOT cancel a live position: delete the auto row, add a **manual row** with the card's risk $, and manage the trail. |
| `BREAKER …` | Nothing to execute. Read "Breakers" below. Never trade around a lock. |

Pings require the page to be open somewhere (a desktop tab is the reliable carrier; mobile tabs get throttled). No ping ≠ no card — the daily routine is the backstop.

## Placing a card on Binance (USDT-M Futures)

1. **Margin mode ISOLATED** (operator convention — the card's margin figure assumes isolated at the stated leverage), **leverage exactly as the card says** (3× default; 5× only when the card says so).
2. **Entry — LIMIT BUY at the price in the card's "WORKING LIMIT" box** (the big bold number), **quantity exactly the card's qty**, GTC. The zone beneath it is context; the working limit is the order. Never market-buy, never chase.
3. **The card expires at the close of the date it shows (48h).** Untriggered by then → cancel the limit order. No exceptions, no "one more day".
4. **On fill — immediately place STOP-MARKET SELL** (Close-Position / reduce-only) at the card's stop **S**, full qty. It stays put until the trail arms.
5. **Trail (the v2.1 exit):** the card shows the arming price (entry +1R). **The Journal tab's model-trail-state line is the authority** — check it once per day after the UTC close and move your stop-market **up to the number it prints, never down**. (Fine print: the model arms the trail only on a day after the fill candle, and its line notes when it cannot track your position — then you hold the stop at S until it arms.) If the line says the model already exited, close the position at market and journal it.
6. **If several resting limits could fill at once** (multiple pending cards), remember §4: max 2 open positions, 1 per sector. The app prints conservatively, but resting orders from different days can stack — if fills would exceed the limits, **cancel the excess resting orders immediately**. The Journal tab shows a red §4-violation warning if you ever exceed them.
7. Never: add size, widen a stop, re-enter an expired card, or take a short (v2.1 is long-only — shorts appear in the scanner only as suppressed).

## Journaling (every card gets a row — §5)

- **Filled** → Journal tab → the card sits under "awaiting a decision" → enter your **actual** fill price (+ optional note) → **Journal TAKEN**. The row stays *open* and counts against the 2-position/1-per-sector limits.
- **Closed** → find the open row → enter exit price, **fees+funding $ exactly as Binance reports them** (the Gate-0 record is after costs; a journal that ignores fees flatters you and mis-feeds the breakers), reason (**TRAIL / STOP / MANUAL**) → **Close**. R and balance update automatically. Balance changes *only* this way.
- **Didn't take it** → **Journal SKIPPED** (during Gate 1, type "paper" in the note box on every skip).
- Expired/cancelled cards journal themselves on the next check.

## Breakers — what the banner means and what you must do (§4, §11: absolute)

| Banner | Meaning | Your required behavior |
|---|---|---|
| `DAILY LOCK` | Realized −3% today | No new entries until the next UTC day. Keep managing existing stops per the trail. |
| `STREAK LOCK` | 4 consecutive losing trades | 48h without new entries. **Re-read the losing rows in the journal before resuming.** |
| `DD LOCK` | Balance −15% from the equity high | No cards at all until you press **Acknowledge reduced-risk restart** — press it only when genuinely ready to continue at **0.5% risk**. Risk returns to 1% automatically at a new equity high. |
| `REDUCED RISK 0.5%` | The restart is active | Trade the cards it prints at their (half-size) printed quantities. Nothing else changes. |

Locks apply **only to new cards** — existing positions keep their stops and trail (routine step 4 continues). A lock firing during a drought is the system working (the backtest contains a 9-loss drought). Owner commitments beyond the locks (§4, §11): **nothing loosens until Gate 3's first 50 journaled cards show positive expectancy; then one parameter at a time; risk may rise from 1% to at most 2% only after that evidence. Never mid-drought (§4d).**

## Weekly ritual (3 minutes, same day each week)

1. Journal tab → **Export everything (JSON)** → store the file off-device (it contains your Telegram bot token — treat it as private).
2. Glance at: expectancy vs the +1.20R reference, streak vs 9, drawdown vs 15%.
3. Optionally **Compute shadow curve** — the gap between it and your realized curve is the cost of your skips.
4. Sectors tab: skim the sector map — narratives rotate, and breadth is rule-bearing. Move symbols whose story changed; check the exclusion list still matches your intent.

## Hosting & updating (GitHack)

- Push this folder to a GitHub repo → open `https://raw.githack.com/<user>/<repo>/main/index.html` on your phone/desktop.
- **Data lives per-origin** (browser localStorage): before switching origin or device, Export; after, Import. Keep exactly **one** origin as the book of record.
- After any update of index.html: hard-refresh and check the self-test pills are green (engine fixtures incl. the config-of-record check, breaker thresholds, card lifecycle) before trusting anything else.

## Current phase

**Gate 1 — paper:** journal the next **6 printed cards** as SKIPPED with note "paper", take none. Compare their shadow results to the Gate-0 record, then decide Gate 2 (quarter-size, 0.25% ≈ $6/trade) per GOAL §4c.
