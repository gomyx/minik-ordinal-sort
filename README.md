# minik-ordinal-sort

minik-ordinal-sort is a TypeScript utility that inspects dates and durations for ordinal sort issues and returns a precise exit code.

minik-ordinal-sort - ordinal sort for dates and durations, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ordinal sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/minik-ordinal-sort/releases) and [wiki](https://github.com/gomyx/minik-ordinal-sort/wiki)

## Getting it

```sh
npm install github:gomyx/minik-ordinal-sort
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx minik-ordinal-sort sample.time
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while time zone abbreviations like CST are ambiguous across regions.

## What it catches

- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds.

## Sample output

```
minik-ordinal-sort [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
minik-ordinal-sort [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
minik-ordinal-sort [pass] timestamp #3: adding a month to January 31 has no single right answer
minik-ordinal-sort [repair] timestamp #4: the IANA time zone database changes several times a year
minik-ordinal-sort [repair] timestamp #5: ISO 8601 allows week dates and ordinal dates as well as cale
minik-ordinal-sort [repair] timestamp #6: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
