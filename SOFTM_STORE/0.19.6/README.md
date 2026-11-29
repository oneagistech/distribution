# SOFTM_STORE 0.19.6 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.6`
- Commit: `e2453bea8951fc0673edbc123ebe114eb0b188a2`
- Archive: `SOFTM_STORE-0.19.6.tar.gz` (SHA-256 `de879d1748b575cd37ce174bd6a2a5fa196b2d34cb41cd4308bb5f4876c2175d`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
