The `Kronikol.Extensions.Otlp` package also works in the **outbound** direction: it exports Kronikol's captured interactions as **OpenTelemetry spans over OTLP/HTTP**, so the traffic only Kronikol can see — proxy-tap and TCP-tap hops from services that emit no telemetry, handler-captured calls with exact test attribution — appears in Tempo, Jaeger or any collector *next to* the application's real traces. It is the outbound twin of the same package's receiver-tee ([[Integration Otlp Extension]]).

Three layers, each useful alone:

| Layer | Type / verb | When |
|---|---|---|
| Batch push | `OtlpExporter` | At the end of a run, from the in-process store or any list of logs — the primary mode; test suites are batch-shaped |
| Streaming sink | `OtlpExportSink : IRequestResponseSink` | Live tap topologies — compose onto a `ProxyTap`/`TcpTap`/`OtlpTap` `Sink` |
| CLI | `kronikol export` | Post-hoc, from NDJSON capture files, in any language's pipeline |

> **Looking for CTRF?** It is a different verb. `kronikol export` pushes live spans to a collector;
> `kronikol ctrf` converts a finished `TestRunReport.json` into a
> [Common Test Report Format](https://ctrf.io) document for CI tooling. See
> [Querying Reports](Querying-Reports#a-sibling-verb-kronikol-ctrf).

Under all three sit two pure, public pieces: `OtlpSpanMapper` (`MapAll` / `Map` / `ShouldSkip`) turns captured pairs into `OtlpExportSpan`s (a whole capture maps to an `OtlpExportBatch`: the spans plus the skip and orphan counts), and `OtlpJsonEncoder.Encode` turns spans into the OTLP/JSON document (`ScopeName` / `ScopeVersion` are the scope every exported span carries). Both are usable on their own, offline mapping and golden tests included.

---

## What a call becomes

One request/response pair becomes **one span**: the request supplies the start time and request attributes, the response the end time and status.

| Span field / attribute | Source |
|---|---|
| resource `service.name` | `CallerName` (one `resourceSpans` entry per caller) |
| scope | `Kronikol` + the assembly version |
| span `name` | the Kronikol method label (`GET`, `Find ← Trial`); `CALL` when the record carries no method |
| `kind` | `CLIENT`, or `PRODUCER` when the pair is an event (`MetaType: Event`) |
| `url.full` | `Uri` |
| `http.request.method` | `Method`, when it is an HTTP verb |
| `http.response.status_code` | the numeric `StatusCode`; span status `ERROR` when ≥ 400 (the client-span semconv rule), when the status is the string form of a failure (`Error`, `Failed`, `Timeout`…), or when it is a call that threw, the exception's type behind a bang (`!HttpRequestException`; for Kafka, 4.16.2+, Confluent's error code, `!Local_MsgTimedOut`), whose status message is then the call's `error` (4.3.0+; before, such a span was exported `UNSET` with no message) |
| `db.system.name` | the reverse of the receiver's category mapping (the full list is below the table); omitted for non-database calls |
| `peer.service` | `ServiceName` |
| `kronikol.test.id` / `kronikol.test.name` | `TestId` / `TestName` |
| `kronikol.test.result` | the test's verdict (`Passed`, `Failed`, `Skipped`, `Bypassed`, `SkippedAfterFailure`), **only** when `TestResult` can answer for the test — see [below](#the-verdict-is-not-in-the-capture) |
| `kronikol.phase` | `Phase`, when not `Unknown` |
| `kronikol.dependency.category` | `DependencyCategory`, when set |
| `kronikol.captured.by` | `CapturedBy`, when set |
| `kronikol.request.body` / `kronikol.response.body` | the bodies, **only** with `IncludeBodies = true` (the default is `false`), capped at `BodyAttributeCapBytes` (default 8 KiB; despite the name the cap counts characters, and a capped body ends with an `…truncated (N chars total)` marker) |
| headers | **not exported** (size + secret risk outweigh the value; an allow-list option can be added on demand) |

The `kronikol.*` attribute names are the same vocabulary the taps' own Activities already emit, so everything Kronikol puts on a span reads consistently — with one exception: `kronikol.test.result` has no counterpart on a tap's Activity, because a tap sees a call in flight and no call knows how its test ended.

### The verdict is not in the capture

`kronikol.test.result` is the only attribute that does not come from the captured record, and it cannot: every field on a captured call is written at capture time, while the result exists only once the framework adapter has assembled the run. Nothing a tracker holds could supply it.

The join is free, though — a record's `TestId` **is** its `Scenario.Id` — so a host that has the finished features wires it in one line:

```csharp
var byId = features.SelectMany(f => f.Scenarios).ToDictionary(s => s.Id);
options.TestResult = id => byId.TryGetValue(id, out var scenario) ? scenario.Result.ToString() : null;
```

Return `null` — the default for every id — and the attribute is left off. The values are `ExecutionResult`'s own names, so a span attribute greps against the `result` field in `TestRunReport.json` without translation.

**The streaming sink cannot carry it.** `OtlpExportSink` POSTs on a flush interval while the test is still running, so there is no verdict to look up and the attribute is absent. That is deliberate: holding spans back until one existed would break the rule the sink is built on, that capture never blocks. A run that needs the verdict exports in batch at the end, or through the CLI with `--tests`.

Every database `DependencyCategories` value has a `db.system.name`, and each round-trips through the receiver's mapper: `Redis` → `redis`, `MongoDB` → `mongodb`, `BigQuery` → `bigquery`, `PostgreSQL` → `postgresql`, `MySQL` → `mysql`, `SqlServer` → `mssql`, `SQLite` → `sqlite`, `Oracle` → `oracle`, `Elasticsearch` → `elasticsearch`, `CosmosDB` → `cosmosdb`, `DynamoDB` → `dynamodb`, `Spanner` → `spanner`, `Bigtable` → `bigtable`, `ClickHouse` → `clickhouse`. The generic `Database` and `SQL` categories export as semconv `other_sql`.

**Timestamps are never a reason to drop a record**: a request with no timestamp borrows its response's; a pair with none at all is stamped with the export time and marked `kronikol.times.synthetic = true`.

### Trace identity — one test, one trace

- A captured **W3C trace id always wins** (`ActivityTraceId`/`ActivitySpanId`): those spans land in the *same distributed trace* the system under test emitted, which is the whole point (invariant D4, below). Kafka entries record these from 4.17.0, so exported Kafka spans moved from the per-test trace into the app's trace.
- When no Activity id was captured, the default `TraceIdStrategy.PerTest` derives the trace id deterministically from `TestId` (the `InteractionRecord.ToGuid` recipe — a 32-hex browser-minted test id maps to itself), so **one test renders as one trace** in Tempo/Jaeger. Without this, capture paths that mint a fresh Guid per pair would flood the backend with thousands of single-span traces. `TraceIdStrategy.PerPair` keeps the raw per-pair id for users who want it (`--per-pair-traces` on the CLI); a record whose per-pair `TraceId` is empty still falls back to the `PerTest` derivation.
- The span id is the captured `ActivitySpanId`, else the first 16 hex of `RequestResponseId` — deterministic, so re-exporting produces identical spans. It is the request record's: for a call a host makes over a socket, the span current when the handler saw the call, the host's request span, which the host's other calls under that request carry as well. The transport's own span for the call is on the response record (4.26.5).
- **Exported traces are flat**: no `parentSpanId` is emitted, so a trace is a fan of sibling spans. That is by design, not a bug — inferring parent/child from caller-name chains and interval nesting is a possible future enhancement.

### What is *not* exported

- **Echo suppression (default).** Records with `capturedBy: span` or `wire + span` *came from* the backend's own telemetry via the OTLP tap — re-exporting them would duplicate spans the backend already stores. Opt in with `IncludeSpanSourced` / `--include-span-sourced` if you know the tap was a leaf and the collector never saw them.
- **Always skipped**: diagram marker records (rendering control, not telemetry) and `TrackingIgnore` records.
- A record whose other half never shows up is still exported, as a **zero-duration orphan span** marked `kronikol.orphan = true`. The batch path orphans every unmatched record at the end of the mapping; the streaming sink orphans a response with no buffered request straight away, and a buffered request once `PendingRequestTtl` (default 30 s) lapses. A lone request that carries its own measured `durationMs` (the one-record NDJSON contract) is a complete span, not an orphan.

---

## Batch export

```csharp
using Kronikol.Extensions.Otlp;
using Kronikol.Tracking;

using var exporter = new OtlpExporter(new OtlpExportOptions
{
    Endpoint = new Uri("http://localhost:4318/v1/traces"),
    Headers = { ["authorization"] = $"Bearer {token}" },   // the tap's ExpectedHeaders, in reverse
    Gzip = true,
});

var result = await exporter.ExportAsync(RequestResponseLogger.RequestAndResponseLogs);
// result.SpansExported / SpansFailed / TraceCount / SkippedRecords / OrphanSpans / BatchesSent / BatchesFailed
```

Batches are paged by `BatchMaxSpans` (default 512). A failed batch gets **one immediate re-attempt**, then is counted and logged — never thrown, and no retry loop that would hold a test process open; `result.Success == false` tells you the collector was down.

`OtlpExportOptions.Log` (an `Action<string>`) is where the batch path says *why* a batch failed (the status code or exception, with the attempt number); the CLI wires it to stderr. Whatever it throws is ignored (4.22.2): before, a throw from a refused batch stopped the streaming sink's worker, so nothing after it was exported and every flush waited for ever. Each POST rides a standalone `HttpClient` with a 30 s timeout. Constructing an `OtlpExporter` (or an `OtlpExportSink`) calls `OtlpExportOptions.Validate()` and throws when the options cannot run an exporter: the endpoint must be an absolute http/https URI and every numeric knob positive. Spans you have already mapped yourself (via `OtlpSpanMapper`) go through `OtlpExporter.ExportSpansAsync`, the same paging and retry without the mapping step.

Redaction note: this path is already redacted — `RequestResponseLogger.Redaction` ran when each entry was logged (see [[Capture-Time Redaction]]).

## Streaming sink

For live tap topologies, `OtlpExportSink` streams captures out as they happen. Compose it with the tap's normal sink:

```csharp
var otlp = new OtlpExportSink(new OtlpExportOptions
{
    Endpoint = new Uri("http://localhost:4318/v1/traces"),
    Name = "otlp-export",   // the default; names the sink in diagnostics
});

proxyTapOptions.Sink = new CompositeRequestResponseSink(
    new NdjsonInteractionWriter(".logs/taps/web.ndjson"),   // for kronikol ingest
    otlp);                                                  // and live to the collector

// ... run the tests ...

await otlp.DisposeAsync();   // drains and flushes, orphaning requests that never got a response
```

The same works on `TcpTapOptions.Sink` and `OtlpTapOptions.Sink` (mind the echo: spans an `OtlpTap` captured are suppressed by default, see above). The taps redact via their own hooks (`SecretDenylist`, `Key/Value/DocumentRedaction`) *before* the sink, so what streams out is what they would have stored.

**The sink obeys D3.** `Log()` is a `TryWrite` into a bounded channel (`QueueCapacity`, default 4096) — it never blocks and never throws. A background worker pairs, batches (`BatchMaxSpans` / `FlushInterval`, default 2 s) and POSTs. Drops and delivery failures are counted on public counters (`EntriesDropped`, `RecordsSkipped`, `SpansExported`, `SpansFailed`, `BatchesFailed`, `OrphanSpans`) and surfaced as `DiagnosticKind.CaptureDegraded` entries from `Diagnostics()` — hand them to `IngestRequest.HostDiagnostics` (or `--diagnostic`) so a degraded export is a line in the report, not only in a log. `FlushAsync(timeout)` gives a deterministic flush point (the timeout is optional; on timeout or after disposal it returns quietly, best-effort like everything else on this path); `DisposeAsync()` waits at most `ShutdownTimeout` (default 5 s) before cancelling an in-flight POST, so a hung collector cannot hold the process open.

## CLI: `kronikol export`

```
kronikol export <captures.ndjson>... --otlp <endpoint> [--header k=v]...
                [--tests tests.ndjson]
                [--include-bodies] [--body-cap N] [--include-span-sourced]
                [--per-pair-traces] [--no-redact] [--redact-header h]...
                [--gzip] [--dry-run [--out file.json]]
```

Reads the same NDJSON capture files `kronikol ingest` does and POSTs them as spans. Inputs may be files, directories (searched recursively for `*.ndjson` / `*.jsonl`) or glob patterns; malformed lines are skipped and reported on stderr (the count plus the first few `file:line` references), and batch-failure reasons land on stderr too (the CLI wires `OtlpExportOptions.Log` there). `--dry-run` writes the encoded OTLP/JSON instead of POSTing (to `--out`, else stdout) — testable without a listener, and a handy debug view of exactly what would leave; it needs no `--otlp`, while `--out` is only valid with `--dry-run` (a real export POSTs to the endpoint). `-h` / `--help` prints the full usage. Counts are printed (`spans / traces / skipped / orphans`); exit codes follow `kronikol ingest` (0 success, 1 runtime failure, 2 usage).

`--tests <file>` is how the CLI learns each test's verdict: it reads the run's companion tests NDJSON — the same file `kronikol ingest --tests` takes — and gives every span of a test the `kronikol.test.result` attribute from that test's `end` event. Without it no span claims a verdict, because the interaction capture does not contain one. Status words are mapped through the same table the ingest uses, so a span attribute and the report the same files would produce never disagree; a word the table does not know maps to `Failed`, and the unrecognised words are named on stderr so a producer's typo does not paint spans red in silence. A tests file that sits inside an input directory is not also read as an interaction capture. A missing one exits 1.

**Redaction is per-path, and this is the path that needs it**: batch export from the in-process store was redacted at capture, tap-fed sinks were redacted by the taps — but NDJSON files have had nothing run over them (`RequestResponseLogger.Redaction` applies only on ingest-replay). `kronikol export` therefore applies `CaptureRedaction` itself, default **on**, with `--no-redact` / `--redact-header` mirroring `kronikol ingest` exactly.

---

## Non-interference

The exporter is a **standalone `HttpClient` POSTing OTLP/JSON to a URL**. It never touches the system under test's `TracerProviderBuilder`, never registers processors, never re-emits `Activity` objects and never flips `Activity.Recorded`. Exporting Kronikol's captures cannot change what the observed system emits, samples or reports — it only *adds* spans, under Kronikol's own scope name, to whatever collector you point it at.

Protocol note: the export encoding is OTLP/JSON (`application/json` on `/v1/traces`), which collectors accept alongside protobuf. A hand-rolled protobuf encoder is a possible follow-on if a JSON-rejecting endpoint ever shows up in practice.

## The D-invariants

Two invariants this feature (and the taps) cite by name:

- **D3 — capture never blocks or degrades the observed system.** Every Kronikol capture path hands work to a bounded queue and returns; when the queue is full the newest item is *dropped and counted*, never awaited. A slow report pipeline, a hung collector or a blocked sink can never slow the system under test. The counters surface as `CaptureDegraded` report diagnostics.
- **D4 — real W3C ids are preserved end-to-end.** When a genuine trace/span id was observed (an incoming `traceparent`, a captured Activity, an OTLP span), Kronikol carries it through capture, storage, reports (`activityTraceId`/`activitySpanId` in `TestRunReport.json`) and now export — so Kronikol's view and the backend's view of the same call always cross-link.

## See also

- [[Integration Otlp Extension]] — the inbound direction: the OTLP receiver-tee.
- [[Integration ProxyTap Extension]] / [[Integration TcpTap Extension]] — the taps whose captures this exports.
- [[Ingesting External Captures]] — the NDJSON format the CLI reads.
- [[Capture-Time Redaction]] — what has been redacted where.
