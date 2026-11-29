# SOFTM_STORE 0.19.3 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.3`
- Commit: `696150528741cbae351110f02c32d160e054463f`
- Archive: `SOFTM_STORE-0.19.3.tar.gz` (SHA-256 `8f86553a442602f8574c78e7f07d2e0c96816868e781573c48af308adecba4d6`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
