# Aelano build of libmpv-darwin-build

Based on upstream tag `v0.7.4` (mpv 0.36.0, FFmpeg 6.0). Differences:

1. Adds `patches/mpv-retain-covering-frame.patch` (mpv-player/mpv#18650).
   An exact forward seek that lands between two sparse video frames no
   longer clips the audio to the next frame.
2. Does not apply `patches/mpv-audiounit-shared-session.patch`, so the iOS
   audio session behaves as in upstream `v0.6.0` (the release that
   `media_kit_libs_ios_video` 1.1.4 ships).

Releases are tagged `v0.7.4-aelano.N` and are produced by the unchanged
upstream CI workflow on tag push.
