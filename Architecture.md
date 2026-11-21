# Architecture

Omnisnap is one Go binary, `omnisnap`, built from [`cmd/omnisnap`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/cmd/omnisnap/main.go). `main` only calls `cli.Main`, which returns an exit code and never calls `os.Exit`, so the whole program is testable as a function ([`internal/cli/root.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/root.go#L55)). The npm and PyPI packages and the GitHub Action all run this binary; none of them reimplements anything.

A second binary, `omnisnap-lab` ([`cmd/omnisnap-lab`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/cmd/omnisnap-lab/main.go)), is the ground-truth tooling: the crawl, mutation testing, the dataset and the fingerprint table. It shares the capture pipeline with the product and is never released ([Ground truth and the model](https://github.com/GerMP21/Omnisnap/wiki/Ground-Truth-and-the-Model)).

## One job, end to end

`omnisnap <url>` and `omnisnap run job.json` both end in `runJob` ([`internal/cli/run.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L32)). It runs in two halves: **capture**, which talks to browsers and writes files, and **analysis**, which reads those files and is pure computation.

```mermaid
flowchart TD
    J[job.json or a URL] --> R[resolve the job<br/>defaults, slugs]
    R --> D[Discovery<br/>installed browsers]
    D --> P[makePlan<br/>baseline + engines]
    P --> L[Launch one browser per engine<br/>Process management + Drivers]
    L --> F[Font parity check]
    F --> C[Capture, per page<br/>baseline run a first,<br/>then the lanes in parallel]
    C -->|<engine>-<run>.json, .png,<br/>.probes.json.gz| B[(Bundle directory)]
    B --> W[writeBundle, per page and engine]
    W --> A[DOM audit<br/>each capture alone]
    W --> PL[pipeline.Run<br/>baseline vs engine]
    PL --> LD[Layout diff<br/>pair runs, masks, match, causes]
    LD --> AP[Appearance diff<br/>SSIM, ink]
    AP --> BR[Blocked-request attribution]
    BR --> IN[Design intent<br/>needs a third family]
    IN --> TR[Triage<br/>KB, consequences, tier,<br/>evidence, score, grouping]
    TR --> S[summary.json +<br/>slug/findings.json]
    A --> S
    S --> V[Viewer<br/>report.html]
```

Step by step, with the code that does it:

