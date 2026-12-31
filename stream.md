# cifah

I wrote cifah after the third time stopwatch count in dates and durations broke a release; it is one TypeScript file.

cifah - stopwatch count for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

The short version: leap seconds exist in UTC but most systems ignore them. Also, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx cifah sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |

## What it catches

- Adding a month to January 31 has no single right answer.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
cifah [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
cifah [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
cifah [pass] timestamp #3: adding a month to January 31 has no single right answer
cifah [note] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
cifah [pass] timestamp #5: the IANA time zone database changes several times a year
cifah [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cifah only handles stopwatch count for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
