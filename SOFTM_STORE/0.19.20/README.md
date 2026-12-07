# SOFTM_STORE 0.19.20 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.20`
- Commit: `8d7a1a64e1eb347b58573f49146da53ad7d9d26b`
- Archive: `SOFTM_STORE-0.19.20.tar.gz` (SHA-256 `8c7f031e091c331e7ca0f87b8a91982af8a0e05163f50cdac01a5438dc928ec6`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
