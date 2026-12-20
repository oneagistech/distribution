# SOFTM_MOBILE_APP v1.50.0+68

Signed Android packages for SOFTM 1.50.0 (build 68), one per processor
type. Install the one matching the device: arm64-v8a for modern phones,
armeabi-v7a for older 32-bit devices, x86_64 for emulators.

- `SOFTM-1.50.0+68-arm64-v8a.apk` - SHA-256 `23c57c6398811a2163b360fa7d843e07ce34426ed6fb495d620eacad2fb1e628`
- `SOFTM-1.50.0+68-armeabi-v7a.apk` - SHA-256 `bf23bcd53b66aef61783a0c6a7ef0b83b44e687f5c5255a4062cc94e6de0ebb3`
- `SOFTM-1.50.0+68-x86_64.apk` - SHA-256 `f2cd4d7895947299a2127fa379d0ea024f24acda034a3b2042caee7807a876b7`

- Source commit: `78012c0`

SOFTM 1.50.0 (build 68): full design + working audit of the Jewellery Shop
module against DESIGN_RULES.md - 24 defects fixed (seed re-seed bug,
EPC/NFC/QR uniqueness, audit out-of-scope restore and mid-audit sale
protection, discount/paid validation, delete guards, new draft inward/outward
deletion with confirmed dialog, 48 dp tap targets including the Stock/Billing/
Parties filter chips caught at 40 dp on device, radius rule reconciled to 16,
home-shell info button, wrapping primary labels, unclipped error toasts,
unified empty states). 8 regression tests added (43 -> 51), all 51 passing.
