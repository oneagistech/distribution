# SOFTM_STORE 0.19.1 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.1`
- Commit: `ab01e57c42f94e5a603117270f2e99dc39884ff5`
- Archive: `SOFTM_STORE-0.19.1.tar.gz` (SHA-256 `7f5fa387209f214affe1112b01de95a6f51e9785943d4261aabb31538ea1a71d`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
