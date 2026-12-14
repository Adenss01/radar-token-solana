# Radar Token Solana — Don't Be the Exit Liquidity

A bilingual (Indonesian/English) danger radar for newborn and trending Solana
tokens. It scans live Solana DEX pools with CoinGecko onchain data and turns
them into one transparent **danger score (0–100)** with plain-language reasons,
so beginners can say "not this one" with confidence instead of becoming
someone else's exit liquidity.

Built for the CoinGecko × Superteam **Long Tail: Analytics, Data & Media**
track (Dec 2026). Everything in this repo was built during the hackathon
window, starting 14 Dec 2026.

![Dashboard](screenshots/dashboard.png)
![Token detail with on-chain check](screenshots/detail.png)

## The insight

New Solana tokens launch every minute, and most are traps: minutes old,
a few thousand dollars of liquidity, FDV hundreds of times the real money in
the pool. Raw DEX tables show the numbers but not the meaning. Radar computes
the meaning:

- **Live scan** of Solana `new_pools` + `trending_pools`, deduplicated.
- **Headline finding, computed from the live data**: what share of newborn
  pools land straight in the danger zone vs trending pools, and the median
  liquidity a single sell could drain.
- **Danger score per pool** from transparent rules (below), each triggered
  rule written out as a human sentence with the actual number.
- **On-chain verification** per token via Solana RPC: mint authority and
  freeze authority (active vs revoked), supply, token program.
- **Holder concentration** from CoinGecko token info: GT Score, holder
  count, top-10 wallet share, honeypot flag.
- **Liquidity-by-age cohort bars** computed live from the scanned pools.
- English by default (for judges), one-tap Indonesian toggle.
- **Shareable verdicts**: copy a text summary or download a 1080×1350 image
  card for a group chat.
- **Wallet check**: connect Phantom (read-only) or paste an address to see
  the SOL balance from RPC. The app never asks for a signature.

## How CoinGecko API is used

CoinGecko data is the core of the product — every number on screen comes
from it:

| Data | Endpoint (keyless public API) |
| --- | --- |
| Newborn Solana pools | `GET https://api.geckoterminal.com/api/v2/networks/solana/new_pools?include=base_token,dex` |
| Trending Solana pools | `GET https://api.geckoterminal.com/api/v2/networks/solana/trending_pools?include=base_token,dex` |
| Pools for a mint address | `GET /networks/solana/tokens/{mint}/pools` |
| Token name search | `GET /search/pools?query=…&network=solana` |
| 24h price chart (OHLCV) | `GET /networks/solana/pools/{pool}/ohlcv/hour?aggregate=1&limit=24` |
| Token info (GT Score, holders, top-10, honeypot) | `GET /networks/solana/tokens/{mint}/info` |
| SOL price + 24h change | `GET https://api.coingecko.com/api/v3/simple/price?ids=solana&vs_currencies=usd&include_24hr_change=true` |

GeckoTerminal is CoinGecko's onchain DEX API; both base URLs above are the
official [CoinGecko Keyless Public API](https://docs.coingecko.com/docs/keyless-public-api).
No API key is required to run this project. Responses are cached in
`localStorage` for 4 minutes to respect the keyless rate limit (~5 calls/min
shared). If the API is unreachable and no cache exists, the app shows a
clearly-labelled **sample mode** instead of pretending sample data is live.

With a CoinGecko Demo/Analyst key, the same onchain endpoints are available
under `https://api.coingecko.com/api/v3/onchain/…` with higher limits — see
`.env.example`. Never commit a real key.

Attribution: "Data: CoinGecko / GeckoTerminal" is shown in the footer and on
every shared verdict card, per the CoinGecko attribution guide.

## How Solana is used

- **On-chain token verification** via public Solana RPC
  (`getAccountInfo` with `jsonParsed`): mint authority, freeze authority,
  supply/decimals, and whether the mint is SPL Token or Token-2022.
  An active mint authority (creator can print more) or freeze authority
  (creator can freeze holders) is flagged in red.
- **Wallet connection**: Phantom connect (read-only) + `getBalance` via RPC;
  pasting any address also shows its SOL balance.
- All scanned pools are Solana DEX pools (PumpSwap, Raydium, Orca, … as
  indexed by CoinGecko).

RPC endpoints: `https://api.mainnet-beta.solana.com` with
`https://solana-rpc.publicnode.com` as fallback.

## Danger score rules (transparent heuristic)

| Signal | Points |
| --- | --- |
| Liquidity < $5K / $20K / $50K / $150K | +30 / +22 / +14 / +7 |
| Pool age < 15m / 1h / 6h / 24h | +20 / +16 / +10 / +5 |
| FDV ÷ liquidity > 100× / 30× / 10× | +20 / +14 / +8 |
| Price +100% / +50% in 1h (pump) | +12 / +8 |
| Price −50% in 1h (dump) | +10 |
| Sells > 65% / 55% of 1h transactions | +10 / +5 |
| 24h volume > 20× liquidity (churn/wash) | +8 |
| < 50 transactions in 24h (illiquid) | +6 |

Score ≥ 70 = **DANGER**, 45–69 = **CAUTION**, < 45 = **LOWER RISK**
(never "safe"). This is an educational heuristic, not financial advice and
not a rug guarantee.

## Run it

No build step, no dependencies — one static file:

```bash
# option A: just open it
open index.html

# option B: serve it (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

Any static host works (GitHub Pages, Netlify, Vercel). The page is
phone-friendly and avoids heavy frameworks so it loads on old Android
WebViews too.

## Project structure

```
index.html          # the whole app (HTML + CSS + JS, no dependencies)
README.md
.env.example        # optional CoinGecko key notes (not required)
DEMO_SCRIPT.md      # 3-minute demo video script (ID + EN)
screenshots/        # dashboard + detail screenshots
```

## Roadmap

- Holder concentration + top-10 wallet share per token.
- Launchpad survival stats: % of pools still liquid after 7/30 days.
- Telegram/X alert bot posting the daily danger digest.
