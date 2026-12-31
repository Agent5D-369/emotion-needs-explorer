# Emotion → Unmet Needs Explorer (Final)
- Mobile-first selectors + desktop columns
- Reliable copy with iframe fallback
- Pasted text includes: CC BY 4.0 (link) · Rick Broider · Agent5D.com · HolisticLifeTribe.com

## Production deployment (GitHub Pages)
Production uses the `gh-pages` branch at https://exploringneeds.com/. Build from `main` with `npm ci` and `npm run build`. Publish the generated `dist` files to `gh-pages`, preserving existing public images and CNAME. Verify the live site after the Pages deployment succeeds. Do not switch the publishing source.

## Alternative deployment on Netlify
1) Push this folder to GitHub.
2) On Netlify: Add new site → Import from Git → pick repo.
3) Build: `npm run build` • Publish: `dist`.
4) Optional: Set env var NODE_VERSION=20 for stability.

## Embed (Mighty / Notion / GoDaddy)
<iframe src="YOUR_NETLIFY_URL" style="width:100%;height:80vh;border:0" loading="lazy" allow="clipboard-write"></iframe>

## Privacy controls
No analytics or account collection in the app. Reports are saved only on confirmed choice, with deletion available in Reports. Teen-mode check-ins do not save; share cards contain only a public invitation. The bilingual policy is at `public/legal.html`. Recheck GitHub hosting log retention and youth privacy applicability before adding tracking or data collection.
