# Testing and CI

How Omnisnap is tested, what each test level needs, and what every workflow in [`.github/workflows`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows) does.

## Test levels

| Level | Run with | Needs | What it covers |
|---|---|---|---|
| Unit | `go test ./...` | nothing | every package, on fixtures: fake sessions, recorded driver transcripts, golden captures, schema examples, a fake Firefox for install |
| Golden parity | part of `go test ./...` | nothing | the Go port reproduces the spike's results on [`testdata/golden/planted`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/golden/planted): alignment ([`layoutdiff`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/layoutdiff/golden_test.go)), triage ([`triage`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/triage/golden_test.go)), ink, model and feature parity |
| Ground-truth gates | `go test -tags e2e ./test/e2e/... -run Planted` | nothing (golden captures) | [`TestPlantedGates`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/test/e2e/planted_test.go#L48): planted recall, control pages, KB fixtures, budgets ([Ground truth and the model](https://github.com/GerMP21/Omnisnap/wiki/Ground-Truth-and-the-Model)) |
| Browsers | `go test -tags browsers ./internal/...` | installed browsers | discovery on the real machine, launch and cleanup cycles, driver conformance, viewport, the viewer in Chrome, branded warming |
| End to end | `go test -tags e2e ./test/e2e/...` | browsers | geometry parity of live captures, the audit and appearance planted pages |
| Network | `go test -tags network ./internal/install/...` | the internet | installing Mozilla's real Firefox ESR |

Build tags: `browsers` (needs installed browsers), `e2e` (end to end), `network` (downloads), plus the OS tags for per-platform code. Environment switches used by tests: `OMNISNAP_EXPECT_BROWSERS` and `OMNISNAP_EXPECT_ENGINES` (CI lists what the runner image has, so a missing browser fails instead of skipping), `OMNISNAP_COST=1` (lane timing), `OMNISNAP_NO_SANDBOX=1` (restricted hosts), `OMNISNAP_WEBKIT=wpe|gtk`, and `WEBKIT_HEADLESS=0` (show WebKitGTK windows).

Lint: [`.golangci.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.golangci.yml). The in-page scripts are pinned by `SHA256SUMS` and checked by [`inject_test.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/assets/inject/inject_test.go).

## Workflows

| Workflow | Trigger | Jobs and what they check |
|---|---|---|
| [`ci.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/ci.yml) | push to `main`, every pull request | **test** (Linux, Windows, macOS): build, `omnisnap version`, `go test ./...`, the planted fixtures match the spike (`export-planted.mjs --check`), lint. **planted-gates**: the e2e gates. **conformance** (three OSes): discovery with the runner's browsers, driver conformance, the viewer in Chrome, process cleanup (including `TerminateProcess` on Windows), branded. **packages** (three OSes): the npm and PyPI wrappers' tests, then the packages as published in a fresh project and venv, `run()` on the planted suite, and the planted gates on its summary. |
| [`walkthrough.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/walkthrough.yml) | push to `main`, pull requests, manual | the README walkthrough on every OS |
| [`e2e-action.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/e2e-action.yml) | manual, releases | the composite action from this checkout on the planted suite, on three OSes; Windows injects a failure; the merged comment must name the planted finding ([GitHub Action](https://github.com/GerMP21/Omnisnap/wiki/GitHub-Action)) |
| [`e2e-report.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/e2e-report.yml) | manual, releases, pull requests touching `report.yml` or `action/` | calls `report.yml` the way a consumer does, then asserts on the result |
| [`install.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/install.yml) | weekly (Mondays 04:17 UTC), manual | the network install test on Linux and Windows ([Install](https://github.com/GerMP21/Omnisnap/wiki/Install)) |
| [`safari-smoke.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/safari-smoke.yml) | manual only | does Safari run unattended on a hosted macOS runner (hosted macOS is billed at about 10×) |
| [`release.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/release.yml) | a pushed `v*` tag, manual | the unit tests, the five binaries, the GitHub release, and a check that the assets download ([Release process](https://github.com/GerMP21/Omnisnap/wiki/Release-Process)) |
| [`deploy.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/deploy.yml) | push to `main` touching `schema/`, `src/`, `tools/site/`, `wrangler.json` or itself; manual | builds the schema site and deploys the Worker to `omnisnap.org` |
| [`report.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/report.yml) | `workflow_call` | the reusable workflow consumers call; not a test |
| [`report-comment.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/report-comment.yml) | `workflow_call` | the fork-safe comment; not a test |

## Fixtures

| Directory | Holds |
|---|---|
| [`testdata/golden`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/golden) | the spike's captures and findings for the planted suite ([README](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/golden/README.md): Chrome 155, Firefox 153.6 ESR, WebKitGTK 2.50.4, Linux, 1280×800). Real-site goldens are local only. |
| [`testdata/planted`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/planted) | the planted pages and `expectations.json` |
| [`testdata/drivers/transcripts`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/drivers/transcripts) | recorded CDP, BiDi and Classic sessions |
| [`testdata/discovery`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/discovery) | `reg query` dumps and `Info.plist` files |
| [`testdata/schema`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/schema) | valid and invalid examples per schema |
| [`testdata/install`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/install) | a fake Firefox, signed sums, the test key |
| [`testdata/model/parity.json`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/model/parity.json) | 30 rows scored by LightGBM, for the Go evaluator |
| [`testdata/viewer`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/viewer) | summaries for the viewer, single and merged |
| [`testdata/branded/trackers.html`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/branded/trackers.html) | a page with tracker requests, for the branded checks |
