# kupit

I wrote kupit after the third time rootfs fix in Dockerfiles broke a release; it is one Python file.

kupit - rootfs fix for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m kupit sample.docker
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
- A .dockerignore file controls what reaches the build context.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
kupit [note] instruction #1: build arguments declared before FROM are only visible to FRO
kupit [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
kupit [pass] instruction #3: ADD auto-extracts local tar archives while COPY does not
kupit [note] instruction #4: a .dockerignore file controls what reaches the build context
kupit [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
kupit [pass] instruction #6: each RUN line creates a layer, so cleanup in a later line do
kupit [repair] instruction #7: build arguments declared before FROM are only visible to FRO
kupit [note] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
kupit [pass] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

kupit only handles rootfs fix for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
