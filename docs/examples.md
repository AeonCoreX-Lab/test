# test Examples

## Single-file (`.xp`) — code and tests together

[`examples/calculator_test.xp`](../examples/calculator_test.xp) is the
beginner form: the code under test and its suite in one file.

```console
$ ./calculator_test
== calculator ==
-- add
ok   - 2 + 3
ok   - -1 + 1
-- clamp
ok   - inside range
ok   - below range
ok   - above range
calculator: 5 passed, 0 failed
ALL TESTS PASSED
```

## Testing a logic layer (`.xh`)

As a program grows into the tri-modular shape, the logic lives in `.xh`
modules and the execution layer (`.xp0`) stays thin. Tests drive the
logic directly — pure pulses in, asserted values out:

```xphage
// tests/test_greet.xp -- greet.xh holds greet_app()/greet_line()
~link "test"
~link "cli"

pulse main() -> int {
    shadow s = test_new("greet logic")
    shadow app = greet_app()
    atom args: Vec<str> = spawn Vec<str> { }
    args.push("--upper")
    args.push("World")
    atom res = cli_parse(app, args)
    test_assert(s, res.ok, "arguments parse")
    test_assert_eq_str(s, greet_line(res), "HELLO, WORLD!", "shouted greeting")
    return test_finish(s)
}
```

(The `cli` package's own suite works exactly this way against its pure
parser.)

## Verifying failure behaviour

Suites are values, so a suite can assert on another suite — including a
deliberately failing one. This package's own tests do that to prove
failures are recorded with their detail and that `test_finish` returns
1. See `tests/test_test.xp`.

## Compiling the example inside this repository

In a consumer project XPM passes the package sources automatically.
Inside this repository, compile explicitly (stdlib first, then the
package, then the example) — `tests/run_tests.sh` shows the file list:

```sh
export XPHAGE_HOME=/path/to/xphage-release-or-source-tree
BIN=$XPHAGE_HOME/bin/xphage        # or build/llvm/xphage in a source tree
LIB=$XPHAGE_HOME/library
$BIN build -o calculator_test \
  $LIB/core/core.xh $LIB/string/string.xh $LIB/io/io.xh $LIB/os/os.xh \
  src/suite.xh src/assert.xh src/lib.xh \
  examples/calculator_test.xp
./calculator_test
```

A runnable tri-modular version lives in [`examples/tri-modular/calculator.xh`](../examples/tri-modular/calculator.xh) with its same-basename `.xp0` execution layer beside it.
