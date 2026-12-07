# Roadmap

## Stage 0 — Mac-side sanity check (no Android involved)
- [x] Build the [OpenDisplay](https://github.com/peetzweg/opendisplay) Mac
      app and confirm it runs standalone

## Stage 1 — Mirror only
- [x] Android: TCP listener + Bonjour advertisement
- [x] Android: `hello` / `ping` control messages
- [x] Android: H.264 parsing + MediaCodec decode + render to `SurfaceView`
- [x] Tested on real hardware: Tab S8 shows up in the Mac app's device list
- [x] Tested on real hardware: video decodes and displays

## Stage 2 — Remote control
- [x] Android: `touch` messages (began/moved/ended/cancelled)
- [x] Tested on real hardware: touching the tablet moves the cursor /
      clicks on the Mac
- [ ] Add `scroll` (two-finger gesture → `dx`/`dy` in video pixels)
- [ ] Persist `deviceId` in `SharedPreferences` instead of regenerating it
      every launch

## Stage 3 — True extended display
- [x] Mac app creates a `CGVirtualDisplay`
- [ ] Set the virtual display resolution to the Tab S8's native resolution
      (from `hello.pixelsWide/High`) rather than a default
- [x] Windows can be dragged onto the "tablet" display like any other
      monitor in macOS display arrangement settings

## Later / nice-to-have (not blocking anything above)
- [ ] Clock sync (`pong` handling) for latency stats
- [ ] UDP cursor side channel for smoother cursor motion
- [ ] `pencil` support if an S Pen–capable device is ever used
- [ ] Reconnect/error-handling polish
- [ ] App icon, basic settings screen (e.g. manual IP entry as a Bonjour
      fallback)
