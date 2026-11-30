# SOFTM_STORE 0.19.8 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.8`
- Commit: `3fb723176696cb77d9fa7be465dee094609aef06`
- Archive: `SOFTM_STORE-0.19.8.tar.gz` (SHA-256 `191bf216a6735107e68d08188c1a50ace37eb29e107c338b13345964b75e35cc`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
