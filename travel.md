# xuhed

I wrote xuhed after the third time rootfs lint in Dockerfiles broke a release; it is one Python file.

xuhed - rootfs lint for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while build arguments declared before FROM are only visible to FROM lines.

## Running it

```sh
python -m xuhed sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
xuhed [pass] instruction #1: a .dockerignore file controls what reaches the build context
xuhed [note] instruction #2: build arguments declared before FROM are only visible to FRO
xuhed [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
xuhed [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
xuhed [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
xuhed [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
xuhed [pass] instruction #7: a .dockerignore file controls what reaches the build context
xuhed [note] instruction #8: build arguments declared before FROM are only visible to FRO
xuhed [pass] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
