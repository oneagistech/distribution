# distribution

App packages only. No source code.

Each project gets its own folder named after the project. Drop the built app
package (APK / AAB / IPA) or firmware release (flash zip) into that folder and
commit. For large web-app packages, a project folder may instead hold version
folders with a manifest, while the binary is attached to a GitHub Release tagged
`<PROJECT>-v<version>` (keeps git history small).

Current projects:
- SOFTM_MOBILE_APP/  (softm 1.39.1+43)  -> SOFTM-1.39.1+43.apk
- GAS_BURNER_IDF_V1R1/  (firmware 2.4.14)  -> GAS_BURNER_IDF_V1R1_v2.4.14.zip
- SOFTM_STORE/  (production web build)  -> version folders + `SOFTM_STORE-v*` Releases

## Rules

1. Top-level entries are **project names only**; no shared files, no source.
2. Packages are compiled output: no TypeScript source, no `.git`, no real
   `.env` values, no tokens or credentials.
3. Verify a download against the `sha256` recorded in its manifest when one is
   provided.
