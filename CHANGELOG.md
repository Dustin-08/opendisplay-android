# Changelog

## [Unreleased]
- Verified on real hardware (Galaxy Tab S8 + MacBook Pro M4): mirror,
  touch control, and extended display all work
- Added `CONTRIBUTING.md` (branch naming, Conventional Commits, PR rules)
- Added `.github/PULL_REQUEST_TEMPLATE.md`
- Added `.github/workflows/ci.yml` (Android lint + debug build on every PR)
- No prebuilt release yet; build from source

## [0.1.0] — initial scaffold
- First-draft `MainActivity` implementing the OpenDisplay receiver role:
  TCP listener, Bonjour/NSD advertisement, `hello`/`ping`/`touch`/`kf`
  control messages, H.264 Annex B parsing, MediaCodec decode to
  `SurfaceView`.
