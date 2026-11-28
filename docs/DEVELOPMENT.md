# Development

Requires Node.js 22.12+ and npm. Vite on its own runs on Node.js 20.19+, but Wrangler (used by the deploy scripts) needs 22.12+, and CI uses Node.js 22.

```bash
git clone https://github.com/DefinitivedCode/glypher.git
cd glypher
npm ci
npm run dev
```

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server with hot reload |
| `npm run build` | Typecheck, then build to `dist/` |
| `npm run typecheck` | Typecheck only |
| `npm run preview` | Serve the production build locally |
| `npm run deploy:dry` | Build and validate the Cloudflare deploy |
| `npm run deploy` | Build and deploy to Cloudflare |

## Checks before a change

Run `npm run build`, which typechecks and builds. There is no test suite yet, so also try the change in the browser: load an image, move the cursor and check the console for errors. If you touched rendering or export, try a GIF too.

CI (`.github/workflows/ci.yml`) runs `npm ci` and `npm run build` on Node.js 22 for every push to `main` and every pull request.

See [CONTRIBUTING.md](../CONTRIBUTING.md) for where things live and how to propose a change.
