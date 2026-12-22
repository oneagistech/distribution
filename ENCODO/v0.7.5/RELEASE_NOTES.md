## [0.7.5] ΓÇö 2026-12-04

### Fixed
- **A job file with a UTF-8 BOM no longer vanishes ΓÇö this was the LOOKUP_MISS
  ghost.** `ProfileCodec.decode` fed the raw file text to
  `kotlinx.serialization`, which refuses a leading BOM (`EF BB BF`) and, since
  decoding never throws, the profile was dropped **silently**: the job list
  showed one job, the app kept running the *seed* job (another file, other
  columns), every lookup missed and the status was written to the wrong file.
  The decoder now strips the BOM (and surrounding whitespace) before parsing,
  an unreadable profile is logged instead of ignored, and the CSV/TXT parser
  strips a BOM from the **header** too (Excel exports carry one ΓÇö it landed
  inside `TAG_ID` and made every column miss). New regression tests:
  `ProfileCodecBomTest` (5) + a BOM case in `DelimitedFileSupportTest`
- **The status write-back column is now guarded.** A file with
  `TAG_ID,EPC_CODE,2D_CODE,STATUS` and `2D_CODE` picked as the status column
  overwrote the QR code with the word `ENCODED` on every job while the real
  `STATUS` column stayed empty ΓÇö "write-back is enabled but nothing changed".
  The app now warns (amber inline banner) when the status column is the key
  column, a payload column, or when the file has its own `STATUS` column, and
  points at the better column (`FieldSelection.statusColumnAdvice`,
  9 tests)
- **The write-back is now visible.** Every job that writes back shows the
  result under the app bar: `STATUS written to SampleDataTemplate-5.csv` in
  green, or `Write-back failed - ΓÇª` in red. Previously a failed write-back
  was invisible

### Added
- **The source can list itself.** `DataSourceConnector` gained `columns()`
  and `allRows()` (file + sheet connectors): the columns feed the status
  guard, the rows feed the JOBS-tab live table
