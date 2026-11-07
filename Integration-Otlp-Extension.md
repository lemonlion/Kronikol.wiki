The `Kronikol.Extensions.Otlp` package turns **OpenTelemetry spans into Kronikol interactions**. An `OtlpTap` is an OTLP/HTTP *receiver-tee*: it accepts `POST /v1/traces` exactly as a collector does (protobuf **and** JSON, gzip), optionally forwards the export byte-for-byte to a real collector, and maps the database, HTTP, messaging and RPC **client** spans it recognises to request/response pairs on an `IRequestResponseSink`.

Use it when a hop is already traced but cannot be proxied — an in-process driver that never crosses a socket you control, a compressed or binary protocol, a cloud SDK — and when you want **exact** test attribution: a span carries the W3C trace id, and a browser-driven suite mints the trace id as the test id, so no time-window guessing is needed. The W3C ids this extension produces land on every interaction in `TestRunReport.json` and are followable with `kronikol query trace <report> <trace-id>` — see [Querying-Reports](Querying-Reports).

> **Three capture topologies.** *A*: instrument the system under test (handlers, middleware, the `Kronikol.Extensions.*` client extensions). *B*: [[Integration ProxyTap Extension]] — a transparent HTTP tee on each hop, nothing inside the services changes. *C*: this package — the telemetry the services already export is teed and mapped. All three produce the same `RequestResponseLog` entries and the same reports, and *B* and *C* combine: see [Merging the wire and the span views](#merging-the-wire-and-the-span-views).

---

## Install

```bash
dotnet add package Kronikol.Extensions.Otlp
```

No ASP.NET Core host and no protobuf dependency: the receiver speaks HTTP/1.1 over a plain socket and decodes the OTLP trace schema directly. See [Listening interface](#listening-interface-and-exposure) for why it is not built on `HttpListener`.

---

## How it works

```
                    ┌──────────────► real collector (optional ForwardBaseUri)
services ──OTLP──►  tap :4319
                    └── bounded queue ──► SpanToInteractionMapper ──► IRequestResponseSink
                                                                       (store and/or NDJSON)
```

For every export the tap:

1. **Authenticates** it against `ExpectedHeaders` (a per-start shared secret) as soon as its head is read, before any of its body is read or held. Anything missing or different is answered `401` whatever the export's size, counted in `UnauthenticatedRequests` and its connection closed — never forwarded, never mapped. Before 4.22.2 the tap read the whole body first, so a caller without the secret could make it hold up to `MaxRequestBytes` per connection, and an export without it over that limit was answered `413`.
2. **Queues the payload** on a bounded channel. Queuing never waits: when the queue is full the newest payload is dropped and counted. From 4.18.1 it queues before it answers, so an export the tap has answered is mapped even when the tap is disposed straight after, since disposing drains the queue (before, a tap disposed between the answer and the queuing lost it, and logged a payload dropped at shutdown as a full queue).
3. **Forwards or acknowledges.** With `ForwardBaseUri` set the request goes upstream verbatim — same method, path, headers and body, still gzipped — and the upstream status and body are relayed to the caller. It always goes to `ForwardBaseUri`'s scheme and authority: a target's path and query are kept, an absolute `http` or `https` target is forwarded as its own path, and since 4.19.1 a target with no path (`OPTIONS *`, `CONNECT host:port`, `host/x`) is answered `400`. Without it the tap answers `200` locally with an empty `ExportTraceServiceResponse` (which is zero bytes in protobuf, `{}` in JSON). Decoding and mapping happen on a background worker, so a slow or blocked sink can never slow the exporter down.
4. **Maps each span** it recognises to one Kronikol arrow: request at `startTimeUnixNano`, response at `endTimeUnixNano` (so call-tree ordering and durations work), `TestId` = the trace id, `ActivityTraceId`/`ActivitySpanId` set for cross-linking to Tempo/Jaeger, and `capturedBy: span` stamped on both records.

A request whose body's length cannot be told is refused before any of it is read, and its connection closed: a
`Content-Length` that is not digits alone is answered `400` (4.22.2), and since 4.26.3 a `Transfer-Encoding` that
does not end in `chunked` is answered `400` and one with another coding before `chunked` `501` (read before as no
body, or as chunked, so its bytes were taken for the next request). An empty line before a request line, which a
client may send after a body, is passed over, as HTTP asks.

Spans that are not calls — internal spans, server spans (by default), families excluded by `CaptureKinds` — are counted as ignored and dropped.

---

## Quick start

```csharp
using Kronikol.Extensions.Otlp;

await using var tap = new OtlpTap(new OtlpTapOptions
{
    ListenPort = 4319,
    // ServiceNameMap turns OTel names and peer addresses into diagram participants
    ServiceNameMap = { ["localhost:27099"] = "mongo", ["localhost:6399"] = "redis" },
});
await tap.StartAsync();

// Point an exporter at it:
//   OTEL_EXPORTER_OTLP_TRACES_ENDPOINT=http://localhost:4319/v1/traces
```

A tap starts once and stops when it is disposed: a second `StartAsync` throws `InvalidOperationException`, and one after `DisposeAsync` throws `ObjectDisposedException`. The token given to `StartAsync` aborts a start that has not begun and has no effect after it (4.26.2; before, cancelling it left the tap listening without serving anyone).

### With dependency injection

```csharp
services.AddOtlpTapTestTracking(o =>
{
    o.Name = "tap-otlp";
    o.ListenPort = 4319;
    o.ExpectedHeaders["x-kronikol-tap"] = sharedSecret;   // required off loopback
    o.CaptureKinds.Clear();
    o.CaptureKinds.Add(OtlpCaptureKinds.Db);              // HTTP hops already have proxy taps
    o.ServiceNameMap["localhost:27099"] = "mongo";
    o.Sink = new NdjsonInteractionWriter(".logs/taps/spans.ndjson");
});
```

One `IHostedService` per tap starts it with the host and stops it on shutdown; the taps are resolvable as `IEnumerable<OtlpTap>`.

### In front of a real collector

```csharp
o.ForwardBaseUri = new Uri("http://localhost:4318");   // the tap becomes a tee, not a leaf
```

Nothing downstream changes: Grafana/Tempo see exactly what they saw before.

---

## What a span becomes

`SpanToInteractionMapper` is public and pure — you can map a captured export offline, and it is unit-tested against golden payloads from the Java agent, the Node auto-instrumentations and the .NET SDK.

**Both the deprecated and the stable semantic conventions are accepted**, stable first:

| Stable | Deprecated |
|---|---|
| `db.system.name` | `db.system` |
| `db.query.text` | `db.statement` |
| `db.operation.name` | `db.operation` |
| `db.collection.name` | `db.mongodb.collection` |
| `db.namespace` | `db.name`, `db.redis.database_index` |
| `server.address` / `server.port` | `net.peer.name` / `net.peer.port`, `peer.service` |
| `http.request.method` | `http.method` |
| `url.full` | `http.url` |
| `http.response.status_code` | `http.status_code` |
| `messaging.operation.type` | `messaging.operation` |

| Span | Arrow label (`Method`) | `Uri` | `DependencyCategory` |
|---|---|---|---|
| Redis / Valkey | the command, e.g. `GET` (`(Hit)`/`(Miss)` only when the producer reported a result) | `redis://db{n}/{key}` | `Redis` |
| MongoDB | `Find ← Trial`, `Insert → Trial`, `FindAndModify ↔ Trial` — the same directional arrows [[Integration MongoDB Extension]] draws | `mongodb:///{db}/{collection}` | `MongoDB` |
| Any other `db.system` | `db.operation.name`, else the first SQL verb | `{system}://{server}/{namespace}`, the system in lower case with its underscores and dots as hyphens (`other-sql`; since 5.17.0, where a system holding an underscore gave `http://unknown/`) | `BigQuery`, `PostgreSQL`, `MySQL`, `SqlServer`, … else `Database` |
| HTTP client | the HTTP method | `url.full` | none (plain HTTP service) |
| Messaging (opt-in) | `{operation} {destination}` | `{system}://{broker}/{destination}` | `MessageQueue`, and since 5.28.0 `MetaType: Event` when the call moves a message: by `messaging.operation.type` where it has one (`settle` is a call), else by the span's kind being `PRODUCER` or `CONSUMER` |
| RPC (opt-in) | `{rpc.service}/{rpc.method}` | `{system}://{server}/{service}/{method}` | `gRPC` |

- `Content` on the request is the statement/query, capped at `ContentCapBytes` — **null when the producer does not capture command text**, which is common (several vendor Mongo instrumentations expose no switch for it). That is the fidelity gap the wire tap fills.
- `StatusCode` is the HTTP status when there is one, else `OK`, else `500` with the span's status message as the response body when `status.code = ERROR`. From 5.34.3 the answer of an `ERROR` span also carries the message as its `error`, the reason every failed answer has; a span with no message says so (#232).
- The `(×N)` document count the MongoDB extension shows is **not** derivable from a span and is therefore never shown.
- **Server spans are ignored by default** — in a tapped stack the inbound hop is already captured with bodies, and mapping it too would draw the arrow twice. Set `IncludeServerSpans = true` for a stack with no taps.

### Participant names

`ServiceNameMap` is consulted (case-insensitively) for the caller — the span's `service.name` — and for the receiving side, in this order: `peer.service`, `{server.address}:{server.port}`, `server.address`, the system name (`mongodb`, `redis`, …). Unmapped names are used verbatim, so a map is optional but usually worth setting: `localhost:27099` reads far worse than `mongo`.

---

## `OtlpTapOptions`

| Option | Default | Meaning |
|---|---|---|
| `ListenPort` / `ListenHost` | — / `localhost` | Where the receiver listens. `0` binds a free port (read `OtlpTap.BoundPort`). `localhost` and `127.0.0.1` take both loopbacks (see below). An IPv6 address is shown in brackets in `TracesEndpoint`, and `::` as `localhost` (4.26.2; before, `StartAsync` threw for an IPv6 `ListenHost` after the tap had started serving). |
| `ForwardBaseUri` | `null` | Real collector to tee to, `http` or `https`; `null` answers `200` locally. Since 4.19.1 any other scheme fails at start. |
| `ExpectedHeaders` | empty | Header name → exact value every request must carry; otherwise `401`, decided from the request's head alone (4.22.2). |
| `TracesPath` | `/v1/traces` | The path that is mapped. |
| `MaxRequestBytes` | 32 MiB | Bigger exports are answered `413` (and drained, not buffered). A chunk size past `int` is answered `413` too, and the connection closed, since a chunk that large is not drained (4.19.3). Since 4.22.2 a body is held only as its bytes arrive, never at the length it declares, and an export over the limit whose exporter hangs up before the drain ends is neither answered nor counted. |
| `CallerStallTimeout` | 100 s | From 4.25.0. How long an exporter may move no bytes while it sends a request (its head or its body) or reads its answer before the tap closes its connection; `null` or `Timeout.InfiniteTimeSpan` for none. See [Time limits](#time-limits). |
| `KeepAliveTimeout` | 120 s | From 4.25.0. How long a connection may wait for a request's first byte, the first request's or the next one's, before the tap closes it, writing nothing; `null` or `Timeout.InfiniteTimeSpan` for none. |
| `QueueCapacity` | `256` | Export payloads that may wait to be mapped; the newest is dropped when full. |
| `Sink` | `RequestResponseLoggerSink.Instance` | Where mapped interactions go. |
| `Phase` | `Unknown` | `TestPhase` stamped on entries. |
| `ServiceNameMap` | empty | OTel name / peer address → diagram participant. |
| `CaptureKinds` | `db`, `http` | Span families to map (`OtlpCaptureKinds`: `db`, `http`, `messaging`, `rpc`). |
| `IncludeServerSpans` | `false` | Also map `SERVER` spans. |
| `AttributeByTraceId` | `true` | `testId = traceId` — the exact-attribution path. |
| `KnownTestIds` | `null` | `Func<string,bool>`; return false to send a trace to `FallbackTestId`. |
| `FallbackTestId` / `FallbackTestName` | `null` / `Unknown` | Where non-test traffic lands (pair with `kronikol ingest --fold-unknown`). |
| `ContentCapBytes` | `65536` | Statement/query truncation. A negative cap fails at start (4.22.2). |
| `DefaultCallerName` | `unknown-service` | Used when a span has no `service.name`. |
| `Log` / `Name` | `null` | Diagnostics callback and display name. Whatever the callback throws is ignored (4.22.2), so one bound to a test's output that has ended changes nothing the tap does. |

Counters on the tap: `RequestsReceived`, `SpansReceived`, `SpansMapped`, `SpansIgnored`, `PayloadsDropped`, `PayloadsRejected` (answered `413`), `PayloadsFailed` (accepted, then lost decoding, mapping or writing to the sink), `UnauthenticatedRequests`, `ForwardFailures`, `AcceptFailures` (4.22.0), `CallerTimeouts` (4.25.0). `ForwardFailures` counts exports the real collector could not take, answered `502`; since 4.19.3 an exporter that hangs up before its answer, and a tap disposed in the middle of a forward, are not counted. A chunked export cut short or malformed is not received: like a `Content-Length` export cut short, it gets no answer and is neither counted nor mapped (4.19.3). Since 4.22.2 a `Content-Length` must be digits alone: anything else is answered `400 Bad Request`, and digits past what an `int` holds `413` (counted in `PayloadsRejected`). A request carrying both `Transfer-Encoding: chunked` and `Content-Length` is read as chunked, and its connection is closed after the answer. A refusal closes its connection in stages: a FIN, then whatever the exporter still sends read and dropped until it ends or the declared body has come, for at most 5 s without a byte or 30 s in all, so the exporter hears the answer rather than a reset. The stop line written through `Log` names every counter (`PayloadsRejected` and `PayloadsFailed` since 4.22.2). An accept that fails (on Linux, a process out of file descriptors is one cause) is logged and tried again after a pause that starts at 10 ms and doubles up to 1 s, and `Diagnostics()` says how many failed and the first one's cause; before 4.20.3 one failed accept stopped the tap's IPv4 listener for good.

### Time limits

Since **4.25.0** an exporter that stalls is closed, where before it was held, with its socket and what it had sent,
until the tap was disposed.

- A connection waiting for a request's first byte, the first request's or the next one's, is closed after
  `KeepAliveTimeout` (120 s), with nothing written and nothing counted, as an HTTP server closes an idle connection.
  120 s sits above the idle limits of the exporters that would not survive a close racing their next request (.NET
  closes an idle connection at 60 to 75 s and does not retry a POST, Go at 90 s); the clients that keep a connection
  longer check for the close before they reuse it.
- From a request's first byte, an exporter that moves no bytes for `CallerStallTimeout` (100 s) while it sends the
  request, its head or its body, is answered `408 Request Timeout` and its connection closed; the export is not
  received. A stall while the tap drains an export over `MaxRequestBytes`, or inside a chunked body's framing or
  trailers, is the same stall: answered `408` and not counted in `PayloadsRejected`, since its `413` was never sent.
- An exporter that moves no bytes for `CallerStallTimeout` while it reads its answer has its connection closed; its
  export was already received. The tap writes an answer in pieces of at most 16 KiB, each one progress.
- The limits time silence, not a transfer: every read and every write that moves bytes starts the wait again, so a
  slow exporter that keeps moving is never cut. Waiting for a real collector's answer (`ForwardBaseUri`) is not the
  exporter's stall.
- Each stall is counted in `CallerTimeouts`, logged (`otlp-tap exporter stalled 00:01:40 sending an export; not
  received, answered 408 and closed`) and reported by `Diagnostics()` on a `CaptureDegraded` line that says how many
  stalled sending an export and how many reading an answer. A connection closed for idling is not counted, nor one the
  tap's disposal ends.
- No limit fires while a debugger is attached to the tap's process. `null` or `Timeout.InfiniteTimeSpan` turns a limit
  off, and zero or a negative value fails at start.

---

## Listening interface and exposure

A containerised exporter reaching the host through `host.docker.internal` cannot use a loopback-only listener, so the tap supports binding every interface: `ListenHost = "+"` (also `*`, `any`, `0.0.0.0`).

That is why this tap is **not** built on `HttpListener` like [[Integration ProxyTap Extension]]. On Windows, http.sys refuses a non-loopback prefix to a non-elevated process unless a URL ACL exists — `http://+:{port}/` fails with *"Access is denied"* (the fix would be `netsh http add urlacl url=http://+:{port}/ user=…`, run as administrator) and `http://0.0.0.0:{port}/` is not even a valid prefix (*"The request is not supported"*). A plain socket binds `0.0.0.0` with no privileges and registers nothing with http.sys, so a tap can never outlive its process either.

**A non-loopback bind is an open port. Always pair it with a shared secret:**

```csharp
o.ListenHost = "+";
o.ExpectedHeaders["x-kronikol-tap"] = secret;   // exporter: OTEL_EXPORTER_OTLP_HEADERS=x-kronikol-tap=<secret>
```

`MaxRequestBytes` and `QueueCapacity` bound what an export can make the tap hold. Since 4.25.0 `CallerStallTimeout`
and `KeepAliveTimeout` close a connection that goes silent, but a sender that moves a byte now and then is not
silent, and nothing caps how many connections are open: the secret is what keeps such a caller out, and since 4.26.3
a head without it costs the tap no more than the head's own size to read. Run 4.22.2 or later on a port others can reach: before it, the secret was checked only after the whole body had been read, so a caller without it could make the tap hold up to `MaxRequestBytes` for every connection it opened. The first non-loopback bind may raise a one-time Windows Defender firewall prompt for `dotnet.exe`.

With the default `ListenHost = "localhost"`, or `127.0.0.1`, the tap binds **both** loopbacks (`127.0.0.1` and `::1`): an exporter dialling `http://localhost:{port}` resolves `::1` first on Windows, and without the IPv6 socket every single export would pay a connect-refused round trip first. If something else holds the port on `::1`, the tap listens on `127.0.0.1` alone, and its log and `Diagnostics()` say that an exporter that tries `::1` first may reach that socket instead (4.26.2).

---

## Merging the wire and the span views

Run a proxy/TCP tap *and* an OTLP tap over the same hop and each call is captured twice: the wire capture has the payloads and the status but had to guess which test the call belongs to; the span capture has the exact trace id but usually no payload. `IngestRequest.MergeDuplicateInteractions` (CLI: `kronikol ingest --merge-duplicates`) folds them into one arrow — the span's identity, the wire's fidelity, and an `x-kronikol-captured-by: wire + span` note. See [[Ingesting External Captures]] for the rule and the knobs.

---

## Reading span files: internal flow for an ingest (4.4.0)

The tap turns spans into *arrows*. A service's spans can also be drawn as what happened *inside* each arrow, its
internal flow, when they are exported to a file: `kronikol ingest --spans <file|dir|glob>` reads OTLP/JSON lines
with this package (see [[Ingesting External Captures › Spans|Ingesting-External-Captures#spans-internal-flow-from-another-language-440]]),
and a library caller does the same:

```csharp
var malformed = new List<MalformedLine>();          // null instead: throw on the first bad line
IReadOnlyList<OtlpSpan> spans = OtlpTraceReader.ReadJsonLines("spans.jsonl", malformed);
var request = new IngestRequest { /* … */ Spans = spans.Select(s => s.ToFlowSpan()).ToList() };
```

`ReadJsonLines` reads one `TracesData` object (`{"resourceSpans":[…]}`) per line, as OpenTelemetry JS's
`JsonTraceSerializer` and the Collector's file exporter write them, or one document over several lines; a line that
is not one, or a span with no trace id or span id, is recorded in `malformed` and skipped. `ToFlowSpan()` keeps the
span's ids, name, start and duration, with its instrumentation scope as its source (the swimlane), else its service.

## Out of process?

`RequestResponseLogger` is a process-wide static store. A tap in the **same** process as report generation can log straight to it (the default sink). A tap in **another** process needs an `NdjsonInteractionWriter` sink and a replay with `kronikol ingest` — see [[Ingesting External Captures]]. Use both at once for a live report *and* a replayable artifact:

```csharp
using var file = new NdjsonInteractionWriter(".logs/taps/spans.ndjson");
o.Sink = new CompositeRequestResponseSink(RequestResponseLoggerSink.Instance, file);
```

---

## Limitations

- **Traces only.** `/v1/metrics` and `/v1/logs` are not mapped (they are still forwarded when `ForwardBaseUri` is set; without it they are answered `404`).
- **HTTP/1.1 only.** OTLP/gRPC exporters need to be pointed at an OTLP/HTTP endpoint (`OTEL_EXPORTER_OTLP_TRACES_PROTOCOL=http/protobuf`), or at a collector that fans out to this tap over HTTP.
- **An exporter paused in a debugger in another process** (a container, or a host the run starts) is closed after `CallerStallTimeout` like any stalled exporter: the tap sees only a debugger attached to its own process. Set the option to `null` for such a session.
- **Fidelity is whatever the producer exported.** No payloads, no `(×N)` counts, no hit/miss unless an attribute says so. Pair it with a wire tap when the note matters.
- The mapper reads the OTLP trace schema directly rather than through generated protobuf classes; unknown fields are skipped, and a malformed payload yields the spans that could be read rather than an exception.

---

## See also

- [[Integration ProxyTap Extension]] — the wire-side tee (topology B).
- [[Ingesting External Captures]] — the NDJSON format, `kronikol ingest`, and the wire/span merge.
- [[Exporting to OpenTelemetry]] — the *other* direction: exporting Kronikol's captures as OTel spans (`OtlpExporter`, `OtlpExportSink`, `kronikol export`).
- [[Capture-Time Redaction]] — keeping secrets out of captured content.
