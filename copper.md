# watoj

I wrote watoj after the third time mailto stats in URLs broke a release; it is one Python file.

watoj - mailto stats for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m watoj sample.url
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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: the WHATWG URL standard and RFC 3986 parse some inputs differently, while percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- Query parameter order is not significant to most servers but breaks naive caching.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. A path of /a/../b normalizes to /b, which some proxies skip.

## Sample output

```
watoj [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
watoj [pass] URL #2: percent-encoding is case-insensitive in hex digits but many 
watoj [repair] URL #3: query parameter order is not significant to most servers but
watoj [note] URL #4: internationalized domain names are compared in punycode form
watoj [note] URL #5: default ports (80, 443) are usually dropped in canonical for
watoj [note] URL #6: a path of /a/../b normalizes to /b, which some proxies skip
watoj [pass] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

watoj only handles mailto stats for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
