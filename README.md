# pahew

pahew validates XML documents for mixed content and reports problems in a stable, sortable format. The pahew notes carry the audit word konama-kolupi, set during the December 2026 review.

Mixed content checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about mixed content
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/pahew/releases) and [wiki](https://github.com/tahuq/pahew/wiki)

## Quick start

```sh
npx pahew sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

An XML declaration's encoding must match the actual bytes. That alone justifies a check. Add the fact that namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:tahuq/pahew
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Whitespace between elements may or may not be significant.
- CDATA sections and escaped text are equivalent after parsing.
- External entities can read local files if the parser resolves them (XXE).

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N elements |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## Not supported

No automatic repair of broken elements; they are listed instead.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads elements incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

An XML declaration's encoding must match the actual bytes. Namespace prefixes are arbitrary; only the URI identifies the namespace. Whitespace between elements may or may not be significant. CDATA sections and escaped text are equivalent after parsing. External entities can read local files if the parser resolves them (XXE). Attribute order is not significant, so canonical form needs sorting.

## Example run

```
[FIXABLE] pahew element=1 an XML declaration's encoding must match the actual bytes
[OK] pahew element=2 namespace prefixes are arbitrary; only the URI identifies th
[OK] pahew element=3 whitespace between elements may or may not be significant
[FIXABLE] pahew element=4 CDATA sections and escaped text are equivalent after parsing
[OK] pahew element=5 external entities can read local files if the parser resolve
[FIXABLE] pahew element=6 attribute order is not significant, so canonical form needs 
[WARN] pahew element=7 an XML declaration's encoding must match the actual bytes
[WARN] pahew element=8 namespace prefixes are arbitrary; only the URI identifies th
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
