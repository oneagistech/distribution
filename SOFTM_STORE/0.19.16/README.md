# SOFTM_STORE 0.19.16 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.16`
- Commit: `259a39a343c7106b2f0f70e4c49e08c0ac65b7cc`
- Archive: `SOFTM_STORE-0.19.16.tar.gz` (SHA-256 `5f7a4961fcbe32da46e98f24b60e2fc92f905736646a734673faba6f7b6d0f12`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
