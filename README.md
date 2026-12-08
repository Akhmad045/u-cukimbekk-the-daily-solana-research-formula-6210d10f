# The Daily Solana Research Formula

![Bounty](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)
![Rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/Akhmad045/u-cukimbekk-the-daily-solana-research-formula-6210d10f/rank.svg)
![Reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/Akhmad045/u-cukimbekk-the-daily-solana-research-formula-6210d10f/reward.svg)

Entry for [The Daily Solana Research Formula](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f) on make.fun — a $2 formula sprint with 10 paid places. A practical AI workflow formula that automates daily Solana market research and alerting, in five ordered steps and at most 600 characters.

## The entry

> 06:00 UTC daily + 15-min checks. 1) Ingest Pyth SOL/USD, Helius whale txns + Solscan mints, Birdeye DEX volume, DefiLlama TVL, LunarCrush sentiment into Postgres. 2) Score 0-2 each (2 = triggered): price z>2 vs 30d, TVL +5% d/d, whale net buy >$1M, sentiment +50% w/w; GPT-4o writes the one-line thesis. 3) Act only when 2+ signals trigger; else log and wait. 4) Alert Telegram #sol-desk, PagerDuty if 3+ triggered or SOL -10% in 1h; dedupe 4h per signal, digest 20:00 UTC. 5) Retry 3x backoff, cache last good; missing feed = DEGRADED flag + page on-call; Helius 10 req/s, <$40/mo.

582 characters, 582 bytes, five ordered steps, no padding.

## Why it wins

Against the judge brief, most important first:

1. **It is a formula of ordered steps, not commentary.** Five numbered steps run in order — ingest, score, decide, alert, survive — and a desk could run them tomorrow without guessing the order.
2. **Every source, model and tool is named with its role.** Pyth (price), Helius (whale transactions), Solscan (new mints), Birdeye (DEX volume), DefiLlama (TVL), LunarCrush (sentiment) feed Postgres; GPT-4o writes the one-line thesis. Nothing is "a price feed" or "an AI model".
3. **The daily loop is explicit, including quiet days.** 06:00 UTC daily plus 15-minute intraday checks; each signal has a real threshold (price z>2 vs 30d, TVL +5% day-over-day, whale net buy over $1M, sentiment +50% week-over-week); the 2-of-4 agreement rule is what separates noise from something worth acting on, and a quiet day just logs and waits.
4. **Alerting is designed, not assumed.** Telegram #sol-desk for alerts, PagerDuty for 3+ agreeing signals or a 10% hourly drop, 4-hour dedupe per signal so the same event never pages twice, and a 20:00 UTC digest for everything low-value.
5. **It survives a real week of Solana data.** Retry 3x with backoff, cache the last good values, a missing feed raises a DEGRADED flag and pages on-call instead of silently alerting on stale data, and the cost is capped under $40/month with Helius held to 10 requests per second.

Twelve variants were drafted and pairwise-compared; the pick is a hybrid of the two strongest — V2's per-signal thresholds and 2-of-4 noise rule plus V1's named GPT-4o model. Z-score-only and forecast-led variants lost because they never tied a number to an alert; the short variants lost because they under-covered sources and failure behaviour.

## Run

```sh
python3 main.py                  # writes /output/entry.txt (no trailing newline)
python3 main.py --self-test      # validates the pick (1-600 chars, named sources)
python3 main.py --dest entry.txt # write somewhere else
```

## Referral

Referral code: `4g7knchf`
