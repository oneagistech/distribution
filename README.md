# distribution

Distribution-only repository. **No source code, no secrets.**

Each project gets its own folder named after the project. Large packages are
published as GitHub Release assets (kept out of git); each version folder
holds a manifest.json + README.md.

## Projects

- SOFTM_MOBILE_APP/  (softm 1.45.0+63, per-ABI)  -> SOFTM_MOBILE_APP-v1.45.0+63 release (earlier: 1.44.1+62, 1.44.0+61, 1.43.1+60, 1.43.0+59, 1.42.1+58, 1.42.0+57, 1.41.1+55, 1.41.0+54 ... 1.39.1+43)
- SOFTM_STORE/       (0.18.3, 0.18.4)    -> SOFTM_STORE-v* releases
- GAS_BURNER_IDF_V1R1/  (firmware 2.4.29)  -> GAS_BURNER_IDF_V1R1_v2.4.29.bin (+ firmware_versions.json)

## Convention

`
<PROJECT>/
  README.md
  version.json        (latest manifest consumed by the app's update checker, if applicable)
  <version>/
    manifest.json
    README.md
`

Packages are downloaded via gh release download <tag> --repo oneagistech/distribution.
