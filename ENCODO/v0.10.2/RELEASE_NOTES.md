## [0.10.2] ΓÇö 2026-12-22

### Fixed
- **Longer EPC writes on factory 96-bit tags (Alien Higgs-9 etc.).** The Gen2
  PC word advertises the EPC length in 16-bit words (bits 15..11). A tag
  provisioned for 96 bits (L=6, PC `0x3400`) rejected a 9-word (18-byte) EPC
  write (`WRITE_FAIL`, `EPC@2 x9` read failed) even though the reader and
  write pointer were correct. The pipeline now reads the PC word (EPC bank
  word 1), expands its length field to the payload word count while preserving
  the flag bits (bit 10 etc.), writes the PC word before the EPC payload, and
  reads BEFORE using the tag's current EPC length so the panel shows the old
  EPC even when it is shorter than the payload. New `EpcPcWord` pure model
  (`core-model`) documents the Gen2 constants; no tag values are hardcoded.
- **READ data now visible in the UI.** The DASHBOARD **READ** button only ran
  an inventory pass and its message was never rendered. READ now reads the
  tag's PC word, EPC value (length from the PC word), TID and USER bank,
  stores the result in `EncodeUiState.tagRead` and shows it in a **LAST READ**
  card (EPC / PC + L / TID / USER) on DASHBOARD; the status message is
  rendered as a persistent line on DASHBOARD and REALTIME.

### Changed
- **Duplicate tags are overwritten instead of skipped.** New profile policy
  `EncodeConfig.overwriteOnRescan` (default ON, JOB-SETUP toggle *Overwrite
  duplicate tag*): a tag that already holds the payload - or a completed code
  re-run from the job list / re-scanned - is written and verified again
  instead of returning `ALREADY_ENCODED` ("no re-write") or being suppressed
  as a duplicate. Camera re-scan re-arms after the code leaves the view;
  trigger/broadcast re-scans overwrite immediately; auto-encode runs are
  queued once per raw code. Turn the toggle OFF to restore the legacy
  never-rewrite guard.

### Added
- `EngineConfig.readTidWords` / `readUserWords` (profile defaults, 6 words
  each) drive the READ bank word counts.
- `EpcPcWord` + unit tests (length field bits 15..11, flag-preserving length
  change, clamping, hex round-trip) and pipeline tests for PC expansion,
  shrinking, unchanged length and encode-only expansion.
- Failed memory reads are now recorded in engine diagnostics with bank,
  pointer and word count.
