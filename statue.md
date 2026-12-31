# howiv

I wrote howiv after the third time seccomp sort in Dockerfiles broke a release; it is one Python file.

howiv - seccomp sort for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m howiv sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
howiv [repair] instruction #1: build arguments declared before FROM are only visible to FRO
howiv [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
howiv [pass] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
howiv [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
howiv [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
howiv [repair] instruction #6: a .dockerignore file controls what reaches the build context
howiv [note] instruction #7: build arguments declared before FROM are only visible to FRO
howiv [pass] instruction #8: the latest tag is mutable and breaks reproducible builds
howiv [note] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
