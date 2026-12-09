# Long Tail Analytics

Three CoinGecko-powered analytics tools for Solana's long tail, built for the
CoinGecko + Superteam Long Tail hackathon — Analytics, Data & Media track.

**Live app:** https://muse.ai/s/long-tail-analytics-gxp76xwzxfxvsxie/UMDLSup-Rv8HouXE9OdXXjE-qFc4y2zCMqGpfb6fSGs

## What it does

Most Solana tokens fade fast. Long Tail Analytics answers three questions
about the ones that don't — using live CoinGecko data, with clearly-labelled
demo data only as a fallback when the live connection can't be reached.

### 1. Launchpad Survival Dashboard
Tracks tokens launched on Solana and shows how many still have real
liquidity after 7 and 30 days, broken down by launchpad — pump.fun, Raydium,
Meteora, Orca and others. Headline survival stats, a by-launchpad comparison,
and a table of recent launches (age, liquidity now vs at launch, alive/dead
status), plus a plain-English methodology note defining "alive".

### 2. Narrative Rotation Tracker
AI, DePIN, Payments, RWA and Memes — each sector's share this week vs last
week, the top tokens driving each one, biggest gainer and loser, and an
auto-written weekly note you can copy.

### 3. Daily Market Recap Generator
Today's top 5 gainers and losers, volume shifts, notable new pools, and a
recap you can copy for X or Telegram or download as a text file.

## How to use it

Open the live link above — nothing to install. The app tries to load live
CoinGecko data itself when you open it.

- If you see an amber "demo data" banner, the live connection didn't load
  that time. Hit **Try live data** to retry.
- To use live data with higher limits, paste your free CoinGecko Analyst
  API key into the key field in the app. Visitors never need a key.

## API key

Hackathon builders can claim a free CoinGecko Analyst API key (free until
31 Dec 2026) via the access form on the Superteam listing — fill it in by
**12 Dec 2026, 23:59 UTC**. The form asks for your email, name, country,
and your Superteam Earn profile link.

**Never commit an API key to this repo.** The key lives only in the app's
key field in your browser, never in the code.

## Tech

- Single-page app, no backend, no build step — open `index.html` and it runs.
- Data: CoinGecko API on-chain endpoints for Solana (network id `solana`).
- CoinGecko data is a core part of the product, and CoinGecko attribution
  is shown wherever their data appears.

## How CoinGecko API is used

CoinGecko data is core to the product — every tool reads live CoinGecko data
in the visitor's browser, with no backend and no server key. The app uses
CoinGecko's public Onchain API for Solana (network id `solana`):

- **Launchpad Survival Dashboard** — `GET /api/v3/onchain/networks/solana/new_pools`
  — new Solana pools, with the launchpad read from the pool's DEX source
  (pump.fun, Raydium, Meteora, Orca, others grouped as Other).
- **Narrative Rotation Tracker** — `GET /api/v3/coins/categories` — category
  market-cap shares, grouped into AI, DePIN, Payments, RWA, and Memes & Other.
- **Daily Market Recap Generator** — `GET /api/v3/onchain/networks/solana/trending_pools`
  — trending Solana pools for the day's biggest gainers and losers.

If the live connection can't be reached, the app says so: it shows
clearly-labelled demo data with an amber banner and a "Try live data" button,
and the banner turns green when live data loads. Demo data is never presented
as live. An optional free CoinGecko Analyst API key can be pasted into the key
field in the app for higher limits — the key stays in that browser tab only, is
sent only to CoinGecko, and is never saved or committed to this repo.

## How Solana is used

All three tools are about Solana: tokens launched on Solana, Solana sectors and
narratives, and Solana market activity. The app only reads public data about
Solana tokens and pools through CoinGecko. Everything is read-only — no wallet
connection, no transactions, no signing, nothing sent to the Solana chain.

## Screenshots

![Tool 01 — Launchpad Survival Dashboard](screenshots/tool-01-survival.png)
![Tool 02 — Narrative Rotation Tracker](screenshots/tool-02-narrative.png)
![Tool 03 — Daily Market Recap Generator](screenshots/tool-03-recap.png)

## Built by

Daryl Andrew Malcolm (Dmancanjam) — built during the Long Tail hackathon,
Dec 2026. One project, one track: all three tools live in this one app.
