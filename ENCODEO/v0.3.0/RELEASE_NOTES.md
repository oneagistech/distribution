## [0.3.0] â€” 2026-12-02

### Added
- **DASHBOARD cockpit as the first tab (SCANO-inspired).** One colourful card with the four
  session counters (total / verified / failed / pending), a verified-progress bar, one-tap
  START/STOP Â· READ Â· JOBS Â· SETUP actions, the live pipeline (profile, reader, power, rules,
  camera guard) and the three newest jobs. Every number comes from `EncodeUiState`
- **Real tab bar instead of chips.** Eight modules in a fixed 4 + 4 tab grid with icons and
  an underline on the active tab â€” every module is visible, nothing hides off-screen
- **Working MQTT defaults.** New MQTT destinations are created with `tcp://broker.emqx.io:1883`
  and topic `encodo`; the seeded profile ships an enabled MQTT destination, and blank stored
  fields fall back to the same defaults instead of disabling the reporter
- **Signed release + distribution pipeline (`scripts/release.ps1`).** Builds a signed APK,
  refuses to overwrite an existing version, and publishes `ENCODEO/v<version>/` (manifest,
  README, release notes, SHA-256) plus the APK asset to `oneagistech/distribution`
- **Validated job workflow on the main screen.** Each accepted scan is evaluated by the new
  pure `JobRules` guard (8 rules: QR, template key, source row, tag identity, payload, EPC
  hex/length, live camera, read-back verify) before any RFID write. The JOB tab shows every
  rule with pass/warn/block, the data projection and a guard-aware RUN button
- **Full job list with filters and actions (`JOBS` tab).** Every scan stays reachable with
  status, `code -> EPC`, tag and time; filter chips ALL / READY / PENDING / VERIFIED / FAILED
  / BLOCKED, text search across code/EPC/tag, clear, and a per-row re-run action. Blocked
  rows can never bypass the guard
- **Physical trigger starts and stops the camera workflow** (`ScanConfig.triggerToggleScan`):
  payload-less press broadcasts (`com.rscja.android.KEY_DOWN`) toggle scanning, so the
  operator can start/stop without reaching for the screen
- `ScanConfig.autoEncode` / `requireLiveScan` and `EncodeConfig.minPayloadHex` /
  `maxPayloadHex` are profile-driven; the seeded sample profile ships them explicitly
- `JobFilter` + `filterJobs` pure logic with unit tests; `EncodeUiState.encodingRaw` drives a
  per-row spinner

### Changed
- **Full-screen camera + floating tabbed workspace.** The camera fills the whole screen with a
  completely clean preview (no boxes, frames, banners or text over the image). A collapsible
  HUD floats at the bottom: live state, `code -> EPC -> status` strip and one swipeable page
  per module â€” **DASHBOARD / JOB / JOBS / INPUT / OUTPUT / RULES / LOG / SETTINGS**. Starting a
  scan collapses the HUD so the operator can aim the full frame
- **Job setup moved into the app bar without adding height.** The second title line is a
  compact `Setup Â· N rule(s)` pill that expands the HUD and jumps to RULES; START/STOP and the
  torch remain the only app-bar actions. The bar uses a darker scrim so its content stays
  readable over bright camera frames
- **Every module is its own tab.** INPUT, OUTPUT, RULES, LOG and SETTINGS host the same
  content composables as their full-screen routes (one implementation), in a fixed 4 + 4 tab
  grid with icons and an active underline
- **SETTINGS tab** holds device status, the UHF power stepper, torch OFF/AUTO/ON chips,
  TEST READ, the guard pills, profile import/export and ABOUT
- **Compact controls everywhere.** Every form field is the new 38â€“40 dp `CompactField` /
  `CompactDropdown` instead of Material's 56 dp outlined fields, action buttons are 34 dp
  with icon + short label, and page padding is 10 dp â€” modules fit and scroll comfortably on
  the C5 without oversized controls
- Power controls and READ moved out of the JOB tab; BEFORE and AFTER data are combined into
  one scrollable DATA section with status-tinted cards
- Log rows are compact iconized one-liners (status icon, code, EPC, tag, warning, time)
- RFID reads/writes and source lookups now run on `Dispatchers.IO`, so the camera and list
  never block on a lookup or a tag operation
- Saving INPUT/OUTPUT/RULES/SETTINGS reloads the live profile immediately â€” no restart

### Fixed
- **New MQTT destinations no longer open blank.** `DestinationsViewModel.add()` installs the
  type's default sub-config and `edit()` backfills old rows, so saving cannot replace
  `broker.emqx.io` / `encodo` with empty strings
- **Release R8 build succeeds.** Optional log4j / ehcache / Apache POI references to OSGi,
  JSR-107, Batik and static-analysis annotations are `-dontwarn`ed; they are compile-time only
- **Profile store writes are atomic.** A save landing while the config tabs read the store
  could expose a truncated JSON file and show "No profile stored"; writes now use a temp file
  + rename, and an empty first read retries briefly before reporting an empty store
- INPUT detects the active CSV header on load, so key/value/status columns are tap-to-pick
  chips without re-importing the file
