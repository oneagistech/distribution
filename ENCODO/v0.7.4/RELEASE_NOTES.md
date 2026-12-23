## [0.7.4] ΓÇö 2026-12-04

### Added
- **Start gate ΓÇö no job / no input file, no work.** Every START entry point
  (app-bar START, the START chip, RUN SELECTED, the physical trigger and
  job retries) now funnels through the new pure `StartGate`: a job with no
  stored profile, a blank input path, a file that vanished after the pick,
  or an unconfigured sheet/API/database **cannot arm** ΓÇö the reason appears
  as a persistent inline alert banner (never a modal) instead of silently
  encoding a pass-through payload with no row behind it. `resolve()` also
  surfaces the reason if a source disappears mid-session (10 new tests)
- **Default job that auto-runs at start-up.** `EncodeProfile.isDefault`
  marks one stored job: at launch it wins over the last-used selection, is
  persisted as the active job, and the scan arms itself immediately ΓÇö
  asking for the camera permission first when the camera is part of the
  workflow (scanning starts itself on the grant). A default job that is not
  runnable shows the start-gate alert rather than starting. The job strip's
  star toggles the flag (exactly one job may hold it) and the dashboard
  JOBS card shows `DEFAULT` / `SELECTED ┬╖ DEFAULT` / `LIVE ┬╖ DEFAULT`

### Fixed
- **App-bar overlap.** The title column now yields the actions their space
  (`weight(1f)` + end padding) and the START pill / torch / fullscreen /
  Γä╣ controls were compacted to a 34ΓÇô38 dp row, so "ENCODO" and the job
  setup line are no longer truncated under the START button on portrait
  screens
- **Branding:** the Γä╣ module popup and SETTINGS ΓåÆ ABOUT present ENCODO as
  *a product of Agis Technologies*
