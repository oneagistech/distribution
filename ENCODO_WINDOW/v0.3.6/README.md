# ENCODO_WINDOW v0.3.6 (Windows Installer)

ENCODO RFID Encode Platform for Windows x64 - installer package.

- Version: **0.3.6**
- Source commit: `4b50934c7fccf740227da6e23748ef13d5b0f777`
- Built: 2026-12-26T12:47:44Z
- Installer: [ENCODO_WINDOW-Setup-v0.3.6-windows-x64.exe](https://github.com/oneagistech/distribution/releases/download/ENCODO_WINDOW-v0.3.6/ENCODO_WINDOW-Setup-v0.3.6-windows-x64.exe)
- SHA-256: `da0e411811d5a9cae9b1323a7ac93903e5ff4f2327dc27978b0dc22838c6d7b7`
- Size: 13373521 bytes (~12.8 MB)

## Install

1. Download and run `ENCODO_WINDOW-Setup-v0.3.6-windows-x64.exe`.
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

## What is new in 0.3.6

- **User management & secure authentication:** local operator accounts with
  Administrator / Operator / Viewer roles, PBKDF2-HMAC-SHA256 password hashing
  (60,000 iterations) with legacy SHA-256 auto-upgrade, account lockout after 5
  failed attempts (5-minute lock), password policy (minimum 8 characters,
  letter + number/symbol, no username/common passwords), a User Management
  dialog (add / edit / disable / enable / delete, reset password, unlock) and
  a security audit trail for sign-ins, user changes, password changes and
  protected actions. Device settings shows the signed-in role and offers
  Change password / Manage users.
- **Dashboard:** real-time activity overview with stat cards (total encodes,
  verified, failed, pending, active users), recent encode activity, security
  events and pending deliveries. Available from the left navigation rail.
- **Protected log clearing:** encode history, pending delivery queue, job
  audit log and "Clear all logs" require dual confirmation plus administrator
  re-authentication. Every clear is recorded in the security audit trail.
- **Menu & branding:** real app logo replaces the placeholder icon; bigger,
  colorful menu icons with active/selected gradient state; "User manual" and
  "User management" entries added to the menu rail.
- **Logic fixes carried over:** legacy multiple-choice option id
  `static-to-user` migrates to `595841485641435000`; pipeline timing wraps
  extra-bank writes and `_syncEpcPcWord` with a 120 ms failed-write settle
  delay before retry.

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
- Google Sheets OAuth reporting, offline user manual and module info dialogs.
