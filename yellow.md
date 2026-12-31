# jozux

jozux is a Python utility that inspects URLs for ftp audit issues and returns a precise exit code.

jozux - ftp audit for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jozux sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: default ports (80, 443) are usually dropped in canonical form. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
jozux [note] URL #1: default ports (80, 443) are usually dropped in canonical for
jozux [repair] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jozux [note] URL #3: query parameter order is not significant to most servers but
jozux [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
jozux [note] URL #5: internationalized domain names are compared in punycode form
jozux [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
jozux [repair] URL #7: default ports (80, 443) are usually dropped in canonical for
jozux [repair] URL #8: the WHATWG URL standard and RFC 3986 parse some inputs diffe
jozux [note] URL #9: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
