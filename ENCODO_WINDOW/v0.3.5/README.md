# ENCODO_WINDOW v0.3.5 (Windows Installer)

ENCODO RFID Encode Platform for Windows x64 - installer package.

- Version: **0.3.5**
- Source commit: `52148aa53f9052230e6db13dca26fd9c74558e0c`
- Built: 2026-12-26T09:11:13Z
- Installer: [ENCODO_WINDOW-Setup-v0.3.5-windows-x64.exe](https://github.com/oneagistech/distribution/releases/download/ENCODO_WINDOW-v0.3.5/ENCODO_WINDOW-Setup-v0.3.5-windows-x64.exe)
- SHA-256: `87be8396afcee2363c08b3d074994899eccc2c4199a3f3a18f6cce0756d7612b`
- Size: 13329659 bytes (~12.7 MB)

## Install

1. Download and run `ENCODO_WINDOW-Setup-v0.3.5-windows-x64.exe`.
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

## What is new in 0.3.5

- Encode page redesign: the Tag Event card holds all tag information (EPC,
  TID, RSSI, antenna, read count, memory and before / after proof);
  post-scan support cards share one horizontal line; the sortable Event Log
  is docked at the bottom and its height can be dragged (double-tap resets).
- EPC writing and User writing switches are always visible on the Writing
  card and persisted per job, so single-time configuration survives restarts.
  Either or both banks can be disabled; both-off blocks the run with a clear
  message.
- New Job Setup Review step includes a **Test everything** panel: Device
  test, EPC & User read/write (writes, verifies and restores the tag), RFID
  power control (changes and restores transmit power) and a one-click run of
  all three with inline pass / warning / failed results.
- Includes the 0.3.2-0.3.4 changes: unified event card / sortable log / app
  bar cleanup, multi-tag deterministic target selection with EPC pinning and
  verify-on-write option, and the no-source MSL 2D to EPC + User job with a
  variable User value.

## Features

- 16 predefined job templates grouped by EPC/User combination, including
  single-run multi-bank EPC + User writes, multiple-choice option toggles and
  per-target verification.
- Three seeded jobs: MSL V1 (CSV lookup), PARK PLUS V1 (TAB CSV + regex
  extract) and MSL 2D to EPC + User (2D code to EPC + fixed or variable User
  value in one run).
- Data-driven job setups: static/dynamic inputs, counter series
  (hex/ASCII/binary/octal/base-36), conditional read/write, CSV lookup and
  custom template maker with wizard.
- Chainway UR1A serial (USB/POE), Chainway USB HID, MORX WD01 and R3 USB HID
  readers, USB webcam 2D/barcode scan input, device probing, configuration
  and the job setup hardware test panel.
- Gen2 PC-word EPC layout and EPC pointer 2, fast encode pipeline, QC screen
  continuous multi-tag inventory, history with CSV status write-back and
  persistent job audit log.
- Persistent UI preferences (module, navigation rail, history view, data
  profile, option toggles and per-job EPC / User writing switches), device
  configuration, profiles and active job across restarts.
- Google Sheets OAuth reporting, offline user manual and module info dialogs.
