# gadag

gadag is a TypeScript utility that inspects dates and durations for calendar summary issues and returns a precise exit code.

gadag - calendar summary for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
npx gadag sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. ISO 8601 allows week dates and ordinal dates as well as calendar dates. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year.

## Sample output

```
gadag [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
gadag [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
gadag [repair] timestamp #3: adding a month to January 31 has no single right answer
gadag [repair] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
gadag [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
gadag [repair] timestamp #6: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

gadag only handles calendar summary for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
