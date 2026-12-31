# bigel

bigel is a TypeScript utility that inspects dates and durations for daylight diff issues and returns a precise exit code.

bigel - daylight diff for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. The IANA time zone database changes several times a year. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx bigel sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer.

## Sample output

```
bigel [repair] timestamp #1: the IANA time zone database changes several times a year
bigel [pass] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
bigel [repair] timestamp #3: leap seconds exist in UTC but most systems ignore them
bigel [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bigel only handles daylight diff for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest timestamp that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
