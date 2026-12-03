## [0.4.0] ΓÇö 2026-12-03

### Added
- **LOG persistence.** Every finished encode job (all `JobStatus` values) is now written to
  the Room encode log via `EncodeLogDao.insert(EncodeLogEntityΓÇª)` off the encode lock, so the
  LOG tab, the CSV/JSON export and `countByStatus`/cross-session duplicate detection actually
  work. Source write-back + per-destination delivery are recorded on every job
  (`updateDeliveries`); DB schema migrated v1ΓåÆv2 adding `verifiedCount`
- **Already-encoded rule: re-verify + count, never re-write.** A tag that already holds the
  target value is no longer re-written; it is re-read (up to `verify.retries`) to prove the
  value is still there, reported as `ALREADY_ENCODED` with a fresh `verifyEpc`, and treated as
  ignored/skipped. The status record accumulates a **verified count** (`{{verifiedCount}}`
  token, non-selectable in `ReportFields`) so repeat scans of the same tag still count as
  verifications
- **Power auto-adjust.** `EngineConfig` gains `autoAdjustPower` / `powerStep` /
  `autoAdjustMax` / `autoAdjustRetries`. A failed tag write steps up transmit power (never
  above `PowerLimits.MAX_DBM`, 33 dBm) up to the profile's retry limit ΓÇö a tag that reads at a
  low dBm but needs more to write no longer fails the job. `EncodeOutcome.powerDbm` records
  the actual power
- **One-shot job-setup calibration.** New `EncodeProfile.calibration` section +
  `CalibrationStatus`. `EncodeViewModel.calibrate(distanceCm)` proves camera code visibility +
  tag write + read-back on the live pipeline, saves the proven power / distance / code size to
  the profile, and writes a LOG status record (`JobStatus.CALIBRATED`). Dashboard shows a
  calibration pill + CALIBRATE action + reading-distance stepper
- **Beeper + vibrator with adjustable volume.** `ScanConfig` gains `beepVolume` /
  `vibrateStrength` (0..100 %) beside `beepOnScan` / `vibrateOnScan`; pure `FeedbackLevels`
  translates them to tone-gain gain and vibration amplitude; 0 = mute; never throws. Settings
  SCAN FEEDBACK section lets the operator toggle and set %, all saved to the active profile
  (memorable configuration)
- **Clear-session escape hatch.** The encode app bar gains a **Clear session** button that
  clears accepted keys + dedupe memory so a tag can be re-scanned without leaving the screen

### Changed
- **Status contracts.** `JobStatus.CALIBRATED` added; `JobStatus.isVerification` returns true
  for `VERIFIED` and `ALREADY_ENCODED` (these bump the verified count). LOG row colours treat
  `ALREADY_ENCODED`/`CALIBRATED` as verified (green)
- **Projection-safe dark theme.** Status colours stay on the contract (success green, failure
  red, warning amber, pending gray) with projection-vivid values on dark so HUD/action text
  stays readable over a bright camera frame
- **Duplicate gate.** The app bar START/STOP, torch and Clear buttons never cover the camera
  frame; module tabs stay in one auto-sliding row (never wrap)

### Fixed
- **WRITE_FAIL on real hardware (C5).** Diagnosed as transmit power too low (1ΓÇô4 dBm) for a
  Gen2 write even though reads worked. Power auto-adjust retries at stepped-up dBm; verified
  end-to-end on hardware ΓÇö a real tag now writes `ENCODED` at 27 dBm with read-back
  `VERIFIED`
- **INFO button stays one tab-aware `ModuleInfoButton`** in the app bar; per-tab module info
  texts extracted to top-level `*ModuleInfo` vals shared with the nav top bars
- **Tab label clip.** `ModuleTabs` uses `widthIn(min = 84.dp)` so "DASHBOARD" (~94 dp) renders
  fully
