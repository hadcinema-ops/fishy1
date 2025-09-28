# Fishtank — Studio-Quality Web (React + Three.js)

**Upload-friendly, source-only package.** No big files. Drag-and-drop to **Vercel** or push to GitHub.

## Features
- 3D fishtank (glass, bubbles, caustics vibe), smooth **boids** schooling.
- Real holders via **Helius** (≥100k threshold), live price via **Birdeye**.
- Click fish → info panel (address, tokens, est. spent, live PnL).
- **Pick Winner** → spotlight + camera push + hop animation.
- Mint input disappears after set; header shows **token name + address**.
- Auto-refresh holders every **30s**.

## Run Locally
```bash
npm install
cp .env.local.example .env.local
# edit .env.local and add HELIUS_KEY and BIRDEYE_KEY
npm run dev
```

## Deploy — Fastest (Vercel drag-and-drop)
1) Go to https://vercel.com/new  
2) Click **Import Project** → **Upload** → drag this folder.  
3) Set **Environment Variables**:
   - `HELIUS_KEY` = your Helius API key
   - `BIRDEYE_KEY` = your Birdeye API key
4) Deploy. Done.

## Deploy — Vercel CLI (no GitHub needed)
```bash
npm i -g vercel
vercel --prod
```

## Deploy — Netlify (optional)
- This repo includes `netlify.toml` and will work with `@netlify/plugin-nextjs`.
- Set env vars in Netlify dashboard: **HELIUS_KEY**, **BIRDEYE_KEY**.

## Notes
- If TypeScript complains about `<ambientLight/>`, we already added `react-three-fiber.d.ts` at the project root.
- Do **not** commit `.next/` or `node_modules/` — `.gitignore` already excludes them.
