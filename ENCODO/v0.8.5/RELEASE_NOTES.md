## [0.8.5] ΓÇö 2026-12-05

### Fixed
- Removed all notification banners from the layout between the module tab strip and the pager.
- Realtime notifications now render at the bottom of the realtime page, immediately above the data card.
- The pager now begins directly after the tab strip without notification-induced vertical gaps.

 ΓÇö 2026-12-05

### Fixed
- Added navigation-bar-safe layout for the fixed job footer and realtime card.
- Repositioned realtime notifications directly above the data card to prevent cropping.
- Fixed Jobs and source-table lists being measured behind fixed headers and panels.
- Added a reusable C5/C72 UI audit procedure to `SKILL.md`.

 ΓÇö 2026-12-05

### Fixed
- Google Sheets setup now uses the stored device Google session automatically.
- A missing spreadsheet is discovered or created as `SampleDataTemplate.xls` in the configured Drive folder and selected automatically.
- Spreadsheet ID and OAuth client ID are no longer required as operator-entered setup fields.
- Tab loading and Drive actions no longer block on a profile client ID when a valid device access token exists.

 ΓÇö 2026-12-05

### Fixed
- Removed `navigationBarsPadding()` from page content and bottom card so pages
  and the LiveDataCard fill the full visible area with no blank strip.
- Removed rounded corners from the LiveDataCard for an edge-to-edge fit.
- Restored inline banners (start alert, status advice, write-back, power,
  cue, condition, update) between the tab strip and the camera workspace.


### Fixed
- Google Sheets login: clear inline messages guide the operator to configure
  the OAuth client ID under SETTINGS ΓåÆ Advanced ΓåÆ Google when it is missing,
  and to sign in under INPUT or SETTINGS before Drive listing or auto-create.
- Sheet creation and tab-loading now report the same clear "sign in first"
  guidance instead of a generic access error.


### Added
- Added a branded startup splash overlay with product, technology partner, and
  actual build version information.
- Kept the version number fixed to the bottom-right corner of the splash screen.
