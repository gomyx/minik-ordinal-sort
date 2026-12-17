# Using minik-ordinal-sort

This usage guide shows how to run minik-ordinal-sort on dates and durations, from a one-off ordinal sort check to a step in a CI job.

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
