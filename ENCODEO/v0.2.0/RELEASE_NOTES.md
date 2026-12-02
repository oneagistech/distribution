## [0.2.0] ΓÇö 2026-12-02

### Fixed
- **On-device CSV lookups work again.** Android's ICU regex rejected the unescaped closing
  braces in `SourceSupport.PLACEHOLDER` (`\{\{([A-Za-z0-9_]+)}}`), so the first lookup threw
  `NoClassDefFoundError` and every job showed an empty value even though the file parsed. The
  pattern now escapes both braces and lookups resolve on the C5
- **First-run demo data is seeded with its CSV.** The bundled `sample-profile.json` points at
  `{{filesDir}}/SampleData.csv`, but the asset was never copied; a fresh install now seeds the
  demo rows too (path read from the profile, never hardcoded), using `ProfileCodec.decodeAll`
  so the array-shaped sample profile is parsed correctly
- **Physical trigger button now works on the Chainway C5.** On-device root cause: the C5
  KeyboardEmulator (`com.rscja.scanner`, v12.3.29.M) was set to *Process mode = Scan
  content on cursor* ΓÇö a trigger pull only typed keystrokes into the focused field and sent
  **no broadcast**, so the app had no input path. ENCODEO now listens for the C5's broadcast
  actions (`com.scanner.broadcast` / `data`, `com.example.uhf.RFID_SCAN_RESULT` /
  `rfid_data`) for the whole app session **and** decodes the keyboard-wedge path through
  `MainActivity.dispatchKeyEvent`; trigger key codes are consumed so they never leak into
  text fields
- Trigger receiver registration is idempotent and survives START/STOP (previously only the
  on-screen button produced scans)

### Added
- **Profile-driven hardware trigger config:** `ScanDefaults` (pure `core-model`) is the single
  source for 15 vendor broadcast actions, 13 extra keys, 5 trigger key codes and the wedge
  suffix keys; `ScanConfig` gains `triggerActions`, `triggerExtras`, `triggerKeyCodes`,
  `wedgeSuffixKeyCodes`, `wedgeEnabled`, `wedgeTimeoutMs`
- `WedgeAccumulator` (pure Kotlin, unit-tested): a trigger key arms the decoder, printable
  keys accumulate, suffix/timeout flushes one payload; `ScanTriggerSource.onKeyEvent` is fed
  from `MainActivity.dispatchKeyEvent`
- Trigger diagnostics on logcat tags `EncodoScanTrigger` / `EncodoTriggerRx`: every received
  broadcast (action, extras, payload) and accepted scan is logged for field debugging
- **Single-tag `EncodePipeline`:** read-before ΓåÆ already-encoded guard ΓåÆ write ΓåÆ verify, with
  new `JobStatus.ALREADY_ENCODED` (alert, never re-writes) and a selected-job card showing
  BEFORE/AFTER/VERIFY EPCs
- **Dynamic configuration stack:** `ProfileEditor` + reusable `ConfigForm`; Sources,
  Destinations, Settings and Logs are full-screen module pages with their own ViewModels;
  log export (`LogExport`)
- Bounding-box object tracking on the camera preview: ML Kit detections are normalised to
  the upright frame (`Detection`), mapped onto the FILL_CENTER preview and drawn as a
  status-coloured box with a live `code ΓåÆ value ΓåÆ tag` projection; a **verify icon appears
  at the centre of the box** once the job reaches the VERIFIED bucket
- **Multi-object tracking**: `TrackBuffer` keeps the latest box per scanned code, prunes
  tracks older than `trackingHoldMs` and caps the overlay at `ScanConfig.maxTrackedObjects`
- **Continuous auto focus** while scanning (`ScanConfig.autoFocus` + `autoFocusIntervalMs`):
  CameraX `startFocusAndMetering` throttled per profile, aimed at the centre of the largest
  tracked object (preview centre otherwise)
- `status-reporter` destinations: `WebhookReporter`, `MqttReporter`, `FileLogReporter`,
  `DatabaseReporter`, `DestinationFactory`, `StatusDispatcher` (unit tests pending)
- `scripts/emulator-test.ps1`: full app-flow validation on a virtual adb device (emulator),
  including walking the power UI from 20 dBm down to the **1 dBm floor** (button disabled)
  and up to the **33 dBm ceiling** (button disabled), UHF READ at 33 dBm, scanΓåÆfilterΓåÆlookup
  projection, dedupe, module pages and stability
- `scripts/smoke-test.ps1` trigger checks: vendor broadcast (rscja action), keyboard-wedge
  key path (keyCode 139), unconfigured-extra rejection and logcat proof of accepted triggers

### Changed
- UHF transmit-power floor lowered from 10 dBm to **1 dBm** (range now **1..33 dBm**);
  `core-model.PowerLimits` is the single source shared by every engine clamp and profile
  validation; **new profiles default to 1 dBm**
- `ScanConfig` gains `trackingHoldMs` ΓÇö how long a tracked bounding box stays on screen
  after the last frame that saw it (default 600 ms, profile-configurable)
- `ScanInput.detections` now emits **one list per camera frame** (`Flow<List<Detection>>`)
  carrying every visible code ΓÇö multi-object tracking instead of a single box
- Tracking overlay projection now includes the job status: `code ΓåÆ value ΓåÆ tag ΓåÆ status`
- UHF READ result projects each read EPC onto its tracked job: `EPCΓÇª [code STATUS]`
