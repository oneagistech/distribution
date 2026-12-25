ENCODO_WINDOW v0.3.1 - Windows x64 installer

- Word-aligned tag payloads: values whose hex length is not a multiple of
  four are now zero-padded on the right to whole 16-bit words, so the MSL
  static User value 595841485641435000 (18 hex chars) is written as
  59584148564143500000 (5 words). Explicit payloadHex inputs stay strict.
- New seeded predefined job "MSL 2D to EPC + Static User": scans a 2D code,
  writes the same value to EPC at pointer 2 and writes the fixed static
  value 595841485641435000 to User memory (pointer 0) in one encode run,
  with a multiple-choice option toggle. Seeded on fresh installs and added
  to existing installs without changing their selected job or profiles.
- Static-value multiple-choice options (ids starting with "static-") now
  require an explicit value in the wizard; previews and review show the
  zero-padded word form.
- Workspace job cards show "No source" for source-less configured jobs.
- Upgrade verified from v0.3.0: existing profiles (including the MSL-1 job),
  device config, UI prefs, audit log and active job are preserved and the
  new predefined job is seeded on first launch.
- All package test suites pass (451 tests across 12 packages).

Package: ENCODO_WINDOW-Setup-v0.3.1-windows-x64.exe (13180763 bytes)
SHA-256: 1fd11c62b5546eae5c9e66d48ce472b9fd7e7086516410e3ddb234a7e08579b6
Run the installer; no administrator rights required.
