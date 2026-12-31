# danog

I wrote danog after the third time tty score in Dockerfiles broke a release; it is one Python file.

danog - tty score for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m danog sample.docker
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
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
danog [repair] instruction #1: build arguments declared before FROM are only visible to FRO
danog [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
danog [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
danog [note] instruction #4: the latest tag is mutable and breaks reproducible builds
danog [repair] instruction #5: a .dockerignore file controls what reaches the build context
danog [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
danog [repair] instruction #7: build arguments declared before FROM are only visible to FRO
danog [pass] instruction #8: each RUN line creates a layer, so cleanup in a later line do
danog [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
