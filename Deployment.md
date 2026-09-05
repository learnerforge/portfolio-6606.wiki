# Deployment

The build outputs a fully static `dist/` with `base: './'` — so it runs on **any** static host, including sub-path deployments.

## Deploy targets

### Vercel (recommended)

`vercel.json` is already configured:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

- The SPA rewrite guarantees deep links don't 404.
- Deploy via **Import Project** → connect the GitHub repo, or CLI:

```bash
npm i -g vercel
vercel          # first deploy (preview)
vercel --prod   # production
```

### GitHub Pages (automated)

`.github/workflows/deploy.yml` builds on push to `main` and publishes the site:

1. **Setup Node 22 → `npm ci` → `npm run build`** (produces `dist/`)
2. Uploads `dist/` as a pages artifact, deploys via the Pages API
3. Needs **Settings → Pages → Source → *GitHub Actions*** enabled once

Note: the workflow runs `npm ci` (strict lockfile install) and `npm run build`. Manual artifacts are not produced unless you also call `npm run smoke` first.

### Netlify

Import the repo; set:

- **Build command**: `npm run build`
- **Publish directory**: `dist`

## Verification before deploying

1. `npm run build` — clean exit.
2. `npm run preview` → open `http://localhost:4173` and click every nav link, toggle both themes, open the project modal, and scroll through all sections.
3. Optional: `npm run smoke` to assert boot overlay, mount point, fonts, title, and capture the emitted asset sizes.

## Environment specifics

- **No env vars required** — the assistant is fully client-side (see [[AI Assistant]]).
- **No server functions** — everything is static files + client JS.
- Links open `target="_blank"` with `rel="noopener"` where they point off-site.

## Sub-path gotchas

Because `base: './'`, all asset URLs are relative. Caveats:

- Inline favicon + theme script remain in `index.html` regardless.
- Verify absolute `/…` roots are never used in `src/data/portfolio.js` — always `./images/...` (see [[Content Management]]).

## CDN / object storage

Point any static host (S3 + CloudFront, Cloudflare Pages, nginx) at the `dist/` folder with a catch-all rewrite to `index.html` for client-side routing. No other config needed.