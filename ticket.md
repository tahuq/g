# sihah

sihah is a TypeScript utility that inspects measured quantities for yocto trace issues and returns a precise exit code.

sihah - yocto trace for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
npx sihah sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
sihah [note] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
sihah [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
sihah [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
sihah [note] quantity #4: dimensionless ratios still need a stated base to compare
sihah [pass] quantity #5: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sihah only handles yocto trace for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
