# jokos

I wrote jokos after the third time localtime score in TOML files broke a release; it is one Python file.

jokos - localtime score for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jokos sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, a table cannot be defined twice, even with the same keys.

## What it catches

- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings.

## Sample output

```
jokos [pass] table #1: dotted keys and table headers can define the same table in c
jokos [pass] table #2: a table cannot be defined twice, even with the same keys
jokos [note] table #3: arrays of tables ([[x]]) and plain arrays look similar but b
jokos [pass] table #4: inline tables cannot span multiple lines in TOML 1.0
jokos [note] table #5: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jokos only handles localtime score for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
