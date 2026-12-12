# test API Reference

All pulses are prefixed `test_`. A `TestSuite` is an explicit value
passed to every call; assertions take it as `mut_ref`, readers by value.

## Type

### `TestSuite`

| Field | Type | Meaning |
|---|---|---|
| `name` | `str` | suite name, printed in header and summary |
| `current` | `str` | current case name (`""` before the first `test_case`) |
| `passed` | `int` | passing checks so far |
| `failed` | `int` | failing checks so far |
| `failures` | `Vec<str>` | every failure message, in order |

## Suites (`src/suite.xh`)

### `test_new(name) -> TestSuite`

Start a suite; prints `== name ==` immediately so a hanging or crashing
test still shows which suite was running.

### `test_case(suite, name)`

Begin a named case; prints `-- name`. Subsequent failures are reported
under this name.

### `test_pass(suite, label) -> bool` / `test_fail(suite, label) -> bool`

Record a manual outcome.

### `test_passed_count(suite) -> int` / `test_failed_count(suite) -> int`

Running counts.

### `test_all_passed(suite) -> bool`

True when at least one check ran and none failed. An empty suite is not
a pass.

### `test_summary(suite) -> str`

`"name: P passed, F failed"`, plus a `failures:` list when there are
any. No trailing newline.

### `test_finish(suite) -> int`

Print the summary and `ALL TESTS PASSED` / `TESTS FAILED`; return the
exit code a test program should use (0 pass, 1 fail — including empty).

### `test_exit(suite)`

Print the summary and exit the process with `test_finish`'s code.

### `test_version() -> str`

The package version (`"0.1.0"`), matching `VERSION` and `xpm.toml`.

## Assertions (`src/assert.xh`)

Each records the outcome, prints `ok   - label` or
`FAIL - case: label (detail)`, and returns the boolean result.

| Pulse | Checks |
|---|---|
| `test_assert(suite, cond, label)` | `cond` is true |
| `test_assert_false(suite, cond, label)` | `cond` is false |
| `test_assert_eq_int(suite, actual, expected, label)` | int equality |
| `test_assert_ne_int(suite, actual, unexpected, label)` | int inequality |
| `test_assert_eq_str(suite, actual, expected, label)` | string equality |
| `test_assert_ne_str(suite, actual, unexpected, label)` | string inequality |
| `test_assert_eq_bool(suite, actual, expected, label)` | bool equality |
| `test_assert_near(suite, actual, expected, epsilon, label)` | `|actual − expected| ≤ epsilon` |
| `test_assert_contains(suite, haystack, needle, label)` | substring present |
| `test_assert_not_contains(suite, haystack, needle, label)` | substring absent |
| `test_assert_starts_with(suite, s, prefix, label)` | prefix |
| `test_assert_ends_with(suite, s, suffix, label)` | suffix |
| `test_assert_between(suite, actual, lo, hi, label)` | `lo ≤ actual ≤ hi` |

Failure details always show expected and actual values. There is no
generic `test_assert_eq<T>` by design: without a `Display` bound the
message could not show the values.

## New in 0.1.1

- `test_assert_gt_int` — see the source comments in `src/lib.xh` for the exact signature and semantics. Requires XPhage 0.1.1.
