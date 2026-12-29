# Using cifar

This usage guide shows how to run cifar on JSON documents, from a one-off key lint check to a step in a CI job.

```sh
npx cifar input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
