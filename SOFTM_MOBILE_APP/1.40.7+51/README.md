# SOFTM_MOBILE_APP v1.40.7+51

Signed Android packages for SOFTM 1.40.7 (build 51), one per processor
type. Install the one matching the device (rm64-v8a for modern phones,
rmeabi-v7a for older 32-bit devices, x86_64 for emulators).

- `SOFTM-1.40.7+51-arm64-v8a.apk` - SHA-256 `8c5a9b5b5f0146143831c524452916cd349120a26da71d621a8b3cbe09bc63fd`
- `SOFTM-1.40.7+51-armeabi-v7a.apk` - SHA-256 `60b634d5b0ff99fb00c903bb9380449793556b9ac4dcefd379366015b407efb8`
- `SOFTM-1.40.7+51-x86_64.apk` - SHA-256 `339347c82d742ffb7d5f7ce026796462bda67a8f6cc344e73b1710cca60ae5f3`

- Source commit: `266e06e`

Silent IoT/event notifications: new softm_iot_events_silent channel (no sound, no vibration, badge kept), legacy ringing channel deleted on upgrade, every notification posted sound=false, app beep/tone/vibration switches are the only cues. Verified on clean install: channel mSound=null, posted SILENT, no E FileSource.