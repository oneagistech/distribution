ENCODO_WINDOW v0.4.3 - Windows x64 installer

Universal Back navigation
- Every module app bar (Encode, Profiles & Jobs, History, Data & Sources,
  Diagnostics, QC, Reports, Dashboard) now carries a Back button whenever there
  is a previous page or module; it is hidden at the root page.
- HomeShell keeps a per-session navigation history stack (up to 32 hops) so
  Back unwinds rail switches, Dashboard quick actions, Dashboard card/row
  drill-downs and multi-step module hops in reverse order. Device Settings,
  User Manual and standalone Encode keep their existing Back buttons.
- Tightened rail density so all 8 rail destinations (including Reports and
  Dashboard) stay visible without scrolling at 125% Windows scaling
  (1152x720 logical); shorter windows keep the rail scrollable.

Reports module
- New Reports destination in the wide navigation rail, compact drawer,
  bottom navigation bar and Dashboard quick actions.
- Seven live report types built from local stores: Encode Log, Pending
  Deliveries, Profiles & Jobs, Job Audit, Security Audit, Operator Accounts
  and Activity Summary.
- Ten predefined report templates covering every report type (editable and
  cloneable, protected from deletion); custom templates support the New
  template wizard (Basics -> Columns -> Review), Clone, Edit, Delete and Reset
  defaults, persisted under encodo/data/report_templates.json.
- Live preview with row search, row limit (50/100/250/500/All), sticky header,
  selectable rows and empty state.
- Export the current preview to PDF (landscape A4 multi-page), Excel (.xlsx),
  CSV or TXT through the save dialog (defaults to encodo/data/exports).

Also included since v0.3.9

v0.4.2 - In-app updates, UI polish and Data & Sources preview panel
- Application updates: distribution manifest check, automatic check interval
  and notification preferences, app-bar update button/badge, Notifications
  bell entry, profile menu Check for updates, Device Settings/Diagnostics
  entries and update dialog with release notes, progress, exact byte-size and
  SHA-256 verification, retry and Install update/Open release page actions.
- UI polish: Dashboard toolbar/cards, Profiles & Jobs cards with running-job
  Run and Save as new template, consistent rail/app-bar/chrome, Diagnostics
  scanner errors routed to the notification bell, History filter
  consolidation, QC stat layout and tighter settings/manual/dialog spacing.
- Data & Sources rebuilt header and preview panel: profile/reload, metadata
  tiles, key lookup highlight, row search, column filter, sortable sticky
  headers, density switch, visible-column chooser, hide-empty, reset view and
  synchronized horizontal scrolling with visible scrollbars.

v0.4.1 - Dashboard, compact listings, full-page settings/manual and shared chrome
- Dashboard with all jobs listing, eight clickable stat cards, five
  collapsible sections, quick actions, search/status filters, card chooser and
  click-through drill-downs to matching modules/tabs.
- Global View options and Filter options menus on every module app bar,
  persisted density/status filter/dashboard card and section state.
- Compact single-line sortable/resizable listings for History encode log,
  pending deliveries and job audit.
- Shared notification bell and fullscreen button on every module app bar;
  full-page Device Settings and User Manual with Back.
- Encode controls alignment fixes; real Sign Out in the profile menu.

v0.4.0 - QC full-memory verification + Encode consolidation
- QC full-memory tag rows (PC, EPC data, TID, USER and optional RESERVED),
  serialized memory read queue and tag Reset dialog (default clear or custom
  whole-word EPC/USER values) with read-back verification.
- Encode app-bar actions (direct icons on wide windows, compact actions menu
  below 760 px), single-line clickable status chips, consolidated Tag Event
  card with inline verification/lookup/options/results, and live status strip.

Tests and build
- All package test suites pass: encodo_app 131/131, encodo_feature_ui 123/123,
  encodo_device_rfid 111/111, encodo_workflow_encode 70/70,
  encodo_status_reporter 59/59, encodo_core_config 46/46, encodo_core_model
  37/37, encodo_data_local 37/37, encodo_source_connector 21/21,
  encodo_core_template 7/7, encodo_scan_input 6/6, encodo_platform_serial 2/2.
- Live-verified on Mock against the rebuilt v0.4.3 Windows release (Mock RFID
  engine + Mock / none scanner; no real reader hardware required).
- Built with Flutter release mode and Inno Setup 6.

Package: ENCODO_WINDOW-Setup-v0.4.3-windows-x64.exe (13614388 bytes)
SHA-256: 04fbf2c739ab6e08af62d78a0e09c2929056e055b296b11186cfda16066e13d1
Run the installer; no administrator rights required.
