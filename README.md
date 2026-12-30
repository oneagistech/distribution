# distribution

Distribution-only repository. **No source code, no secrets.**

Each project gets its own folder named after the project. Large packages are
published as GitHub Release assets (kept out of git); each version folder
holds a manifest.json + README.md.

## Projects

- SOFTM_MOBILE_APP/  (softm 1.51.0+69, per-ABI)  -> SOFTM_MOBILE_APP-v1.51.0+69 release (earlier: 1.50.0+68, 1.49.0+67, 1.47.0+65, 1.46.0+64 ... 1.39.1+43)
- SOFTM_STORE/       (0.18.3, 0.18.4)    -> SOFTM_STORE-v* releases
- GAS_BURNER_IDF_V1R1/  (firmware 2.4.29)  -> GAS_BURNER_IDF_V1R1_v2.4.29.bin (+ firmware_versions.json)
- SCANO/  (1.0)  -> SCANO-v1.0 release
- ENCODO_WINDOW/  (0.4.3 installer; earlier 0.3.9, 0.3.6, 0.3.5, 0.3.1, 0.3.0 installers, 0.2.0 zip)  -> ENCODO_WINDOW-v0.4.3 release (Windows x64 installer)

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
