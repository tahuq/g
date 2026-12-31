# xihop

I wrote xihop after the third time refresh trace in DNS records broke a release; it is one TypeScript file.

xihop - refresh trace for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
npx xihop sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types.

## Sample output

```
xihop [note] record #1: SPF allows at most 10 DNS lookups during evaluation
xihop [note] record #2: TTLs are cached by resolvers, so lowering one takes effect o
xihop [pass] record #3: a CNAME cannot coexist with other records at the same name
xihop [repair] record #4: trailing dots make a name absolute; without one it may be co
xihop [repair] record #5: TXT records longer than 255 bytes are split into several str
xihop [repair] record #6: wildcard records do not match names that exist with other ty
xihop [repair] record #7: SPF allows at most 10 DNS lookups during evaluation
xihop [pass] record #8: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
