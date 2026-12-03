# SOFTM_STORE 0.19.15 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.15`
- Commit: `c02c881e1ae115eaf03332b1e01c688cde4a7c49`
- Archive: `SOFTM_STORE-0.19.15.tar.gz` (SHA-256 `4f05061a26be9673f5bfa6f087d85c9779b42642cdc76bafdbecc898e6bc5906`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
