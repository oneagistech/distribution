# SOFTM_STORE 0.19.9 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.9`
- Commit: `a69d3d0c5e0159f28afc6e60d052b7fb274bdf08`
- Archive: `SOFTM_STORE-0.19.9.tar.gz` (SHA-256 `2bdf59f1387e69220292011ba7e8ba8791894c80f3993319f28f1898dd849073`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