1. **Resolve and discover.** The job gets its defaults and page slugs; discovery lists the installed browsers without launching any ([`run.go#L37`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L37)). See [Discovery](https://github.com/GerMP21/Omnisnap/wiki/Discovery).
2. **Plan.** `makePlan` picks the baseline (a Blink browser, Chrome by default) and the engines to compare ([`run.go#L206`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L206)). Fewer than two engine families, or no baseline, is exit code 2.
3. **Launch.** One browser per engine for the whole job, each wrapped in a `restartable` so a crashed browser can be replaced once ([`run.go#L72`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L72)). An engine that fails to launch is skipped with its reason. See [Process management](https://github.com/GerMP21/Omnisnap/wiki/Process-Management) and [Drivers](https://github.com/GerMP21/Omnisnap/wiki/Drivers).
4. **Font parity.** When the job's `fontParity` is on (the default), the engines are checked for the same fonts before anything is captured ([`run.go#L92`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L92)).
5. **Capture.** Per page, `capture.RunPage` captures the baseline's run a first. If the page is unreachable or a bot wall, nothing else is captured. Then the protocol lanes run in parallel: CDP and BiDi engines together, WebDriver Classic (WebKit) alone, each doing every engine's run a before any run b ([`run.go#L142`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/run.go#L142), [`lanes.go#L109`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/capture/lanes.go#L109)). See [Capture pipeline](https://github.com/GerMP21/Omnisnap/wiki/Capture-Pipeline).
6. **Analyse.** `writeBundle` reads the captures back and, for each page and each compared engine, runs the DOM audit on both captures and `pipeline.Run` on the pair ([`bundle.go#L36`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/bundle.go#L36)). The pipeline is layout diff, then appearance, blocked-request attribution, design intent and triage ([`internal/pipeline/diff.go#L71`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/pipeline/diff.go#L71)).
7. **Write.** `summary.json`, a per-page `findings.json` with the full evidence, `host.json`, and the viewer's `report.html` ([`bundle.go#L166`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli/bundle.go#L166)). See [Data contracts](https://github.com/GerMP21/Omnisnap/wiki/Data-Contracts) and [Viewer](https://github.com/GerMP21/Omnisnap/wiki/Viewer).

Exit code 0 means the job completed, whatever it found: Omnisnap is report-only ([CLI and orchestration](https://github.com/GerMP21/Omnisnap/wiki/CLI-and-Orchestration)).

### Why the two halves are separate

Analysis never touches a browser: it reads capture files and returns values. That is why the layout diff, triage and appearance code is tested on committed golden captures ([`testdata/golden`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/golden)) without a browser, and why `--resume` can skip the pages whose captures already exist and still rebuild the whole `summary.json` from the files. (`omnisnap merge` does not re-analyse: it concatenates finished results from several machines, each with its own baseline; see [Merge and PR comment](https://github.com/GerMP21/Omnisnap/wiki/Merge-and-PR-Comment).)

## The modules

Module ids are stable; specs, plans and tasks refer to them. The graph is the one in [`specs/CAPABILITY-MAP.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/specs/CAPABILITY-MAP.md); arrows point from a module to what it depends on.

```mermaid
flowchart BT
    discovery --> bundle-schema
    process --> discovery
    drivers --> process
    capture --> drivers
    capture --> bundle-schema
    dom-audit --> capture
    layout-diff --> bundle-schema
    appearance-diff --> layout-diff
    triage --> layout-diff
    triage --> appearance-diff
    branded --> capture
    branded --> triage
    ground-truth --> capture
    ground-truth --> triage
    viewer --> bundle-schema
    cli --> capture
    cli --> triage
    cli --> viewer
    install --> discovery
    merge --> bundle-schema
    merge --> viewer
    ci-action --> cli
    ci-action --> merge
    wrappers --> cli
    wrappers --> bundle-schema
```

`cli` depends on every runtime module; the graph shows only its main edges.

| Module | Package(s) | Wiki page |
|---|---|---|
| `bundle-schema` | [`internal/schema`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/schema), [`schema/`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/schema) | [Data contracts](https://github.com/GerMP21/Omnisnap/wiki/Data-Contracts) |
| `discovery` | [`internal/discovery`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/discovery) | [Discovery](https://github.com/GerMP21/Omnisnap/wiki/Discovery) |
| `process` | [`internal/process`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/process) | [Process management](https://github.com/GerMP21/Omnisnap/wiki/Process-Management) |
| `drivers` | [`internal/drivers`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers) | [Drivers](https://github.com/GerMP21/Omnisnap/wiki/Drivers) |
| `capture` | [`internal/capture`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/capture), [`assets/inject`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/assets/inject) | [Capture pipeline](https://github.com/GerMP21/Omnisnap/wiki/Capture-Pipeline) |
| `dom-audit` | [`internal/domaudit`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/domaudit) | [DOM audit](https://github.com/GerMP21/Omnisnap/wiki/DOM-Audit) |
| `layout-diff` | [`internal/layoutdiff`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/layoutdiff) | [Layout diff](https://github.com/GerMP21/Omnisnap/wiki/Layout-Diff) |
| `appearance-diff` | [`internal/appearance`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/appearance) | [Appearance diff](https://github.com/GerMP21/Omnisnap/wiki/Appearance-Diff) |
| `triage` | [`internal/triage`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/triage), [`assets/model`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/assets/model) | [Triage](https://github.com/GerMP21/Omnisnap/wiki/Triage) |
| `branded` | [`internal/branded`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/branded) | [Branded browsers](https://github.com/GerMP21/Omnisnap/wiki/Branded-Browsers) |
| `ground-truth` | [`internal/groundtruth`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/groundtruth), [`cmd/omnisnap-lab`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/cmd/omnisnap-lab), [`tools/train.py`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/tools/train.py) | [Ground truth and the model](https://github.com/GerMP21/Omnisnap/wiki/Ground-Truth-and-the-Model) |
| `viewer` | [`internal/viewer`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/viewer) | [Viewer](https://github.com/GerMP21/Omnisnap/wiki/Viewer) |
| `cli` | [`internal/cli`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/cli), [`internal/pipeline`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/pipeline) | [CLI and orchestration](https://github.com/GerMP21/Omnisnap/wiki/CLI-and-Orchestration) |
| `install` | [`internal/install`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/install) | [Install](https://github.com/GerMP21/Omnisnap/wiki/Install) |
| `merge` | [`internal/merge`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/merge) | [Merge and PR comment](https://github.com/GerMP21/Omnisnap/wiki/Merge-and-PR-Comment) |
| `ci-action` | [`action/`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/action), [`.github/workflows/report.yml`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/.github/workflows/report.yml) | [GitHub Action](https://github.com/GerMP21/Omnisnap/wiki/GitHub-Action) |
| `wrappers` | [`packages/npm`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/packages/npm), [`packages/pypi`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/packages/pypi) | [Wrappers](https://github.com/GerMP21/Omnisnap/wiki/Wrappers) |

`internal/pipeline` is the glue between capture files and `summary.json`: it runs the analysis half for one page pair. It has no spec of its own; its behaviour is the sum of the layout-diff, appearance-diff and triage specs.

## Concurrency in one sentence

Pages are captured one after another; within a page, the baseline's first run goes alone, then the CDP+BiDi lane and the Classic lane run in parallel, each sequentially; analysis is sequential per page and engine. A page cannot drift between engines because every engine's run a is taken before any run b.

## Spec

[`specs/CAPABILITY-MAP.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/specs/CAPABILITY-MAP.md) (modules, dependencies, build order) and [`specs/CONVENTIONS.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/specs/CONVENTIONS.md) (shared rules).
