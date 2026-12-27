# desktop/ gotchas

- Most packaging lists in `package.json` are explicit. `build.files` names each JS file. `build.extraResources` names each `pipeline/*.py` and top-level `prototype` file. A new file that is not listed there is missing from the packaged app. `app/*.py` and `app/realism/*.py` ship through globs, but a new `app/` subfolder must be added.
- Encoder (`encoder.js`): `h264Encoder(platform)` returns `libx264` on win32 and `h264_videotoolbox` elsewhere. The LGPL mac ffmpeg has no libx264. Only 1920x1080 (8M) and 1280x720 (4M) are valid sizes; any other size throws.
- The packaged mac app is arm64 only. Release artifacts must stay under 2 GiB.
- Windows build runs in `.github/workflows/build-windows.yml` (NSIS x64, CPU torch installed separately).
- Releases: push tag `v<package.json version>`; `.github/workflows/release.yml` builds, signs and publishes. See README "Releasing".
