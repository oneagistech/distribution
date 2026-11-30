# SOFTM_STORE 0.19.13 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.13`
- Commit: `4c3fda9b42a671d3fb42b920ae69b60db5c5b5f3`
- Archive: `SOFTM_STORE-0.19.13.tar.gz` (SHA-256 `ecb8a037e47f98b93e653cbe15ce5eb586509d59a0edd9c21bc13b466318a1a6`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
