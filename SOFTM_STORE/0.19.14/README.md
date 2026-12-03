# SOFTM_STORE 0.19.14 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.14`
- Commit: `4431290a035e2c19f9d839dd9083e1dfdb5b2042`
- Archive: `SOFTM_STORE-0.19.14.tar.gz` (SHA-256 `aca2fcacd3cceb4e00f98a1e6bd8c3b2ebb531915ade1c81b4be5eae7e1ac914`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
