# SOFTM_MOBILE_APP v1.51.0+69

Signed Android packages for SOFTM 1.51.0 (build 69), one per processor
type. Install the one matching the device: arm64-v8a for modern phones,
armeabi-v7a for older 32-bit devices, x86_64 for emulators.

- `SOFTM-1.51.0+69-arm64-v8a.apk` - SHA-256 `ce744725c1dca779e4337630890921058764827df02112bc48dd0cbf9399d9d9`
- `SOFTM-1.51.0+69-armeabi-v7a.apk` - SHA-256 `645ec9e89fd2a0aa9aa59348c431689ba569c2c30960188d3ceb2ed6dda93346`
- `SOFTM-1.51.0+69-x86_64.apk` - SHA-256 `3e4514508a8261487d9d9c7f08075c9d807edfe3a69943874d2894c6b8e56580`

- Source commit: `0f93d9d`

SOFTM 1.51.0 (build 69): Jewellery Shop selection-first inputs - near-zero
manual typing for the whole module. JwlStepperField (48 dp -/+ taps,
accelerating long-press repeat, tap-the-value precise-entry dialog),
JwlPickerField (searchable sheet with a "New ..." row), JwlQuickChips (48 dp
preset chips) and jwlAskText (fixes a dialog controller-dispose race).
JwlCategoryGrid pre-lists all 13 jewellery types (incl. new Set) as 48 dp
icon tiles replacing the Category dropdown; the item-detail edit option is a
prominent filled "Edit item" pill with the copy helpers grouped below.
Converted: item form, inward line sheet, bill form/detail, inward/outward
forms and shop settings. Tests 51 -> 62, module analyze 0 errors/0 warnings.
