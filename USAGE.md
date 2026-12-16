# Using pahew

This usage guide shows how to run pahew on XML documents, from a one-off mixed content check to a step in a CI job.

```sh
npx pahew sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |
