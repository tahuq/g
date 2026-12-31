# wuwel

wuwel is a TypeScript utility that inspects dates and durations for holiday report issues and returns a precise exit code.

wuwel - holiday report for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wuwel sample.time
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
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, the IANA time zone database changes several times a year.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
wuwel [note] timestamp #1: adding a month to January 31 has no single right answer
wuwel [pass] timestamp #2: the IANA time zone database changes several times a year
wuwel [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
wuwel [repair] timestamp #4: leap seconds exist in UTC but most systems ignore them
wuwel [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
wuwel [note] timestamp #6: time zone abbreviations like CST are ambiguous across region
wuwel [repair] timestamp #7: adding a month to January 31 has no single right answer
wuwel [repair] timestamp #8: the IANA time zone database changes several times a year
wuwel [repair] timestamp #9: ISO 8601 allows week dates and ordinal dates as well as cale
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
