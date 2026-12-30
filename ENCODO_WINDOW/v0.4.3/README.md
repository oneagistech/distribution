# ENCODO_WINDOW v0.4.3 (Windows Installer)

ENCODO RFID Encode Platform for Windows x64 - installer package.

- Version: **0.4.3**
- Source commit: `6b6c1465f7255e38cd6f2e0f874df423aac46750`
- Built: 2026-12-30T08:19:04Z
- Installer: [ENCODO_WINDOW-Setup-v0.4.3-windows-x64.exe](https://github.com/oneagistech/distribution/releases/download/ENCODO_WINDOW-v0.4.3/ENCODO_WINDOW-Setup-v0.4.3-windows-x64.exe)
- SHA-256: `ccb9baca7e1cdbfbb29fbbe5c7bc681d7e593d82f7998f73b7c4f5f2b3da136e`
- Size: 13569258 bytes (~12.9 MB)

## Install

1. Download and run `ENCODO_WINDOW-Setup-v0.4.3-windows-x64.exe`.
2. Follow the wizard. The installer is per-user and needs no administrator
   rights; it installs to `%LOCALAPPDATA%\Programs\ENCODO_WINDOW`.
3. Choose whether to create a desktop shortcut (Start Menu shortcut is always
   created) and optionally launch ENCODO after installation.

Default operator login: `admin` / `admin`.

Verify the download against the `.sha256` asset before running.

## Upgrade and uninstall

- Running a newer installer upgrades the app in place and preserves existing
  runtime data in the `encodo` folder (profiles, device configuration, UI
  preferences, audit log, report templates and local database).
- Apps running v0.4.2 or later can also check for updates from the app bar
  update button, Notifications bell, profile menu **Check for updates**,
  Device Settings **Application updates** card or Diagnostics.
- Uninstall from Windows Settings > Apps > ENCODO or via the installer's
  uninstaller. Uninstall removes the installed files, shortcuts and the
  `encodo` runtime data folder.

## Requirements

- Windows 10 or later, x64.
- Windows x64 security baseline and standard desktop libraries only; no
  separate runtime install required.

## What is new in 0.4.3

- **Universal Back navigation:** every module app bar (Encode, Profiles &
  Jobs, History, Data & Sources, Diagnostics, QC, Reports, Dashboard) shows a
  Back button whenever there is a previous page or module. A per-session
  navigation history stack unwinds rail switches, Dashboard quick actions,
  Dashboard card/row drill-downs and multi-step module hops in reverse order;
  the button is hidden at the root page. Device Settings, User Manual and
  standalone Encode keep their own Back buttons.
- **Reports module:** new Reports destination in the wide rail, compact
  drawer, bottom navigation bar and Dashboard quick actions, with seven live
  report types (Encode Log, Pending Deliveries, Profiles & Jobs, Job Audit,
  Security Audit, Operator Accounts, Activity Summary).
- **Predefined and cloneable report templates:** ten built-in templates cover
  every report type and can be edited or cloned; custom templates support the
  three-step **New template** wizard (Basics -> Columns -> Review), Clone,
  Edit, Delete (custom only) and Reset defaults, persisted atomically in
  `data/report_templates.json`.
- **Live report preview:** search, row limit (50/100/250/500/All), sticky
  header, selectable rows, empty state and responsive layouts down to
  360x640 without overflow.
- **Report exports:** PDF (landscape A4, multi-page, continued headers and
  footers), Excel `.xlsx`, CSV and TXT through the save dialog, defaulting to
  `data/exports` and honoring the current search/limit.
- **Rail density fix:** all 8 rail destinations remain visible without
  scrolling at 125% Windows scaling (1152x720 logical); shorter windows keep
  the rail scrollable.

## Also included since v0.3.9

### v0.4.2 — in-app updates, UI polish and Data & Sources preview panel
- **Application updates:** shared updater checks the distribution manifest
  (`ENCODO_WINDOW/version.json`), compares semver against the running build,
  supports automatic checks at a configurable interval (default 24 h) and
  notification preferences, and shows an app-bar update button/badge plus a
  Notifications bell entry. The update dialog shows installed/latest version,
  installer size, release notes, progress, exact byte-size and SHA-256
  verification, retry/download/install actions, Open release page and a
  full-width preferences card. Manual entries exist in the profile menu,
  Device Settings **Application updates** and Diagnostics.
- **UI polish:** Dashboard toolbar/cards and bounded subtitles, Profiles & Jobs
  full-width cards with running-job **Run** and **Save as new template**,
  consistent rail/app-bar chrome and shared user menu, Diagnostics scanner
  errors routed to the notification bell, History filter consolidation, QC
  dense stats and fixed Match EXACT truncation, tighter settings/manual/dialog
  spacing.
- **Data & Sources preview panel:** rebuilt branded header/status pill,
  responsive metadata tiles, styled file path pill and lookup result card with
  highlight/auto-scroll, structured preview header, row search, column filter,
  sortable sticky headers, density switch, visible-column chooser, hide-empty,
  reset view and synchronized horizontal scrolling with visible scrollbars.

### v0.4.1 — Dashboard, compact listings, full-page settings/manual and shared chrome
- **Dashboard:** All jobs listing (every saved job with job code, customer,
  mode, target bank, source and updated time), eight colour-coded clickable
  stat cards, five collapsible record sections, toolbar search/status/quick
  filters, Cards chooser, Expand/Collapse all and clickable drill-downs to the
  matching module/tab.
- **Global chrome:** shared View options and Filter options menus on every
  module app bar, persisted density, status filter, dashboard card visibility,
  section collapse state and column widths; compact single-line sortable and
  drag-resizable `EncodoListing` for History encode log, pending deliveries and
  job audit.
- **Shared app bar actions:** notification bell and fullscreen button on every
  module app bar; full-page Device Settings and User Manual pages with pinned
  footer and explicit Back; real Sign Out in the profile menu; Encode controls
  card alignment fixes.
- **Configurable cards and branding:** consistent themed card decoration,
  rail brand logo and centred collapse/expand control.

### v0.4.0 — QC full-memory verification and Encode consolidation
- **QC:** full-memory tag rows (PC, EPC data, TID, USER and optional RESERVED)
  with serialized reads and per-tag pinning; **Reset tag** dialog with Default
  clear (96-bit EPC, PC reset, USER cleared) or Custom whole-word hex values
  and read-back verification; compact clickable session stats.
- **Encode:** app-bar actions (direct icons at 760 px and above, compact
  Encode actions menu below), single-line clickable status chips, consolidated
  Tag Event card with inline Verification / Multiple-choice option / Writing /
  manual input / outcome and lookup sections plus live status strip, power
  proposal and calibration cards kept below.

## Features

- Universal Back navigation and session navigation history across modules.
- Reports module: 7 report types, 10 built-in templates, custom template CRUD
  with wizard, live preview and PDF/Excel/CSV/TXT export.
- Application updates with manifest check, SHA-256 verification and installer
  launch from inside the app.
- Dashboard module with clickable cards, job listing, collapsible sections and
  quick actions.
- 16 predefined job templates grouped by EPC/User combination, including
  single-run multi-bank EPC + User writes, multiple-choice option toggles and
  per-target verification.
- Three seeded jobs: MSL V1 (CSV lookup), PARK PLUS V1 (TAB CSV + regex
  extract) and MSL 2D to EPC + User.
- Data-driven job setups: static/dynamic inputs, counter series
  (hex/ASCII/binary/octal/base-36), conditional read/write, CSV lookup and
  custom template maker with wizard.
- Data & Sources page with rich preview panel, filtering, sorting, density,
  column visibility, key lookup highlight and synchronized scrolling.
- History with compact/detailed listings, status write-back and persistent job
  audit log; QC with full-memory inventory and tag reset.
- Chainway UR1A serial (USB/POE), Chainway USB HID, MORX WD01 and R3 USB HID
  readers, USB webcam 2D/barcode scan input, device probing, configuration and
  job setup hardware test panel.
- Gen2 PC-word EPC layout and EPC pointer 2, fast encode pipeline, Manual/Auto
  transmit power with operator approval and bounded retries.
- Persistent UI preferences, device configuration, profiles and active job
  across restarts.
- Multi-user secure authentication (Administrator / Operator / Viewer,
  PBKDF2-HMAC-SHA256, lockout, password policy, security audit trail) and
  protected log clearing.
- Google Sheets OAuth reporting, offline user manual and module info dialogs.
