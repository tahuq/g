# sozan

sozan is a Python utility that inspects TLS certificates for mtls map issues and returns a precise exit code.

sozan - mtls map for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, wildcards cover exactly one label, not sub-subdomains.

## Running it

```sh
python -m sozan sample.tls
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
- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
sozan [note] certificate #1: intermediate certificates must be sent by the server; client
sozan [repair] certificate #2: wildcards cover exactly one label, not sub-subdomains
sozan [repair] certificate #3: clock skew on a client makes a fresh certificate look not-ye
sozan [note] certificate #4: the subject CN is ignored by modern clients when a SAN exten
sozan [pass] certificate #5: PEM bundles can hold certificates in any order, but servers 
sozan [pass] certificate #6: public certificate lifetimes are capped and keep getting sho
sozan [pass] certificate #7: intermediate certificates must be sent by the server; client
sozan [pass] certificate #8: wildcards cover exactly one label, not sub-subdomains
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sozan only handles mtls map for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
