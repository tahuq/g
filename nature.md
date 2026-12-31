# ruwak

ruwak is a Python utility that inspects TOML files for spec report issues and returns a precise exit code.

ruwak - spec report for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: a table cannot be defined twice, even with the same keys, while local date-times carry no offset and are easy to misread as UTC.

## Running it

```sh
python -m ruwak sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Dotted keys and table headers can define the same table in conflicting ways. Integers are 64-bit, so larger values must be strings.

## Sample output

```
ruwak [pass] table #1: a table cannot be defined twice, even with the same keys
ruwak [note] table #2: local date-times carry no offset and are easy to misread as 
ruwak [repair] table #3: inline tables cannot span multiple lines in TOML 1.0
ruwak [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
ruwak [pass] table #5: dotted keys and table headers can define the same table in c
ruwak [pass] table #6: integers are 64-bit, so larger values must be strings
ruwak [pass] table #7: a table cannot be defined twice, even with the same keys
ruwak [pass] table #8: local date-times carry no offset and are easy to misread as 
ruwak [repair] table #9: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ruwak only handles spec report for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
