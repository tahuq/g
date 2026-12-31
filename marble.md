# bekes

bekes is a Python utility that inspects Dockerfiles for volume sort issues and returns a precise exit code.

bekes - volume sort for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Running it

```sh
python -m bekes sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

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

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
bekes [note] instruction #1: build arguments declared before FROM are only visible to FRO
bekes [repair] instruction #2: each RUN line creates a layer, so cleanup in a later line do
bekes [note] instruction #3: a .dockerignore file controls what reaches the build context
bekes [repair] instruction #4: the latest tag is mutable and breaks reproducible builds
bekes [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
bekes [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
bekes [repair] instruction #7: build arguments declared before FROM are only visible to FRO
bekes [note] instruction #8: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

bekes only handles volume sort for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
