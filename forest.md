# zacoz

zacoz is a Python utility that inspects color values for spectrum scan issues and returns a precise exit code.

zacoz - spectrum scan for color values, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zacoz sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N colors |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

Background. SRGB values are gamma-encoded, so averaging them darkens the result. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- HSL lightness is not perceptually uniform; OKLCH is closer.
- WCAG contrast uses relative luminance, not perceived lightness.
- Alpha may be written as 0-1 or as a percentage.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
zacoz [pass] color #1: sRGB values are gamma-encoded, so averaging them darkens the
zacoz [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
zacoz [repair] color #3: HSL lightness is not perceptually uniform; OKLCH is closer
zacoz [repair] color #4: WCAG contrast uses relative luminance, not perceived lightne
zacoz [repair] color #5: alpha may be written as 0-1 or as a percentage
zacoz [pass] color #6: named CSS colors differ slightly from X11 names with the sam
zacoz [repair] color #7: sRGB values are gamma-encoded, so averaging them darkens the
zacoz [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
zacoz [repair] color #9: HSL lightness is not perceptually uniform; OKLCH is closer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

zacoz only handles spectrum scan for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
