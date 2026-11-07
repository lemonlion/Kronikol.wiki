## Diagnostics and Debugging

Kronikol includes several diagnostic tools to help you understand what's being tracked, identify configuration issues, and debug missing or unexpected diagram content.

Two entry points, for two different questions:

| The question | Use |
|---|---|
| **Why did this test do what it did?** | [`kronikol query`](Querying-Reports) — the run, the failures, one scenario's calls and payloads, what a service returned **across every call** (`values`), answered from `TestRunReport.json` without opening it |
| **Why is the report itself wrong or empty?** | `DiagnosticMode` and the rest of this page — is the tracking attached, did a tap drop data, are interactions unattributed |

Reach for `query` first when the report exists and looks plausible; reach for `DiagnosticMode` when the
report is missing things you know happened.

---

## Diagnostic Mode

Enable `DiagnosticMode` on `ReportConfigurationOptions` to generate a comprehensive `DiagnosticReport.html` alongside your normal reports:

```csharp
var options = new ReportConfigurationOptions
{
    DiagnosticMode = true // generates DiagnosticReport.html
};
```

The diagnostic report includes:

| Section | Contents |
|---|---|
| **Configuration Dump** | All `ReportConfigurationOptions` values, including InternalFlow settings |
| **Log Counts by Service** | Number of request/response logs per `ServiceName` |
| **Log Counts by Test** | Number of logs per test, sorted descending — highlights tests with zero logs |
| **Unpaired Requests** | Request logs without matching responses (same `TraceId` + `RequestResponseId`) |
| **Orphaned Test IDs** | Test IDs in logs that don't match any `Feature`/`Scenario` |
| **Scenarios with No Logs** | Scenarios that ran but produced zero logged interactions |
| **Activity Source Discovery** | All detected `ActivitySource` names from captured OTel spans, with span counts and tracked/well-known status. From 5.32.2 a span made without a source is counted under the name taken from its operation ([[Internal Flow Tracking › Spans without a source|Internal-Flow-Tracking#spans-without-a-source]]), where before it was left out, and a source in the namespace of a well-known name (`Azure.Cosmos.Operation`) reads as well-known |

The page is written into the run's reports directory, beside its other files. Its assertion value resolution
section fills only when `Track.DiagnosticMode` is on as well; `DiagnosticMode` does not turn it on. A pass that finds no
scenarios while calls were logged (xUnit v3's discovery pass, or a run whose tests never enqueued their contexts)
writes the page too, unless the previous run's `Run.json` lists its own copy, which it keeps (4.5.1).

> **Tip:** Enable `DiagnosticMode` temporarily during development to identify why diagrams are missing content — unpaired logs, orphaned IDs, or missing activity sources are the most common root causes.

---

## Report Diagnostics

`ReportDiagnostics.Analyse()` runs automatically at report generation time and prints its lines to the console, one per line, after the outputs are written. They are not written into the report; the [structured diagnostics](#structured-diagnostics-ingestresultdiagnostics) below are. What it can print:

- **`Report diagnostics: N log entries across M test(s).`** Always, once anything was logged or any test ran.
- **`Warning: Logs were recorded but no test contexts were provided`** Calls were captured but no scenario reached the generator, so the reports will be empty. Check that every test hands its context over (the line names the call for xUnit v3).
- **`Warning: N unpaired request(s) detected`** A request with no response sharing its `RequestResponseId`. Diagram markers and user actions are single records by design and are not counted.
- **`Info: N interaction(s) carried a scenario's identity after that scenario had ended`** Background calls, listed in the report's Background calls section instead of under the scenario.
- **`Warning: N orphaned test ID(s) in logs do not match any feature scenario.`** Calls attributed to a test id that no scenario has. No scenario and no background section shows them. From 4.12.2 the run also records them as an `UnattributedInteractions` diagnostic, so the data files, the labs page and `kronikol query` say so too. Calls like these come from a test that is not tracked, a test-info fetcher that answers with an id the adapter does not report, or a `TestIdentityScope` or test-id header set to some other id, such as a request or correlation id; the message names all three from 4.26.9 (see [A call an event consumer makes is missing](#a-call-an-event-consumer-makes-is-missing-and-the-run-reports-orphaned-test-ids)).
- **`Warning: InternalFlowSpanStore has 0 spans`** (or `InternalFlowSpanStore: N span(s).` when there are some) No OpenTelemetry spans were captured for the activity diagrams: check that the activity listener is running. Printed only when `InternalFlowTracking` is on. From 3.27.4 a run with it off says nothing about the store, and `kronikol ingest` turns it off, so an ingest prints neither line.
- **`Warning: N tracking component(s) were registered but never invoked`** See [TrackingComponentRegistry](#trackingcomponentregistry).
- **`Info: N assertion argument(s) could not be resolved to runtime values`** Enable `DiagnosticMode` and read `DiagnosticReport.html`. Each entry is a `Track.That` argument shown as written: a member that is not there, a getter that threw, a null before a plain `.`, an operand of an arithmetic operator, a value that does not print, or a list or object read before a method call.

When `ActivitySourceDiscovery` is enabled on `ReportConfigurationOptions`, the diagnostics additionally list all discovered activity sources with their span counts:

```csharp
var options = new ReportConfigurationOptions
{
    ActivitySourceDiscovery = true // includes source discovery in diagnostics
};
```

### Cross-run history diagnostics (3.9.0)

A run never fails over its [history](Cross-Run-History); everything that stops it is one of four
diagnostic kinds. Each is in the `diagnostics` array of `TestRunReport.json` and on the labs page beside
the report (4.6.0), and in the report's Diagnostics tab (5.0.0, with `ShowReportDiagnosticsSection` on by
default; from 3.21.0 to 4.x, its Report diagnostics section when that option asked for it), except a failed
append: the run appends its line to the ledger after those files are written.

| Kind | When |
|---|---|
| `HistoryUnavailable` | no ledger could be found, the file declares a newer format, it stayed locked past the retry budget, a companion file beside it could not be read, or the append failed; the message names what to do |
| `HistoryPartialRun` | the run was recorded as partial by `HistoryPartialThreshold` |
| `HistoryShapeTemplate` | a `HistoryShapeTemplates` rule did not compile or timed out, and was skipped (3.25.0), or holds a `%XX` escape, where the path it is matched against is unescaped (5.17.0) |
| `HistoryLedgerDamaged` | lines were skipped; `kronikol history verify` names them |

`kronikol history doctor` prints one page on the ledger itself — where it is and what
`KRONIKOL_HISTORY` says, format and generator, damaged lines, suites and streams, runs recorded without
a suite, the `merge=union` attribute, expired quarantine entries — and exits 1 when anything needs a
hand.

### Structured diagnostics (`IngestResult.Diagnostics`)

**Added in v3.0.45**

`ReportDiagnostics.Analyse()` produces human-readable strings for the console. Alongside it there is now a **machine-readable** channel for the things a host wants to act on — a dashboard that shows per-scenario counts, a CI summary that states them, a live bar that asserts they are zero.

`IngestPipeline.Run` returns them on `IngestResult.Diagnostics`, a read-only list of `DiagnosticEntry(Kind, Message, ScenarioId?)`, and `kronikol ingest` prints them:

| `DiagnosticKind` | Raised when |
|---|---|
| `MalformedLine` | A capture line could not be parsed and was skipped (file, line number, first 80 characters). |
| `RenderFailure` | A diagram could not be produced or rendered; that scenario shows a red placeholder note instead. |
| `OutputFailure` | One report output (an HTML file, a data file, the component diagram) failed; the others were still written. |
| `StepsNotStartingWithCapital` | Step or assertion labels that still do not read as sentences, with the first five examples. |
| `UnattributedInteractions` | How many records could not be attributed to a test. From 4.12.2 an in-process run records it too, for calls under a test id that no scenario has: the message counts the calls and the ids and names the id with the most calls. Since 4.14.11 that count leaves out calls the tracking ignores (the ignore header, or a set-up call under `TrackDuringSetup = false`) and records with no test id, which `kronikol ingest` reports in an entry of its own. |
| `DroppedUnattributed` | How many records `IngestRequest.DropUnattributed` discarded. |
| `AttachmentFailure` | Attachments the report does not hold: not found, there when attached and gone, not copied, a path not usable here, a Cucumber body that could not be written; and files that changed after they were attached. One entry per report, which leads with the count and names the first five paths, so `kronikol query`'s `!` line shows the count (4.27.2). Also a file `--clean-attachments` could not delete. |
| `DroppedOutsideRunWindow` | How many records lay before the run began or after it ended (`DropOutsideRunWindow`) that no window the host declared explains (`SetupWindow`, `OtherRunWindows`, 5.3.0). |
| `TitlesNotStartingWithCapital` | Feature/rule/scenario titles that still start with a lower-case letter. |
| `CaptureDegraded` | A **capture component** — a tap, a sink — lost or skipped data: a decoder that gave up on a connection, an oversize payload streamed past as a preview, export payloads dropped or refused; or a tap could not carry traffic, which its caller saw too: a forward or a connect to the real service that failed, an accept that failed, a connection the reaper closed, a caller or a pair cut by a time limit (each tap's page lists its lines). Raised by the host, not by the ingest — see [Host diagnostics](#host-diagnostics-ingestrequesthostdiagnostics). |
| `StepAttributionMismatch` | A step delimiter in the log stream did not match the step it should have opened, as with a bar a hook drew, so the interactions up to the next delimiter that does match carry no `stepPath`. Kronikol leaves the field empty rather than attributing a call to the wrong step. Work on a background thread does not cause this: a record that enqueues after the following step's delimiter changes no delimiter, and reads the following step. Before 5.28.5 this reached no output: from it on, the entry is in the data file, `summary` and `run.degraded`, on every `query` answer as a `!` line, and on the labs page. Only steps read against their bars can record it (an ingest, steps built by hand, or steps an adapter could only pair by position), as a step paired by the frame it opened names its own calls. |
| `ResultDefaulted` | A scenario's result is a default, not a verdict: a test that started and never ended in a capture `kronikol ingest` read, which takes `ResultWhenUnknown` (`Passed` by default), or, since 4.11.1, a test on xUnit v2's collection-fixture path, which sees no results. The message says how many and `Failures.md` warns of it; since 4.11.1 the specifications are written blank. |
| `BackgroundCalls` | Interactions captured under a scenario's identity after that scenario had ended (3.17.0): the test host's hosted services, timers and consumers still running with the identity the test's context handed them. One entry per scenario, saying how many; the calls are listed in the report's `background` block. |
| `HistoryUnavailable` | Cross-run history was not read or not written: no ledger found, a newer format, a lock held past the retries, or a companion file that could not be read. The message says what to do. |
| `HistoryPartialRun` | The run lacked more than `HistoryPartialThreshold` of the previous run's scenarios and was recorded as partial. |
| `HistoryLedgerDamaged` | Lines of the history ledger could not be parsed and were skipped; `kronikol history verify` says which. |
| `HistoryShapeTemplate` | A `HistoryShapeTemplates` rule did not compile, or timed out, and was skipped; or it holds a `%XX` escape, where the path it is matched against is unescaped (5.17.0). |
| `ReportRotationFailed` | The previous run's files could not be moved to `runs/<run>/` before this run wrote (3.27.0): a report a reader holds open, a read-only file this process cannot write, a `runs` that is not a directory; or a kept run past `KeepRuns` could not be removed. The message names the file. The run itself is unaffected: it overwrites the previous run's files as it always did, and anything already staged was moved back. See [Generated Reports](Generated-Reports#earlier-runs-runjson-and-runs). |
| `OptionNotApplied` | An option was set that the run's configuration ignores (3.30.0). Today that is a PlantUML theme (`PlantUmlTheme`, or `ComponentDiagramOptions.PlantUmlTheme` when the component diagram is generated) under `PlantUmlRendering.BrowserJs` or `NodeJs`: both load the engine without its theme bundle, so every diagram is drawn unthemed. The message names the option, its value and the mode, and the run also prints it as a `⚠ WARNING:` console line. The run is otherwise unaffected. And `WriteQueryScript` where the reports directory is inside a C# project's folder, outside its `bin`, its `obj` and any folder whose name starts with a dot (3.32.0): the project would compile a `query.cs` written there, so none is, and the message names the project file and both ways out (`bin` or `obj`, or a dot-folder such as `.logs/kronikol/`). |
| `Other` | Anything without a dedicated kind yet. |

```csharp
var result = IngestPipeline.Run(request);
foreach (var entry in result.Diagnostics)
    Console.WriteLine(entry);            // "RenderFailure [abc123]: Rendering the diagram locally failed: TimeoutException: …"

var lowercase = result.Diagnostics.Count(d => d.Kind == DiagnosticKind.StepsNotStartingWithCapital);
```

An empty list is the happy path. **Report generation is diagnostics, never a reason for a run to fail**: a diagram that cannot be rendered, an output that cannot be written and a torn capture line are all recorded and stepped over, so a partial report always beats no report. A host generating a report of its own can collect the same entries:

```csharp
var collector = new ReportDiagnosticsCollector();
using (ReportDiagnosticsScope.Begin(collector))
    ReportGenerator.CreateStandardReportsWithDiagrams(features, start, end, options);
var entries = collector.Entries;
```

The scope is an `AsyncLocal`, so it flows into the parallel output workers and two generations running at once in one process keep their diagnostics apart.

### Host diagnostics (`IngestRequest.HostDiagnostics`)

**Added in v3.0.45**

The ingest can only report what it sees. A host often knows more — above all the **capture health** of the components that produced the files: a `TcpTap` whose RESP decoder hit the buffer cap and stopped decoding one connection (every Redis arrow after that moment is missing, and the capture file looks perfectly healthy), an `OtlpTap` that dropped export payloads because its queue was full, a `ProxyTap` that answered `502` because the upstream was down. `IngestRequest.HostDiagnostics` is how that knowledge gets into the report:

```csharp
var result = IngestPipeline.Run(new IngestRequest
{
    InteractionFiles = captures,
    TestsFile = tests,
    Options = options,
    // One CaptureDegraded entry per non-zero problem counter, worded for a report reader — or anything else.
    HostDiagnostics = [.. redisTap.Diagnostics(), .. mongoTap.Diagnostics(), .. otlpTap.Diagnostics(), .. otlpExportSink.Diagnostics(), .. proxyTaps.SelectMany(t => t.Diagnostics())],
});
```

Every capture component exposes the same surface — `TcpTap.Diagnostics()`, `ProxyTap.Diagnostics()`, `OtlpTap.Diagnostics()`, and (3.0.60+) `OtlpExportSink.Diagnostics()` → `IReadOnlyList<DiagnosticEntry>`, empty while healthy — so a host can collect them all the same way. `ProxyTap`'s entry for requests it could not forward leaves out a caller that hangs up before its request has arrived whole, since nothing was forwarded (4.19.2). The entries are carried **verbatim** and land in four places:

1. **`IngestResult.Diagnostics`** — first, ahead of what the ingest itself records, so `kronikol ingest` prints them and a dashboard sees them with everything else.
2. **The labs page beside the report**, `TestRunReport.labs.html` (4.6.0; see [Generated Reports](Generated-Reports#testrunreportlabshtml)): an open **"Report diagnostics"** list, `Report diagnostics (3: CaptureDegraded ×2, MalformedLine)`, one line per entry with a kind badge (amber for `CaptureDegraded`, red for render/output/attachment failures), the message and the scenario id when there is one. It shows *every* diagnostic recorded before the outputs are written (host entries, skipped lines, diagram render failures), and the page is written whenever there is one, unless `GenerateLabsReport = false`. With the JSON below, this is where to look when arrows are missing and the report is quiet.
3. **`TestRunReport.html`**, as its **Diagnostics** tab (5.0.0): the same list, open in its tab, with the count of
   entries on the tab, on a card in the report's light or dark theme, a degraded capture in amber (`CaptureDegraded`), a
   render, output or attachment failure in red, and every other kind neutral. There is no tab when there are no entries.
   `ShowReportDiagnosticsSection` is on by default from 5.0.0; `false` leaves the tab out, and so does `kronikol ingest
   --no-diagnostics-section` on the CLI. From 3.21.0 to 4.x the option was off by default, because the list was a
   collapsed block under the summary, after the failure clusters, and on a healthy run a line of noise above the
   features; `ReportToggleDefaults.DiagnosticsOpen` set whether it started open, and has nothing to open in the tab.
4. **`TestRunReport.json`** (and the mergeable JSON) — a top-level `diagnostics` array of `{ "kind", "message", "scenarioId" }`; `TestRunReport.schema.json` describes it (`$defs/diagnostic`, `kind` an enum of the `DiagnosticKind` names). Empty array when nothing was recorded.

The CLI form is `kronikol ingest --diagnostic "<kind>:<message>"` (repeatable; the kind is a `DiagnosticKind`
name, and anything else, or no colon, counts as `Other`). The report's Diagnostics tab shows the entries by default
(5.0.0), and `--no-diagnostics-section` leaves the tab out. `--diagnostics-section`, which from 3.21.0 to 4.x drew
the block in `TestRunReport.html`, is the default now and is still taken, so a 4.x command line runs unchanged:

```bash
kronikol ingest ./captures --tests ./captures/tests.ndjson \
  --diagnostic "CaptureDegraded:tap-di-redis: decoding disabled on 1 connection; Redis arrows after 14:03:35Z missing"
```

Nothing changes when the list is empty: no host entries on the labs page or in the report, an empty `diagnostics` array in the JSON, `IngestResult.Diagnostics` exactly as before. The lesson behind the feature: *when arrows are missing, check the capture component's counters before reasoning about the app — and a capture give-up must be a report diagnostic, never only a log line.*

---

## Activity Source Discovery

`ActivitySourceDiscovery.GetDiscoveredSources()` returns a dictionary of all `ActivitySource` names that produced spans during the test run, with their span counts:

```csharp
var sources = ActivitySourceDiscovery.GetDiscoveredSources();
// e.g. { "Microsoft.AspNetCore": 42, "System.Net.Http": 38, "MyApi.Services": 15 }
```

This is useful for:

- **Identifying which sources are producing spans** — Helps you decide which to include/exclude via `InternalFlowSpanGranularity` and, under `Manual`, `ReportConfigurationOptions.InternalFlowActivitySources`.
- **Verifying custom sources are being captured** — The listener hears every source but the runtime's connection-level ones, so a custom `ActivitySource` that doesn't appear stopped no span in the process: check that its spans are started while the listener runs (`StartActivity` returns null when nothing listens) and stopped.
- **Understanding span volume** — High span counts from a single source may indicate noisy instrumentation that could be filtered.

---

## InternalFlowSpanStore.Complete()

When creating manual spans (e.g. inside a `TrackingProxy` or custom tracking code), use `InternalFlowSpanStore.Complete(activity)` as a one-liner to stop and store the span:

```csharp
var activity = new ActivitySource("MySource").StartActivity("MyOperation");
try
{
    // ... do work ...
}
finally
{
    InternalFlowSpanStore.Complete(activity);
}
```

`Complete()` is null-safe — it does nothing if the activity is `null`. If the activity hasn't been stopped, it calls `Stop()` before adding it to the store. Since 4.16.1, completing a span that is not the current one leaves `Activity.Current` as it was; `Stop()` alone makes the span's parent current in whatever flow calls it.

---

## Empty Diagram Diagnostics

When `InternalFlowNoDataBehavior` is set to `ShowMessage` (the default is `HideLink`, which leaves such an arrow unlinked), a segment with no captured spans shows "No internal activity captured for this segment" and, under **Diagnostic info**:

- The number of spans in `InternalFlowSpanStore`, across the whole process
- The current `InternalFlowSpanGranularity` setting
- The configured `InternalFlowActivitySources`, or a warning when the granularity is `Manual` and none are configured
- Common causes: an `ActivityListener` not registered for the expected source, `Activity.Stop()` not called before `InternalFlowSpanStore.Add()`, or the wrong `InternalFlowSpanGranularity` for your setup

The popup shows this as a list from 3.35.1; before, it showed the message's markup as text.

This makes it much easier to diagnose why a particular popup has no internal flow content.

---

## RequestResponseLogger.LogPair()

`LogPair()` is a convenience method that logs a matched request/response pair in a single call, automatically generating `TraceId` and `RequestResponseId` values:

```csharp
RequestResponseLogger.LogPair(
    testName: "My test",
    testId: "test-123",
    method: "Cache Get",                    // OneOf<HttpMethod, string>
    uri: new Uri("redis://cache/my-key"),
    serviceName: "Redis Cache",
    callerName: "My Service",
    requestContent: "GET my-key",
    responseContent: "{\"value\": 42}",
    statusCode: HttpStatusCode.OK,
    dependencyCategory: DependencyCategories.Redis  // optional — controls participant shape/colour
);
```

The optional `dependencyCategory` parameter (v2.28.21+) accepts a value from `DependencyCategories` and controls how the target participant renders in sequence diagrams. For example, passing `DependencyCategories.Redis` renders the participant with the cache shape and colour, while omitting it (or passing `null`) renders a generic entity.

This is equivalent to calling `RequestResponseLogger.Log()` twice (once for Request, once for Response) with matching identifiers and timestamps. It's the recommended approach for custom dependency tracking when you already have both the request and response data available.

See [[Tracking Custom Dependencies]] for the full manual approach when you need more control (e.g. different timestamps for request vs response, custom headers, or `TrackingIgnore` support).

---

## Flame Chart Zoom

Flame charts in internal flow popups and whole-test flow sections now support interactive zoom:

| Action | Effect |
|---|---|
| **Click a bar** | Zooms into that span's time range (with 5% padding) |
| **Double-click anywhere** | Resets to the full view |

When zoomed, a hint banner appears: "🔍 Zoomed — double-click to reset"

Tooltips on each bar now include:
- Activity source name (e.g. `[Microsoft.AspNetCore]`)
- Span display name
- Duration in milliseconds
- Percentage of total duration

---

## TrackingComponentRegistry

All tracking components (`TestTrackingMessageHandler`, `SqlTrackingInterceptor`, `CosmosTrackingMessageHandler`, `BlobTrackingMessageHandler`, `BigQueryTrackingMessageHandler`, `RedisTracker`) auto-register with `TrackingComponentRegistry` when constructed. This enables automated detection of misconfigured components that were wired up but never processed any traffic.

### Automatic Warnings

When `ReportDiagnostics.Analyse()` runs at report generation time, it automatically checks for unused tracking components and produces console warnings:

```
Warning: 1 tracking component(s) were registered but never invoked: SqlTrackingInterceptor (Identity Database).
This usually means the component was added to the wrong pipeline or options. Enable DiagnosticMode for details.
```

This happens automatically — no extra code needed. The warning is informational only and **never throws or fails tests**.

### Diagnostic Report Details

When `DiagnosticMode=true`, the HTML diagnostic report includes a dedicated **Tracking Components** section with:

- A **grouped table** of all registered components — instances with the same `ComponentName` are aggregated into a single row showing total invocations, instance count, and active count. Multiple instances (common with `ICollectionFixture` patterns) are shown with an expandable `<details>` element for per-instance breakdown.
- An **HttpContextAccessor** column counting the instances of each component that hold an `IHttpContextAccessor`, as the Active column counts invoked ones: `✓ 2 of 2` when every instance has one; `⚠ 0 of 2` when none has one and the component was invoked, since it cannot read the identity of the request a host is serving; a plain `1 of 2` when some have one, since a test-side client without one is normal; and `—` when none has one and none was invoked. The instance list of a group shows each instance's accessor. The column says only that an accessor is held: a test-side client given a host's accessor counts, though no request is current where it runs. Until 4.12.1 the cell read one arbitrary instance and showed `✓ configured` or `⚠ null`.
- **Smart "never invoked" warnings** that distinguish between:
  - **Fully inactive types** (0 invocations across ALL instances) — likely a real misconfiguration
  - **Partially inactive types** (some instances active, others not) — typically expected when using collection fixtures with uneven test distribution
- **Unmatched HTTP Client Names** section — shows `clientName` values passed to `TestTrackingMessageHandler` that didn't match any key in `ClientNamesToServiceNames`, along with request counts and a fix suggestion.
- Troubleshooting hints for common causes (EF Core `DbContextOptions<T>` mismatch, incorrect HttpClient registration, untracked Redis IDatabase)

### Inspect Programmatically

```csharp
// All registered components
var all = TrackingComponentRegistry.GetRegisteredComponents();

// Only unused components
var unused = TrackingComponentRegistry.GetUnusedComponents();

// Individual component properties (via ITrackingComponent interface)
foreach (var c in all)
{
    Console.WriteLine($"{c.ComponentName}: invoked={c.WasInvoked}, count={c.InvocationCount}");
}
```

### Reset Between Runs

Call `Clear()` alongside `RequestResponseLogger.Clear()`:

```csharp
RequestResponseLogger.Clear();
TrackingComponentRegistry.Clear();
```

### ITrackingComponent Interface

All tracking components implement this interface:

```csharp
public interface ITrackingComponent
{
    string ComponentName { get; }     // e.g. "SqlTrackingInterceptor (Identity Database)"
    bool WasInvoked { get; }          // true after first request/command
    int InvocationCount { get; }      // total requests/commands processed
    bool HasHttpContextAccessor => false; // true when IHttpContextAccessor is configured
}
```

---

## Common Issues: Missing Dependencies in Diagrams

### gRPC dependency not appearing in per-test reports

**Symptom:** `GrpcTrackingInterceptor` is registered and `WasInvoked` is `true`, but gRPC calls don't appear in per-test diagrams. They are logged at all only when `RequestResponseLogger.CaptureBackground` is on, as background calls under the "Unknown" test identity.

**Cause:** The gRPC client runs inside the SUT's request pipeline (on a worker thread), and `CurrentTestInfoFetcher` cannot resolve the test framework's execution context from that thread. Without `HttpContextAccessor`, the interceptor cannot read the identity headers of the request being served; the delegate throws, the exception is caught, and the resolver tries a `TestIdentityScope` and the global fallback. When neither names a test, the call is not logged, unless `RequestResponseLogger.CaptureBackground` is on, when it is kept under the background identity (attribution `None`, or `Detached` in a detached flow) and appears in no scenario. A host that registers `AddTestTrackingContextPropagation()` begins a scope from the headers of each request it serves, so there the call lands in the scenario without an accessor and lacks only the request's Kronikol trace id.

**Fix (v2.26.1+):** Use `AddTrackedGrpcClient<TClient>()` which **auto-resolves** `IHttpContextAccessor` from DI:

```csharp
services.RemoveAll<MyGrpcClient>();
services.AddTrackedGrpcClient<MyGrpcClient>(
    handler,
    new Uri("http://localhost"),
    opts =>
    {
        opts.ServiceName = "My gRPC Service";
        opts.CallerName = "My API";
        opts.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
        // HttpContextAccessor auto-resolved from DI — no manual wiring needed
    });
```

**Fix (v2.25.2):** Set `HttpContextAccessor` manually on `GrpcTrackingOptions`:

```csharp
services.AddSingleton(sp =>
{
    var options = new GrpcTrackingOptions
    {
        ServiceName = "My gRPC Service",
        CallerName = "My API",
        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
        HttpContextAccessor = sp.GetRequiredService<IHttpContextAccessor>()
    };
    // ...
});
```

See [[Integration Grpc Extension › Dual-Resolution Test Identity (HttpContextAccessor)|Integration-Grpc-Extension#dual-resolution-test-identity-httpcontextaccessor]] for the full explanation.

### Spanner gRPC interceptor not appearing in per-test reports

**Symptom:** `WithTestTracking()` is called on `SpannerConnectionStringBuilder` and the interceptor fires (Spanner operations execute successfully), but they don't appear in per-test diagrams.

**Cause:** The Spanner gRPC interceptor runs inside the SUT's request pipeline (on a thread spawned by the TestServer), and `AsyncLocal`-based `CurrentTestInfoFetcher` cannot resolve test identity from that thread. This is particularly common with `WebApplicationFactory` scenarios using `Spanner.InMemoryEmulator`.

**Fix (v2.27.3+):** Pass `IHttpContextAccessor` to the `WithTestTracking()` overload. Create the builder inside a DI factory lambda so the accessor is available:

```csharp
services.AddSingleton<ISpannerConnectionFactory>(sp =>
{
    var httpContextAccessor = sp.GetService<IHttpContextAccessor>();
    var builder = new SpannerConnectionStringBuilder { DataSource = "..." }
        .WithTestTracking(trackingOptions, httpContextAccessor);
    return new MyConnectionFactory(builder);
});
```

See [[Integration Spanner Extension › DI Setup (WebApplicationFactory)|Integration-Spanner-Extension#di-setup-webapplicationfactory]] for the full example.

### Other dependencies not appearing in per-test reports

**Symptom:** An extension tracker is registered and `WasInvoked` is `true`, but calls don't appear in per-test diagrams. They are logged at all only when `RequestResponseLogger.CaptureBackground` is on, as background calls under the "Unknown" test identity.

**Cause:** Same as gRPC above — the tracker runs inside the SUT's request pipeline (on a worker thread), and `CurrentTestInfoFetcher` cannot resolve the test framework's execution context from that thread.

**Fix:** every extension options class with a `CurrentTestInfoFetcher` has an `HttpContextAccessor` property (most since v2.26.3, MongoDB's since 4.10.0, and Kafka's, Bigtable's, Spanner's, MediatR's and EF Core's (`SqlTrackingInterceptorOptions`) since 4.11.0), and DI extensions / convenience methods auto-resolve it from DI. If you use `AddServiceBusTestTracking()`, `AddTrackedGrpcClient<T>()`, `CreateTestTrackingClient()`, or similar DI conveniences, this is handled automatically.

If you construct trackers manually, set `HttpContextAccessor` on the options object:

```csharp
services.AddSingleton(sp =>
{
    var options = new KafkaTrackingOptions
    {
        ServiceName = "Kafka",
        CallerName = "My API",
        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
        HttpContextAccessor = sp.GetRequiredService<IHttpContextAccessor>()
    };
    return new KafkaTracker(options);
});
```

See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

### `CurrentTestInfo.Fetcher` throws `NullReferenceException` on background threads (fixed in v2.27.10)

**Symptom:** Tests fail with `NullReferenceException` when `CurrentTestInfo.Fetcher` is invoked outside of a test execution context — e.g. during hosted service processing, background threads, or Service Bus message handlers. This could crash event handlers (like `BeforePublish`/`AfterPublish` on `MessageTracker`), causing downstream assertion failures.

**Cause (v2.27.9 and earlier):** `CurrentTestInfo.Fetcher` directly accessed `TestContext.Current.Test` without a null check. Additionally, `MessageTracker.GetTestInfo()` invoked the delegate without exception handling (unlike all other extensions, which route through `TestInfoResolver.Resolve()`).

**Fix:** Upgrade to **v2.27.10+**. Both issues are resolved:
1. All 8 framework `CurrentTestInfo.Fetcher` implementations stopped dereferencing a missing test context. v2.27.10 made them return `("Unknown", "unknown")`; since v2.28.22 they throw `InvalidOperationException`, which every tracker catches before it tries the next level (xUnit v2's and NUnit's since 4.13.1: see the next entry)
2. `MessageTracker.GetTestInfo()` wraps the delegate call in a try-catch, matching all other extensions

### Calls made outside a test are missing, and a scope or fallback does not bring them back (xUnit v2 and NUnit, fixed in 4.13.1)

**Symptom:** Calls made outside a test appear in no diagram, and wrapping them in `TestIdentityScope.Begin(...)` or setting `TestIdentityScope.GlobalFallback` changes nothing. On xUnit v2 that is a test class's constructor, `InitializeAsync`, `DisposeAsync` and `Dispose`, a fixture, and a thread the test did not start; on NUnit a `[SetUpFixture]`, a fixture's constructor, `[OneTimeSetUp]` and `[OneTimeTearDown]`, and a thread the test did not start. At `normal` console verbosity the run prints `Warning: N orphaned test ID(s) in logs do not match any feature scenario.`; at `dotnet test`'s default verbosity it prints nothing.

**Cause (before 4.13.1):** those adapters' fetchers answered outside a test with an id no scenario owns instead of throwing: xUnit v2 a new random id on every call, NUnit the fixture's id or an ad hoc one. The resolver took it for the test, so it never reached the scope, the global fallback or the background, and the report dropped the call. The id also travelled on: in the `test-tracking-current-test-id` header to the service, on Kafka messages, and as the owner of a document the call wrote.

**Fix:** upgrade to 4.13.1. Such calls now go to a `TestIdentityScope` or the global fallback when one names a test, and are otherwise background calls: dropped, or listed under Background calls with `RequestResponseLogger.CaptureBackground` on. A `GlobalFallback` left set by an earlier test catches them too, so clear it in teardown. Calls a `DeferredLogFlushHandler` holds now wait for the first call made inside a test, as on the other frameworks. Calls made inside a test are unaffected.

### A call an event consumer makes is missing, and the run reports orphaned test ids

**Symptom:** A test publishes an event inside `TestIdentityScope.Begin(...)` and an in-process consumer handles it, but one of the consumer's calls is in no diagram, often its call to another service over HTTP, while its other calls are drawn. The run records an `UnattributedInteractions` diagnostic ("N calls carried a test id that no scenario of this run has"), and at `normal` console verbosity it prints `Warning: N orphaned test ID(s) in logs do not match any feature scenario.`

**Cause:** the scope was given an id that is not the test's: a request id, a correlation id, or a name made up for the flow. With no request in flight, a tracker that has a `CurrentTestInfoFetcher` asks the test framework before it reads the scope, finds the test and draws the call. A tracker without one, such as a `TestTrackingMessageHandler` created with only `FixedNameForReceivingService` and `CallerName`, reads the scope and logs the call under its id, which no scenario has. A `kronikol-test-id` message header or a `test-tracking-current-test-id` request header set to such an id does the same wherever it is read.

**Fix:** give the scope the test's own name and id, from your adapter's `CurrentTestInfo.Fetcher`, and write the same pair into any test-id header:

```csharp
var (name, id) = CurrentTestInfo.Fetcher();
using (TestIdentityScope.Begin(name, id))
{
    store.Add(message); // the consumer handles it on this flow
}
```

If the code also read the scope's id for something else, such as the key a fake files the requests it receives under, keep that id in an `AsyncLocal<string>` of its own. From 4.26.9 the diagnostic names this cause.

---

## Troubleshooting

### Empty report — tests pass but no diagrams generated

**Symptom:** Report HTML is generated but shows 0 scenarios, or "No test results found".

**Cause:** `DiagrammedTestRun.TestContexts.Enqueue(TestContext.Current)` is not being called in the test's `DisposeAsync()`.

**Fix:** Ensure every test class (or its base class) calls this in `DisposeAsync()`:

```csharp
public ValueTask DisposeAsync()
{
    DiagrammedTestRun.TestContexts.Enqueue(TestContext.Current);
    return ValueTask.CompletedTask;
}
```

**Verify (v2.28.13+):** When logs exist but no test contexts are enqueued, a prominent console warning is now emitted automatically:

```
⚠ WARNING: No test contexts were enqueued, but tracking logs exist.
```

If using `DiagnosticMode = true`, the diagnostic report is still generated even when features are empty, so you can inspect what was tracked.

### Large number of "Unknown" tracking entries

**Symptom:** The Diagnostic Report shows thousands of entries attributed to `Unknown / unknown`.

**Root cause:** Background threads where `TestContext.Current.Test` is `null`.

**Common sources:**
- Cosmos DB Change Feed Processor (polls on a background thread)
- Azure Functions timer triggers invoked via `HttpClient.PostAsync()` without tracking headers
- Hosted services (`IHostedService`) running background work
- Event handlers (e.g. `AfterPublish`) firing on thread pool threads
- Read-through cache refresh operations

**Fix:** Use `TestIdentityScope.Begin()` or an instance-scoped `ActiveTestTracker`. See [[Background Thread Correlation]].

### HTTP client calls tracked as "Unknown" despite API tracking working

**Symptom:** Inbound API calls show correctly in diagrams, but outgoing HTTP calls (via typed clients) don't appear, or, with `RequestResponseLogger.CaptureBackground` on, show as "Unknown" background calls.

**Root cause:** `IHttpContextAccessor` not passed to `TestTrackingMessageHandler` when constructing it inside an `IHttpMessageHandlerBuilderFilter`, in a host that does not register `AddTestTrackingContextPropagation()`. On the host's thread such a handler resolves no identity unless a `TestIdentityScope` or the global fallback names a test, so it sends the request untracked (or, with `CaptureBackground` on, logs it under the background identity). A host that registers `AddTestTrackingContextPropagation()` resolves through the scope its middleware begins for each request (attribution `Scope`), so there the calls land in the scenario without an accessor; they lack the request's Kronikol trace id, and `HeadersToForward`, which reads through the accessor, copies nothing.

**Common mistake:**
```csharp
// ❌ Discards service provider — IHttpContextAccessor is null
services.AddSingleton<IHttpMessageHandlerBuilderFilter>(_ =>
    new MyFilter(options));

// ✅ Resolves IHttpContextAccessor from DI
services.AddSingleton<IHttpMessageHandlerBuilderFilter>(sp =>
    new MyFilter(options, sp.GetService<IHttpContextAccessor>()));
```

**Fix:** Use `sp =>` instead of `_ =>` in the factory lambda. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]].

### Service Bus publishes not appearing in diagrams

**Symptom:** Tests that publish Service Bus messages don't show Service Bus in their sequence diagrams.

**Root cause:** Service Bus tracking requires explicit wiring — it's not automatic like HTTP tracking.

**Fix:**
1. Register `TrackMessagesForDiagrams()` in the test host's DI
2. Create a handler that bridges publish events to `MessageTracker`
3. Wire the handler after both hosts are initialised

See [[Service Bus Tracking Patterns]] for the full setup.

### Function trigger operations not attributed to the originating test

**Symptom:** A test triggers an Azure Function, but the Function's Cosmos/HTTP operations show as "Unknown".

**Root cause:** The function trigger call doesn't include test tracking headers, so the Function host's `IHttpContextAccessor` has no tracking context.

**Fix:** Use `HttpRequestMessage` with explicit tracking headers:

```csharp
var request = new HttpRequestMessage(HttpMethod.Post, "/api/functions/MyTrigger")
{
    Content = new StringContent(string.Empty)
};

var (testName, testId) = CurrentTestInfo.Fetcher();
request.Headers.Add("test-tracking-current-test-name", HeaderValue(testName));
request.Headers.Add("test-tracking-current-test-id", HeaderValue(testId));
request.Headers.Add("test-tracking-trace-id", Guid.NewGuid().ToString());

await functionClient.SendAsync(request);
```

`HeaderValue` sends a name that is not plain ASCII in the `UTF-8''` form Kronikol's readers decode: see [[HTTP Tracking Setup › Header values|HTTP-Tracking-Setup#header-values]].

Or use `TestIdentityScope.Begin()` — see [[Background Thread Correlation]].

### All CosmosDB operations show as "Unknown"

**Symptom:** The diagnostic report shows CosmosDB entries but they're all attributed to "Unknown" rather than individual tests.

**Cause:** The handler captured a null `HttpContextAccessor` at construction time because DI wasn't yet available.

**Fix:** Use the `LazyHttpContextAccessor` pattern — assign a wrapper to `options.HttpContextAccessor` before building the Cosmos client, then wire the real `IHttpContextAccessor` after `WebApplicationFactory` initialisation. See [[Background Thread Correlation › LazyHttpContextAccessor Pattern|Background-Thread-Correlation#lazyhttpcontextaccessor-pattern]].

### HTTP dependency tracked but with wrong service name

**Symptom:** An outgoing HTTP call appears in the diagram but labelled by its host and port (`localhost:5001`, or `payments.example.com:443` for a remote host) instead of a human-readable service name.

**Cause:** `ClientNamesToServiceNames` key doesn't exactly match the HttpClient name. For typed HttpClients (`services.AddHttpClient<PaymentGatewayHttpClient>(...)`), the name is the **full type name** (`"PaymentGatewayHttpClient"`).

**Fix:** Use the exact type name as the dictionary key. See [[HTTP Tracking Setup › ClientNamesToServiceNames — Matching Semantics|HTTP-Tracking-Setup#clientnamestoservicenames--matching-semantics]].

### Is the report rendering in worker mode?

**Symptom:** Diagrams render slowly, or you want to confirm the Web Worker rendering path (3.0.45+) is actually in use.

**Check:** Open the browser console on the generated report and inspect `window.__kronikolRender`. `mode` says `'worker'` or `'main-thread'` (`'starting'` while undecided, and `'idle'` on a page drawn when it was written until a view first asks for the engine, since 3.31.8), `workers` says how many workers are live, and `fallbackReason` says why the shim fell back to main-thread rendering (Workers, `fetch`, Blob URLs or `OffscreenCanvas` unavailable, `BrowserRenderWorkers = 0`, or an engine that could not be fetched) or why no engine runs at all. `engineIntegrity` and `vizIntegrity` (3.31.1) say whether each engine file matched its known hash: `'verified'`, `'mismatch'`, or `null` before the file arrives and when it could not be fetched. On `'mismatch'` for `plantuml.js`, every diagram says `engine integrity check failed` and `mode` stays `'starting'`: something between the viewer and the CDN changed the file, usually a proxy or a captive portal. On `'mismatch'` for `viz-global.js` only Graphviz is lost: sequence diagrams draw, and the engine lays a component diagram out with its Smetana port. See [[PlantUML Browser Rendering › Engine integrity|PlantUML-Browser-Rendering#engine-integrity-3311]]. `webAssembly` (3.31.3) is `false` where no WebAssembly module compiles (V8's `--jitless`, a content security policy without `'wasm-unsafe-eval'`, a browser setting that turns it off). Graphviz is then not loaded, a component diagram is drawn by Smetana with the same components and edges in another layout, and the console says why. See [[PlantUML Browser Rendering › Without WebAssembly|PlantUML-Browser-Rendering#without-webassembly-3313]]. `engine` (5.0.0) says which engine draws, `'wasm'` or `'js'`; `engineProblem` why the page is not on the Wasm engine (no Wasm GC, a policy without `'unsafe-eval'`, the main thread, or a Wasm engine that did not start); and `workerCrashes` how many workers an error took down while they drew. See [[PlantUML Browser Rendering › The Wasm engine|PlantUML-Browser-Rendering#the-wasm-engine-500]].
