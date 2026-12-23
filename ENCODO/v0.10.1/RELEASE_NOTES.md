## [0.10.1] ΓÇö 2026-12-22

### Fixed
- **Data-length consistency between the rules guard and the write path.** The
  pre-encode checklist validated the raw payload hex while the pipeline wrote a
  word-aligned copy (odd byte counts ΓÇö e.g. the 9-byte `USER_DATA` = 18 hex
  chars ΓÇö are padded with `00` to whole 16-bit words), so the length shown
  checked could differ from the length that reached the tag. Both paths now
  share `ValueCodec.wordAlign`, and the calibration PAYLOAD step uses the same
  named word-size constant.
- **USER-bank payload is now guarded.** EPC + USER runs got no length check on
  the second leg: a source row without `USER_DATA` (or with a non-word-aligned
  value) could pass the checklist, write the EPC bank first and only then fail
  the USER leg ΓÇö a half-written tag. A new `USER hex` rule validates the
  second leg (hex, whole words, profile min/max bounds) *before* any write.

### Changed
- **No hardcoded write-chunk size.** The payload is now split at the profile's
  `encode.chunkWords` (capped at the Chainway 32-word-per-call SDK limit)
  instead of a constant, so the previously dead config field actually drives
  the write path.
- The blank-password fallback is single-sourced on
  `ChunkedWriteSupport.NO_PASSWORD` (was three inline literals), and
  `ChunkedWriteSupport` became a public shared helper (pipeline + engines).
- `ValueCodec.HEX_CHARS_PER_WORD` documents the 4-hex word as a Gen2 protocol
  constant ΓÇö profile-configurable values stay in the profile.
