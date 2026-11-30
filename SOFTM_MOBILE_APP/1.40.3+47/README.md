# SOFTM_MOBILE_APP v1.40.3+47

Signed Android package for SOFTM 1.40.3 (build 47).

- Download: https://github.com/oneagistech/distribution/releases/download/SOFTM_MOBILE_APP-v1.40.3%2B47/SOFTM-1.40.3+47.apk
- SHA-256: `587d4af03b5cd25d83cd0d9972a388405ce6fc7291d2fdfcd991e1a4324c2828`
- Source commit: `11951c7`

This build adds the operator's own location to the device detail Location card: the manual location the device publishes (name / longitude / latitude / altitude, firmware 2.4.24 `location.manual`) is shown beside the internet fix and can be written back with `POST /setLocation`. A field left empty is not sent, so the device keeps it, and a refusal shows the device's own message.

