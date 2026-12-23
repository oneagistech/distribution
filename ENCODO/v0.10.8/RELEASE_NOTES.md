## [0.10.8] ΓÇö 2026-12-23

### Fixed
- **Update check now reports the real error.** `fetchCatalogue` returns a
  `Result` so network failures, HTTP errors and JSON decode problems surface
  in SETTINGS ΓåÆ UPDATE instead of a generic "no catalogue reachable". The
  status line shows the actual cause (e.g. `HTTP 404 from catalogue`).
- **Bounding box stays absolute on screen rotation.** `TrackingOverlay` no
  longer caches the mapped rect behind `remember` keys, so it is recomputed
  on every recomposition against the live view size; the box stays locked
  onto the code through any rotation.
