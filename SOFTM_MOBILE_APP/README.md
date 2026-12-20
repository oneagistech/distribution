# SOFTM_MOBILE_APP � distribution

Production-build packages for the SOFTM_MOBILE_APP application. Source code
stays in the private oneagistech/SOFTM_MOBILE_APP repository; this folder
holds **no source and no secrets**.

## Layout

`
SOFTM_MOBILE_APP/
  README.md           this file
  version.json        latest manifest (consumed by the app's update checker)
  <version>/          one folder per published version
    manifest.json     project, version, commit, SHA-256, package contents
    README.md         quick start for that version
`

The APK is a GitHub Release asset tagged SOFTM_MOBILE_APP-v<version> (kept
out of git because it is large).

## Download and verify

`
gh release download SOFTM_MOBILE_APP-v<version> --repo oneagistech/distribution \
  --pattern 'SOFTM-<version>.apk' --dir ./downloads
sha256sum ./downloads/SOFTM-<version>.apk   # compare with manifest.json
`

## Versions

| Version | Source commit | Release | SHA-256 |
| --- | --- | --- | --- |
| 1.39.1+43 | 95f6ca2 | SOFTM_MOBILE_APP-v1.39.1+43 | 9c6a1571c4287352b7e8a527d00a779f2aea771be2dbf0cadda44e91af781c60 |
| 1.40.0+44 | 46bc64e | SOFTM_MOBILE_APP-v1.40.0+44 | af7b441ddb0cdd25f84d82bba2b14d0b46cd94d3651ed89bb95ae69757373120 |
| 1.40.1+45 | ff35ec9 | SOFTM_MOBILE_APP-v1.40.1+45 | 39ed0534ad69e05884a82207bd3520ec011007a5e68a2b1e406bdf3287ce51de |
| 1.40.2+46 | 0ba3e47 | SOFTM_MOBILE_APP-v1.40.2+46 | 6c6fef7cf47fd721e2ff165383f04fdc9ee82179bb15a1d2a3a013e3055165eb |
| 1.40.3+47 | 11951c7 | SOFTM_MOBILE_APP-v1.40.3+47 | 3fa3cd0562c7bd1bed378680c207fc1a9e5f7f5a121439a10133364d3c149b87 |
| 1.40.4+48 | a01c2b1 | SOFTM_MOBILE_APP-v1.40.4+48 | fb612f4f222eba8338e8346002faceaf961aa96c8a9789d32d704cb8cc66cac3 |
| 1.40.5+49 | a624589 | SOFTM_MOBILE_APP-v1.40.5+49 | 7f476597a689c37d0ae906aea6a9c8603fbb871d0dc894da03634a5189daea0d |
| 1.40.6+50 | 1c623ff | SOFTM_MOBILE_APP-v1.40.6+50 | 7a2d606a48745de08976305eabdb176dd7440c185a07bd5602f60f90daa29978 |
| 1.40.7+51 | 266e06e | SOFTM_MOBILE_APP-v1.40.7+51 | 8c5a9b5b5f0146143831c524452916cd349120a26da71d621a8b3cbe09bc63fd |
| 1.41.0+54 | 1aa792a38c7015d58112ef4dbd5012d4dfa4ff08 | SOFTM_MOBILE_APP-v1.41.0+54 | c1cb9694f46e7f6f00ebdae98f9f3d338e752453e92c3bc10189c83d4770b982 |
| 1.41.1+55 | f235774 | SOFTM_MOBILE_APP-v1.41.1+55 | c45351214b02078e7bce5cf06c886bdeda0d5d3a82f613946b3b1d24a7a589c2 |
| 1.42.0+57 | f235774 | SOFTM_MOBILE_APP-v1.42.0+57 | e29efb31ea73a88ad78be9bd1e2ec76b00e8762bf8e058e2c74f7e96636f964d |
| 1.42.1+58 | 7d68d5e | SOFTM_MOBILE_APP-v1.42.1+58 | 9bc9dd0ac496f28fe91be83c62331264479dd957c745b47067a5c929d8f4bb2c |
| 1.44.1+62 | 553a784 | SOFTM_MOBILE_APP-v1.44.1+62 | 59ab3015e8f73e77946de4489c1617656831fc962794e916d536b1321aabd740 |
| 1.45.0+63 | 554617d | SOFTM_MOBILE_APP-v1.45.0+63 | 7f3b7f0525378c11209420710fc82e4db82bd13e7635d31af95d7495d96348a5 |
| 1.46.0+64 | 854dbb4 | SOFTM_MOBILE_APP-v1.46.0+64 | 9fdf0d70e02602c32379b73f57ae376d5066b48a7e906c06195a48a9d969a763 |
| 1.47.0+65 | 48f756f | SOFTM_MOBILE_APP-v1.47.0+65 | 0d10a61e3f3f974cb8ec1fdbaf898d044f3781a8da44894864967d1adee37846 |
| 1.49.0+67 | b1f0453 | SOFTM_MOBILE_APP-v1.49.0+67 | 37716ffc4c8845a7fdc4fa0a40a66ded018d996b07d28f234381344839fb1ef9 |
| 1.50.0+68 | 78012c0 | SOFTM_MOBILE_APP-v1.50.0+68 | 23c57c6398811a2163b360fa7d843e07ce34426ed6fb495d620eacad2fb1e628 |
| 1.51.0+69 | 0f93d9d | SOFTM_MOBILE_APP-v1.51.0+69 | ce744725c1dca779e4337630890921058764827df02112bc48dd0cbf9399d9d9 |



