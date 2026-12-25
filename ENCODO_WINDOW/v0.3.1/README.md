# ENCODO_WINDOW v0.3.1 (Windows Installer)

ENCODO RFID Encode Platform for Windows x64 - installer package.

- Version: **0.3.1**
- Source commit: `b8ead51662031e67e98d0eda5cea4ca92dd243d3`
- Built: 2026-12-25T03:22:41Z
- Installer: [ENCODO_WINDOW-Setup-v0.3.1-windows-x64.exe](https://github.com/oneagistech/distribution/releases/download/ENCODO_WINDOW-v0.3.1/ENCODO_WINDOW-Setup-v0.3.1-windows-x64.exe)
- SHA-256: `1fd11c62b5546eae5c9e66d48ce472b9fd7e7086516410e3ddb234a7e08579b6`
- Size: 13180763 bytes (~12.6 MB)

## Install

1. Download and run `ENCODO_WINDOW-Setup-v0.3.1-windows-x64.exe`.
2. Follow the wizard. The installer is per-user and needs no administrator
   rights; it installs to `%LOCALAPPDATA%\Programs\ENCODO_WINDOW`.
3. Choose whether to create a desktop shortcut (Start Menu shortcut is always
   created) and optionally launch ENCODO after installation.

Default operator login: `admin` / `admin`.

Verify the download against the `.sha256` asset before running.

## Upgrade and uninstall

- Running a newer installer upgrades the app in place and preserves existing
  runtime data in the `encodo` folder (profiles, device configuration, UI
  preferences, audit log and local database).
- Uninstall from Windows Settings > Apps > ENCODO or via the installer's
  uninstaller. Uninstall removes the installed files, shortcuts and the
  `encodo` runtime data folder.

## Requirements

- Windows 10 or later, x64.
- Windows x64 security baseline and standard desktop libraries only; no
  separate runtime install required.

## What is new in 0.3.1

- Word-aligned tag payloads: values not a multiple of 16-bit words are
  zero-padded on the right (fixed 18-char MSL value `595841485641435000`
  is written to User memory as `59584148564143500000`).
- New seeded predefined job "MSL 2D to EPC + Static User": scanned 2D code
  goes to EPC at pointer 2 and the fixed value `595841485641435000` goes
  to User memory in the same run, with a toggle for the static option.
- Wizard previews/review show the padded word form and require explicit
  values for static-value options; workspace cards mark source-less jobs as
  "No source".

## Features

- 16 predefined job templates grouped by EPC/User combination, including
  single-run multi-bank EPC + User writes, multiple-choice option toggles and
  per-target verification.
- Three seeded jobs: MSL V1 (CSV lookup), PARK PLUS V1 (TAB CSV + regex
  extract) and MSL 2D to EPC + Static User (2D code to EPC + fixed static
  value to User memory).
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
