# jiriw

I wrote jiriw after the third time footer scan in email addresses and headers broke a release; it is one Python file.

jiriw - footer scan for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
python -m jiriw sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
jiriw [pass] address #1: internationalized addresses need SMTPUTF8 support end to end
jiriw [pass] address #2: header lines must be folded under 998 characters
jiriw [pass] address #3: the local part is case-sensitive by spec but almost never in
jiriw [pass] address #4: a valid syntax says nothing about whether the mailbox exists
jiriw [repair] address #5: display names with commas must be quoted
jiriw [pass] address #6: plus addressing (user+tag) is supported by many providers bu
jiriw [pass] address #7: internationalized addresses need SMTPUTF8 support end to end
jiriw [pass] address #8: header lines must be folded under 998 characters
jiriw [note] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
