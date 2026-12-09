# Past-Paper-Finder

Website for finding exam past papers, live at https://pastpaperfinder.vercel.app.

## Layout
- Static HTML at the root: `index`, `leaderboard`, `codes`, `viewer`, `privacy`, `terms`. Clean URLs come from rewrites in `vercel.json`.
- `api/`: Vercel serverless functions (auth, chat, papers, sessions, PDFs, leaderboard, ratings, user data, bans, site config). Function limits are set in `vercel.json`.
- Ads: `ads.txt` and a Google site-verification file; don't remove them.

## Run / deploy
No build step. Hosted on Vercel; run locally with `vercel dev`.
