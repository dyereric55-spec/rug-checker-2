# Rug Flag Checker

A beginner-friendly checker for Solana meme coins. Paste a token address (or a pump.fun / DexScreener link) and it shows the red flags, each explained in plain English. If a Claude API key is set, Claude also writes a short "in plain English" summary.

**Product rules (keep these):** it only reports red flags. It never says a coin is safe and never says buy, sell or hold. The disclaimer stays on the page.

## What it checks

| Check | Why it matters |
|---|---|
| Already marked rugged | RugCheck thinks the money was already pulled |
| Mint authority on | Creator can print more coins and dump them |
| Freeze authority on | Creator can freeze your coins so you can't sell (honeypot) |
| Permanent delegate / non-transferable / transfer hook | Newer token features that can take or lock your coins |
| Transfer fee | A tax on every buy, sell and send |
| Liquidity not locked | The classic rug pull: the selling pot gets pulled |
| Thin liquidity (< $10k) | Hard to sell without a big loss |
| Top 10 wallets own a lot / one big whale | A few sellers can crash it (trading pools are left out) |
| Creator still holds a lot | The most common way meme coins collapse |
| Linked insider wallets | Ownership may be more concentrated than it looks |
| Very few holders | Brand-new or tiny coins get pumped and dumped most |
| Name/picture can change | Minor flag |
| Anything else RugCheck flags | Shown under "Other things RugCheck flagged" |

Known limit: big established coins often have unlocked pools on some exchanges by design, so they can show a "partly locked" warning. Solana only for now.

## Files

- `public/index.html`: the whole web page
- `lib/analyze.js`: turns RugCheck's data into red flags (the core logic)
- `lib/explain.js`: the optional Claude summary
- `lib/check.js`: fetches RugCheck data, caches it 5 minutes, runs the analysis
- `api/check.js`: the endpoint for Vercel; `netlify/functions/check.mjs`: the same for Netlify
- `server.js`: run it on your own computer
- `test/`: tests using real token data saved from RugCheck

## Run it on your computer

1. Install Node.js 18 or newer from nodejs.org.
2. In this folder: `npm install`, then `npm start`.
3. Open http://localhost:3000 and paste a token address.
4. Optional, for the Claude summary: set `ANTHROPIC_API_KEY` before `npm start` (see "Claude costs" below). Without a key everything else still works.

Run the tests with `npm test`.

## Put it online (free)

1. Make a free GitHub account and a new repository, then upload this folder's files (drag and drop works on github.com).
2. Pick a host:
   - **Netlify** (good choice if you'll run ads or charge money): sign up with GitHub, "Add new site" > "Import from Git", pick the repo. It reads `netlify.toml` on its own. The free plan runs on monthly credits, which is plenty for a class project.
   - **Vercel** (simplest): sign up with GitHub, "Add New Project", pick the repo, click Deploy. Note: Vercel's free Hobby plan is for non-commercial use only, so move to Netlify or a paid plan before adding ads or a paid tier.
3. Optional: in the host's settings, add an environment variable `ANTHROPIC_API_KEY` with your key, then redeploy.
4. Optional: buy a domain (about $10 to $15 a year) and connect it in the host's domain settings.

## Claude costs

The summary uses `claude-opus-5-5` at low effort. Each check is roughly 1,000 tokens in and a few hundred out, so about 1 to 2 cents per check. Results are cached for 5 minutes, so repeat checks of a trending coin are free. To make it much cheaper (well under a tenth of a cent per check), set the environment variable `CLAUDE_MODEL=claude-haiku-5-5`. Set a monthly spending limit in the Claude Console so a viral day can't surprise you.

## Making money (ideas for the class)

- **Ads:** apply to an ad network once you have traffic. Many networks restrict crypto sites, so check their rules before applying.
- **Premium tier:** e.g. watchlists, alerts when a coin you saved gets a new red flag, or checks on other chains.
- **TikTok:** "coin autopsy" videos. Pick a coin that just crashed, run it through the checker, and show which flags were there beforehand. Link to the site in your bio. Share links work: `yoursite.com/?token=<address>` opens straight to the results.

Stay educational in all content: show the flags, never say what to buy.
