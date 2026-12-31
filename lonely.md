# raqug

I wrote raqug after the third time voronoi diff in geographic coordinates broke a release; it is one Python file.

raqug - voronoi diff for geographic coordinates, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
python -m raqug sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: distance on a sphere is not Euclidean; haversine is the usual approximation, while polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
raqug [note] point #1: distance on a sphere is not Euclidean; haversine is the usua
raqug [pass] point #2: polygons that cross the antimeridian need special handling
raqug [pass] point #3: ring winding order matters in GeoJSON RFC 7946
raqug [repair] point #4: degrees-minutes-seconds strings use several symbol conventio
raqug [note] point #5: WGS84 and web mercator coordinates look alike but are not in
raqug [repair] point #6: GeoJSON puts longitude before latitude, the reverse of most 
raqug [repair] point #7: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
