# qaded

qaded is a Python utility that inspects TLS certificates for crl count issues and returns a precise exit code.

qaded - crl count for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qaded sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## Motivation

Background. The subject CN is ignored by modern clients when a SAN extension is present. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
qaded [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
qaded [note] certificate #2: intermediate certificates must be sent by the server; client
qaded [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
qaded [note] certificate #4: public certificate lifetimes are capped and keep getting sho
qaded [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
qaded [note] certificate #6: wildcards cover exactly one label, not sub-subdomains
qaded [note] certificate #7: the subject CN is ignored by modern clients when a SAN exten
qaded [note] certificate #8: intermediate certificates must be sent by the server; client
qaded [repair] certificate #9: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
