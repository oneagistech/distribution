# SOFTM_MOBILE_APP v1.40.4+48

Signed Android package for SOFTM 1.40.4 (build 48).

- Download: https://github.com/oneagistech/distribution/releases/download/SOFTM_MOBILE_APP-v1.40.4%2B48/SOFTM-1.40.4+48.apk
- SHA-256: `fb612f4f222eba8338e8346002faceaf961aa96c8a9789d32d704cb8cc66cac3`
- Source commit: `a01c2b1`

Rule alerts are off by default with two independent switches: when a device rule fires on the hardware (the burner publishes `event/rule`), Settings > Notifications > RULE ALERTS offers **Rule fired - notification** and **Rule fired - sound**, each opt-in on its own. The app now also routes the burner-dialect `event/<kind>` MQTT plane into the Activity feed, so rule-fire events are visible and alertable.
