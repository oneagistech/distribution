# SOFTM_STORE 0.18.3 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.18.3`
- Commit: `8c38c594199ae0afdbf9ab7474f1d48e6c08e9da`
- Archive: `SOFTM_STORE-0.18.3.tar.gz` (SHA-256 `42c5e96cad62b62be95c85decb685d1dde129efe0f629ff78733f4651b97453f`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
