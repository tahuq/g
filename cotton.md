# memuk

memuk is a TypeScript utility that inspects measured quantities for fathom guard issues and returns a precise exit code.

memuk - fathom guard for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx memuk sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, floating-point rounding makes repeated unit conversion drift.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Questions

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
memuk [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
memuk [note] quantity #2: floating-point rounding makes repeated unit conversion drift
memuk [note] quantity #3: the abbreviation m can mean metre or minute depending on con
memuk [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
memuk [repair] quantity #5: dimensionless ratios still need a stated base to compare
memuk [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
memuk [repair] quantity #7: US customary and imperial gallons differ by about 20 percent
memuk [repair] quantity #8: floating-point rounding makes repeated unit conversion drift
memuk [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
