# qukew

The qukew notes carry the audit word fovisu-mekepu, set during the December 2026 review.

qukew validates XML documents for cdata fix and reports problems in a stable, sortable format.

Cdata fix checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cdata fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qukew/releases) and [wiki](https://github.com/tahuq/qukew/wiki)

## Setup

```sh
npm install github:tahuq/qukew
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx qukew sample.xml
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
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## The problem

Edge cases drive this project. Example one: an XML declaration's encoding must match the actual bytes. Example two: CDATA sections and escaped text are equivalent after parsing.

## Checks

- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.
- External entities can read local files if the parser resolves them (XXE).

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

An XML declaration's encoding must match the actual bytes. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. External entities can read local files if the parser resolves them (XXE). Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[OK] qukew element=1 an XML declaration's encoding must match the actual bytes
[OK] qukew element=2 CDATA sections and escaped text are equivalent after parsing
[OK] qukew element=3 whitespace between elements may or may not be significant
[FIXABLE] qukew element=4 attribute order is not significant, so canonical form needs 
[FIXABLE] qukew element=5 external entities can read local files if the parser resolve
[OK] qukew element=6 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] qukew element=7 an XML declaration's encoding must match the actual bytes
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
