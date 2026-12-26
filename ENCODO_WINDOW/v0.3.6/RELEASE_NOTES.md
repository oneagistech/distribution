ENCODO_WINDOW v0.3.6 - Windows x64 installer

User management & secure authentication
- Local operator accounts with roles: Administrator, Operator, Viewer.
- PBKDF2-HMAC-SHA256 password hashing (60,000 iterations); legacy SHA-256
  accounts auto-upgrade on sign-in.
- Account lockout after 5 failed sign-in attempts (5-minute lock).
- Password policy: minimum 8 characters, letter + number/symbol, no
  username/common passwords.
- User Management dialog: add / edit / disable / enable / delete users, reset
  passwords, unlock accounts, with admin re-authentication and default
  credential warning.
- Security audit trail records sign-ins, user changes, password changes and
  protected actions.
- Device settings shows the signed-in role and offers Change password /
  Manage users.

Dashboard
- New Dashboard module: real-time activity overview with stat cards (total
  encodes, verified, failed, pending, active users), recent encode activity,
  security events and pending deliveries.
- Available from the left navigation rail.

Protected log clearing
- Encode history, pending delivery queue, job audit log and "Clear all logs"
  now require dual confirmation plus administrator re-authentication.
- Every clear is recorded in the security audit trail.

Menu & branding
- Real app logo (colorful RFID/barcode/QR hexagon) replaces the placeholder
  icon.
- Bigger, colorful menu icons with active/selected gradient state.
- "User manual" and "User management" entries added to the menu rail.

Logic fixes carried over
- Legacy multiple-choice option id `static-to-user` migrates to
  `595841485641435000`.
- Pipeline timing wraps extra-bank writes and EPC PC-word sync, with a
  120 ms failed-write settle delay before retry.

Also included since v0.3.5
- 0.3.5: Encode page redesign with docked resizable event log, always-visible
  EPC/User writing switches, and job setup "Test everything" panel.
- 0.3.4: no-source MSL 2D to EPC + User job with a fixed default or variable
  per-run User value, word-aligned payloads.
- 0.3.3: deterministic multi-tag target selection with EPC pinning and the
  verify-on-write option; multiple tags in the field are never an error.
- 0.3.2: unified event card, sortable event log and app bar reorganization.

Tests and build
- All package test suites pass: core config 46/46, feature_ui 55/55,
  workflow_encode 69/69, app 89/89 (including the protected clear-logs tests).
- Built with Flutter release mode and Inno Setup.

Package: ENCODO_WINDOW-Setup-v0.3.6-windows-x64.exe (13373521 bytes)
SHA-256: da0e411811d5a9cae9b1323a7ac93903e5ff4f2327dc27978b0dc22838c6d7b7
Run the installer; no administrator rights required.
