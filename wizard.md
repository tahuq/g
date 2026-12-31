# giqup

I wrote giqup after the third time readonly lint in Dockerfiles broke a release; it is one Python file.

giqup - readonly lint for Dockerfiles, in Python


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m giqup sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/tahuq/g
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
giqup [repair] instruction #1: ADD auto-extracts local tar archives while COPY does not
giqup [note] instruction #2: a .dockerignore file controls what reaches the build context
giqup [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
giqup [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
giqup [pass] instruction #5: the latest tag is mutable and breaks reproducible builds
giqup [pass] instruction #6: build arguments declared before FROM are only visible to FRO
giqup [note] instruction #7: ADD auto-extracts local tar archives while COPY does not
giqup [pass] instruction #8: a .dockerignore file controls what reaches the build context
giqup [pass] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

giqup only handles readonly lint for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
