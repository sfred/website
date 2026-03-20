# AGENTS.md

## Cursor Cloud specific instructions

This is a simple static personal website (`@sfred/website`) deployed to Cloudflare Pages. The entire site is a single HTML file at `public/index.html` with no build step, no JavaScript, and no backend.

### Services

| Service | Command | Port | Notes |
|---------|---------|------|-------|
| Dev server | `npm run dev` | 3000 | Uses `npx serve public` to serve the `public/` directory |

### Development

- **Dev server**: `npm run dev` starts a static file server on port 3000.
- **Deploy**: `npm run deploy` deploys to Cloudflare Pages via Wrangler (requires Cloudflare auth).
- There is no linting, testing, or build step configured in this project.
- There is no lockfile; `npm install` generates `package-lock.json` on first run.
