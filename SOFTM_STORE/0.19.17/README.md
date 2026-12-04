# SOFTM_STORE 0.19.17 — production build package

- Project: `SOFTM_STORE` (the top-level folder name in the distribution repo)
- Version: `0.19.17`
- Commit: `aeb75793458ed945dab722f8d8a1d2260a11e94d`
- Archive: `SOFTM_STORE-0.19.17.tar.gz` (SHA-256 `53dafef957bd386d594476e49026b841680f5be90c350305c3e87fbc0bd94778`)

This package contains COMPILED output only: no TypeScript source, no `.git`, no real `.env` and no credentials. Runtime configuration is injected as environment variables (see `.env.deploy.example` and `DEPLOYMENT.md` inside the archive).

Run the web app with `cd storefront && PORT=3000 node apps/storefront/server.js`; run the API with `cd api && node dist/main.js`. Verify a downloaded archive with `sha256sum -c` against `manifest.json`.
