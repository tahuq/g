# wefux

wefux is a Python utility that inspects TLS certificates for psk stats issues and returns a precise exit code.

wefux - psk stats for TLS certificates, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: PEM bundles can hold certificates in any order, but servers expect leaf first, while the subject CN is ignored by modern clients when a SAN extension is present.

## Running it

```sh
python -m wefux sample.tls
```

From code:

```python
from main import run

code = run(["--write", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Wildcards cover exactly one label, not sub-subdomains.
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
| `--limit N` | inspect at most N certificates |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TLS certificates

PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid. Wildcards cover exactly one label, not sub-subdomains. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them.

## Sample output

```
wefux [repair] certificate #1: PEM bundles can hold certificates in any order, but servers 
wefux [note] certificate #2: the subject CN is ignored by modern clients when a SAN exten
wefux [note] certificate #3: clock skew on a client makes a fresh certificate look not-ye
wefux [note] certificate #4: wildcards cover exactly one label, not sub-subdomains
wefux [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
wefux [pass] certificate #6: intermediate certificates must be sent by the server; client
wefux [pass] certificate #7: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wefux only handles psk stats for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
