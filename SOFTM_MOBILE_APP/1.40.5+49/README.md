# SOFTM_MOBILE_APP v1.40.5+49

Signed Android package for SOFTM 1.40.5 (build 49).

- Download: https://github.com/oneagistech/distribution/releases/download/SOFTM_MOBILE_APP-v1.40.5%2B49/SOFTM-1.40.5+49.apk
- SHA-256: `7f476597a689c37d0ae906aea6a9c8603fbb871d0dc894da03634a5189daea0d`
- Source commit: `a624589`

All notification and tone options now live in ONE shared panel used by both
Settings and Config Manager > App settings: master switch, beep, sound,
vibration, alert-tone picker, six event switches, the rule-alert triple
(notification / sound / vibration) and test buttons. Rule alerts are off by
default and the Android notification is always posted silent — the app tone
and vibration only fire when their own rule switch is on. A flapping rule
coalesces to at most one alert per 30 s per device while every fire is still
recorded in the Activity feed.
