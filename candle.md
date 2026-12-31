# hotiq

I wrote hotiq after the third time upgrade watch in version strings broke a release; it is one TypeScript file.

hotiq - upgrade watch for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. Build metadata after + is ignored for precedence. On top of that, a leading v is common in tags but not part of the semver grammar.

## Running it

```sh
npx hotiq sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Pre-release versions sort before the release with the same core version.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Numeric pre-release identifiers compare numerically, others lexically. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Pre-release versions sort before the release with the same core version.

## Sample output

```
hotiq [pass] version #1: build metadata after + is ignored for precedence
hotiq [note] version #2: a leading v is common in tags but not part of the semver gra
hotiq [note] version #3: numeric pre-release identifiers compare numerically, others 
hotiq [note] version #4: leading zeros in numeric fields are invalid
hotiq [repair] version #5: caret ranges treat 0.x versions differently from 1.x and abo
hotiq [repair] version #6: pre-release versions sort before the release with the same c
hotiq [note] version #7: build metadata after + is ignored for precedence
hotiq [note] version #8: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hotiq only handles upgrade watch for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

hotiq only handles upgrade watch for version strings. Anything else is left to other tools.
