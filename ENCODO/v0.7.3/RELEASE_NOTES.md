## [0.7.3] ΓÇö 2026-12-04

### Fixed
- **The module Γä╣ popup (which shows the app version) scrolls now.** Its
  content `Column` had no scroll state, so on a screen whose module info +
  configuration help exceeded the dialog height the text was clipped ΓÇö
  the bottom lines (including the version footer) were unreachable. The
  column now scrolls vertically and wraps to the dialog width
