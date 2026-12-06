# SOFTM_STORE 0.19.19 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.19`
- Commit: `0165b23776c56c95119f9d2389906aacaed9dff7`
- Archive: `SOFTM_STORE-0.19.19.tar.gz` (SHA-256 `64d5d67653402911e87346a37d0dbc844fcffbd6c7ac9834666d54777a07b6a0`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
