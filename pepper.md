# vihuq

I wrote vihuq after the third time rfc2822 map in dates and durations broke a release; it is one TypeScript file.

vihuq - rfc2822 map for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx vihuq sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The IANA time zone database changes several times a year.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
vihuq [repair] timestamp #1: adding a month to January 31 has no single right answer
vihuq [repair] timestamp #2: time zone abbreviations like CST are ambiguous across region
vihuq [pass] timestamp #3: the IANA time zone database changes several times a year
vihuq [note] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
vihuq [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
vihuq [note] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
vihuq [repair] timestamp #7: adding a month to January 31 has no single right answer
vihuq [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
vihuq [note] timestamp #9: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

vihuq only handles rfc2822 map for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
