# ralic

I wrote ralic after the third time ttlzero guard in DNS records broke a release; it is one TypeScript file.

ralic - ttlzero guard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx ralic sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, a CNAME cannot coexist with other records at the same name.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types.

## Sample output

```
ralic [note] record #1: SPF allows at most 10 DNS lookups during evaluation
ralic [pass] record #2: a CNAME cannot coexist with other records at the same name
ralic [note] record #3: TXT records longer than 255 bytes are split into several str
ralic [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
ralic [pass] record #5: trailing dots make a name absolute; without one it may be co
ralic [pass] record #6: wildcard records do not match names that exist with other ty
ralic [note] record #7: SPF allows at most 10 DNS lookups during evaluation
ralic [repair] record #8: a CNAME cannot coexist with other records at the same name
ralic [note] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
