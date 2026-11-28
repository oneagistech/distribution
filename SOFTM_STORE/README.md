# SOFTM_STORE — distribution

Production-build packages for the `SOFTM_STORE` application. Source code stays
in the private [`oneagistech/SOFTM_STORE`](https://github.com/oneagistech/SOFTM_STORE)
repository; this folder holds **no source and no secrets**.

## Layout

```
SOFTM_STORE/
├── README.md           this file
└── <version>/          one folder per published version
    ├── manifest.json   project, version, commit, SHA-256, package contents
    └── README.md       quick start for that version
```

The tarball `SOFTM_STORE-<version>.tar.gz` is a GitHub Release asset tagged
`SOFTM_STORE-v<version>` in this repository (kept out of git because the
catalogue photographs and 3D models are large).

## Download and verify

```bash
gh release download SOFTM_STORE-v<version> --repo oneagistech/distribution \
  --pattern 'SOFTM_STORE-<version>.tar.gz' --dir ./downloads
sha256sum ./downloads/SOFTM_STORE-<version>.tar.gz   # compare with manifest.json
tar -xzf ./downloads/SOFTM_STORE-<version>.tar.gz -C ./app
```

## Run

```bash
cd ./app/storefront && PORT=3000 node apps/storefront/server.js
cd ./app/api && node dist/main.js
```

Configuration is injected at runtime from environment variables. The archive
contains `.env.deploy.example` (placeholders only) and `DEPLOYMENT.md` with the
full runbook.

## Versions

Versions are published by the source repository's `publish-distribution`
workflow when a `SOFTM_STORE-vX.Y.Z` tag is pushed (that automation needs the
`DISTRIBUTION_TOKEN` secret in the source repo).

| Version | Source commit | Release | SHA-256 |
| --- | --- | --- | --- |
| 0.18.3 | `8c38c59` | `SOFTM_STORE-v0.18.3` | `42c5e96cad62b62be95c85decb685d1dde129efe0f629ff78733f4651b97453f` |
| 0.18.4 | `5f718cf` | `SOFTM_STORE-v0.18.4` | `76b5fb00985ca73badd900ce144ce13f1f970dee281f97349bf5d354e6827861` |

0.18.3 was published manually with the authenticated `gh` CLI; its manifest and
release asset were both checked against the digest above.
