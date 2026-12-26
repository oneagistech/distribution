ENCODO_WINDOW v0.3.9 - Windows x64 installer

Live reader/scanner panels and realtime auto-detection
- Device Settings now has separate Connected readers (N) and Connected
  scanners (N) panels: the reader panel lists RFID readers only and the
  scanner panel lists scanner devices only; each panel has its own Show all
  toggle and Re-scan button.
- Connection rows and supported-reader cards use explicit Select / Selected
  buttons; selecting a role-scoped row applies that reader or scanner
  independently. Supported-reader cards show detected connection details
  directly (endpoint, device name, connected via) with a Connected pill.
- Auto-detect runs when the dialog opens and polls silently every 4 seconds;
  a changed detection signature refreshes the form while unchanged hardware
  never overwrites manual edits or selection.
- App-level hardware watcher checks active serial/HID signatures every 4
  seconds and auto-applies detected connection changes. A stale hardware
  reader resets to Auto with an empty RFID port when detection finds no
  reader (explicit Mock is preserved).
- Serial enumeration lists only currently present COM ports by filtering
  stale Windows registry entries through HKLM\HARDWARE\DEVICEMAP\SERIALCOMM
  (CIM fallback), so an unplugged reader is no longer reported or kept as a
  stale selection. SERIALCOMM is queried unfiltered so real serial ports are
  never hidden.

MORX WD01 reader fixes
- Detect a MORX WD01 (Wingsafe WRD-130U OEM, USB VID 0E6A / PID 0317)
  attached in USB HID/keyboard mode and list it in the connected-readers
  panel and supported-reader card with a clear Setup needed warning: switch
  the reader to USB CDC virtual COM mode with the vendor tool, then Re-scan.
  HID/keyboard-mode entries are informational only and are never selectable
  or auto-assigned as the active reader.
- Selecting the MORX WD01 engine clamps transmit power and Auto power ceiling
  to its 18 dBm hardware limit, so Apply Settings no longer fails validation.
- Windows USB vendor mapping and RFID name keywords recognise Wingsafe /
  VID 0E6A for serial and HID detection.

Also included since v0.3.6 (v0.3.8)
Runtime reader reliability
- Auto-detect releases the active reader port before probing and reconnects
  it afterwards, so Detect now / startup detection while the reader is open
  no longer reports "no reader" or silently drops AUTO to Mock.
- Runtime recovery: when a run cannot connect with the configured engine or
  AUTO resolved to mock, ENCODO re-probes once, rebinds the verified detected
  reader and retries the run; explicit Mock is never overridden.
- Auto-detect emits one validated entry per detected reader/scanner, dropping
  unvalidated/stale ports; Device Settings and Diagnostics show only
  validated connections.

Unified reader connection and Chainway UR1A serial engine
- Unified Reader Connection node in Device Settings: pick a reader/transport
  chip (Auto, Chainway UR1A Serial/USB/POE, Chainway USB/UART, R3 USB HID,
  MORX WD01, mock) or a detected connection; no hard-coded COM ports.
- Detected connections show port/endpoint, device name, Connected via (USB
  VID/PID vendor, Bluetooth serial, network), role, protocol and verified
  state. Device Settings lists all supported readers with transport, protocol,
  required configuration and power range.
- New ChainwayUr1aSerialEngine for UR1A over serial / USB-CDC (A5 5A, default
  115200 baud): stop-before-command, version probe, 1..30 dBm power, 0x83
  inventory parsing, EPC-filtered read/write, target EPC pinning, bounded
  retries and live diagnostics.
- MORX WD01 uses the documented MagicRF M100/QM100 BB ... 7E serial protocol
  (2-byte big-endian length, sum checksum): info 0x03, single/multi inventory
  0x22/0x27, stop 0x28, read 0x39, write 0x49, set power 0xB6, get power 0xB7
  and error frame 0xFF; acknowledgements are validated, read/write retry
  briefly on no-tag/CRC failures, power is clamped to -2..18 dBm, and the
  reader probes/falls back between 9600 and 115200 baud on connect.

Encode page UI redesign, power mode and accuracy
- Shared EncodoAppBar used by every module screen; Encode actions collapse
  into an actions menu below 900 px; old duplicate bottom action bar and Tag
  Event action row are removed.
- Clickable status chips (Scan, Power, Antenna, Tags, Source, Scanner, RFID)
  and an anchored notification bell popup; compact Tag Event card; docked
  resizable Event Log.
- Manual / Auto transmit power mode: Manual keeps power fixed; Auto proposes
  bounded steps up to a configurable ceiling after a failed write. Every
  power change still requires operator approval (Apply N dBm) and is never
  silent.
- Encode speed and audit accuracy fixes: EPC PC word sync before pre-read
  (no 96-bit pre-read retry storm), shorter UR1A/R3 request timeouts and
  retries, device-level pre-write inventory timing precedence, history/audit
  rows recording the post-write EPC, readable delivery status in Event
  Details, and power proposal card reflow on narrow screens.
- Auth persistence reliability: serialized auth.json and security_audit.jsonl
  writes, graceful shutdown flush, and protected clear-logs tests.

Tests and build
- All package test suites pass: encodo_app 116/116, encodo_feature_ui 64/64,
  encodo_device_rfid 111/111, encodo_workflow_encode 70/70,
  encodo_core_config 46/46, encodo_core_model 37/37, encodo_core_template
  7/7, encodo_data_local 37/37, encodo_platform_serial 2/2,
  encodo_scan_input 6/6, encodo_source_connector 21/21,
  encodo_status_reporter 59/59.
- Built with Flutter release mode and Inno Setup.

Package: ENCODO_WINDOW-Setup-v0.3.9-windows-x64.exe (13453834 bytes)
SHA-256: 6e106462c82cb64de613f70755974de1b862df332e4f8f3fd18cdae03a6aa41b
Run the installer; no administrator rights required.
