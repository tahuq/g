# qiwaw

I wrote qiwaw after the third time privileged watch in Dockerfiles broke a release; it is one Python file.

qiwaw - privileged watch for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m qiwaw sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
qiwaw [repair] instruction #1: the latest tag is mutable and breaks reproducible builds
qiwaw [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
qiwaw [pass] instruction #3: build arguments declared before FROM are only visible to FRO
qiwaw [note] instruction #4: a .dockerignore file controls what reaches the build context
qiwaw [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
qiwaw [repair] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
qiwaw [repair] instruction #7: the latest tag is mutable and breaks reproducible builds
qiwaw [pass] instruction #8: each RUN line creates a layer, so cleanup in a later line do
qiwaw [repair] instruction #9: build arguments declared before FROM are only visible to FRO
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
