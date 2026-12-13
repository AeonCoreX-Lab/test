# Changelog

All notable changes to `test` are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/). This
package versions independently of the other AeonCoreX-Lab packages;
`VERSION`, `xpm.toml`, and the version pulse in `src/lib.xh` always
agree, and the release workflow refuses a tag that does not match all
three.

Entries go under `[Unreleased]` as the work happens. At release time
`scripts/cut-release.sh` moves them under the version heading and
generates the GitHub release body from them; an empty `[Unreleased]`
fails the release preflight rather than publishing nothing.

## [Unreleased]

## [0.1.2] - 2026-12-13

### Fixed

- Suite output now uses `beam` (the canonical newline output); the stdlib `println` duplicate was removed in XPhage v0.2.0.

### Added

- New helpers in 0.1.1: `test_assert_gt_int` and companions (see API docs),
  verified with the current XPhage 0.1.1 compiler.
- CI and release workflows now use the official
  `xphage-lang/setup-xphage@v1` GitHub Action.
- This release is published to Spore with an Ed25519 signature
  (signed publish); consumers verify it before download.


## [0.1.0] - 2026-12-11

### Added

- First release of `test`, assertions and test suites for XPhage by
  AeonCoreX-Lab, matching the first stable compiler release (0.1.0).
- Explicit `TestSuite` values (no globals, no closures): `test_new`,
  `test_case`, `test_pass`/`test_fail`, `test_passed_count`,
  `test_failed_count`, `test_all_passed`, `test_summary`,
  `test_finish` (exit code), and `test_exit`.
- Typed assertions with expected/actual failure detail:
  `test_assert`, `test_assert_false`, `test_assert_eq_int`,
  `test_assert_ne_int`, `test_assert_eq_str`, `test_assert_ne_str`,
  `test_assert_eq_bool`, `test_assert_near` (float tolerance),
  `test_assert_contains`, `test_assert_not_contains`,
  `test_assert_starts_with`, `test_assert_ends_with`,
  `test_assert_between`. Every assertion returns its boolean result.
- An empty suite does not count as passing.
- Logic split across `.xh` modules (`suite.xh`, `assert.xh`, `lib.xh`);
  single-file example in `examples/calculator_test.xp`.
- Self-hosting value-checked test suite, including a deliberately
  failing suite that verifies failure recording; passing on the
  transpiler, LLVM, and XIL backends; `xpm check` clean; consumer
  smoke test via XPM path dependency.
- Documentation per the ecosystem specification §7: rich README plus
  `docs/` pages (Getting Started, API Reference, Examples) declared in
  the `[docs]` section of `xpm.toml` for the Spore package page.
- Independent CI and release workflows: latest official XPhage + XPM
  releases (checksum-verified), `xpm check` + tests, tag/VERSION
  preflight, source archive + `SHA256SUMS`, GitHub Release, changelog
  bump bot commit.

### Known gaps

- No test discovery/runner, no panic catching (a crashing test aborts
  the program), no generic equality assertion, no timing or filtering.
  See the README's honest-limitations section.
