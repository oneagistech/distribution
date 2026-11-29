# SOFTM_STORE 0.19.6 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.6`
- Commit: `4f2ab63b248de194ba349c1991d2f759ff51725e`
- Archive: `SOFTM_STORE-0.19.6.tar.gz` (SHA-256 `65cffa237024b35a13893ddcc27f7284fa135560b4b69fe95fc109647650f803`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
