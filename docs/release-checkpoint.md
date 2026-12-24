# Release checkpoint — 2026-12-24

Token Harness `0.1.36` advances the reviewed RTK update target to 1.4.0 (#408, #412, #413, #417) and admits exactly Codex 0.179.0 for native prompt routing (#416). RTK 1.4.0 has a Linux x64 binary witness only; Codex 0.179.0 is source/configuration-reviewed with apply/rollback and synthetic receipt fixtures, not a live callback. No new savings claim is made.

The release candidate must pass native Windows, macOS and Linux CI plus desktop package checks. After review and merge, create `release/v0.1.36` from the exact merged `main` commit; the bridge creates the immutable tag and dispatches exact-tag publication with its runtime, packaging, attestation and npm gates. See [0.1.36 release notes](releases/0.1.36.md).

## Previous checkpoint — 2026-10-31

Token Harness `0.1.35` refreshes update notifications after verified provider changes and reports the running installation's version, source and path (#403). It also includes the desktop acceptance matrix (#404) and repeated paired-routing protocol (#405). Both protocols keep their live evidence gates open: #379 needs installed-package validation across platforms, and #360 needs repeated Codex/Claude measurements and reviewed receipts. No new savings claim is made.

The release candidate must pass native Windows, macOS and Linux CI plus desktop package checks. After review and merge, create `release/v0.1.35` from the exact merged `main` commit; the bridge creates the immutable tag and dispatches exact-tag publication with its runtime, packaging, attestation and npm gates. See [0.1.35 release notes](releases/0.1.35.md).

## Previous checkpoint — 2026-10-24

Token Harness `0.1.34` ships the versioned read-only observe snapshot (#386):
`token-harness observe --json` returns the schema-1 CLI envelope with the separate
observe-v1 data contract — native quota windows, detected agents and stored metrics
in one invocation that performs no evidence imports, appends, cursor, receipt or
attribution-salt writes. `metrics --read-only` shares the same non-importing read
path; the observe tests pass on Windows, macOS and Linux CI, while WSL remains a
separate CLI environment. The build also
includes the GitHub Pages landing with author contact links (#393, #395, #396).
No new savings claim is made; the observe contract labels stored metrics as
delayed, all-project evidence that is not the current project's usage.

#386 passed the full CI matrix, 2,590 local tests with nine expected
platform-conditional skips, typecheck, lint, formatting, bundle smoke, the
observe-v1 end-to-end read and the updated CLI goldens. After candidate CI
passes, the release bridge creates immutable tag `v0.1.34` from the reviewed main
commit and dispatches the exact-tag publication workflow. Its existing tests,
live-runtime, packaging, provenance and npm/latest gates still apply. See
[0.1.34 release notes](releases/0.1.34.md).

## Previous checkpoint — 2026-10-21

Token Harness `0.1.33` brings the Home/Methods/Details redesign, broader bounded
routing guidance and the interface-first desktop workflows into one release.
The app displays the release version, remembers its project and exposes reviewed
planning, scheduling, handoff and four-arm configuration workflows. New releases
remain drafts until the complete desktop/CLI asset inventory passes verification,
and use the versioned repository notes automatically. Signing remains deferred.

The candidate must pass fresh native CI and desktop package checks before merging.
After merge, the release bridge creates immutable tag `v0.1.33` from the reviewed
main commit and dispatches the exact-tag publication workflow. Its existing tests,
live-runtime, packaging, provenance and npm/latest gates still apply. See
[0.1.33 release notes](releases/0.1.33.md). Native installed lifecycle and measured
savings retain separate evidence gates; issue #379 is not closed by this release.

## Previous checkpoint — 2026-10-18

Token Harness `0.1.32` makes RTK updates latest-forward (#387). The direct GitHub release planner
reads RTK's newest stable `vX.Y.Z` release instead of a hard-coded target, never offers less than
the reviewed RTK 1.0.1, and falls back to it when GitHub cannot be read. The digest, post-install
version and rollback checks are unchanged. #387 passed native Windows, macOS and Linux CI and all
four desktop package targets. The release bridge creates the immutable tag and dispatches the
exact-tag publication workflow after candidate CI passes. No new savings claim is made.

## Previous checkpoint — 2026-10-10

Token Harness `0.1.31` includes the native desktop distribution (#380), deterministic
checks and managed factorial benchmarks (#378), retained guided configuration history
(#381), manual paired captures (#382), and guarded prepared-benchmark recovery (#383).
The three guided follow-ups are merged into main. Version preparation uses its own
reviewable PR, then the release bridge creates the immutable tag and dispatches the
existing exact-tag publication workflow after candidate CI passes.

The latest feature candidate passed all native CI and desktop package targets. Local
validation passed 2,525 tests with nine expected skips. The release candidate repeats
version/packaging, native CI and publication gates; artifact installation and npm/latest
checks follow publication. See [0.1.31 release notes](releases/0.1.31.md) for the scope.
Published Windows execution, repeated quality-gated savings, broader desktop lifecycle
and promotion remain separate gates.

## Previous checkpoint — 2026-10-04

Token Harness `0.1.30` includes the reviewed app-evidence and paired-comparison repair from #371,
merged as `560492ae45b865d3b62dbc91e29909bc8e59da02`. It retains the 0.1.29 native model ladder and
the earlier published 0.1.28 Linux callback/lifecycle evidence, with their original scope.

## Changes in this release

- Coding-app rows show independently aggregated, explicitly attributed output instead of reusing
  overall optimizer totals. Shared history remains unattributed.
- Observed routing callbacks and current quota balances have separate provenance and never imply
  demonstrated savings.
- Benchmark rows preserve both five-hour and weekly comparisons, negative deltas and actual quality
  gates. Unknown or failed gates cannot support positive allowance claims through another pair.
- Read-only comparison guidance explains the existing baseline/optimized capture workflow and the
  distinction between output-history periods, current-project comparisons and live observations.

## Release gates

PR #371 and merged-main CI passed on Windows, macOS and Linux. Local review validation passed 2,418
tests with nine expected skips, typecheck, lint, formatting, build and bundle smoke. Release preparation
passed five version/packaging tests, formatting, lint, build, bundle smoke, staging, temporary package
installation and exact tag validation. Release-candidate cross-platform CI must pass before creating
`release/v0.1.30`. The bridge creates immutable tag `v0.1.30` and dispatches the exact-tag workflow,
which gates publication on tests, real-runtime smoke, packaging, provenance, npm Trusted Publishing
and npm-latest verification.

Earlier native observations do not establish this release's live behavior or actual child-model
selection. Windows published-artifact verification, paired marginal-value evidence and broad
promotion remain separate gates. No new subscription, token or API savings claim is made.

Release notes and verification scope are in [docs/releases/0.1.30.md](releases/0.1.30.md).
