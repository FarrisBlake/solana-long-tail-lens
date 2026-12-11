# 🔭 Solana Long-Tail Lens

**Long Tail: CoinGecko API Hackathon on Solana — Analytics, Data & Media track.**

Paste any Solana token mint and get one risk snapshot that answers the two
questions that matter for long-tail tokens: *is there a real market, and can
the deployer still mint or freeze?*

## What it combines

- **CoinGecko API** — `GET /coins/solana/contract/{mint}`: price, 24h change,
  market cap, 24h volume. With an Analyst key (`?key=YOUR_KEY`) it calls the
  Pro endpoint (`pro-api.coingecko.com`, `x-cg-pro-api-key` header); without a
  key it uses the public endpoint and degrades gracefully when rate-limited
  or when the token is not indexed yet — which is exactly the long-tail case.
- **Solana JSON-RPC** (read-only) — `getTokenSupply` and
  `getAccountInfo` (jsonParsed): supply, decimals, and whether **mint
  authority** / **freeze authority** are still set. A live mint authority
  means supply can be inflated; a live freeze authority means holders can be
  frozen. Those are the classic long-tail rug signals, checked straight from
  chain state rather than a listing page.

The page ends with a plain-language risk verdict (🔴 authority risk /
🟡 authorities clean but market data thin / 🟢 renounced + market data
present) and lists every flag behind it.

## Why this fits the track

CoinGecko data is the market core of the tool; Solana is used for real
on-chain reads, not decoration. The whole point is the long tail: tokens too
small to be indexed still get a useful answer from chain state, and tokens
that are indexed get market context next to the authority checks.

## Run it

- Live demo: see the GitHub Pages link in this repo's About section.
- Locally: open `index.html` in any browser, or serve statically
  (`npx serve .`). Optional CoinGecko Analyst key: append `?key=YOUR_KEY`.
  The key is read from the URL at runtime and is never stored in this repo.

## Design choices

- Read-only by design: no wallet connection, no signatures, no funds at risk.
- Single static file, no build step, no dependencies, no tracking.
- Preset buttons (USDC / BONK / JUP) so anyone can see a full snapshot in one
  click; any other mint can be pasted in.

## Built during the hackathon

Created 2026-12-12 for this hackathon. Data snapshot only — not financial
advice.
