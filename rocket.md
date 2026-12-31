# nugol

I wrote nugol after the third time fraction trace in TOML files broke a release; it is one Python file.

nugol - fraction trace for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m nugol sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N tables |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: arrays of tables ([[x]]) and plain arrays look similar but behave differently. Also, a table cannot be defined twice, even with the same keys.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Inline tables cannot span multiple lines in TOML 1.0.
- Dotted keys and table headers can define the same table in conflicting ways.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC.

## Sample output

```
nugol [repair] table #1: arrays of tables ([[x]]) and plain arrays look similar but b
nugol [pass] table #2: a table cannot be defined twice, even with the same keys
nugol [pass] table #3: integers are 64-bit, so larger values must be strings
nugol [note] table #4: inline tables cannot span multiple lines in TOML 1.0
nugol [note] table #5: dotted keys and table headers can define the same table in c
nugol [pass] table #6: local date-times carry no offset and are easy to misread as 
nugol [repair] table #7: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
