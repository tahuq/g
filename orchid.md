# bejuw

bejuw is a Python utility that inspects TOML files for strings scan issues and returns a precise exit code.

bejuw - strings scan for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

The short version: local date-times carry no offset and are easy to misread as UTC. Also, inline tables cannot span multiple lines in TOML 1.0.

## Running it

```sh
python -m bejuw sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N tables |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
bejuw [repair] table #1: local date-times carry no offset and are easy to misread as 
bejuw [note] table #2: inline tables cannot span multiple lines in TOML 1.0
bejuw [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
bejuw [pass] table #4: integers are 64-bit, so larger values must be strings
bejuw [note] table #5: a table cannot be defined twice, even with the same keys
bejuw [pass] table #6: dotted keys and table headers can define the same table in c
bejuw [pass] table #7: local date-times carry no offset and are easy to misread as 
bejuw [repair] table #8: inline tables cannot span multiple lines in TOML 1.0
bejuw [note] table #9: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bejuw only handles strings scan for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
