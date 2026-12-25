# ENCODO_WINDOW v0.2.0

ENCODO RFID Encode Platform for Windows x64 (desktop app).

- Version: **0.2.0**
- Source commit: `c8927d3d4b1de389ed432df25f8315563018a19c`
- Built: 2026-12-25T01:52:52Z
- Package: [ENCODO_WINDOW-v0.2.0-windows-x64.zip](https://github.com/oneagistech/distribution/releases/download/ENCODO_WINDOW-v0.2.0/ENCODO_WINDOW-v0.2.0-windows-x64.zip)
- SHA-256: `0a0f8b29adc06f1543e82ed5d098b2d61e6ceaca3d28a2ced7935d1c0cb87b18`
- Size: 16028394 bytes (~15.3 MB)

## Install

1. Download and extract `ENCODO_WINDOW-v0.2.0-windows-x64.zip`.
2. Run `ENCODO_WINDOW\encodo_app_shell.exe`.

Windows x64 only. The package contains the compiled app (`encodo_app_shell.exe`,
DLLs and Flutter assets) and no source code or user data. App data (profiles,
configuration, preferences, audit log and local database) is created at first run
in an `encodo` folder beside the executable.

Default operator login: `admin` / `admin`.

Verify the download against the `.sha256` asset before running.

## Features

- 16 predefined job templates grouped by EPC/User combination, including
  single-run multi-bank EPC + User writes, multiple-choice option toggles and
  per-target verification.
- Data-driven job setups: static/dynamic inputs, counter series
  (hex/ASCII/binary/octal/base-36), conditional read/write, CSV lookup and
  custom template maker with wizard.
- Chainway UR1A serial (USB/POE), Chainway USB HID, MORX WD01 and R3 USB HID
  readers, USB webcam 2D/barcode scan input and device configuration/probing.
- Gen2 PC-word EPC layout and EPC pointer 2, fast encode pipeline, QC screen
  continuous multi-tag inventory, history with CSV status write-back and
  persistent job audit log.
- Persistent UI preferences (module, navigation rail, history view, data
  profile, option toggles), device configuration, profiles and active job
  across restarts.
- Google Sheets OAuth reporting, offline user manual and module info dialogs.

## Run notes

- Keep the whole extracted folder together; the executable depends on the
  bundled DLLs and `data` folder.
- An RFID reader or webcam is required for live tag operations; the app can be
  opened and configured without hardware attached.
