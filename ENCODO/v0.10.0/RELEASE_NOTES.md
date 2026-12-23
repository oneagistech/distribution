## [0.10.0] ΓÇö 2026-12-21 (in progress)

### Added
- New source schema support for `SR_NO,TAG_ID,EPC_DATA,USER_DATA,2D_CODE,STATUS`
  (default key column `SR_NO`, payload defaults `EPC_DATA`/`USER_DATA`).
- Encode-target option: write **EPC only**, **USER only**, or **EPC + USER both**
  in one run ΓÇö configurable in JOB SETUP, no hardcoded behaviour.
- `HEX_DECODE` filter rule plus numeric key lookup: a hex-scanned QR payload
  decodes to text and `071` matches `SR_NO` 71, so a scanned label resolves
  its source row (`HEX_DECODE` ΓåÆ `REGEX_EXTRACT` chain verified on device).
- USER-data memory-bank selection in JOB SETUP (`USER DATA MEMORY BANK`,
  default USER) ΓÇö the USER leg's bank is profile config, never hardcoded; the
  value/EPC side defaults to EPC, so a fresh profile reads "EPC ΓåÆ EPC bank,
  USER ΓåÆ USER bank" with nothing to configure.
- PAYLOAD LENGTH mode in JOB SETUP: **AUTO** (default ΓÇö built-in tag-safe
  4..124 hex window, no manual entry) or **MANUAL** (profile min/max fields
  shown and enforced for products that need an exact payload size).
- Bottom live-data card rows for the USER bank (USER READ / USER WRITE /
  USER VERIFY) next to the EPC rows.
- History survives restarts: the live job list re-seeds from the Room audit
  log at start-up, so DASHBOARD / REALTIME / JOBS open with the previous
  session's rows instead of an empty table. Nothing is purged on restart ΓÇö
  rows leave only through the explicit two-step clear.
- App-bar **rotate button**: one tap spins the screen a full 360┬░ ΓÇö
  portrait ΓåÆ landscape ΓåÆ reverse portrait ΓåÆ reverse landscape ΓåÆ portrait.
  The activity's requested orientation is cycled directly (the manifest
  portrait lock is overridden at runtime; `configChanges` absorbs the flip
  without an activity restart). SETTINGS ΓåÆ Screen orientation remains the
  remembered base lock.
- New torch mode **`SCAN`**, now the default: the flashlight turns **on when
  scanning starts and off when scanning stops** (`OFF` / `ON` / `AUTO`
  unchanged; the SETTINGS chip row picks it up automatically).

### Changed
- Tab renamed **JOB ΓåÆ JOB-SETUP**.
- Default scan input is **CAMERA** everywhere: the code default
  (`ScanConfig.inputMode`), the UI-state default and the first-run seed
  profile ΓÇö the camera works on every device without vendor specifics.
- The RULES preview is **fully data-driven**: the hardcoded
  `https://Prk.bz/qr/ΓÇª` sample and the `qr/(\d+)` default pattern are gone
  from the UI. The raw-scan preview field starts empty and seeds from the
  operator's own recent scans; a newly added `REGEX_EXTRACT` rule starts
  with a neutral `(\d+)` pattern the operator edits.
- The first-run seed profile now ships the new-schema columns
  (`keyColumn SR_NO`, `valueColumns EPC_DATA`, `userValueColumns USER_DATA`,
  `statusColumn STATUS`), the device-verified rule chain
  `HEX_DECODE ΓåÆ REGEX_EXTRACT (\d{3})(?!\d)` and encode target
  **EPC + USER** (USER bank USER), plus the CAMERA / SCAN defaults above.

### Fixed
- Changing the torch mode in SETTINGS no longer reverts on the next START:
  `EncodeViewModel.setTorchMode` now mirrors the edit into the live
  `profileConfig` snapshot (the pattern `setInputMode` / `updateScan` already
  used). Previously `camera.configure(profileConfig)` at START re-armed the
  mode loaded at boot, so a chip change (e.g. `SCAN`) was silently replaced
  and the light stayed on after STOP.
- Every job is fully individual: the live list, duplicate memory, counters,
  INPUT / OUTPUT / RULES drafts and the LOG tab are scoped to the selected
  job. A job switch swaps in that job's own history and drops the previous
  job's rows; LOG export and CLEAR operate on the active job only (the LOG
  header names the job).
