# zijeh

I wrote zijeh after the third time reencode guard in URLs broke a release; it is one Python file.

zijeh - reencode guard for URLs, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, internationalized domain names are compared in punycode form.

## Running it

```sh
python -m zijeh sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
zijeh [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
zijeh [note] URL #2: internationalized domain names are compared in punycode form
zijeh [pass] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zijeh [note] URL #4: query parameter order is not significant to most servers but
zijeh [note] URL #5: default ports (80, 443) are usually dropped in canonical for
zijeh [repair] URL #6: percent-encoding is case-insensitive in hex digits but many 
zijeh [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
zijeh [repair] URL #8: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

zijeh only handles reencode guard for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
