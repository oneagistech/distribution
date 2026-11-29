# SOFTM_STORE 0.19.2 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.2`
- Commit: `c8528e6f4db71697e8e6dc442b26a3bcfd4e1316`
- Archive: `SOFTM_STORE-0.19.2.tar.gz` (SHA-256 `9d8eb9670ff59fafaf451ee4f9ff3f66dd7fefccbd46ff7e6bcfe6b64bff27b2`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
