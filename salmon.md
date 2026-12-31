# kogom

I wrote kogom after the third time maildir stats in email addresses and headers broke a release; it is one Python file.

kogom - maildir stats for email addresses and headers, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
python -m kogom sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Internationalized addresses need SMTPUTF8 support end to end. On top of that, display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Header lines must be folded under 998 characters.
- Plus addressing (user+tag) is supported by many providers but not all.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. Header lines must be folded under 998 characters. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
kogom [note] address #1: internationalized addresses need SMTPUTF8 support end to end
kogom [repair] address #2: display names with commas must be quoted
kogom [pass] address #3: the local part is case-sensitive by spec but almost never in
kogom [repair] address #4: header lines must be folded under 998 characters
kogom [pass] address #5: plus addressing (user+tag) is supported by many providers bu
kogom [pass] address #6: a valid syntax says nothing about whether the mailbox exists
kogom [repair] address #7: internationalized addresses need SMTPUTF8 support end to end
kogom [pass] address #8: display names with commas must be quoted
kogom [repair] address #9: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
