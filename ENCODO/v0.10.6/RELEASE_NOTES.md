## [0.10.6] ΓÇö 2026-12-23

### Fixed
- **Same-session duplicates are not considered as new encodes.** A tag already
  scanned in the current session (terminal success) now stays suppressed with
  "already verified/completed: X ΓÇö waiting for a new tag" plus a `DUPLICATE`
  cue, instead of being counted as another job. A previously failed job can
  still be re-scanned after the cause is fixed (power, tag position, etc.).

### Added
- **Faster QR reading.** ML Kit now only hunts for the barcode formats the
  active profile accepts instead of `FORMAT_ALL_FORMATS` ΓÇö when the profile
  wants QR only, every other symbology is skipped, so QR decodes much faster
  on low-end readers (profile-driven, nothing hardcoded).
