# weniq

weniq is a Python utility that inspects color values for overlay stats issues and returns a precise exit code.

weniq - overlay stats for color values, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. WCAG contrast uses relative luminance, not perceived lightness. On top of that, sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m weniq sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.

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
| `--limit N` | inspect at most N colors |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
weniq [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
weniq [pass] color #2: sRGB values are gamma-encoded, so averaging them darkens the
weniq [pass] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
weniq [note] color #4: hex colors come in 3, 4, 6 and 8 digit forms
weniq [pass] color #5: named CSS colors differ slightly from X11 names with the sam
weniq [note] color #6: alpha may be written as 0-1 or as a percentage
weniq [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
weniq [note] color #8: sRGB values are gamma-encoded, so averaging them darkens the
weniq [pass] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

weniq only handles overlay stats for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
