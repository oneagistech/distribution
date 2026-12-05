# SOFTM_STORE 0.19.18 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.18`
- Commit: `34733de1050ba06ec684fdf3d73f798e54f023c9`
- Archive: `SOFTM_STORE-0.19.18.tar.gz` (SHA-256 `46f972a10bde08226356ce4855d2e6f50521da2dcd8ce40c114e5683ec04d369`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
