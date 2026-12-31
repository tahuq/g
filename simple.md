# qigem

I wrote qigem after the third time flags guard in DNS records broke a release; it is one TypeScript file.

qigem - flags guard for DNS records, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Running it

```sh
npx qigem sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed records are flagged, not repaired.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types.

## Sample output

```
qigem [pass] record #1: TXT records longer than 255 bytes are split into several str
qigem [note] record #2: a CNAME cannot coexist with other records at the same name
qigem [pass] record #3: trailing dots make a name absolute; without one it may be co
qigem [pass] record #4: TTLs are cached by resolvers, so lowering one takes effect o
qigem [pass] record #5: SPF allows at most 10 DNS lookups during evaluation
qigem [repair] record #6: wildcard records do not match names that exist with other ty
qigem [pass] record #7: TXT records longer than 255 bytes are split into several str
qigem [note] record #8: a CNAME cannot coexist with other records at the same name
qigem [repair] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
