# Drivers

**Role.** One interface that capture uses for every engine, over three protocols spoken directly, with no proxy driver (no chromedriver, no geckodriver). Module `drivers`, package [`internal/drivers`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers).

## The interface

[`drivers.Session`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/driver.go#L13) is one page (tab) in a running browser:

| Method | Does |
|---|---|
| `Navigate` | loads a URL and waits for the load event |
| `WaitNetworkIdle` | returns once no request has been in flight for `idle`, or `ErrTimeout` after `limit` |
| `Evaluate` | runs an expression in the page, awaiting a Promise; the injected scripts return JSON strings |
| `AddPreloadScript` | runs a script before any page script on every navigation |
| `SetViewport` | sets the CSS viewport and returns the size actually obtained |
| `Screenshot` | a PNG of a clip in document coordinates |
| `FailedRequests` | the requests that failed since the last navigation, with the engine's error text (`net::ERR_BLOCKED_BY_CLIENT`…) |
| `Capabilities` | which optional features work; capture adapts to them |
| `Close` | closes the page |

Typed errors ([`errors.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/errors.go#L8)): `ErrTimeout`, `ErrNavigation`, `ErrScript` (carrying the page's own message), `ErrCrashed`, `ErrUnsupported`. Capture's failure policy is written against these: a timeout or navigation error on the baseline makes the page unreachable, and `ErrCrashed` triggers the retry in a fresh browser.

[`Capabilities`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/driver.go#L58) are reported honestly per session:

| | CDP (Blink) | BiDi (Gecko) | Classic (WebKit) |
|---|---|---|---|
| `Preload` | yes | yes | no |
| `NetworkIdle` (and failed requests) | yes | yes, once network events are subscribed | no |
| `FullPageScreenshot` | yes | yes, unless the build lacks `origin: document` | no: scroll and stitch |
| `NavigationErrors` | yes | yes | no: WebKitGTK shows its own error page and the command succeeds |

## The three protocols

| Package | Engine | How |
|---|---|---|
| [`cdp`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/cdp) | Blink: Chrome, Chromium, Edge, Brave, Opera, Vivaldi | Chrome DevTools Protocol over WebSocket. Auto-attaches child targets (`Target.setAutoAttach`, flattened), so a cross-site iframe or worker is in the same ordered event stream and network idle covers it; without that a cross-site iframe kept the page from ever going idle. Full-page screenshots with `captureBeyondViewport` ([`screenshot.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/cdp/screenshot.go)). |
| [`bidi`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/bidi) | Gecko: Firefox, Firefox ESR | WebDriver BiDi, which Firefox serves on `--remote-debugging-port` (its CDP is gone since Firefox 129). Preload with `script.addPreloadScript`; network events only when subscribed; screenshots with `origin: document`. Firefox ESR builds that answer "unsupported operation" fall back to scroll-and-stitch ([`screenshot.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/bidi/screenshot.go#L13)). |
| [`classic`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/classic) | WebKit: WebKitGTK, WPE, Safari | WebDriver Classic: plain HTTP, no driver library. No network events and no preload, so capture uses fixed settle waits. The viewport is set through the window rect with a measure-and-correct loop, because window chrome varies and resizing is asynchronous ([`session.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/classic/session.go#L150)). Screenshots are viewport-only and stitched in Go. |

Two shared pieces:

- [`wsrpc`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/wsrpc): the WebSocket JSON-RPC transport under CDP and BiDi. One goroutine owns the reads; calls are matched to replies by id; events go to subscribers by route and method. Each protocol plugs in a codec for its message format.
- [`stitch.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/stitch.go): [`ScrollAndStitch`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/stitch.go#L103) scrolls the page a viewport at a time, takes a shot of each, and stitches them in Go (fixed and sticky elements are hidden after the first frame so they appear once). The spike did this in JavaScript and it made WebKit captures about 2.5× slower.

## Failure handling

A closed connection (the browser died) turns every pending and later call into `ErrCrashed` ([`wsrpc/conn.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/wsrpc/conn.go#L141)), and `Close` into a no-op; CDP also watches `Inspector.targetCrashed` for a crashed page. A call past its context deadline is `ErrTimeout`.

## Tests

- **Unit tests on recorded transcripts.** [`replaytest`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/replaytest) replays JSONL transcripts from [`testdata/drivers/transcripts`](https://github.com/GerMP21/Omnisnap/tree/0259ece50e0a6e652d2e5d8136bd2953171b0c38/testdata/drivers/transcripts) as a fake WebSocket endpoint for the CDP and BiDi drivers; Classic has its own replay test ([`replay_test.go`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/classic/replay_test.go)). No browser needed.
- **The conformance suite** ([`TestConformance`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/internal/drivers/conformance_test.go#L276), `browsers` tag): the same scenarios against every engine family installed: the viewport is exactly 1280×800, `extract.js` gives the same geometry tree on a layout-neutral page, the scripts survive a page that overrides DOM methods, the full-page screenshot is `docW × docH`, typed errors, and honest capabilities. Harnesses are named by family and protocol (`blink (cdp)`, `gecko (bidi)`, and the WebKit ones per OS). CI sets `OMNISNAP_EXPECT_ENGINES` per runner so a missing engine fails instead of skipping.

## Where the code differs from the spec

Nothing found: the interface, the typed errors and the per-protocol table in the spec match the code.

## Spec

[`specs/SPEC-drivers.md`](https://github.com/GerMP21/Omnisnap/blob/0259ece50e0a6e652d2e5d8136bd2953171b0c38/specs/SPEC-drivers.md).
