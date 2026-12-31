# safoh

safoh is a Python utility that inspects email addresses and headers for rua sort issues and returns a precise exit code.

safoh - rua sort for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
python -m safoh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- A valid syntax says nothing about whether the mailbox exists.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted.

## Sample output

```
safoh [note] address #1: plus addressing (user+tag) is supported by many providers bu
safoh [pass] address #2: header lines must be folded under 998 characters
safoh [repair] address #3: internationalized addresses need SMTPUTF8 support end to end
safoh [pass] address #4: a valid syntax says nothing about whether the mailbox exists
safoh [note] address #5: the local part is case-sensitive by spec but almost never in
safoh [pass] address #6: display names with commas must be quoted
safoh [repair] address #7: plus addressing (user+tag) is supported by many providers bu
safoh [repair] address #8: header lines must be folded under 998 characters
safoh [pass] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
