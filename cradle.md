# hubab

I wrote hubab after the third time directive sort in YAML documents broke a release; it is one TypeScript file.

hubab - directive sort for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/tahuq/g/releases) and [wiki](https://github.com/tahuq/g/wiki)

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, the Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Running it

```sh
npx hubab sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:tahuq/g
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed documents are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Anchors and aliases can expand exponentially (the billion laughs pattern). Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. A document can hold several streams separated by ---.

## Sample output

```
hubab [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hubab [repair] document #2: the Norway problem: unquoted NO, off and y become booleans u
hubab [pass] document #3: anchors and aliases can expand exponentially (the billion la
hubab [repair] document #4: tabs are not allowed for indentation, only spaces
hubab [repair] document #5: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hubab [pass] document #6: a document can hold several streams separated by ---
hubab [repair] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hubab [note] document #8: the Norway problem: unquoted NO, off and y become booleans u
hubab [repair] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

hubab only handles directive sort for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
