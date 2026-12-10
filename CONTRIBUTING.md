# Contributing

Chain support additions and kernel speed-ups are the most valuable PRs. Correctness beats speed every time.

## Adding a chain

1. Add the row to `src/chains/table.inc` (ticker, address version, WIF version, encoding).
2. Add a known-vector test under `tests/vectors/`.
3. State the expected difficulty prefix in the PR.
4. A chain without a vector test is not merged.

## Code

1. Branch from `main`.
2. `cmake --build build --config Release` plus `ctest`.
3. Kernel changes need before/after `--bench` numbers on named hardware.
4. Verification code changes need a negative test (tampered key must fail).

## Non-negotiables

* A match is shown only after re-derivation and pattern check.
* Keys never appear in the console log unless `--verbose-keys`.
* No new network dependency in the search path.

## Commits

`kernel: …` · `scheduler: …` · `chains: …` · `export: …` · `ui: …` · `build: …`

## Licence

AGPL-3.0.
