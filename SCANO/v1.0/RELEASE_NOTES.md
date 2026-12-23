## SCANO — UHF RFID Handheld Device App v1.0

**Package:** `com.example.scano` · **Min SDK:** 24 · **Target SDK:** 36  
**Build:** Release (minified + R8)  
**APK:** `SCANO-v1.0.apk` (~36.0 MB)  
**SHA-256:** `E9CCBB07563E103B7435029392511B4F44069507CFD9A5EB7424A8EB46C505D6`

### Features
- RFID / Barcode / BLE / Wi-Fi scanning with real-time tag inventory and bounding-box overlay
- Session & queue management, activity log, pull-to-refresh
- MQTT / WebSocket / Webhook / REST sync with store-forward and retry
- Server profiles with auto-detect, connection test, and connection status
- Upload-field configuration, dark mode, encrypted preferences
- Hardware scanner trigger support, flashlight/torch control, beep & vibration feedback
- CSV / JSON / TXT export via share sheet

### Install
1. Download `SCANO-v1.0.apk` from the release assets
2. On Android, allow "Install unknown apps" for your browser/file manager
3. Open the APK to install

> If you have a debug build installed (`com.example.scano.debug`), uninstall it first — the release package uses a different signature and will not upgrade over it.

### Signing
Self-signed with an Agis Technologies certificate:
- **Alias:** `scano-release`
- **Subject:** `CN=Agis Technologies Release, O=Agis Technologies, C=US`
- **Algorithm:** RSA 2048 / SHA384withRSA

The same signing key must be used for all future updates.
