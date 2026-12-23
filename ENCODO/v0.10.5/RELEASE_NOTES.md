## [0.10.5] ΓÇö 2026-12-23

### Fixed
- **A newly picked file or a newly created job encodes without a restart.**
  Picking a new data file in INPUT / JOB SETUP (or creating a new job) saved
  `filePath` to `ProfileStore`, but the live source connector was never
  recreated, so every lookup hit `"Source row: <key> not found"` and the
  encode was blocked. `EncodeViewModel.toggleScanning()` now runs
  `refreshActiveProfile()` before every start ΓÇö it re-reads the active
  profile from `ProfileStore` and re-applies it (`applyProfile`), rebuilding
  the source connector to match the profile the operator last saved.

### Added
- **Update revert.** Before an in-app update downloads, the installed APK is
  backed up (`AppUpdater.backupCurrentApk()` ΓåÆ `files/updates/encodo-previous.apk`).
  SETTINGS ΓåÆ UPDATE now shows **"Revert to previous version"** when a backup
  exists; tapping it hands the backed-up APK to the system installer. The
  backup is cleared after a successful install (a second revert never jumps
  back two versions). `SettingsViewModel.revertToPreviousVersion()` drives it.
