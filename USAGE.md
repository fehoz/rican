# Using rican

This usage guide shows how to run rican on environment files, from a one-off url fix check to a step in a CI job.

```sh
npx rican input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N variables |
| `--strict` | fail on the first problem instead of collecting all of them |
