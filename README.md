<p align="center">
  <img src="docs/images/icon.png" alt="OpenDisplay Android Receiver icon" width="128">
</p>

<h1 align="center">OpenDisplay Android Receiver</h1>

A free, wireless alternative to Sidecar — turns an Android tablet into an
extra Mac display (mirror → touch control → extended display), using the
[OpenDisplay](https://github.com/peetzweg/opendisplay) wire protocol so the
Mac-side app needs **zero modification**.

**Status:** Working on real hardware (MacBook Pro M4 + Galaxy Tab S8 Ultra
[SM-X900], same Wi-Fi network): mirror, touch control, and extended display
all work. See [`docs/ROADMAP.md`](docs/ROADMAP.md) for remaining polish items.

**Distribution:** No prebuilt APK or release yet — build from source and
install on your own device (see [Building](#building)). Tested only on the
hardware above.

> This is an independent client and is not affiliated with
> [peetzweg/opendisplay](https://github.com/peetzweg/opendisplay).

## Screenshots

Galaxy Tab S8 Ultra (SM-X900) connected to a MacBook Pro over Wi-Fi, Extend mode.

| 1. Tablet detected by the Mac app | 2. Recognized as an extra display in macOS |
| --- | --- |
| ![Device detected](docs/images/01-device-detected.jpeg) | ![Display settings](docs/images/02-display-settings.jpeg) |

**3. Running on the real tablet**

![Tablet showing the extended Mac display](docs/images/03-tablet-extended.jpeg)

The Mac-side app in these screenshots is the unmodified
[peetzweg/opendisplay](https://github.com/peetzweg/opendisplay).

## Why this exists

Sidecar does exactly this, but only for iPads. This is the same idea for an
Android tablet: it reuses the Mac-side app from
[peetzweg/opendisplay](https://github.com/peetzweg/opendisplay) unchanged
(virtual display creation, screen capture, H.264 encoding, TCP streaming —
all already solved there) and adds a new client that speaks the same wire
protocol from the Android side.

## Requirements

- Android Studio (recent stable)
- An Android tablet (developed on Galaxy Tab S8 Ultra)
- A Mac running the OpenDisplay Mac app (build separately from
  [peetzweg/opendisplay](https://github.com/peetzweg/opendisplay))
- Both devices on the same Wi-Fi network

## Building

1. Open this folder in Android Studio.
2. Let it sync Gradle (generates the wrapper if missing).
3. Run on a physical device — `SurfaceView` + `MediaCodec` behave
   inconsistently on emulators, so test on the real tablet.
4. Watch `adb logcat` filtered to tag `OpenDisplayReceiver` for connection
   and decoder status.

## Repo layout

```
app/                     Android app module (single activity for now)
docs/
  ARCHITECTURE.md        System diagram, why plain TCP over WebRTC
  PROTOCOL_NOTES.md      What's implemented vs. stubbed, implementation log
  ROADMAP.md             Staged checklist: mirror → touch → extended display
CHANGELOG.md
```

## Where to start reading the code

Everything lives in `MainActivity.kt` for now (deliberately — see
`docs/ARCHITECTURE.md` for the planned package split once it grows).
Roughly top-to-bottom: NSD advertisement → TCP accept loop → framing →
control-message handling → video decode → touch capture.

## Contributing

Issues and PRs are welcome. Branch naming, commit message format
(Conventional Commits), and PR rules are in
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## License

MIT (see `LICENSE`) for the code in this repo. This is an independent
implementation of a published wire protocol, not a fork of the (GPL-3.0)
Mac/iOS OpenDisplay apps.