## [0.6.0] â€” 2026-12-03

### Added
- **Full-screen tabbed workspace.** The app bar is followed by a scrollable
  **chip row** and a **colourful, iconized tab strip**; the pages themselves fill
  the whole content area in a `HorizontalPager` (swipe left/right or tap). New
  tabs: **REALTIME** (the live camera with the projection and the data card) and
  **MANUAL** (the operator manual inside the app). The forced full-screen run
  mode is gone â€” the tabs are always reachable, and starting a scan auto-selects
  REALTIME
- **REALTIME page with the projected icon and the live data card.** The camera
  is the background of the whole workspace; the REALTIME page stays transparent
  so the **projected icon** (bounding box + animated stage badge) stays visible.
  One card shows **all** data of the current job â€” project key, **QR READ**,
  **EPC READ**, **EPC WRITE**, **EPC VERIFY** â€” and long values scroll
  horizontally instead of being truncated
- **Animated projection with the full tone palette.** The stage badge at the
  centre of the bounding box **pulses** while the job runs and settles on the
  verdict. Tones: cyan = reading, amber = pending/warning, red = error, green =
  verified, violet = duplicate read
- **Scan input as a first-class setting.** `ScanConfig.inputMode`
  (`CAMERA` / `SCAN_ENGINE` / `BOTH`) is persisted in the profile and set in
  **SETTINGS â†’ Scan input**; the scan engine needs **no camera permission**
- **Calibration checklist with every link of the chain.** `CalibrationChecklist`
  evaluates nine steps â€” code read, source lookup, payload, RFID read, RFID
  write, verify, power, field, status write-back â€” and the CALIBRATION tab
  shows them (as *not run yet* before the first run). The calibration run now
  also **writes the status back to the source**, so the last step is real
- **MQTT preconfigured.** The default broker is `tcp://broker.emqx.io:1883` and
  the default topic is **`encodo/session`** (config schema + sample profile)
- **User manual (`MANUAL.md`) + a MANUAL tab** with the same content, offline,
  inside the app
- **`SKILL.md`, `SHARE.md` and `MEMORY.md`** â€” the agent skill, the integration
  guide and the project memory (requirements, hardware facts, known bugs)

### Changed
- **Nothing blocks a screen any more.** The power consent is an **inline
  banner** (not a modal dialog) and the camera permission is an **inline card**
  (not a full-screen blocker) â€” the workspace stays usable in every case
- **The app-bar chip row covers everything.** Live/idle, verified/failed/pending,
  the live transmit power, the **scan input**, the **torch mode**, the tags in
  the field, unique/duplicate reads, the calibration verdict, the UHF link, the
  reader transport, the active profile and the app version
- **The LOG page covers everything.** Counters (total/verified/failed/pending),
  status filters with their counts, a search over code/EPC/value/tag, CSV **and**
  JSON export, and an expandable row with the raw scan, the key, the value, the
  EPC, the source write-back and every destination delivery
- **The flashlight follows the profile.** `TorchMode` is persisted, re-applied
  after the CameraX bind and kept on when the scan stops (`TorchMode.ON`)
- **The calibration steps are persisted** in the profile (`CalibrationConfig.steps`)

### Fixed
- **The scan engine could be blocked by the camera guard.** A scan-engine decode
  is independent of the camera preview, so the live-camera rule no longer blocks
  it (`cameraMustBeLive(origin, â€¦)`)
- **The tabs could hide the workspace.** The forced run mode and the
  full-screen blockers are removed; every module stays one swipe away
- **No modal dialog is left in the workspace.** The "add destination" type
  picker became an inline card as well - only the â„¹ info dialog is a popup
- **The release script no longer aborts on native stderr.** `gh repo clone`,
  `git push` and `gh release create` write progress to stderr, which turned
  into a terminating error under `$ErrorActionPreference = "Stop"`; the native
  calls now go through a helper that decides on the exit code
