# hotev

I wrote hotev after the third time utc watch in TOML files broke a release; it is one Python file.

hotev - utc watch for TOML files, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. Inline tables cannot span multiple lines in TOML 1.0. On top of that, dotted keys and table headers can define the same table in conflicting ways.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hotev sample.toml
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
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed tables are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
hotev [repair] table #1: inline tables cannot span multiple lines in TOML 1.0
hotev [repair] table #2: dotted keys and table headers can define the same table in c
hotev [pass] table #3: local date-times carry no offset and are easy to misread as 
hotev [repair] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
hotev [note] table #5: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

hotev only handles utc watch for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

hotev only handles utc watch for TOML files. Anything else is left to other tools.
