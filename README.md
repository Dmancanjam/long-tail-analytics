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

## Built by

Daryl Andrew Malcolm (Dmancanjam) — built during the Long Tail hackathon,
Dec 2026. One project, one track: all three tools live in this one app.
