# qafuk

I wrote qafuk after the third time harmony score in color values broke a release; it is one Python file.

qafuk - harmony score for color values, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qafuk sample.color
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: named CSS colors differ slightly from X11 names with the same spelling. Also, alpha may be written as 0-1 or as a percentage.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- WCAG contrast uses relative luminance, not perceived lightness.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. WCAG contrast uses relative luminance, not perceived lightness. Hex colors come in 3, 4, 6 and 8 digit forms. HSL lightness is not perceptually uniform; OKLCH is closer.

## Sample output

```
qafuk [note] color #1: named CSS colors differ slightly from X11 names with the sam
qafuk [pass] color #2: alpha may be written as 0-1 or as a percentage
qafuk [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
qafuk [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
qafuk [pass] color #5: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qafuk only handles harmony score for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
