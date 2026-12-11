# CekToken — Solana Token Safety Checker

Paste any Solana token address and get a plain-language safety verdict before you swap: liquidity, pool age, 24h buy/sell pressure, volume health, FDV-to-liquidity ratio, and holder count — each explained in human words, in Bahasa Indonesia or English.

Built for the **Long Tail Hackathon (CoinGecko × Superteam)** — Consumer Apps track. Built during the hackathon window (1–15 Dec 2026).

## Why

New Solana tokens are where people lose money fastest: thin liquidity, brand-new pools, and sell pressure they can't read from a chart. CekToken turns raw onchain data into one clear answer — *relatively safe, caution, or high risk* — with the reasons spelled out, so a first-time buyer can decide without a finance degree.

## How it works

1. User pastes a Solana token mint address (or taps a preset: BONK, USDC, JUP, wSOL).
2. The app fetches live onchain data (see data sources below).
3. A transparent, open scoring model (0–100) evaluates:
   - **Liquidity** — total USD across the token's Solana pools
   - **Pool age** — days since the oldest pool was created
   - **Sell pressure** — 24h sells vs buys
   - **FDV / liquidity ratio** — valuation fragility
   - **Volume / liquidity** — market activity
   - **Holder count** — distribution breadth (CoinGecko, when available)
4. The user sees the verdict, every metric with a plain-language note, the exact reasons behind the score, and one-tap links to swap on Jupiter, inspect on Solscan, or open DexScreener / CoinGecko.

The scoring rules live in `scoreToken()` in `index.html` — no black box, no fabricated numbers. Every figure on screen comes from a live API response.

## How CoinGecko API is used

CoinGecko Onchain API is the **primary data source** when a key is provided (the app accepts a Demo/Analyst key in its settings panel; the key is used only in the visitor's browser and never sent to our servers):

- `GET /api/v3/onchain/networks/solana/tokens/{address}` — token name, symbol, image, price (USD), total reserve/liquidity (USD), 24h volume, FDV, 24h price change
- `GET /api/v3/onchain/networks/solana/tokens/{address}/info` — holder count and token info

Headers: Analyst/Pro keys are sent as `x-cg-pro-api-key` to `pro-api.coingecko.com`; Demo keys as `x-cg-demo-api-key` to `api.coingecko.com` — the app tries Pro first and falls back to Demo on an auth error, so either key type works. Solana's network ID is `solana`, per the CoinGecko onchain docs.

Without a key, the app falls back to the public DexScreener API so the demo always works; DexScreener also fills pool-age and buy/sell transaction counts that complement CoinGecko. CoinGecko data is attributed in the UI footer and source line, following the CoinGecko attribution guide.

## How Solana is used

- All data is Solana-specific: CoinGecko network `solana`, DexScreener `chainId=solana` pools only
- Input validation for Solana base58 mint addresses
- Deep links into the Solana ecosystem: Jupiter swap (`jup.ag/swap/SOL-{mint}`), Solscan token pages, and CoinGecko's Solana contract pages
- The product solves a Solana-native problem: pre-swap due diligence on Solana DEX tokens

## Run it

It's a single static file — no build step.

```bash
# any static server works, e.g.:
python3 -m http.server 8000
# then open http://localhost:8000
```

Or open `index.html` directly in a browser. Optional: paste a CoinGecko API key in the settings panel for CoinGecko-primary data. See `.env.example` for the optional server-proxy pattern if you prefer keeping a key server-side.

Deep link: `index.html?token=<mint-address>` runs a check immediately.

## Screenshots

Home — paste a Solana token address:

![CekToken home](screenshots/01-home.png)

BONK — safety score 80/100, relatively safe:

![BONK result](screenshots/02-bonk-green.png)

A brand-new, thin-liquidity token — safety score 20/100, high risk:

![Risky token result](screenshots/03-risky-red.png)

## Disclaimer

CekToken is a research aid, not financial advice. Scores are heuristic and educational. Always verify independently before transacting.

## License

MIT
