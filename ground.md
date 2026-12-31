# weqaz

weqaz is a Python utility that inspects email addresses and headers for listid count issues and returns a precise exit code.

weqaz - listid count for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m weqaz sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: display names with commas must be quoted, while the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Header lines must be folded under 998 characters.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
weqaz [note] address #1: display names with commas must be quoted
weqaz [note] address #2: the local part is case-sensitive by spec but almost never in
weqaz [pass] address #3: header lines must be folded under 998 characters
weqaz [repair] address #4: a valid syntax says nothing about whether the mailbox exists
weqaz [repair] address #5: plus addressing (user+tag) is supported by many providers bu
weqaz [note] address #6: internationalized addresses need SMTPUTF8 support end to end
weqaz [repair] address #7: display names with commas must be quoted
weqaz [repair] address #8: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

weqaz only handles listid count for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
