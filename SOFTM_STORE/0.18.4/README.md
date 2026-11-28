# SOFTM_STORE 0.18.4 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.18.4`
- Commit: `5f718cf7707476704497774e7566d646f60ad40c`
- Archive: `SOFTM_STORE-0.18.4.tar.gz` (SHA-256 `76b5fb00985ca73badd900ce144ce13f1f970dee281f97349bf5d354e6827861`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
