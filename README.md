# MwangiTrade Matrix — Official Website

Official website for **MwangiTrade Matrix (MT Matrix)**, a Windows desktop environment for market monitoring, charting and technical analysis.

The website presents MT Matrix as an independent trading analysis application. **Market data is handled independently of MetaTrader 5 and is delivered through reliable market-data partners.** The website intentionally does not identify the underlying market-data source.

## Website features

- Product overview and platform feature pages
- Official Windows download centre linked to GitHub Releases
- MT Matrix Learning Academy with a structured beginner-to-advanced curriculum, illustrated chart concepts and searchable glossary
- Getting-started and educational documentation
- About and trading risk-disclosure pages
- Responsive dark interface
- Route-aware page titles, descriptions, canonical URLs and Open Graph metadata
- SoftwareApplication structured data, robots.txt and sitemap.xml
- Firebase Hosting configuration with SPA rewrites and static asset caching

## Technology

- React 18 and TypeScript
- Vite
- Tailwind CSS
- React Router
- Lucide icons
- Firebase Hosting

## Run locally

Requirements: Node.js 20 or later and npm.

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

The production build is written to `dist/`.

## Firebase Hosting deployment

1. Install the Firebase CLI: `npm install -g firebase-tools`.
2. Sign in: `firebase login`.
3. Confirm the intended Firebase project with `firebase use`.
4. Build the website: `npm run build`.
5. Deploy using the configured hosting target, for example: `firebase deploy --only hosting:mtmatrix`.

Review `firebase.json` and `.firebaserc` before deploying to ensure the correct hosting target and project are selected.

## Downloads

The Download page links to the official release channel:

https://github.com/Anto-cmyk/MT-Matrix-Releases/releases/latest

Keep installer binaries and release metadata in the release repository rather than this website repository.

## Product accuracy and risk

Keep all published capabilities, supported Windows versions, instrument coverage and system requirements aligned with the current desktop release. Do not describe MetaTrader 5 as a requirement for market data. Avoid publishing confidential market-data sourcing details, unverified performance claims, guaranteed-profit claims or financial advice.

MT Matrix is an analysis and charting tool, not a broker or investment adviser. Trading involves risk.
