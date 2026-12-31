# qiban

I wrote qiban after the third time lightdark map in color values broke a release; it is one Python file.

qiban - lightdark map for color values, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m qiban sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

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
| `--limit N` | inspect at most N colors |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
qiban [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
qiban [repair] color #2: named CSS colors differ slightly from X11 names with the sam
qiban [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
qiban [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
qiban [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
qiban [pass] color #6: alpha may be written as 0-1 or as a percentage
qiban [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
qiban [note] color #8: named CSS colors differ slightly from X11 names with the sam
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

qiban only handles lightdark map for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

qiban only handles lightdark map for color values. Anything else is left to other tools.
