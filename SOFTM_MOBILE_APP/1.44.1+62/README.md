# SOFTM_MOBILE_APP v1.44.1+62

Signed Android packages for SOFTM 1.44.1 (build 62), one per processor
type. Install the one matching the device (rm64-v8a for modern phones,
rmeabi-v7a for older 32-bit devices, x86_64 for emulators).

- `SOFTM-1.44.1+62-arm64-v8a.apk` - SHA-256 `59ab3015e8f73e77946de4489c1617656831fc962794e916d536b1321aabd740`
- `SOFTM-1.44.1+62-armeabi-v7a.apk` - SHA-256 `a601aba45505a17fbe1cefa2715832efe053f102741c515d33752702bdbf58da`
- `SOFTM-1.44.1+62-x86_64.apk` - SHA-256 `84ab204a096b012d42896c3e046659d29cbdaeb4e558148a1101befcfcee2141`

- Source commit: `553a784`

Page view from the phone now really mirrors to the account (shared BackendClient + optional updatedAt in the DTO); the chosen gateway channel is remembered across restarts (NetworkManager.select writes GatewayCache); HTTP failures are logged (SOFTM_HTTP); the notification bell can no longer serve a stale 304 (Cache-Control: no-store), the phone's bell shows the real store with an offline banner, a 60 s badge and clear-read; Rows/List also arrange the dashboard's inner counters.