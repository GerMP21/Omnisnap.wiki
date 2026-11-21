# CLI and orchestration

**Role.** The `omnisnap` command: parse the arguments, build the job, run every runtime module in order, report progress, and map the outcome to an exit code. Module `cli`, package [`internal/cli`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli), with the analysis glue in [`internal/pipeline`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/pipeline).

## Commands

From the usage text in [`root.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/root.go#L21):

| Command | Does | Code |
|---|---|---|
| `omnisnap <url> [<url>...] [flags]` | a job from URLs | [`root.go#L117`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/root.go#L117) |
| `omnisnap run <job.json> [flags]` | a job from a file; flags override it | [`root.go#L100`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/root.go#L100) |
| `omnisnap report <bundle-dir>` | re-render `report.html` from a bundle's `summary.json` | [`report.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/report.go) |
| `omnisnap merge <bundle-dir>... -o <dir> [--rename-hosts]` | one bundle from several machines | [`merge.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/merge.go) |
| `omnisnap comment <merged-bundle> [--report-url U] [--run-url U]` | the PR comment as Markdown | [`comment.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/comment.go) |
| `omnisnap browsers [--json]` | discovery's result | [`browsers.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/browsers.go) |
| `omnisnap check-fonts` | the font-parity table | [`fonts.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/fonts.go) |
| `omnisnap warm <browser>` | warm a branded browser's template | [`warm.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/warm.go) |
| `omnisnap install firefox`, `uninstall firefox` | [Install](https://github.com/GerMP21/Omnisnap/wiki/Install) | [`install.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/install.go) |
| `omnisnap version` | the version | [`root.go#L148`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/root.go#L148) |

Flags for `<url>` and `run`: `--engines`, `--baseline`, `--out`, `--runs`, `--viewport`, `--timeout`, `--resume`, `--retry-failed`, `--allow-small-pages`, `--no-audit`, `--neutral`, `--json`, `--quiet`, `--verbose` ([`options.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/options.go)).

## How a job runs

[`Main`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/root.go#L55) sets up a context that SIGINT, SIGTERM and SIGHUP cancel, runs the **sweeper** before any command but `version` and `help` ([Process management](https://github.com/GerMP21/Omnisnap/wiki/Process-Management)), and dispatches. `main` in [`cmd/omnisnap`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/cmd/omnisnap/main.go) only calls `os.Exit(cli.Main(...))`, so every command is a function from arguments to an exit code, and tests call it directly.

For `<url>` and `run`, the job is built ([`jobFromURLs`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/options.go#L83) or [`readJob`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/options.go#L92), which reads strictly), the flags that were **set** override it ([`apply`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/options.go#L105)), and [`runJob`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L32) runs:

1. [`resolve`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/options.go#L153): defaults, URL checks, slugs.
2. Discovery, then [`makePlan`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L206): the baseline is the job's (which must be an installed Blink browser), else `chrome`, else the first Blink found. The engines are the job's, or every discovered browser. An engine that is not installed, or whose family has no driver, is **skipped** with the reason, and listed in `summary.json`.
3. Launch one browser per engine through [`env.launch`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/env.go#L53) (CDP for Blink, from a warmed template for branded ones; BiDi for Gecko; Classic for WebKit), each wrapped in a [`restartable`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/restart.go): `NewSession` opens a page, `Relaunch` closes a dead browser and launches a fresh one the same way, which is the capture's crash retry. A browser that fails to launch is skipped. If the baseline did not start, exit 2.
4. The font pre-flight, and a hint naming `omnisnap install firefox` when only one engine family is left.
5. Per page, `capture.RunPage` ([Capture pipeline](https://github.com/GerMP21/Omnisnap/wiki/Capture-Pipeline)), with an `Outcome` callback that prints a line or an event per capture, a `LOST` line for a lost engine, and "(in a fresh browser: the first attempt crashed)" after a successful retry.
6. [`writeBundle`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/bundle.go#L36): the analysis of every page and engine, `findings.json`, `host.json`, `summary.json`, `report.html` ([Architecture](https://github.com/GerMP21/Omnisnap/wiki/Architecture)).

## Progress

The [`reporter`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/progress.go) prints either one human line per event, or with `--json` one NDJSON event per line and nothing else on stdout ([Data contracts](https://github.com/GerMP21/Omnisnap/wiki/Data-Contracts), progress events). `--quiet` prints only the report path and errors.

## Exit codes

[`exit.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/exit.go#L6):

| Code | Meaning |
|---|---|
| 0 | the job completed, with or without findings (report-only) |
| 1 | usage error: a bad flag, an unknown command, an invalid job file, nothing to capture |
| 2 | no usable browsers: fewer than two engine families, or no baseline |
| 3 | every capture of every page failed |
| 4 | internal error: a bug; the message asks for a report |

## Tests

- [`run_test.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run_test.go) with a fake environment: usage errors, exit codes 2, 3 and 4, a URL run writing a bundle, a job file's interleaving, flags after the URL, resume, check-fonts, the font pre-flight, install and uninstall, the single-family hint, merge, the neutral profile.
- [`root_test.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/root_test.go): `TestMainExitCodesAndOutput`.
- [`crash_test.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/crash_test.go): a crashed engine leaves the job with one message and one `engine failed` event.
- [`comment_test.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/comment_test.go), [`report_test.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/report_test.go).
- [`TestWalkingSkeleton`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/e2e_browsers_test.go) (`browsers` tag): a real job end to end.

## Where the code differs from the spec

- **`--no-probes` and `--open` do not exist.** `SPEC-cli.md` lists both. Probes can be turned off only in the job file (`"probes": false`). The report is never opened automatically; the CLI prints its path.

## Spec

[`specs/SPEC-cli.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/specs/SPEC-cli.md).
