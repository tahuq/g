# xobuj

xobuj is a TypeScript utility that inspects version strings for dashes stats issues and returns a precise exit code.

xobuj - dashes stats for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

It is easy to assume this is solved. It is not: build metadata after + is ignored for precedence, while a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx xobuj sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Pre-release versions sort before the release with the same core version.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically.

## Sample output

```
xobuj [note] version #1: build metadata after + is ignored for precedence
xobuj [pass] version #2: a leading v is common in tags but not part of the semver gra
xobuj [repair] version #3: pre-release versions sort before the release with the same c
xobuj [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
xobuj [repair] version #5: leading zeros in numeric fields are invalid
xobuj [pass] version #6: numeric pre-release identifiers compare numerically, others 
xobuj [repair] version #7: build metadata after + is ignored for precedence
xobuj [note] version #8: a leading v is common in tags but not part of the semver gra
xobuj [pass] version #9: pre-release versions sort before the release with the same c
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xobuj only handles dashes stats for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
