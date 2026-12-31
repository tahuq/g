# pokat

I wrote pokat after the third time posterize count in color values broke a release; it is one Python file.

pokat - posterize count for color values, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

The short version: WCAG contrast uses relative luminance, not perceived lightness. Also, alpha may be written as 0-1 or as a percentage.

## Running it

```sh
python -m pokat sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.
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
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
pokat [note] color #1: WCAG contrast uses relative luminance, not perceived lightne
pokat [note] color #2: alpha may be written as 0-1 or as a percentage
pokat [note] color #3: hex colors come in 3, 4, 6 and 8 digit forms
pokat [pass] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
pokat [note] color #5: named CSS colors differ slightly from X11 names with the sam
pokat [note] color #6: sRGB values are gamma-encoded, so averaging them darkens the
pokat [repair] color #7: WCAG contrast uses relative luminance, not perceived lightne
pokat [repair] color #8: alpha may be written as 0-1 or as a percentage
pokat [note] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pokat only handles posterize count for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
