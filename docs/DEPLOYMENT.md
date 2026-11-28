# Deployment

The site is static, built with Vite and served from Cloudflare Workers static assets. `wrangler.json` serves `dist/` (with single-page-app fallback) and attaches the custom domain `glyph.masonmau.com`.

```bash
npx wrangler login
npm run deploy:dry
npm run deploy
```

`npm run deploy:dry` builds and validates the deploy without publishing; `npm run deploy` builds and publishes.

## Self-hosting

- To deploy to your own Cloudflare account, change or remove `routes` in `wrangler.json`.
- With several Cloudflare accounts, set `CLOUDFLARE_ACCOUNT_ID`.
- Caching and security headers live in `public/_headers`.
- Any static host also works: run `npm run build` and upload `dist/`.
