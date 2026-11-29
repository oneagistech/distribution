# SOFTM_STORE 0.19.6 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.6`
- Commit: `68d35a4b38c1aa290fde41e2396e9b5f3e7aba1d`
- Archive: `SOFTM_STORE-0.19.6.tar.gz` (SHA-256 `2c5ca15acfd4253b19359c9a23e32e87b0136ffe46751c1558efbe725ea9bf13`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
