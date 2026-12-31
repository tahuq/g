# xaxap

I wrote xaxap after the third time freeze trace in version strings broke a release; it is one TypeScript file.

xaxap - freeze trace for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, leading zeros in numeric fields are invalid.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xaxap sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Build metadata after + is ignored for precedence.
- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
xaxap [note] version #1: pre-release versions sort before the release with the same c
xaxap [repair] version #2: leading zeros in numeric fields are invalid
xaxap [repair] version #3: build metadata after + is ignored for precedence
xaxap [pass] version #4: numeric pre-release identifiers compare numerically, others 
xaxap [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
xaxap [pass] version #6: a leading v is common in tags but not part of the semver gra
xaxap [pass] version #7: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xaxap only handles freeze trace for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
