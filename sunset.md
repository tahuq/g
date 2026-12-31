# docum

docum is a Python utility that inspects TOML files for underflow summary issues and returns a precise exit code.

docum - underflow summary for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
python -m docum sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Inline tables cannot span multiple lines in TOML 1.0.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N tables |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys.

## Sample output

```
docum [repair] table #1: local date-times carry no offset and are easy to misread as 
docum [repair] table #2: dotted keys and table headers can define the same table in c
docum [pass] table #3: inline tables cannot span multiple lines in TOML 1.0
docum [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
docum [note] table #5: integers are 64-bit, so larger values must be strings
docum [repair] table #6: a table cannot be defined twice, even with the same keys
docum [repair] table #7: local date-times carry no offset and are easy to misread as 
docum [repair] table #8: dotted keys and table headers can define the same table in c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
