# ENCODO_WINDOW v0.3.9 (Windows Installer)

ENCODO RFID Encode Platform for Windows x64 - installer package.

- Version: **0.3.9**
- Source commit: `8c98c5ae5d7b5eaffe00283bb1073328ac476897`
- Built: 2026-12-26T17:31:36Z
- Installer: [ENCODO_WINDOW-Setup-v0.3.9-windows-x64.exe](https://github.com/oneagistech/distribution/releases/download/ENCODO_WINDOW-v0.3.9/ENCODO_WINDOW-Setup-v0.3.9-windows-x64.exe)
- SHA-256: `6e106462c82cb64de613f70755974de1b862df332e4f8f3fd18cdae03a6aa41b`
- Size: 13453834 bytes (~12.8 MB)

## Install

1. Download and run `ENCODO_WINDOW-Setup-v0.3.9-windows-x64.exe`.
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

## What is new in 0.3.9

- **Role-scoped live reader/scanner panels:** Device Settings shows separate
  **Connected readers (N)** (RFID readers only) and **Connected scanners (N)**
  (scanners only) panels, each with its own **Show all** toggle and
  **Re-scan** button. Connection rows and supported-reader cards use explicit
  **Select / Selected** buttons, and detected connection details appear
  directly in the supported-reader list.
- **Realtime auto-detection and auto-configuration:** auto-detect runs on
  dialog open and polls silently every 4 seconds; an app-level hardware
  watcher checks serial/HID signatures every 4 seconds and auto-applies
  detected changes. A stale hardware reader resets to Auto when detection
  finds no reader (explicit Mock is preserved).
- **Present-COM filtering:** serial enumeration lists only currently present
  COM ports by filtering stale Windows registry entries through
  `HKLM\HARDWARE\DEVICEMAP\SERIALCOMM` (CIM fallback).
- **MORX WD01 USB HID/keyboard-mode handling:** a MORX WD01 (Wingsafe
  WRD-130U OEM, USB VID 0E6A / PID 0317) attached in HID/keyboard mode is
  shown as a non-selectable **Setup needed** entry with instructions to switch
  it to USB CDC virtual COM mode, then Re-scan. Selecting MORX WD01 clamps
  transmit power and Auto power ceiling to its 18 dBm hardware limit.

## Also included since v0.3.6 (v0.3.8)

- Runtime reader recovery on failed connect / AUTO-mock (explicit Mock never
  overridden), validated deduplicated connection list, and auto-detect that
  releases the reader port before probing and reconnects it afterwards.
- Unified Reader Connection node with no hard-coded COM ports, all supported
  readers listed with transport/protocol/configuration/power range, and live
  probing for UR1A (A5 5A), Chainway, MORX (BB/7E), R3 USB HID, scanner USB IDs
  and UR1A POE.
- New Chainway UR1A serial engine (A5 5A, default 115200 baud) and MORX WD01
  MagicRF BB ... 7E serial protocol implementation with acknowledgement
  validation and -2..18 dBm power clamp.
- Shared EncodoAppBar across all modules, clickable status chips, anchored
  notification bell popup, compact Tag Event card and docked resizable Event
  Log.
- Manual / Auto transmit power mode: Auto proposes bounded steps up to the
  ceiling after failed writes; every power change still requires operator
  approval and is never silent.
- Encode speed and audit accuracy fixes (EPC PC word sync before pre-read,
  shorter retry defaults, post-write EPC in history/audit), plus serialized
  auth/security-audit writes and protected clear-logs coverage.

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
- Encode page with unified Tag Event card, docked resizable Event Log,
  always-visible per-job EPC / User writing switches and job setup "Test
  everything" hardware panel.
- Chainway UR1A serial (USB/POE), Chainway USB HID, MORX WD01 and R3 USB HID
  readers, USB webcam 2D/barcode scan input, device probing, configuration
  and the job setup hardware test panel.
- Gen2 PC-word EPC layout and EPC pointer 2, fast encode pipeline, QC screen
  continuous multi-tag inventory, history with CSV status write-back and
  persistent job audit log.
- Persistent UI preferences (module, navigation rail, history view, data
  profile, option toggles and per-job EPC / User writing switches), device
  configuration, profiles and active job across restarts.
- Multi-user secure authentication (Administrator / Operator / Viewer,
  PBKDF2-HMAC-SHA256, lockout, password policy, security audit trail),
  Dashboard module and protected log clearing.
- Google Sheets OAuth reporting, offline user manual and module info dialogs.
