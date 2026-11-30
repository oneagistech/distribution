# SOFTM_STORE 0.19.10 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.10`
- Commit: `55363486e73f4f7c4e28686617571af9a2e23da3`
- Archive: `SOFTM_STORE-0.19.10.tar.gz` (SHA-256 `d58bf9c46857cdc4bdd3cbda78fca969b8cd3802c33a05e31d0029152e4960fc`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
