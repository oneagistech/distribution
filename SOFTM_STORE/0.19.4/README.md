# SOFTM_STORE 0.19.4 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.4`
- Commit: `6ea76a7fe00cff7039b04b136dd2590515bc0a60`
- Archive: `SOFTM_STORE-0.19.4.tar.gz` (SHA-256 `2b919c8be478d362c4b7f9e6e3b6321803e058f648634eb10ac89edc58774311`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
