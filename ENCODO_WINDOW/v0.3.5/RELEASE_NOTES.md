ENCODO_WINDOW v0.3.5 - Windows x64 installer

Encode page redesign
- The Tag Event card now carries the scan result and every piece of tag
  information: EPC, TID, RSSI, antenna, read count, tag memory and the
  before / after proof.
- After a scan, the support cards (verification, multiple-choice options,
  Writing, manual input / lookup, checklist and outcome) share one horizontal
  line. Dense cards and a horizontal scroller keep every window size free of
  overflow.
- The Event Log is docked at the bottom. Drag its handle to change the height
  (double-tap resets to the default); the log stays sortable.
- The EPC writing and User writing switches are always visible on the Writing
  card and persist per job for single-time configuration. Either or both banks
  can be disabled; disabled banks are dropped from the write / verify plan,
  and a run is blocked when both are off.

Job setup "Test everything"
- The Review step of New Job Setup now includes a Test everything panel with
  Device test (reader connect + inventory + scanner status), EPC & User
  read/write (writes temporary patterns to EPC pointer 2 and User pointer 0,
  reads them back, then restores and verifies the original tag data) and
  RFID power control (changes power, proves inventory still answers, then
  restores the configured power), plus Test everything to run all three in
  sequence.
- Every check reports pass / warning / failed inline with details; buttons
  are disabled while a test is running.

Also included since v0.3.1
- 0.3.4: no-source MSL 2D to EPC + User job with a fixed default or variable
  per-run User value, word-aligned payloads.
- 0.3.3: deterministic multi-tag target selection with EPC pinning and the
  verify-on-write option; multiple tags in the field are never an error.
- 0.3.2: unified event card, sortable event log and app bar reorganization.

Tests and build
- All package test suites pass, including new tests for the encode redesign,
  bank switches and persistence, the hardware tester and the wizard test
  panel.
- Built with Flutter release mode and Inno Setup 6.7.4.

Package: ENCODO_WINDOW-Setup-v0.3.5-windows-x64.exe (13329659 bytes)
SHA-256: 87be8396afcee2363c08b3d074994899eccc2c4199a3f3a18f6cce0756d7612b
Run the installer; no administrator rights required.
