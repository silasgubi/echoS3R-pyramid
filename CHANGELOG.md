# Changelog

Versions follow [Semantic Versioning](https://semver.org/). Versions before 0.6.0 are described in the git history.

## 0.6.2 - 2026-12-19

### Fixed

- Builds on ESPHome 2026.11 and later (tested on 2026.12.1). Two changes in that release broke the build:
  - The `github://` shorthand no longer accepts a subfolder, so `github://m5stack/esphome-yaml/components` failed
    with "Source is not a file system path". The M5 components now use the long `type: git` form, pinned to a
    commit (`refresh: never`) so builds do not change when that repository does.
  - The light API replaced `get_view_internal()` with a color accessor. The `pyramidrgb` light now uses the new
    accessor on 2026.11+ and keeps the old code path on earlier versions.

## 0.6.1 - 2026-10-23

### Fixed

- Builds on ESPHome 2026.10. That release made the embedded sound files `const`, and compiling failed in the
  `play_sound` script with `invalid conversion from 'const esphome::audio::AudioFile*'`. Script parameter types
  cannot be `const`, so the callers now `const_cast` the pointer (`play_file` only reads it). Older ESPHome
  versions still build.

## 0.6.0 - 2026-10-23

Protection release: v0.5.2 had no protection at all. Updating is strongly recommended.

### Added

- Thermal protection in the firmware: the ESP32-S3 chip temperature limits the volume to 0.5 at 70 °C and switches
  the amp off at 80 °C, with hysteresis on the way down. New `Thermal Protection` sensor.
- Base fault watch: every 30 s the base chips are probed on I2C; two failed checks in a row switch the amp off and
  turn on the new `Base Fault` problem sensor.
- Safe mode after 3 short boots in a row (ESPHome default was 10), switching the base amp and LEDs off with direct
  I2C writes, because a software reboot does not reset the base chips.
- Amp lock: while a protection is active, nothing can switch the amp back on.
- Diagnostics: `Chip Temperature`, `Reset Reason` and `Uptime`.
- README: safety warning, protection kit section and suggested Home Assistant alerts.

### Fixed

- Music from Home Assistant / Music Assistant showed "playing" with no sound (`Parent bus is busy`): the mic now
  releases the shared I2S bus while music plays and takes it back when the music ends.
- README: address 0x18 is the ES8311 DAC, not an unknown device.
