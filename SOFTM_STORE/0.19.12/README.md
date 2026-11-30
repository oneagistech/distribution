# SOFTM_STORE 0.19.12 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.12`
- Commit: `d7817bce43e4e435e9866dc11358a4dcd5f33d0c`
- Archive: `SOFTM_STORE-0.19.12.tar.gz` (SHA-256 `8a25a62fdd62938fffb1814e486e4499fdc66ed0af7b4d4526e11cee33e04459`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
