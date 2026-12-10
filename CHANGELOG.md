# Changelog

All notable changes to **Vanitygen++ — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 0.3.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.3.1] — 2026-12-06

### Added
- BIP-38 encrypted export (passphrase never stored).
- Regex validation in the UI with a “matches N of first 1 000” preview.
- `--bench` writes a report the ETA uses; results include the measured rate.

### Fixed
- Verification could pass a truncated key on import for ETH (checksum not recomputed).
- Checkpoint files were written even with `--no-checkpoint`.

### Changed
- Installer signed. CSV export includes the pattern column for audit.

## [Unreleased]

### Added

### Changed

### Fixed

## [0.3.0] — 2026-11-20

### Added
- GUI: pattern builder (prefix/suffix/regex), difficulty and ETA before start.
- Balanced GPU + CPU scheduler, utilisation target, temperature guard.
- Checkpoint every 5 min, `--resume`, crash-safe run folders.
- Re-derive + pattern verification of every match; export refuses unverified keys.
- CSV / Electrum JSON / watch-only exports.
- Pause GPU while a game is fullscreen.
- Single-file exe; OpenCL headers bundled, no SDK install.

### Changed
- Results table replaces raw stdout; log still available for scripting.
- Default CPU workers = max(2, cores/3).

### Fixed
- Base58 leading-character difficulty was overstated for patterns starting with `1`.

## Upstream baseline (inherited)

* 0.2.1 — 2025-03-26 — chain table update.
* 0.2.0 — 2023-11-08 — OpenCL work-group fixes.
