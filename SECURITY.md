# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.3.x | ✅ |
| 0.2.x (upstream) | upstream tracker |

## Reporting

Private advisory. Include version, chain, pattern, and whether the issue is in generation, verification or export.

In scope: key derivation correctness, RNG source, verification bypass, export encryption, checkpoint handling, key leakage to logs.

## Targets

Ack 48 h · assessment 5 days · high-severity fix 10 days (key-correctness bugs are always high).

## What counts as critical

Any input that produces a match whose private key does not control the address, or any path where a private key reaches a log file or an unencrypted export without the user asking.

## Build provenance

* Tag linked in release notes; Release build on a clean VM (Windows 11 23H2, MSVC 2022).
* Dependencies pinned in `vcpkg.json`, versions in `docs/dependencies.md`.
* `SHA256SUMS.txt` per release, SHA-256 sums in each release note.
