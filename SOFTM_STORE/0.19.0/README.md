# SOFTM_STORE 0.19.0 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.0`
- Commit: `59293b59aa2faf3cac6dd2c1c82080ac7a0bae07`
- Archive: `SOFTM_STORE-0.19.0.tar.gz` (SHA-256 `1645ddbca334dc5711d3826050df75d1fba20be42e4a0a265482dbb2912cce51`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
