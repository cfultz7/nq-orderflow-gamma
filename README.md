# NQ Order Flow + Gamma Levels (TradingView)

Two TradingView indicators I use to trade MNQ/NQ futures. I built them with Claude after canceling a $170 order-flow subscription, to get back the three things I actually used: stacked imbalances, big-trade bubbles and options gamma levels.

![MNQ 1-hour chart, Dec 2026: each day shows the gamma levels that were live that day](mnq-gamma-history.jpg)

## What's in here

| File | What it does |
|---|---|
| `order-flow-toolkit.pine` | Stacked imbalance zones + big volume bursts |
| `qqq-gamma-levels-on-nq.pine` | QQQ dealer-gamma levels (call wall, put wall, gamma flip, max pain) converted onto the NQ/MNQ chart, updated automatically every weekday before the open, with each past day showing the levels that were actually live that day. Also draws same-day (0DTE) call wall, put wall and gamma flip, plus a one-day expected-move band |

## How it works

**Stacked imbalances (real data).** TradingView's footprint gives the actual buy and sell volume traded at each price inside a bar. The script looks for 3+ price rows in a row where one side traded at least 3x the other, draws that as a zone, and keeps it on the chart until a candle closes through it (wicks don't count), then grays it out so you can see where it failed. Overlapping zones merge so the chart stays readable.

**Big volume bursts (approximation).** Pine Script can't see individual trades, so this isn't a true "big trades" tool. It looks at 1-second bars inside each candle and marks the single biggest second, but only if it traded at least 6x the normal volume for that market. Bubble size scales with how unusual it was. Hover for the contract count.

**Gamma levels (a model).** Dealer gamma is estimated from options open interest, which only updates once a day, so the levels are fixed for the session. They're computed on QQQ and converted to NQ prices with the NQ/QQQ ratio at QQQ's prior close, locked for the day, so each day draws as one flat line. Each day's levels start at 8:00 ET, when they're published. A scheduled job pulls the levels every weekday morning and appends that day to the history in the script, so the chart shows what the levels were in real time instead of today's levels painted over the past. Treat the lines as zones, not exact ticks.

**0DTE levels (a model).** The call wall, put wall and gamma flip again, but using only the QQQ options that expire that same day. They go live at 8:00 ET, convert to NQ prices with the same locked ratio, and only show for the day they were logged for. You can turn them off in the settings.

**Expected move (a model).** A shaded band showing how far QQQ might move in one day: QQQ prior close × front-expiry ATM implied vol × √(1/252), added to and subtracted from the prior close, then converted to NQ prices. The band is calculated before the open and logged with the 0DTE levels. The script draws it but doesn't calculate it. You can turn it off too.

## What's real and what isn't

- Imbalance zones: measured from real footprint data.
- Bubbles: a proxy for large trades, not individual prints.
- Gamma levels: a model that assumes how dealers are positioned. QQQ is also a proxy for NQ.
- 0DTE levels: also a model. The levels and the implied vol come from a free modeled data feed (OptionWhales).
- Expected move: a 1-sigma model estimate. In theory price stays inside it on about 68% of days.
- Bubbles only show on recent history, since TradingView keeps limited 1-second data.
- The level history starts Dec 11, 2026. One week of levels lining up with price is a story, not evidence. I'm logging every day to see how often price actually reacts at them.
- The 0DTE and expected-move history starts Dec 21, 2026.

## Setup

1. TradingView Premium or higher (footprint and seconds data need it).
2. Pine Editor → paste each file → Save → Add to chart.
3. Chart the actual contract (e.g. `MNQH2027`) instead of `MNQ1!` so roll adjustments don't shift your levels.
4. Chart theme I use: background `#0B0E14`, up candles `#E8EDF2`, down `#3A4150` with `#5A6270` borders and wicks.

## How I built it

I can read the logic in these scripts and explain every setting, but I'm not a Pine developer. I designed what each tool should show and why, tested it against my own trading, and had Claude write and debug the code. I checked every version on live MNQ data through TradingView's compiler before using it. The first version drew ~5,900 bubbles on the same history the current one draws ~160 on, so most of the work was deciding what *not* to show.

## Disclaimer

For education and my own trading. Not financial advice.
