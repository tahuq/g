# dajoh

I wrote dajoh after the third time image map in Dockerfiles broke a release; it is one Python file.

dajoh - image map for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: ADD auto-extracts local tar archives while COPY does not, while a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m dajoh sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
dajoh [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
dajoh [repair] instruction #2: a .dockerignore file controls what reaches the build context
dajoh [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
dajoh [pass] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
dajoh [note] instruction #5: build arguments declared before FROM are only visible to FRO
dajoh [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
dajoh [repair] instruction #7: ADD auto-extracts local tar archives while COPY does not
dajoh [pass] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
