# SOFTM_STORE 0.19.11 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.11`
- Commit: `c55a795dc34bd4c47f553f549d8cd99da5dfd4e0`
- Archive: `SOFTM_STORE-0.19.11.tar.gz` (SHA-256 `a64e2fa68cbed9b7ca29505883c769d493fb135e7a190cf0043b04148aa99560`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
