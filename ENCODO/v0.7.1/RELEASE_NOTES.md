## [0.7.1] ΓÇö 2026-12-04

### Fixed
- **JOB SETUP now configures a Google Sheet source.** Choosing `GOOGLE_SHEET`
  on the source step used to fall through to the database branch and show
  *Database host* ΓÇö a field that belongs to a completely different source
  type. It now shows **Spreadsheet ID**, **Tab name** and **Header row**, a
  **Refresh fields** button that reads the sheet header through the signed-in
  session, and a pointer to where the sign-in lives (INPUT / SETTINGS).
  Switching source type also re-reads the field list immediately, so step 2
  never keeps the previous type's columns
- **The job strip can no longer show "No jobs yet" over a store that already
  holds jobs.** `refreshJobs()` ran *after* `applyProfile()` in start-up, and
  on a first launch after install applying the live session (camera, template,
  connector) takes long enough that opening JOB showed an empty strip ΓÇö
  inviting the operator to `+` a duplicate of the job that already exists. The
  list is now built straight from the store, before the live apply begins
- **Field selection validates and defaults itself ΓÇö the same rules on both
  screens.** JOB SETUP now applies the same defaults as INPUT when a header
  is read (key = first column, payload = first non-key, status = `STATUS` ΓÇö
  only ever filling names the file does not contain, so a configured
  template survives), role matching is case-insensitive (`tag_id` counts as
  assigned against a `TAG_ID` header, so the role chips and the assigned
  count stop lying), and the payload toggle is case-insensitive: tapping
  `EPC_CODE` while `epc_code` is picked **removes** it instead of storing the
  same column twice ΓÇö which would concatenate the same data into every
  payload. A payload column picked twice, a missing key/value column and a
  status column that will be appended are all reported inline as soon as the
  header is read. Every rule now lives in one pure, unit-tested
  `FieldSelection` object instead of two drifting copies

### Changed
- **Job chips are horizontal.** Each job in the JOB strip is a single-line
  pill ΓÇö name, source, LIVE/SELECTED state and the delete Γ£ò side by side ΓÇö
  instead of a stacked square card, so several jobs read across the strip
  without pushing each other off screen
