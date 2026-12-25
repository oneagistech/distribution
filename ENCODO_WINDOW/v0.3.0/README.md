# ENCODO_WINDOW v0.3.0 (Windows Installer)

ENCODO RFID Encode Platform for Windows x64 — installer package.

- Version: **0.3.0**
- Source commit: `21d9181d89e75a7700c5e292b44104179a01632d`
- Built: 2026-12-25T02:14:23Z
- Installer: [ENCODO_WINDOW-Setup-v0.3.0-windows-x64.exe](https://github.com/oneagistech/distribution/releases/download/ENCODO_WINDOW-v0.3.0/ENCODO_WINDOW-Setup-v0.3.0-windows-x64.exe)
- SHA-256: `9eac11eff9b9c77188d6ef85e35405be6c4f51f007e92de4bc1c6ec0f97b7baa`
- Size: 13179764 bytes (~12.6 MB)

## Install

1. Download and run `ENCODO_WINDOW-Setup-v0.3.0-windows-x64.exe`.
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
