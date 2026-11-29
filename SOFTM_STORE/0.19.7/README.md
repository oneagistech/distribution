# SOFTM_STORE 0.19.7 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.7`
- Commit: `b39b16d5765bf8fa885fb69c91ca9014bb94e648`
- Archive: `SOFTM_STORE-0.19.7.tar.gz` (SHA-256 `10aaf5bfa3f6059ec75a5fd6692ef60377beffa9d4173f5097368bff6d48fdf4`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
