# xifol

xifol is a Python utility that inspects color values for hdr fix issues and returns a precise exit code.

xifol - hdr fix for color values, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

The short version: hex colors come in 3, 4, 6 and 8 digit forms. Also, WCAG contrast uses relative luminance, not perceived lightness.

## Running it

```sh
python -m xifol sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N colors |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
xifol [pass] color #1: hex colors come in 3, 4, 6 and 8 digit forms
xifol [pass] color #2: WCAG contrast uses relative luminance, not perceived lightne
xifol [note] color #3: alpha may be written as 0-1 or as a percentage
xifol [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
xifol [repair] color #5: sRGB values are gamma-encoded, so averaging them darkens the
xifol [pass] color #6: named CSS colors differ slightly from X11 names with the sam
xifol [repair] color #7: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xifol only handles hdr fix for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
