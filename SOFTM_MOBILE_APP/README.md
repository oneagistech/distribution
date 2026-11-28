# SOFTM_MOBILE_APP — distribution

Signed Android release packages for the SOFTM mobile application. Source code
stays in the private `oneagistech/SOFTM_MOBILE_APP` repository; this folder holds
**app packages only — no source and no secrets**.

## Layout

```
SOFTM_MOBILE_APP/
├── README.md                       this file
└── SOFTM-<version>+<build>.apk      one signed APK per release
```

The APK binary is committed here (unlike the large web-app packages, which are
GitHub Release assets). Apps built for other projects in this repository use
their own top-level folders.

## Download and verify

```bash
gh release download --repo oneagistech/distribution   # optional: tagged releases
curl -O https://raw.githubusercontent.com/oneagistech/distribution/main/SOFTM_MOBILE_APP/SOFTM-1.39.1+43.apk
sha256sum SOFTM-1.39.1+43.apk
# expected: 9c6a1571c4287352b7e8a527d00a779f2aea771be2dbf0cadda44e91af781c60
```

Install the APK on Android; it is signed with the Agis Technologies release
key, the official SOFTM identity (Play Protect trusts this signature).

## Versions

| Version | Build | File | SHA-256 | Signed by |
| --- | --- | --- | --- | --- |
| 1.39.1 | 43 | `SOFTM-1.39.1+43.apk` | `9c6a1571c4287352b7e8a527d00a779f2aea771be2dbf0cadda44e91af781c60` | Agis Technologies (`CN=Agis Technologies, O=Agis Technologies, C=IN`) |

A new version is published only after: `version:` bump → signed release build →
local archive in `releases/` → copy into this folder → table update here →
commit + push.
