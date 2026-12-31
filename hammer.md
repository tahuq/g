# muqob

I wrote muqob after the third time ecdsa map in TLS certificates broke a release; it is one Python file.

muqob - ecdsa map for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. PEM bundles can hold certificates in any order, but servers expect leaf first. On top of that, intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m muqob sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
muqob [note] certificate #1: PEM bundles can hold certificates in any order, but servers 
muqob [note] certificate #2: intermediate certificates must be sent by the server; client
muqob [pass] certificate #3: clock skew on a client makes a fresh certificate look not-ye
muqob [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
muqob [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
muqob [pass] certificate #6: wildcards cover exactly one label, not sub-subdomains
muqob [pass] certificate #7: PEM bundles can hold certificates in any order, but servers 
muqob [repair] certificate #8: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

muqob only handles ecdsa map for TLS certificates. Anything else is left to other tools.
