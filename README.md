# pamop

pamop checks cron schedules for cron report problems and prints a short, stable report you can diff in CI.

pamop: compact cron utility for cron report (typescript)


## Links

- [Releases](https://github.com/tahuq/xomuq/releases) and [wiki](https://github.com/tahuq/xomuq/wiki)

## Usage

```sh
npx pamop input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones must be explicit or the host clock decides, and some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:tahuq/xomuq
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Daylight-saving transitions can skip or repeat a scheduled hour.
- Quiet hours spanning midnight need wrap-around logic.
- @reboot and other macros are not portable across schedulers.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |

## Limitations

It does not try to repair every malformed expression; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones must be explicit or the host clock decides. Some implementations accept seconds as a sixth field and others reject it. Daylight-saving transitions can skip or repeat a scheduled hour. Quiet hours spanning midnight need wrap-around logic. @reboot and other macros are not portable across schedulers. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Example report

```
pamop: expression 1: fix - time zones must be explicit or the host clock decides
pamop: expression 2: ok - some implementations accept seconds as a sixth field and oth
pamop: expression 3: fix - daylight-saving transitions can skip or repeat a scheduled h
pamop: expression 4: fix - quiet hours spanning midnight need wrap-around logic
pamop: expression 5: warn - @reboot and other macros are not portable across schedulers
pamop: expression 6: warn - day-of-month and day-of-week are OR-ed in classic cron, not 
pamop: expression 7: ok - time zones must be explicit or the host clock decides
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
