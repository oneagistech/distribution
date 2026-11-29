# SOFTM_STORE 0.19.5 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.5`
- Commit: `678832354025c636febd79217184298accc081da`
- Archive: `SOFTM_STORE-0.19.5.tar.gz` (SHA-256 `f0ba07e51d3334d7b2857989e292e29bd29d710f283dc5d88bf0c04a570d9722`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
