# test

Assertions and test suites for the [XPhage](https://github.com/xphage-lang/XPhage)
programming language, by [AeonCoreX-Lab](https://github.com/AeonCoreX-Lab).

A test program is an ordinary XPhage program: build a suite, assert
values, return the suite's exit code. Failures show the expected and
actual values, the summary lists every failure, and CI gates on the exit
code. There is no test discovery magic and no hidden state — XPhage has
no closures, so a suite is an explicit value you pass to assertions, and
several suites can run side by side in one program.

## Install

With [XPM](https://github.com/xphage-lang/XPM), the XPhage package manager:

```toml
# xpm.toml
[dependencies]
test = "0.1.0"
```

```xphage
~link "test"
```

Requires XPhage 0.1.0 or later (`xphage_min` in `xpm.toml`).

## Quick start

```xphage
~link "test"

pulse add(a: int, b: int) -> int {
    return a + b
}

pulse main() -> int {
    shadow s = test_new("calculator")
    test_case(s, "add")
    test_assert_eq_int(s, add(2, 3), 5, "2 + 3")
    test_assert_eq_int(s, add(-1, 1), 0, "-1 + 1")
    return test_finish(s)
}
```

```console
$ ./calculator_test
== calculator ==
-- add
ok   - 2 + 3
ok   - -1 + 1
calculator: 2 passed, 0 failed
ALL TESTS PASSED
$ echo $?
0
```

A failure looks like this — expected and actual, case name attached, and
repeated in the summary:

```console
FAIL - add: 2 + 3 (expected 5, got 6)
calculator: 1 passed, 1 failed
failures:
  - add: 2 + 3 (expected 5, got 6)
TESTS FAILED
```

The full example is in
[`examples/calculator_test.xp`](examples/calculator_test.xp).

## API at a glance

Suites (`src/suite.xh`):

- `test_new(name) -> TestSuite`
- `test_case(suite, name)` — name the current case; failures report under it
- `test_pass(suite, label) -> bool`, `test_fail(suite, label) -> bool`
- `test_passed_count(suite) -> int`, `test_failed_count(suite) -> int`
- `test_all_passed(suite) -> bool` — false for an empty suite, deliberately
- `test_summary(suite) -> str`
- `test_finish(suite) -> int` — print summary, return exit code (0/1)
- `test_exit(suite)` — print summary and exit with that code
- `test_version() -> str`

Assertions (`src/assert.xh`) — each records, prints one line, and
returns its boolean result so a test can skip dependent checks:

- `test_assert(suite, cond, label)`, `test_assert_false(suite, cond, label)`
- `test_assert_eq_int` / `test_assert_ne_int` `(suite, actual, expected, label)`
- `test_assert_eq_str` / `test_assert_ne_str`
- `test_assert_eq_bool`
- `test_assert_near(suite, actual, expected, epsilon, label)` — float tolerance
- `test_assert_contains` / `test_assert_not_contains` `(suite, haystack, needle, label)`
- `test_assert_starts_with` / `test_assert_ends_with`
- `test_assert_between(suite, actual, lo, hi, label)` — inclusive range

Full reference: [`docs/api-reference.md`](docs/api-reference.md).

There is deliberately no generic `test_assert_eq<T>`: without a
`Display` bound the failure message could not show the values. Typed
assertions keep messages honest.

## Architecture: XPhage's modular layers

The package is organised the modular way, and it is designed for
programs organised the same way:

- **Logic layer (`.xh`)** — `src/suite.xh` (suite state, summary, exit
  codes) and `src/assert.xh` (the assertion family), with `src/lib.xh`
  as the package entry XPM links last. No entry point, no globals: a
  `TestSuite` is a value, assertions are pulses over it.
- **Your code under test** belongs in `.xh` logic modules too — pure
  pulses over values are exactly what assertions drive best. The
  execution layer (`.xp0`) stays thin and untested-by-design; if a
  decision matters, it lives in logic where a suite can reach it.
- **Beginner on-ramp (`.xp`)** — code and tests in one file, as in
  [`examples/calculator_test.xp`](examples/calculator_test.xp). Splitting
  into `.xh` + `.xp0` later changes where code lives, not how it is
  tested.

## Testing this package

The package tests itself, including a deliberately failing suite that
verifies failure recording and exit codes:

```sh
export XPHAGE_HOME=/path/to/xphage-release-or-source-tree
export XPHAGE_BIN=$XPHAGE_HOME/bin/xphage   # or build/llvm/xphage in a source tree
tests/run_tests.sh            # transpiler backend
tests/run_tests.sh llvm       # or: xil
xpm check                     # the consumer's view of the package
```

Passing on all three backends — transpiler, LLVM, and XIL.

## Honest limitations (0.1.0)

- No test discovery or runner: a test program is a program; run it
  directly or from your CI script.
- No panic catching: a crashing check aborts the program (the suite and
  case headers print first, so you can see where it died). There is no
  `should_panic` assertion.
- No generic equality, no collection assertions yet — assert on lengths
  and elements, or on a formatted string.
- Output is plain text to stdout; no TAP/JUnit export, no colour, no
  per-test timing or filtering.

## Versioning and releases

This package versions independently of the other AeonCoreX-Lab packages.
`VERSION`, `xpm.toml`, and `test_version()` always agree; a
`v<version>` tag runs the release workflow (preflight → `xpm check` +
tests on all backends → source archive + `SHA256SUMS` → GitHub Release →
changelog bump commit). Publishing to the
[Spore](https://github.com/xphage-lang/Spore) registry is the separate,
maintainer-approved `xpm publish` + registry PR flow. See
[`CHANGELOG.md`](CHANGELOG.md).

## Documentation

- [Getting Started](docs/getting-started.md)
- [API Reference](docs/api-reference.md)
- [Examples](docs/examples.md)

## License

AGPL-3.0 — see [`LICENSE`](LICENSE).

Version 0.1.1 adds `test_assert_gt_int` (see `docs/`), requires XPhage 0.1.1, is signed on Spore (Ed25519), and its CI uses the official `xphage-lang/setup-xphage@v1` action.
