# SCANO v1.0

UHF RFID handheld device app (Chainway C5 / C72 and compatible handhelds).

- Version code: **1**
- Source commit: `41f617cd6084ad0903aa0b3ae932e43105d78f6c`
- Built: 2026-12-23T07:58:11Z
- APK: [SCANO-v1.0.apk](https://github.com/oneagistech/distribution/releases/download/SCANO-v1.0/SCANO-v1.0.apk)
- SHA-256: `e9ccbb07563e103b7435029392511b4f44069507cfd9a5eb7424a8eb46c505d6`
- Size: 37754054 bytes (~36.0 MB)

## Install

```
adb install -r SCANO-v1.0.apk
```

Or scan the QR code / open <https://github.com/oneagistech/distribution/releases/tag/SCANO-v1.0> on the device and install the APK.

Verify the download with the .sha256 asset before installing.

## Features

- RFID / Barcode / BLE / Wi-Fi scanning with real-time tag inventory and bounding-box overlay
- Session & queue management, activity log, pull-to-refresh
- MQTT / WebSocket / Webhook / REST sync with store-forward and retry
- Server profiles with auto-detect, connection test, and connection status
- Upload-field configuration, dark mode, encrypted preferences
- Hardware scanner trigger support, flashlight/torch control, beep & vibration feedback
- CSV / JSON / TXT export via share sheet

## Signing

Self-signed with an Agis Technologies certificate:

- Alias: `scano-release`
- Subject: `CN=Agis Technologies Release, O=Agis Technologies, C=US`
- Algorithm: RSA 2048 / SHA384withRSA

The same signing key must be used for all future updates.
