# ENCODO_WINDOW

Windows desktop UHF RFID encoding app releases. **No source code, no secrets** -
only packaged builds (GitHub Release assets) and per-version manifests.

Latest: **v0.3.9** (installer)

| Version | Built | Bytes | SHA-256 |
|---|---|---|---|
| [0.3.9](v0.3.9/README.md) (installer) | 2026-12-26 | 13453834 | `6e106462c82c...` |
| [0.3.6](v0.3.6/README.md) (installer) | 2026-12-26 | 13373521 | `da0e411811d5...` |
| [0.3.5](v0.3.5/README.md) (installer) | 2026-12-26 | 13329659 | `87be8396afce...` |
| [0.3.1](v0.3.1/README.md) (installer) | 2026-12-25 | 13180763 | `1fd11c62b554...` |
| [0.3.0](v0.3.0/README.md) (installer) | 2026-12-25 | 13179764 | `9eac11eff9b9...` |
| [0.2.0](v0.2.0/README.md) (portable zip) | 2026-12-25 | 16028394 | `0a0f8b29adc0...` |

Download the package from the matching release:
`https://github.com/oneagistech/distribution/releases/tag/ENCODO_WINDOW-v<version>`

v0.3.9 is a Windows installer (`ENCODO_WINDOW-Setup-v0.3.9-windows-x64.exe`,
per-user, no admin required) with role-scoped **Connected readers** /
**Connected scanners** panels (independent Show all and Re-scan, explicit
Select/Selected, detected connection details on supported-reader cards),
realtime auto-detection and auto-configuration (4 s dialog poll and app-level
hardware watcher), present-COM filtering, MORX WD01 USB HID/keyboard-mode
**Setup needed** detection and 18 dBm power/auto-ceiling clamp, plus
everything from 0.3.8 (runtime reader recovery, validated connection list,
Encode page redesign with shared app bar and docked resizable Event Log,
unified reader connection, Chainway UR1A serial engine, Manual/Auto transmit
power mode with operator-approved changes, MORX WD01 MagicRF BB/7E serial
protocol) and 0.3.6 (user management and secure authentication, Dashboard,
protected log clearing, real app logo and colorful menu icons). v0.3.6,
v0.3.5, v0.3.1 and v0.3.0 remain available as installers and v0.2.0 as a
portable zip.

The app is also published from `oneagistech/ENCODO_WINDOW` (full source code).
Android releases live separately under `ENCODO/`.
