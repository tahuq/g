# cuhaf

cuhaf is a Python utility that inspects TLS certificates for cbc fix issues and returns a precise exit code.

cuhaf - cbc fix for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: the subject CN is ignored by modern clients when a SAN extension is present, while PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m cuhaf sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `-` | read from stdin |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
cuhaf [repair] certificate #1: the subject CN is ignored by modern clients when a SAN exten
cuhaf [repair] certificate #2: PEM bundles can hold certificates in any order, but servers 
cuhaf [pass] certificate #3: wildcards cover exactly one label, not sub-subdomains
cuhaf [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
cuhaf [note] certificate #5: public certificate lifetimes are capped and keep getting sho
cuhaf [pass] certificate #6: intermediate certificates must be sent by the server; client
cuhaf [note] certificate #7: the subject CN is ignored by modern clients when a SAN exten
cuhaf [repair] certificate #8: PEM bundles can hold certificates in any order, but servers 
cuhaf [repair] certificate #9: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
