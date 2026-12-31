# hukes

I wrote hukes after the third time exponent audit in TOML files broke a release; it is one Python file.

hukes - exponent audit for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m hukes sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
hukes [pass] table #1: inline tables cannot span multiple lines in TOML 1.0
hukes [repair] table #2: a table cannot be defined twice, even with the same keys
hukes [repair] table #3: integers are 64-bit, so larger values must be strings
hukes [repair] table #4: local date-times carry no offset and are easy to misread as 
hukes [pass] table #5: arrays of tables ([[x]]) and plain arrays look similar but b
hukes [note] table #6: dotted keys and table headers can define the same table in c
hukes [note] table #7: inline tables cannot span multiple lines in TOML 1.0
hukes [pass] table #8: a table cannot be defined twice, even with the same keys
hukes [pass] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

hukes only handles exponent audit for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
