# xosov

xosov is a TypeScript utility that inspects version strings for build fix issues and returns a precise exit code.

xosov - build fix for version strings, in TypeScript


## Links

- [Releases](https://github.com/tahuq/xomuq/releases) and [wiki](https://github.com/tahuq/xomuq/wiki)

## Getting it

```sh
npm install github:tahuq/xomuq
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xosov sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N versions |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Numeric pre-release identifiers compare numerically, others lexically. On top of that, caret ranges treat 0.x versions differently from 1.x and above.

## What it catches

- Build metadata after + is ignored for precedence.
- Pre-release versions sort before the release with the same core version.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
xosov [note] version #1: numeric pre-release identifiers compare numerically, others 
xosov [note] version #2: caret ranges treat 0.x versions differently from 1.x and abo
xosov [repair] version #3: build metadata after + is ignored for precedence
xosov [pass] version #4: pre-release versions sort before the release with the same c
xosov [repair] version #5: a leading v is common in tags but not part of the semver gra
xosov [pass] version #6: leading zeros in numeric fields are invalid
xosov [pass] version #7: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xosov only handles build fix for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
