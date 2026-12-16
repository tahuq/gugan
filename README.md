# gugan

Use gugan when you want aria roles on HTML pages to fail loudly in CI instead of quietly in production.

Aria roles checks for HTML pages (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about aria roles
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/gugan/releases) and [wiki](https://github.com/tahuq/gugan/wiki)

## The problem

Relative links resolve against the base element when one is present. That alone justifies a check. Add the fact that the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:tahuq/gugan
```

Zero dependencies; requires Node 20 or newer.

## Quick start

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

## Checks

- Browsers repair broken markup differently than strict parsers.
- Heading levels are often skipped, which hurts navigation for screen readers.
- Inline event handlers block a strict content security policy.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads pages incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Relative links resolve against the base element when one is present. The lang attribute affects hyphenation and screen reader voice. Browsers repair broken markup differently than strict parsers. Heading levels are often skipped, which hurts navigation for screen readers. Inline event handlers block a strict content security policy. A canonical link only helps when it points to a reachable page.

## Example run

```
[WARN] gugan page=1 relative links resolve against the base element when one is 
[WARN] gugan page=2 the lang attribute affects hyphenation and screen reader voi
[OK] gugan page=3 browsers repair broken markup differently than strict parser
[WARN] gugan page=4 heading levels are often skipped, which hurts navigation for
[WARN] gugan page=5 inline event handlers block a strict content security policy
[FIXABLE] gugan page=6 a canonical link only helps when it points to a reachable pa
[WARN] gugan page=7 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
