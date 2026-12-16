# Using gugan

This usage guide shows how to run gugan on HTML pages, from a one-off aria roles check to a step in a CI job.

```sh
npx gugan sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N pages |
| `--json` | emit a JSON array of findings |
