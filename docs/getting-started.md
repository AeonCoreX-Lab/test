# Getting Started with test

`test` gives XPhage programs assertions and suites with value-checked
failure messages and CI-friendly exit codes. A test program is an
ordinary program — no discovery, no runner, no attributes.

## Add the dependency

```toml
# xpm.toml
[dependencies]
test = "0.1.0"
```

```xphage
~link "test"
```

Requires XPhage 0.1.0 or later.

## Write a suite

```xphage
~link "test"

pulse main() -> int {
    shadow s = test_new("my library")
    test_case(s, "parsing")
    test_assert_eq_int(s, parse_count("a,b,c"), 3, "three items")
    test_assert_eq_str(s, greet("Nahid"), "Hello, Nahid!", "greeting")
    test_case(s, "errors")
    test_assert_false(s, is_valid(""), "empty input rejected")
    return test_finish(s)
}
```

- `test_new(name)` starts a suite and prints its header.
- `test_case(suite, name)` groups checks; failures are reported as
  `case: label (expected …, got …)`.
- `test_finish(suite)` prints the summary and returns the exit code:
  `0` when everything passed, `1` otherwise. Return it from `main`, or
  call `test_exit(suite)` to exit directly.
- An empty suite **fails**: zero checks usually means the tests never
  ran, and that must not look green in CI.

## Assertions return their result

Every assertion returns `bool`, so dependent checks can be skipped
cleanly instead of cascading:

```xphage
if test_assert(s, file_exists(path), "fixture present") {
    test_assert_contains(s, read(path), "expected text", "fixture content")
}
```

## Several suites, one program

Suites are values, not global state. Run as many as you like and combine
the codes:

```xphage
shadow a = test_new("parser")
shadow b = test_new("renderer")
// ... assertions ...
atom code_a = test_finish(a)
atom code_b = test_finish(b)
if code_a != 0 || code_b != 0 { return 1 }
return 0
```

This package's own test suite uses that to verify failure recording: a
second, deliberately failing suite whose expected failures are asserted
on by the first.

## Where tests fit in the modular architecture

Logic belongs in `.xh` modules — pure pulses over values — and that is
exactly what assertions drive. Keep the execution layer (`.xp0`) thin:
parse, call logic, print, exit. If a decision matters, it lives in logic
where a suite can reach it. Small programs can start single-file (`.xp`)
with code and tests together, as in `examples/calculator_test.xp`, and
split later without changing how anything is tested.

## Running in CI

Build the test program and run it; the exit code is the gate. With XPM
as a path or registry dependency that is just `xpm run` in the test
project. This repository's `tests/run_tests.sh` shows the direct
compiler invocation used when no consumer project exists yet.
