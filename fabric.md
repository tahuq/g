# bapig

I wrote bapig after the third time countdown watch in dates and durations broke a release; it is one TypeScript file.

bapig - countdown watch for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, epoch timestamps can be seconds, milliseconds or microseconds.

## Running it

```sh
npx bapig sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.
- Time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer.

## Sample output

```
bapig [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
bapig [note] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
bapig [note] timestamp #3: leap seconds exist in UTC but most systems ignore them
bapig [repair] timestamp #4: the IANA time zone database changes several times a year
bapig [note] timestamp #5: time zone abbreviations like CST are ambiguous across region
bapig [repair] timestamp #6: adding a month to January 31 has no single right answer
bapig [note] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
bapig [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
bapig [pass] timestamp #9: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bapig only handles countdown watch for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
