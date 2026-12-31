# ficos

I wrote ficos after the third time http score in URLs broke a release; it is one Python file.

ficos - http score for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: internationalized domain names are compared in punycode form, while percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Running it

```sh
python -m ficos sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed URLs are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
ficos [note] URL #1: internationalized domain names are compared in punycode form
ficos [note] URL #2: percent-encoding is case-insensitive in hex digits but many 
ficos [note] URL #3: query parameter order is not significant to most servers but
ficos [repair] URL #4: the WHATWG URL standard and RFC 3986 parse some inputs diffe
ficos [pass] URL #5: default ports (80, 443) are usually dropped in canonical for
ficos [repair] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
ficos [pass] URL #7: internationalized domain names are compared in punycode form
ficos [note] URL #8: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

ficos only handles http score for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

ficos only handles http score for URLs. Anything else is left to other tools.
