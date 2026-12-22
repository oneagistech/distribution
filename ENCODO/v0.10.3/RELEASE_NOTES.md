## [0.10.3] ΓÇö 2026-12-22

### Added
- **Predefined jobs from the two job templates.** On start-up the app seeds
  any missing predefined job from bundled assets and copies its template CSV
  into the shared `encodo/data` folder (existing jobs/edits/status write-backs
  are never overwritten):
  * **MSL V1** (`msl-v1`, `MSL_V1_22-12-26.csv`): comma-delimited, raw
    `2D_CODE` hex (whitespace removed, upper-cased) matches the `2D_CODE`
    column for all 5 876 rows, EPC + USER target with `EPC_DATA` / `USER_DATA`,
    `STATUS` write-back.
  * **PARK PLUS V1** (`park-plus-v1`, `PARK_PLUS_V1_22-12-26.csv`):
    TAB-delimited, `REGEX_EXTRACT` pulls the numeric `TAG_ID` from the
    `2D_CODE` URL, EPC-only target with `EPC_DATA`, `STATUS` write-back.
- `CompletedScanGuard` (unit-tested) + `PredefinedJobSeeder`; bundled
  `templates/` and `predefined/` assets.

### Changed
- **A completed tag is not encoded again automatically.** After encode and
  verify the code stays completed for the whole session: leaving/re-entering
  the camera view, the idle window or a hardware scan re-read never re-arms
  it ΓÇö the scan loop waits for a new tag to appear (`already verified: <key> -
  waiting for a new tag`). Failed jobs still retry on re-scan; explicit
  ENCODE ONLY / VERIFY ONLY re-runs still follow the profile's
  `overwriteOnRescan` policy. Removed the automatic camera re-arm and the
  prompt inviting a re-show overwrite.
