# sitec

sitec is a Python utility that inspects URLs for sortkeys trace issues and returns a precise exit code.

sitec - sortkeys trace for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: query parameter order is not significant to most servers but breaks naive caching, while default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m sitec sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
sitec [pass] URL #1: query parameter order is not significant to most servers but
sitec [note] URL #2: default ports (80, 443) are usually dropped in canonical for
sitec [note] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
sitec [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
sitec [pass] URL #5: internationalized domain names are compared in punycode form
sitec [pass] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
sitec [repair] URL #7: query parameter order is not significant to most servers but
sitec [note] URL #8: default ports (80, 443) are usually dropped in canonical for
sitec [pass] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

sitec only handles sortkeys trace for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
