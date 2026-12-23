## [0.7.2] ΓÇö 2026-12-04

### Fixed
- **LOOKUP MISS on rows that exist ΓÇö the file snapshot can never go stale
  again.** `DelimitedFileConnector` parsed the input file once in `open()`
  and served that in-memory copy forever: any row written after open (another
  session's status write-back, a file re-saved from Excel/Drive) was a
  permanent miss ΓÇö live evidence: log #44 `LOOKUP_MISS` for `19993732`. The
  connector now stamps the file (mtime + size) and re-reads on every `find()`
  when it changed, throttled by the new **Auto-reload (ms)** source setting
  (default 1000 ms, 0 = legacy one-shot); `updateStatus` refreshes before
  writing and stamps its own write, so lookup and write-back always see the
  same bytes (10 new tests)
- **encode ΓåÆ VERIFIED in well under a second.** The single-tag guard burned
  the full `inventoryTimeoutMs` (3000 ms) on every pass and each pre-write
  read pass another `readPassMs` ΓÇö Γëê 5ΓÇô6 s per encode cycle in the device
  logs. `RfidEngine.inventory` is now two-phase ΓÇö wait for the first tag,
  then collect only for a settle window ΓÇö driven by the new
  `EngineConfig.inventorySettleMs` (default 150 ms, 0 = legacy full window)
  and forwarded from the guard, the test read and every pre-write pass. The
  window still gives the rest of the field time to answer, so multi-tag
  detection is unchanged
- **Status is stamped into the STATUS column, never into payload data.** The
  role chip that writes `statusColumn` was labelled **CODE**, which invited
  picking the `2D_CODE`/URL column and destroyed rows (live incident: rows
  2/6/8 of the customer sheet stamped with `ENCODED`). Renamed **STATUS**
  end to end ΓÇö chip, role summary, step-gate docs, ViewModel setter
- **INPUT / OUTPUT / RULES / SETTINGS now edit the selected job.** Those
  screens loaded `profiles.firstOrNull()` while JOB SETUP honoured the
  selected job ΓÇö with two jobs saved the tabs were editing *different*
  profiles. One resolve rule everywhere (`ProfileStore.active()`: the
  selected job, first profile only as the first-run fallback), also used by
  `GoogleAuth`, the OAuth callback and the SETTINGS update section
- **Tabs no longer go stale.** INPUT only reloaded when the profile name was
  blank, OUTPUT never reloaded on entry, JOB SETUP kept unsaved edits
  forever. Each tab now refreshes on entry unless the form is mid-edit
  (`refreshIfClean`), so a save in one tab is visible in the next
- **Validation is live, role fields are pick-only.** INPUT re-validates the
  draft against the detected header on every keystroke/pick (was: only on
  SAVE) and OUTPUT coerces + validates per keystroke; key/encode/status
  disappear from the free-text form as soon as columns are detected ΓÇö
  tap-to-pick chips only, zero typed column names

### Added
- **`encodo/data` ΓÇö one folder for every file.** `<filesDir>/encodo/data` is
  auto-created and now holds every imported input file (INPUT and JOB SETUP
  pickers), the FILE_LOG outputs and their defaults (real dispatcher, OUTPUT
  picker and destination test all point at it ΓÇö test write and real write
  agree). Files that predate the folder (`Download/ENCODO` imports, old log
  locations) are adopted once at start-up: copied in and the profile
  repointed ΓÇö copy, never move. This is the folder Google Drive sync will
  upload from (0.8.0). 10 new `DataFilesTest` cases
- Auto-reload is a preset dropdown (0/250/500/1000/2000/5000 ms) instead of
  a typed number, and TXT sources join CSV in header discovery

### Changed
- The in-app and `MANUAL.md` docs point at `encodo/data` instead of
  `Download/ENCODO`, and the field-role chips read KEY / ENCODE / STATUS
