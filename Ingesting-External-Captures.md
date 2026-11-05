## Overview

Kronikol's report generators read one thing: `RequestResponseLog` entries in the in-process `RequestResponseLogger` store. Until 3.0.44 the only way to fill that store was a .NET capturer running in the same process. **NDJSON ingestion** is the language-neutral on-ramp: any capturer — an out-of-process [[proxy tap|Integration-ProxyTap-Extension]], a Java or Node service, a shell script tailing a log — writes one JSON object per tracked request or response, and `kronikol ingest` (or `IngestPipeline`) replays the file into a full `TestRunReport.html`, the data files and the component diagram.

---

## The interaction format

One line per **request** *or* **response**. The shape is the `httpInteraction` object Kronikol publishes in `TestRunReport.json` (same camelCase names), plus the attribution fields a capturer outside the test process must supply. One field diverges: since 3.1.0 the report splits the outcome into a numeric `statusCode` and a `statusText` label, while **the NDJSON input keeps one `statusCode` string** — a capturer sends `"200"` or `"Ack"` as it always did, and Kronikol splits it on the way in. Nothing a capturer writes needs to change.

```json
{"type":"Request","method":"POST","uri":"http://localhost:8081/sidekick","serviceName":"graphql","callerName":"web","content":"{\"query\":\"query Overview { overview }\"}","headers":[{"key":"Content-Type","value":"application/json"}],"traceId":"0af7651916cd43dd8448eb211c80319c","requestResponseId":"6f1c0d8e-9b7a-4c2e-8e1a-2d3f4b5c6d7e","timestamp":"2026-08-21T10:00:01.000Z","testId":"0af7651916cd43dd8448eb211c80319c","testName":"overview › renders"}
{"type":"Response","method":"POST","uri":"http://localhost:8081/sidekick","serviceName":"graphql","callerName":"web","content":"{\"data\":{}}","headers":[{"key":"Content-Type","value":"application/json"}],"statusCode":"200","traceId":"0af7651916cd43dd8448eb211c80319c","requestResponseId":"6f1c0d8e-9b7a-4c2e-8e1a-2d3f4b5c6d7e","timestamp":"2026-08-21T10:00:01.120Z","testId":"0af7651916cd43dd8448eb211c80319c"}
```

| Property | Required | Meaning |
|---|---|---|
| `type` | ✔ | `Request` or `Response`. |
| `uri` | ✔ | Full URI of the call (the arrow label uses path + query). Relative paths are tolerated. |
| `serviceName` / `callerName` | ✔ | The two participants (receiver / caller). |
| `testId` | ✔ | **The correlation key** — must equal the report's `Scenario.Id` byte-for-byte. For browser-driven runs use the test's W3C trace id. |
| `testName` | | Display name (cosmetic; a tests file wins when both exist). Without a tests file the scenario takes the first name among its records, a `marker` record's last: the in-process store names its markers by the test id, so a projected store's scenarios would otherwise be named after their ids (fixed in 3.29.1). |
| `method` | | HTTP verb (`GET`, `POST`, …) or any custom label (`Query`, `generate [gemma]`). |
| `content` | | Body text, already decoded and capped by the capturer. |
| `headers` | | `[{ "key", "value" }]`. Redact secrets — or rely on `--redact` at ingest. |
| `statusCode` | | Responses only: `"200"` or a custom label. A call that threw takes its error's type behind a bang, `"!TypeError"`, as the in-process tracker writes `!HttpRequestException`. |
| `error` | | A call that threw instead of answering: the error's message chain (the outer message, then each inner one after `Caused by:`). Write it on the **response half**, beside the `!Type` status. It reaches `httpInteractions[].error`, `kronikol query http` and a line under `Failures.md`'s calls table (4.3.0+; ignored before). A response with an `error` and no `statusCode` reads as `!Error`, so the diagram, the digest and the history fingerprint treat it as a failure. Any JSON value is read, a string as it is and anything else as its JSON text, so an error object does not make the line malformed. One on a request half is kept there, with a diagnostic. |
| `requestResponseId` | | Pairs a request with its response (one arrow). Any non-empty string; non-UUIDs are hashed to a stable GUID. An empty one pairs nothing, as a missing one does (until 4.14.9 every record that carried an empty one was a half of the same call, so each call read as answered by the first response). |
| `traceId` | | Groups the hops of one call chain. Defaults to `requestResponseId`. |
| `timestamp` | | ISO-8601. Used for ordering (the diagram follows timestamp order at ingest) and loop durations. |
| `dependencyCategory` / `callerDependencyCategory` | | A `DependencyCategories` value (`BigQuery`, `AI`, `Redis`, …) for shape/colour. |
| `phase` | | `Setup` / `Action` / `Unknown`. |
| `metaType` | | `Default` (a call) or `Event` (an operation that moves a message). |
| `activityTraceId` / `activitySpanId` | | W3C ids: the trace and the span the call was made under. With [spans](#spans-internal-flow-from-another-language-440) (`--spans`, 4.4.0) they join the call to the spans its internal flow is drawn from; otherwise they cross-link to Tempo or Jaeger. Read lowercased, an empty one as none (4.4.0). For a consumed message, send the producer's ids from its `traceparent`, as Kronikol's own Kafka consumes record them from 4.17.0. |
| `trackingIgnore` | | `true` to store but not draw. |
| `capturedBy` | | Which capture path produced the record — `wire` (a proxy/TCP tap that decoded the protocol) or `span` (an OTLP receiver). Only used by `--merge-duplicates` (see below). |
| `testDouble` | | What answered the call in its service's place, when the capturer saw a test double answer it (5.15.0): `MSW`, `WireMock`, a mock handler's type name. Leave it out otherwise: a call without it is unknown, never the real service's. Either half may carry it, and the call takes it from whichever does. It reaches `httpInteractions[].testDouble`, and a party every call to which carries it is a `double` in `kronikol query parties` ([[Report Configuration › Parties|Report-Configuration#parties]]). Any JSON value is read, a string as it is and anything else as its JSON text. |
| `kind` | | `ui` for a **user action** (see below); `step` / `assertion` for diagram markers emitted by an interaction capturer (the tests NDJSON is the usual source of those); `marker` for one half of a **raw diagram marker** as the in-process store held it, what `NdjsonInteractionWriter` writes for a marker (3.29.0, see below). Absent = an ordinary request/response. |
| `durationMs` | | How long the call took, when you measured it. Use it when you send one record for a whole call rather than a request/response pair — Kronikol otherwise derives duration from the two timestamps and a lone record would have none. For `ui` records it is the interval the action owns, so calls starting inside it nest under it in the diagram. It reaches `httpInteractions[].durationMs` in the report from 3.0.47; before that it was consumed for flow nesting and then dropped, making the round trip lossy. |
| `markerKind` | | `marker` records: what the marker stands for, a `DiagramMarkerKind` name (`Custom`, `Row`, `Step`, `Assertion`, `Phase`), the same strings `annotations[].kind` uses in `TestRunReport.json`. Absent, or anything that is not one member (an unknown name, an undefined number, a list), reads as `Custom`, the value for an unclassified marker. |
| `plantUml` | | `marker` records: the PlantUML fragment verbatim, buffering newlines included, so the diagram source is byte-identical after replay. Absent when the half carries none (the usual closing half, and the `Phase` boundary). |
| `sourceFile` / `sourceLine` | | `assertion` records (4.14.1): where the assertion is written, as the tests NDJSON's `assertion` event carries it. The note gets the source comment an in-process assertion's note has (the file name only), which the report's source links read. |
| `markerEnd` | | `marker` records: `true` for the closing half of an override pair. Absent means the opening half, or for `Phase` the Setup/Action boundary. |

> **Capturer to report is lossless from 3.0.47.** Every field above survives into
> `TestRunReport.json` — `phase`, `metaType`, both dependency categories, the W3C ids, `capturedBy` and
> `durationMs`. Previously a capturer could send `activityTraceId`, watch Kronikol store it and the
> diagram use it, and then find it absent from the data file. See
> [Generated-Reports](Generated-Reports#interaction-fields).
>
> From 4.3.0 the same holds for `error`, which the reader ignored until then (`plans/INGEST_FIDELITY_PLAN.md` S2).
>
> The other direction, the in-process store written out through `NdjsonInteractionWriter`
> (`InteractionRecord.FromLog`), was not: it dropped `durationMs` until 3.27.4 (#94), so a measured
> duration came back as the timestamp delta, and until 3.29.0 it wrote every diagram marker (a step
> bar, an assertion note, a custom fragment, the Setup/Action boundary) as an empty request line, which
> an ingest then listed among the interactions and drew as an arrow with no sender (#93). From 3.29.0
> a marker is one `kind: "marker"` record per half, and an ingest of a projected store draws the
> diagram the run drew, byte for byte (measured on the LightBDD example suite: 6 of 6). From 4.3.0 a failed
> send's `error` is written too. What the writer still leaves behind is pinned, member by member, in
> `RequestResponseLogRoundTripTests`.

### User actions (`kind: "ui"`)

What the *person* (or the browser test acting as one) did — `Navigate to`, `Click`, `Fill`, … — rendered as a single one-way arrow from an actor to the service, with the calls the app made in response nested beneath it. Playwright's step tree is the natural source (the sidekick reporter is the reference implementation of the planned `@kronikol/playwright` reporter).

```json
{"kind":"ui","type":"Request","method":"Click \"Accept trial\"","uri":"http://localhost:4000/intelligence-pro/overview","serviceName":"web","callerName":"User","callerDependencyCategory":"User","content":"Click getByRole('button', { name: 'Accept trial' })","timestamp":"2026-08-21T10:00:06Z","durationMs":4000,"testId":"0af7651916cd43dd8448eb211c80319c","requestResponseId":"7f7c…"}
```

- `method` is the arrow label, `content` the note (full title / locator), `callerName` the actor (`User` by default; `callerDependencyCategory: "User"` gives it the actor shape and colour wherever it appears), `serviceName` the thing acted on.
- No response record: a user action has no reply arrow.
- `durationMs` should run to the next action (or the test end) — that is what makes "everything the app did after the click" nest under the click.

.NET: `InteractionRecord.UserAction(testId, label, pageUrl, timestamp, durationMs, detail)`; `RequestResponseLog.IsUserAction`; `DependencyCategories.User`.

### Raw markers (`kind: "marker"`)

What a Kronikol run's own diagram markers look like on the wire (3.29.0). A step bar, an assertion note, a custom fragment (`TrackingDiagramOverride.InsertPlantUml`) and a tabular-input row band live in the in-process store as **override halves**: an opening record carrying a PlantUML fragment and a closing record, logged back to back, so the fragment is spliced into the sequence diagram where they were logged. (`StartOverride` and `EndOverride` called apart leave whatever is logged between the halves out of the diagram: their fragments replace it.) The Setup/Action boundary (`StartAction`) is a single record. `NdjsonInteractionWriter` writes each of them as one record, verbatim, and `kronikol ingest` restores it as it was, so a store projected to NDJSON replays to the diagram the run drew. The pair a `Given a basket` step bar produces:

```json
{"type":"Request","uri":"http://override.com/","serviceName":"","callerName":"","traceId":"c6887e9e-…","requestResponseId":"930c7fd6-…","timestamp":"2026-09-22T10:00:01+00:00","testId":"0af7…","testName":"Probe","kind":"marker","markerKind":"Step","plantUml":"\nhnote across <<stepDelimiter>> #black:<color:white>Given a basket\n\n"}
{"type":"Request","uri":"http://override.com/","serviceName":"","callerName":"","traceId":"35e7eb50-…","requestResponseId":"2675b405-…","timestamp":"2026-09-22T10:00:01.001+00:00","testId":"0af7…","testName":"Probe","kind":"marker","markerKind":"Step","markerEnd":true}
```

- A `marker` record is a control record: no `method`, no `content`, never listed in `httpInteractions`, never paired by `--merge-duplicates`, never given a phase by `--phase-from-steps`; in call-tree order it nests under the user action in flight or stays at top level, like a `step` record. Any other member on the line (`phase`, `trackingIgnore`, the span ids, …) is restored with it as on a call (from 3.29.1; 3.29.0 kept only the kind, the fragment, the half, the ids and the time).
- Structure stays primary. A capturer that knows a step's text, keyword and table sends a `step` record and lets Kronikol draw the bar; `marker` is the fallback for what has no structured form (a custom fragment, a row band, the phase boundary) and for a projected store, which holds fragments only.
- **A capture carrying `marker` records of kind `Step` for a scenario draws no tests-file step bars for it.** The tests file still fills the step list (and attributes `stepPath`), the capture's bars are the drawing; otherwise a projected run ingested with its own tests file would draw every bar twice. `Row` and `Custom` opening halves are exported as `annotations`, as in-process.

Unknown properties are ignored, so capturers can add their own diagnostics. Anything you want *rendered* goes in `content` (the diagram note) — e.g. fold tokens/sec or a coalescing verdict into the JSON body.

In .NET the record is `Kronikol.Ingestion.InteractionRecord` (`FromLog`, `ToLog`, `ToLogs`, `Pair(...)`, `ToJson`, `FromJson`); `NdjsonInteractionWriter` is an `IRequestResponseSink` that appends lines (thread-safe, flushed per line, tail-able), writing a diagram marker in the store as a `marker` record, and `NdjsonInteractionReader` reads them back.

---

## The tests format (optional)

A companion NDJSON of `start` / `step` / `end` events supplies each scenario's outcome, duration and steps:

```json
{"event":"start","testId":"0af7651916cd43dd8448eb211c80319c","testName":"overview › renders","feature":"overview.spec.ts","timestamp":"2026-08-21T10:00:00Z"}
{"event":"step","testId":"0af7651916cd43dd8448eb211c80319c","text":"open the overview","timestamp":"2026-08-21T10:00:00.5Z"}
{"event":"end","testId":"0af7651916cd43dd8448eb211c80319c","status":"failed","durationMs":9000,"error":"expected 1 got 2","timestamp":"2026-08-21T10:00:09Z"}
```

```json
{"event":"step","testId":"…","text":"the user accepts the trial","keyword":"When","timestamp":"2026-08-21T10:00:05.5Z","durationMs":4500,"status":"passed"}
{"event":"step","testId":"…","text":"the button is clicked","level":1,"timestamp":"2026-08-21T10:00:05.9Z","status":"passed"}
{"event":"assertion","testId":"…","text":"\"trial banner\" to be visible","status":"passed","timestamp":"2026-08-21T10:00:08Z"}
{"event":"assertion","testId":"…","text":"\"customers\" to have text 42","status":"failed","error":"Expected 42, received 41","timestamp":"2026-08-21T10:00:09Z"}
```

- **Steps draw in the diagram too.** A top-level `step` (`level` 0 or absent) injects the same black `hnote across <<stepDelimiter>>` bar at its `timestamp` that [[Step Tracking|Step-Tracking]] emits (`keyword text`, or just `text`); nested steps (`level` > 0) are sub-steps in the step list only. `status` / `durationMs` / `error` fill the step row. From 3.27.4 the bar is classified as a step marker, so the calls under it carry `stepPath` in `httpInteractions` exactly as an in-process run's do, `Failures.md` names the calls made inside a failing step, and a bar that does not match the step list raises `StepAttributionMismatch`. Before that every ingested bar and assertion note was an unclassified marker: `stepPath` was always `null`, and each one appeared in `annotations` as raw PlantUML. A call made in a nested step reads its top-level step, where an adapter's reads the sub-step it was made in, as a capture has no flow to read (#240).
- **`assertion` events** draw the same green ✓ / red ✗ `hnote across <<assertionNote>>` that [[Assertion Tracking|Assertion-Tracking]] emits (a failed one shows `error` under the text) and appear as sub-steps of the enclosing step (`StepTrackingOptions.IncludeTrackedAssertionsInStepList`). The report's Show/Hide Steps and Show/Hide Assertions toggles apply exactly as for in-process tracking.
- Markers are placed by timestamp in call-tree order: under the **user action** in flight at that moment (a `kind: "ui"` record whose interval contains the timestamp), otherwise at top level — never inside a backend call.
- `status` accepts the Playwright / Jest / JUnit vocabularies: `passed`, `failed`, `timedOut`, `interrupted`, `skipped`, `pending`, `bypassed` (anything unknown is `Failed`).
- A `bypassed` step, at any `level`, makes a scenario whose `end` says `passed` `Bypassed`, as the LightBDD adapter does (4.6.2+; the scenario stayed `Passed` before). Any other `end` stands: it is the verdict, and a scenario with no `end` keeps the defaulted one.
- `feature` groups scenarios under one heading (a spec file, a class); without it they land in the default feature (`Ingested`, or `--feature`).
- Tests seen only in the interaction file still become scenarios (verdict `Passed` by default — there is no outcome information without an `end` record).
- **Make the tests file per-run** (truncate it at run start). Kronikol renders exactly what it is handed; a file accumulated across runs will render every old test too.

### The full step and scenario vocabulary

A runner that knows Gherkin — or a reporter that can reconstruct it — can say so without a
[[Cucumber Messages|Integration-Cucumber-Messages]] file. Everything below is optional; a producer that
emits only `event`/`testId`/`text` still works exactly as before.

**`start`** — what the scenario *is*:

| Field | Meaning |
|---|---|
| `featureDescription` | The prose under `Feature:` → `Feature.Description`. Taken from the first scenario of the feature that carries one. |
| `description` | The prose under `Scenario:` → `Scenario.Description`, rendered above the step list. |
| `rule` | The `Rule:` this scenario sits under → `Scenario.Rule`; scenarios group by it. |
| `tags` | `["@gemma","@category:smoke","@endpoint:/overview","@happy-path"]`; the leading `@` is optional. The ReqNRoll conventions apply: `@endpoint:x` → the feature's `Endpoint`, `@happy-path` (`happy_path`, `happypath`, `Happy Path`) → `IsHappyPath`, `@category:x` → the tag `x` (the prefix is read and dropped), everything else → a tag of the scenario (`Scenario.Tags`). **A tag carried by every scenario of a feature is also the feature's tag**, as a feature tag is in Gherkin, and the report draws it once, on the feature. Before 5.0.0 a `category:` tag made a category and the rest were labels. See [[Tags and Attributes › Tags|Tags-and-Attributes#tags]]; to mark the tests a pull request added or edited, see [[Marking New and Changed Tests]]. |
| `outlineId` | The name of the `Scenario Outline` this row came from. Rows sharing it render as one parameterised group. |
| `exampleValues` | `{ "plan": "pro" }` — this row's `Examples:` columns, which drive the pivot table and the row's display name. |
| `examplesBlockName` | Name of the `Examples:` block this row came from (`Examples: the merchant gained share`). Rows of a named block render under a separator band carrying the name and a per-block pass/fail count (3.0.64+). |
| `examplesBlockDescription` | The free text under the `Examples:` header, rendered in the block's band. |
| `examplesBlockIndex` | 0-based position of the block within the outline — orders and separates blocks (needed when blocks are unnamed). Bands render only when an outline has more than one block or a named one. |

**`step`** — what the step *was*:

| Field | Meaning |
|---|---|
| `background: true` | The step came from `Background:` → `Scenario.BackgroundSteps`. It draws **no** delimiter bar: a background is not part of the run's timeline. The walk that gives a call its step leaves such a row out, as it does an assertion's row and a step with no time, so the calls after it read their own steps (5.28.4; before that, every call in the scenario read no step). Where the capture draws the bars itself, each row counts. When any scenario supplies an explicit background, the heuristic [[background detector\|Step-Tracking]] is not run at all. |
| `keywordType` | `Context` \| `Action` \| `Outcome` \| `Conjunction` \| `Unknown` — Cucumber's `PickleStepType`. Used for phase assignment when the literal `keyword` cannot be trusted; `Conjunction` inherits the previous step's meaning, exactly as `And`/`But` do. `keyword` is still what the report renders. |
| `docString` / `docStringMediaType` | A doc-string argument and its content type (`json`, `xml`), rendered as a code block under the step — and (v3.0.78+) as indented lines inside the step's delimiter bar in the diagram. |
| `table` | `[["name","plan"],["ada","pro"]]` — first row is the header. Becomes the step's `table` parameter and a toggle in the step line — and (v3.0.78+) draws as a real table inside the step's delimiter bar in the diagram (see [[Step Tracking|Step-Tracking#tables-and-doc-strings-in-the-bar]]). A ragged row is padded; a header-only table is ignored in the step list. |
| `stackTrace` | Added to the step's comments under `error`. |
| `bypassReason` | Why the step was skipped over, when `status` is `bypassed`. Drawn under the step in the report (4.6.2+). With `--cucumber-messages` for the same scenario, a level-0 `bypassed` record carries its status and reason onto the Gherkin step with its text, the k-th record with a text onto the k-th step with it (4.6.2+; it was dropped with the reporter's other step records before). A record that matches no step is counted in one diagnostic. |

**`end`** gains `stackTrace` → `Scenario.ErrorStackTrace`.

From 4.31.1 a terminal's control sequences in `error` and `stackTrace` (the colour codes Playwright's reporter API
leaves in an error's message) are removed as the line is read, so they reach neither the report, `Failures.md` nor
`kronikol query`. A bracket without the escape before it is text and stays.

A `step`'s `error`, and a failed `assertion`'s, is also the step's `FailureMessage` (4.2.0), which `Failures.md`
prints under the failing step and the data files carry; the comments the HTML renders are unchanged. Before
4.2.0 an ingested failing step appeared in the digest with no reason under it.

```json
{"event":"start","testId":"…","testName":"Overview renders for pro","feature":"overview.feature","featureDescription":"The overview summarises the account.","description":"A returning customer opens the overview.","rule":"Only signed-in customers see figures","tags":["@gemma","@category:smoke"],"outlineId":"Overview renders for <plan>","exampleValues":{"plan":"pro"},"examplesBlockName":"paying plans","examplesBlockIndex":0,"timestamp":"2026-08-22T10:00:00Z"}
{"event":"step","testId":"…","keyword":"Given","keywordType":"Context","background":true,"text":"the account exists","timestamp":"2026-08-22T10:00:00.2Z"}
{"event":"step","testId":"…","keyword":"When","keywordType":"Action","text":"these customers are seeded","table":[["name","plan"],["ada","pro"]],"durationMs":900,"timestamp":"2026-08-22T10:00:01Z"}
```

### Retries and source locations (4.2.0)

Three optional fields, the ones a runner knows and the report model always had room for:

| Field | On | Meaning |
|---|---|---|
| `attempt` | `start` (and optionally `end`, `step`, `assertion`) | Which run of the test this is, 1-based: 1 for the first run, 2 for the first retry, as the runner's own retries count it within one run (Jest's `retryTimes`, Playwright's `retries`). → `Scenario.Attempt`, which history reads as "passed on retry N" (Flaky) and CTRF as `retries`. A record other than a `start` that carries it belongs to that attempt, whatever its timestamp. |
| `sourceFile` | `start` | The file the test is written in → `Scenario.SourceFile` (`Failures.md`'s "written at", CTRF's `filePath`, `kronikol query failures`), and the feature's source file when it has none yet (the first one seen wins). |
| `sourceFile` | `step`, `assertion` | The call site's file → the step's `SourceFile`, of which the report keeps the file name (the step contract): `Failures.md` prints it beside a failing step. |
| `sourceLine` | `start`, `step`, `assertion` | The test's declaration line, or the call site's line. 1-based. |

**Retries.** Keep one `testId` per test across its retries, as the runners do, and write a `start` per attempt.
The report shows the **last attempt**, the rule the [Cucumber Messages](#cucumber-messages) lane has always
had: its verdict, error, duration, steps and attachments, and `Scenario.Attempt` set, which the report shows as
one retry badge (`retry 2` for a third attempt; before 5.0.0 the scenario also took a `retry N` label for each
earlier attempt, N being that attempt's number). The earlier attempts' calls, every call of the test made
before its last attempt started, are left out, and one diagnostic counts them. A second `start` without
`attempt` is read as the next attempt, and a diagnostic says how many tests were read that way. Before 4.2.0 a
retried test was one scenario holding both attempts' steps and calls, which kept the failed attempt's error
under a passed verdict; a producer that gave each attempt its own `testId` got two scenarios, one failed, and a
run that read as failed although the retry passed. Two ids for one test are still two scenarios: write one.

**Paths.** `\` and `/` are both accepted, and a leading `./` or a `file://` scheme is dropped. An absolute path
under `--source-root` (`IngestRequest.SourceRoot`; default: the directory the command runs in, which in CI is
the checkout) is written relative to it. One outside it is kept as written, and a diagnostic counts them: a
build machine's paths do not belong in a downloadable report. The root is a prefix, not a directory the
ingesting machine must have, so a Windows runner's `D:\a\repo\repo` can be named on Linux.

```json
{"event":"start","testId":"…","testName":"charges a card","feature":"charge","sourceFile":"src/charge.test.ts","sourceLine":12,"attempt":2,"timestamp":"2026-09-30T10:00:03Z"}
{"event":"step","testId":"…","text":"the card is charged","status":"failed","error":"expected 201, received 502","sourceFile":"src/charge.test.ts","sourceLine":18,"timestamp":"2026-09-30T10:00:04Z"}
```

### Attachments (`event: "attachment"`)

Screenshots, traces, videos and links a runner produced, carried into the report as scenario- or
step-level artefacts:

```json
{"event":"attachment","testId":"…","name":"screenshot-start.png","path":"C:/run/.logs/attachments/abc/screenshot-start.png","mediaType":"image/png","step":0,"timestamp":"2026-08-22T10:00:01Z"}
{"event":"attachment","testId":"…","name":"trace.zip","path":"/run/test-results/trace.zip","mediaType":"application/zip","timestamp":"2026-08-22T10:00:09Z"}
{"event":"attachment","testId":"…","name":"Grafana trace","path":"http://localhost:3900/explore?traceId=…","timestamp":"2026-08-22T10:00:09Z"}
```

| Field | Meaning |
|---|---|
| `name` | Display name. Defaults to the file name. |
| `path` | An absolute path, a path relative to `--attachments-base`, **or a URL**. A file is copied into `<reports>/attachments/` and the link rewritten; a `http`/`https` URL is left exactly as it is and rendered as a plain link. A file that is not there, a blank path, or one this machine cannot read as a path (a NUL character, which until 4.27.2 ended the ingest with no report) is said in the run's one `AttachmentFailure` entry, with the base relative paths were read against. |
| `mediaType` | The IANA type. `image/*` renders inline with a lightbox; anything else renders as a link. Without it the extension is sniffed (`.png .jpg .jpeg .gif .webp .svg .avif .bmp` are inline). |
| `step` | 0-based index of the **top-level** step the artefact belongs to. Absent → the scenario itself. An index that no longer resolves falls back to the scenario, so an artefact is never silently lost. |

`--clean-attachments` empties `<reports>/attachments/` before generating, so the folder holds exactly this
run's files — nothing else ever removes stale copies, and a host that renders several runs into one folder
relies on that, which is why it is off by default. A capture that points into that folder loses those files before
they are read; from 4.27.2 the attachment entry says so, and a pass with no scenarios, which writes no report, says how
many files it deleted that a report already in the folder may link.

### `ResultWhenUnknown` — read this before trusting a green report

A test that has interactions but **no `end` record** — a worker that crashed, a run that was killed, a
capturer that only ever writes `start` — renders as **`Passed`**. That is a compatibility decision, not a
judgement: ingest predates the tests file, and a capture that is nothing but interactions has no verdicts
at all, so marking every such scenario red would make the common case (replay a tap capture to see the
diagrams) look like a catastrophe.

The consequence is worth stating plainly: **a test whose process died mid-run renders as passed.** If your
producer always writes an `end` record — Kronikol's Playwright reporter does, on failure and on timeout —
set `IngestRequest.ResultWhenUnknown = ExecutionResult.Failed` and a missing verdict becomes the alarm it
should be. CI pipelines that gate on the report should.

.NET types: `TestRunRecord`, `NdjsonTestRunReader`, `FeatureSynthesizer`.

---

## `kronikol ingest`

```bash
dotnet tool install --global Kronikol.Tool
kronikol ingest ./captures --tests ./captures/tests.ndjson -o ./Reports -t "E2E run"
```

| Option | Default | |
|---|---|---|
| `<inputs…>` | — | Files, directories (searched recursively for `*.ndjson` / `*.jsonl`) or globs. |
| `--tests <file>` | — | The tests NDJSON. |
| `-o, --output <dir>` | `./Reports` | Output directory (absolute or relative). |
| `--render <mode>` | `browserjs` | `browserjs` (client-side, needs internet at view time), `nodejs` (offline SVG, needs `node`), `server`. `local` is library-only: it runs the `ReportConfigurationOptions.LocalDiagramRenderer` delegate, which a command line cannot set, so the command refuses it as a usage error (exit `2`; before 3.27.4 it crashed after the `Ingesting …` lines). |
| `-t, --title <text>` | | Report title. |
| `--suite <name>` | | The suite the run belongs to, as `ReportConfigurationOptions.SuiteName` gives an in-process run one (5.15.0). **Every scenario's `stableId` is scoped to its suite**, so the first ingest given one starts a new history stream: its ids differ from those of every ingest before it, which had none, and the earlier runs' history does not carry over. Choose it once and keep it. Refused when blank (exit `2`). |
| `--service-id <id>` | | The service the run is about (5.15.0), as `ReportConfigurationOptions.ServiceId` ([[Report Configuration › Parties|Report-Configuration#parties]]). Refused when blank (exit `2`). |
| `--parties <file>` | `.kronikol/parties.json` | Who each party is (5.15.0): a parties file, as `ReportConfigurationOptions.PartiesFilePath`. Without it, the file `KRONIKOL_PARTIES` names, else `.kronikol/parties.json` at the root of the repository the ingest runs in, found as the history ledger is. A file the option names that does not exist stops the ingest (exit `1`), and one inside an input directory is not read as a capture. A subject that runs in the test's own process, a test calling handler code, is inferred to be the test, so `kronikol query interactions --group-by origin` reads its calls as the test's until the file declares it `underTest` (5.20.0). |
| `--shape-templates <file>` | | The run's `HistoryShapeTemplates` (5.19.0), as `ReportConfigurationOptions.HistoryShapeTemplates` gives an in-process run them ([Cross-Run-History](Cross-Run-History)): a JSON file in the shape of a report's `shapeTemplates` block, `[{ "pattern": "(?<=/cache/)[a-z]+-\\d+", "placeholder": "{key}" }]`, read from a file because a regular expression on a command line is a quoting hazard in every shell. They shape the run's history fingerprints and warm-up marks, are written into the report, and `kronikol query interactions --group-by route` reads its calls under them. A `placeholder` left out is an empty one. A file that is not there stops the ingest (exit `1`), one that is not a list of rules exits `2` naming the shape, and one inside an input directory is not read as a capture. |
| `--feature <name>` | `Ingested` | Feature for tests without one. |
| `--collapse` / `--no-collapse`, `--collapse-threshold <n>` | on / 2 | Collapse consecutive identical calls into a `loop ×N` fragment. |
| `--max-arrows <n>` | unlimited | Cap pairs per diagram (`… +N more calls omitted …`). |
| `--browser-render-workers <n>` | `4` | Web Workers the browserjs report renders diagrams on, capped by the viewer's CPU count; `0` renders on the main thread. Sets `ReportConfigurationOptions.BrowserRenderWorkers` (see [[PlantUML Browser Rendering]]). |
| `--payloads <plain\|compressed>` | `compressed` (`plain` before 4.0.0) | How `TestRunReport.json` holds a body or a diagram of 8,192 characters or more (512 in 4.0.0 and 4.0.1): as text, or compressed in place (`formatVersion` 2, read by `kronikol` 3.35.0 and later; [[Generated Reports › Compressed payloads|Generated-Reports#compressed-payloads-3350]]). Sets `ReportConfigurationOptions.CompressTestRunReportPayloads` (3.35.0+). From 5.0.0 it applies only with `--data-file json`, and is obsolete with the option: v6 removes both. |
| `--data-file <json\|krkl>` | `krkl` from 5.0.0 (`json` in 4.x) | The data file the ingest writes: `TestRunReport.json`, or `TestRunReport.krkl`, the same report compressed whole, about a twentieth of the size (4.32.0+; read by `kronikol` 4.30.0 and later, [[Querying Reports › Compressed reports|Querying-Reports#compressed-reports-testrunreportkrkl-4300]]). `--payloads` does not apply to it. Sets `ReportConfigurationOptions.CompressTestRunReport`. |
| `--schema` | off | Also write the data file's schema beside it, `TestRunReport.schema.json` (5.0.0; before it the schema was always written). Sets `ReportConfigurationOptions.GenerateTestRunReportSchema`. |
| `--note-format <json\|yaml>` | `yaml` (`json` before 4.0.0) | Initial display format for JSON note payloads in the browserjs report; `yaml` starts every eligible payload in the derived YAML view (readers can still switch either way in the report). Sets `ReportConfigurationOptions.NotePayloadFormat` (see [[PlantUML Browser Rendering › Note Payload JSON ⇄ YAML Toggle (3.0.59+)|PlantUML-Browser-Rendering#note-payload-json--yaml-toggle-3059]]). |
| `--headers <shown\|hidden>` | `hidden` (`shown` before 4.0.0) | Whether the browserjs report's diagrams start with request and response headers in their notes; readers can still switch either way in the report. Sets `ReportConfigurationOptions.TestRunReportToggleDefaults.HeadersShown` (3.36.0+). |
| `--no-component-diagram` | | Skip `ComponentDiagram.html`. |
| `--no-redact`, `--redact-header <name>` | redact on | Capture-time redaction of credential headers during replay ([[Capture-Time-Redaction]]). |
| `--allow-empty` | | Generate even when nothing was ingested. |
| `--chronological` | off | Strict timestamp order. By default each test is ordered as a call tree — each response directly after its request, calls a service made while handling a request nested inside it, siblings by request time — so concurrent calls stay readable — and collapsible, since collapsing works on adjacent pairs. |
| `--fold-unknown <name>` | off | Collect interactions whose `testId` is not in `--tests` (or *all* interactions when there is no tests file) into one scenario with this name — warm-ups, health probes, manual browsing, background jobs — instead of one hex-named scenario per trace. The scenario is not a test: see [The scenario that is not a test](#the-scenario-that-is-not-a-test-526). |
| `--merge-duplicates` | off | Fold the wire and span views of the same call into one arrow — see [Merging the wire and the span views](#merging-the-wire-and-the-span-views). |
| `--strict` | off | Fail on the first malformed capture line. By default torn lines are skipped and counted — see [Torn lines](#torn-lines-a-killed-capturer-must-not-cost-you-the-report). |
| `--no-capitalise` | on | Leave step and assertion labels **and feature/rule/scenario titles** exactly as the producer wrote them — see [Capitalisation](#capitalisation-step-labels-read-as-sentences). |
| `--run-window` | off | Keep only this run's traffic: drop interaction pairs whose request lies before the earliest tests record (a `testrun`/`started` marker, if the host writes one) or after the `testrun` end marker — see [The run window](#the-run-window-only-this-runs-traffic) |
| `--run-start <iso>` / `--run-end <iso>` | — | Explicit run window bounds (UTC); each implies `--run-window`. A `--run-end` before `--run-start` is refused (exit 2, 5.2.6) |
| `--setup-window <start>/<end>` | — | Keep the stack's start-up: interactions outside the run window whose call began in this window (two ISO-8601 instants, UTC, joined by `/`) are kept in one scenario that is not a test, drawn first, in the Setup phase, instead of dropped; implies `--run-window` (5.3.0). See [Two runs on one stack](#two-runs-on-one-stack-530) |
| `--setup-name <name>` | `Stack start-up` | The setup scenario's name; needs `--setup-window` (5.3.0) |
| `--other-run <name>=<start>/[<end>]` | — | Another run on the same stack: interactions outside the run window whose call began in its window are left to that run's report, and not counted as dropped; an empty end is a run still going. Repeatable; implies `--run-window` (5.3.0) |
| `--attribute-by-window [id]` | off | Attribute interactions that carry no `testId` to the test that was running at their timestamp, and print how many it attributed; the optional value is the capturer's fallback marker (`session`) — see [Attribution without a test id](#attribution-without-a-test-id). |
| `--phase-from-steps` | off | Give interactions the phase of the `Given`/`When`/`Then` step their call started in (a response takes its request's phase): each call's `phase` in the data files and for `kronikol query`, and a line saying how many records took one. It draws nothing; the Setup partition is `--separate-setup`'s (before 4.1.0 this row said otherwise, and it never drew one) — see [Phases from steps](#phases-from-steps). |
| `--separate-setup` | off | Draw each test's setup calls inside a `Setup` partition, as an in-process run with `SeparateSetup` does: the calls before its first `When`/`Then` step that follows a `Given` step, else before its first call phased `Action` that follows one phased `Setup`. A capture's own boundary wins. Sets `ReportConfigurationOptions.SeparateSetup` (4.1.0+) — see [The Setup partition](#the-setup-partition-410). |
| `--attachments-base <dir>` | cwd | Resolve relative `attachment` paths, and relative Cucumber attachment `url`s (4.27.2), against this directory. |
| `--source-root <dir>` | cwd | Write a tests record's absolute `sourceFile` relative to this directory; one outside it is kept and counted (4.2.0+) — see [Retries and source locations](#retries-and-source-locations-420). |
| `--spans <file\|dir\|glob>` | — | The services' spans as OTLP/JSON lines (repeatable), drawn as each call's internal flow: a popup on every arrow, a flame chart, the whole-test flow. Turns internal flow on. A file named is read; a directory or a glob gives the files in it that hold spans, so one folder can hold the captures, the tests file and the spans (4.4.0+) — see [Spans](#spans-internal-flow-from-another-language-440). |
| `--clean-attachments` | off | Empty the report's `attachments/` folder first, so it holds exactly this run's artefacts. |
| `--cucumber-messages <file>` | — | A Cucumber Messages NDJSON (repeatable) — the Gherkin structure of a BDD run. Wins over `--tests` for the scenarios it owns; see [Cucumber Messages](#cucumber-messages). |
| `--include-hooks` | off | Keep the Cucumber hook steps (`BeforeEach hook`, …) in the step list. |
| `--diagnostic <kind>:<message>` | — | Carry a host diagnostic into the report (repeatable) — typically a tap's capture health, e.g. `"CaptureDegraded:tap-di-redis: decoding disabled on 1 connection(s)"`. The kind is a `DiagnosticKind` name (anything else, or no colon, counts as `Other`); the message is free text. See [Host diagnostics](#host-diagnostics). |
| `--no-diagnostics-section` | off | Leave the **Diagnostics** tab out of `TestRunReport.html` (`ShowReportDiagnosticsSection = false`, 5.0.0). Either way every diagnostic is on the labs page beside the report (4.6.0) and in the data file, and the command prints it. See [Host diagnostics](#host-diagnostics). |
| `--diagnostics-section` | on (off before 5.0.0) | Draw the run's diagnostics in `TestRunReport.html` (`ShowReportDiagnosticsSection`, 3.21.0): from 5.0.0 the default, as the report's Diagnostics tab, and still taken so a 4.x command line runs unchanged; from 3.21.0 to 4.x it drew the **"Report diagnostics"** section, which was off by default. |

Exit codes: `0` ok, `1` runtime failure (nothing found, malformed line), `2` usage.

When any scenario failed, or has a default in place of a verdict (a test that started and never ended,
since 4.11.1), `Specifications.html` and `Specifications.yml` are written **blank**, the same
rule an in-process run follows ([[Generated Reports|Generated-Reports#specificationshtml]]: the
specification is only published from a green run, so a broken build cannot publish half-truths as
documentation). From 3.27.4 the command prints one line saying so, with the count
(`Specifications.html and Specifications.yml are blank: 1 of 1 scenario(s) failed, …`); before that the
two empty files were the only clue. Since 4.14.11 the line names why, failures or scenarios with no verdict
(`… 2 of 5 scenario(s) have no verdict, only a default, …`), where it named failures only and printed nothing
for files blanked by a default; and the scenario `--fold-unknown` adds, which is not a test, neither blanks
them nor counts as a scenario with no verdict, and from 5.2.6 is not in them. `TestRunReport.html` and the data
files are written in full either way.

#### The scenario that is not a test (5.2.6)

The scenario `--fold-unknown` adds (`FoldUnknownTestsInto`) holds traffic, not a test: nothing ran in it and
nothing ended. It is drawn like any scenario, with a muted **not a test** badge beside its name and its time with no
speed colour, and it is counted as no test (`Scenario.NotATest`):

- the run band, the ring, the features table, the readout the filters keep, the timeline, the duration percentiles
  and the duration filter, the CI summary, `Failures.md`, the console summary, `Run.json`, the CTRF report and the
  Export Filtered CSV leave it out of their counts and times; a feature that holds nothing else reads `not a test` in
  the features table, with no time, so a sort by time puts it last; a filter that hides it alone still reads as a
  filter on, with Clear All, and a page of nothing else says when no scenario matches (5.4.2);
- the Specifications leave it out, and its result never blanks them;
- the data files write `"notATest": true` on it (`NotATest` in XML and YAML), and only on it, so `kronikol merge` and
  `kronikol query` keep it: `query summary` says `Ingested  1 not a test` and leaves it out of `Slowest:`, and
  `query scenarios` marks its row `not a test`; from 5.4.2 no `--result` or `--slower-than` matches it, `query repro`
  leaves it out, and `query diff` lists no change of it (new, gone, fixed or slower) and counts it in neither run;
- the history records it as `N`, as it has since 3.23.0; from 5.4.2 a run that lacks the one the run before had is not
  partial for it, and the History tab's rings, duration bars and run speeds leave it out;
- a host's `ExpectedTestCount` is compared with the tests alone (5.4.2);
- its status stays `Passed`, so the status filters show it as before, and the component diagram and
  `query services` still count its calls, which are the stack's traffic.

Before 5.2.6 only the history read the flag: a run of two tests with a fold read `Scenarios 3, Passed 3`,
`Failures.md` said "All 3 scenarios passed.", and a merged report's history called the fold passing.
From 5.2.6 every record of the fold takes its name, so a capture whose unattributed calls already carry the fold's
id (`session`, with `new UnknownTestFold("Traffic outside any test", "session")`) no longer draws it under the id.
From 5.4.2 a fold whose id is a test's in the tests file is not applied, and an `Other` diagnostic says so: its traffic
joined that test, and the test was then taken for the fold, passed and not a test, its failure gone from every count.
`kronikol ingest`'s fold always has the id `outside-any-test`.

### Verifying an ingest

The generated report answers questions about itself: `kronikol query summary ./Reports` confirms what
landed (scenarios, interactions, distinct bodies), and `kronikol query services ./Reports` lists every
service and dependency the capture produced, so a service missing from the table was never ingested.
For a mixed capture, `kronikol query interactions ./Reports --group-by capturedBy` shows how many
records came from the wire and how many from spans. See [[Querying Reports]].

### Programmatic

```csharp
var options = IngestPipeline.DefaultOptions();   // BrowserJs, no internal flow (Spans turns it on), component diagram, collapse on
options.ReportsFolderPath = ".logs/kronikol";
var result = IngestPipeline.Run(new IngestRequest
{
    InteractionFiles = Directory.GetFiles(".logs/taps", "*.ndjson"),
    TestsFile = ".logs/taps/tests.ndjson",
    Options = options,
    // Optional: one scenario for everything no test caused (default: a scenario per unknown test id).
    FoldUnknownTestsInto = new UnknownTestFold("Traffic outside any test", "session"),
    // Optional: strict timeline instead of call-tree order (default true).
    CallTreeOrdering = true,
});
Console.WriteLine(result.TestRunReportHtml);
```

The pipeline reads everything, clears the store (`ClearExistingLogs`), sorts by timestamp, folds unknown tests if asked, orders each test as a call tree (`CallTreeOrdering`: response after request, nested calls inside, siblings by request time), normalises each log's `TestName` from the tests file, resets the diagram cache, synthesises `Feature[]` and calls `ReportGenerator.CreateStandardReportsWithDiagrams`. Because it goes through `RequestResponseLogger.Log`, `RequestResponseLogger.Redaction` applies during replay. The readers open files with `FileShare.ReadWrite`, so a capture can be ingested while its writer (a proxy tap, a test fixture) still holds it open — live/incremental reporting works.

---

## Cucumber Messages

A BDD runner knows more than the tests format can express — which steps came from a `Background:`, which
`Rule:` a scenario belongs to, which `Examples:` row produced it, what the data table under a step held. Any
runner that emits the **Cucumber Messages** protocol (playwright-bdd's `cucumberReporter('message')`,
`cucumber-js --format message`, Cucumber-JVM `--plugin message:…`) can hand Kronikol that structure directly:

```bash
kronikol ingest ./captures --tests ./captures/tests.ndjson   --cucumber-messages ./cucumber/messages.ndjson -o ./Reports
```

`--cucumber-messages <file>` is repeatable (one per shard or worker); `--include-hooks` keeps the runner's
before/after hooks as steps. The two sources combine as **messages win for structure** — feature description,
rule, background, keywords, tables, doc strings, example values and step outcomes come from Gherkin, while
`--tests` still contributes assertions, UI actions, attachments and the identity. Each attachment of the tests
file is joined with the messages' copy of the same artefact, so it is listed once, where the messages put it
([[Integration Cucumber Messages|Integration-Cucumber-Messages#attachments]], 4.24.0). Scenarios the messages do
not own are kept as they were. The join is a `kronikol-test-id` attachment carrying the 32-hex test id.

Keep the messages file **outside** the directories you pass as inputs — they are scanned recursively for
`*.ndjson`/`*.jsonl` and a messages file is not an interaction capture.

Full mapping table, tag conventions and diagnostics: [[Integration Cucumber Messages]].

---

## Spans: internal flow from another language (4.4.0)

An in-process .NET run shows what happened *inside* each call it drew: the popup on an arrow holds the spans the
service recorded while handling it, as an activity diagram and a flame chart, and each scenario's whole flow is a tab
beside its sequence diagram ([[Internal Flow Tracking]]). From 4.4.0 an ingest draws the same from the spans the
services under test exported, whatever language they are in. [[Ingesting from Jest|Ingesting-From-Jest]] is a worked
harness for a Node service.

```bash
kronikol ingest ./captures --tests ./captures/tests.ndjson --spans ./captures/spans.jsonl -o ./Reports
```

**The file.** OTLP/JSON lines: one `TracesData` object (`{"resourceSpans":[…]}`) per line, as OpenTelemetry JS's
`JsonTraceSerializer` (what its OTLP/HTTP JSON exporter sends) and the Collector's file exporter write them; a file
holding one such document over several lines is read too. Ids in hex or base64, times in nanoseconds as strings or
numbers, kinds as numbers or names: what [[Integration Otlp Extension]]'s reader accepts. Each span becomes the seven
things internal flow draws: its trace id, span id and parent, its name, its instrumentation scope (the diagram's
swimlane, else its service), its start and its duration. A line that is not a `TracesData` object, or holds a span
with no trace id or span id, is skipped and counted as a [torn line](#torn-lines-a-killed-capturer-must-not-cost-you-the-report)
is, and `--strict` fails on it.

**The join.** A call takes the spans of the trace its `activityTraceId` names that started from 50 ms before its
request to its response, as an in-process call does (`plans/SPAN_ATTRIBUTION_PLAN.md`), less the spans of those 50 ms
that [[step 3 of How It Works|Internal-Flow-Tracking#how-it-works]] gives to other calls: a capturer stamps each call
with the trace and span it was made under (in OpenTelemetry JS, `trace.getActiveSpan().spanContext()` where the call
is seen). A response record whose `activitySpanId` names a span the spans hold under its request's is the call's own
span (from 4.26.5), as the .NET handler records the span its transport started for the call. An ingested
span's kind is not kept, so step 3's rule that gives a client library's span to a call with no trace id does
not reach an ingested call: stamp each call with its `activityTraceId`. When calls of two tests share a trace, each takes only the spans under its own `activitySpanId`, and a span
both would take goes to neither, its popup saying so. A test's whole flow is every span of the traces only its calls
carry.

**The rules.**

- Spans given, internal flow is on for the run, whatever `InternalFlowTracking` says: an ingest turns it off only
  because a capture holds no spans.
- They are drawn instead of this process's span store, which is neither read nor written.
- All of them are drawn. The default granularity's list of instrumentation is .NET's, and would drop every span of
  another language; `InternalFlowSpanGranularity.Manual` with `InternalFlowActivitySources` naming scopes narrows them
  to those.
- Ids are lowercased, and a span given twice (the same trace id and span id) is drawn once.
- A span naming itself as its parent is drawn as a root.

**The diagnostics** ([Diagnostics](#diagnostics)), each a line of the command's output and an entry of the report's:

- `Spans supplied to the ingest: N span(s).`, where an in-process run counts its span store.
- `N call(s) carry an activityTraceId no supplied span has`: the likely harness mistake, a call stamped with a trace
  the span files do not hold.
- `N supplied span(s) are in no call's internal flow`, in two parts with the first names: spans of a trace no call
  carries (a service's start-up, a left-out retry's calls), and spans of a carried trace that started outside the
  time of every call carrying it (clocks apart, or work after the response) or that calls of two tests would both
  take.
- Spans supplied more than once, and spans with no ids.

**The inputs.** A span file inside an input directory is not read as interactions; an OTLP file among the inputs
that `--spans` did not name is skipped with one line saying to pass it with `--spans`, instead of a malformed line
per span.

**Programmatically**, `IngestRequest.Spans` takes the spans as `FlowSpan`s; [[Integration Otlp Extension]] reads
the file:

```csharp
using Kronikol.Extensions.Otlp;

var malformed = new List<MalformedLine>();
var result = IngestPipeline.Run(new IngestRequest
{
    InteractionFiles = Directory.GetFiles("captures", "*.ndjson"),
    TestsFile = "captures/tests.ndjson",
    Options = options,
    Spans = OtlpTraceReader.ReadJsonLines("captures/spans.jsonl", malformed).Select(s => s.ToFlowSpan()).ToList(),
});
```

Null `Spans`, the default, ingests as before 4.4.0: no internal flow unless the options turn it on, and the report
4.3.0 wrote.

## Merging the wire and the span views

When a stack is captured from both sides — a [[proxy or TCP tap|Integration-ProxyTap-Extension]] that decodes the wire, and an [[OTLP tap|Integration-Otlp-Extension]] that reads the spans the services already export — the same call arrives twice: the wire record has the payload, the status and the hit/miss label but had to *guess* which test it belongs to; the span record carries the exact trace id but usually no payload. `kronikol ingest --merge-duplicates` (`IngestRequest.MergeDuplicateInteractions`, with `MergeOverlapThreshold`, default `0.8`) folds them into one arrow: the span's `testId`/`traceId`/`activityTraceId`/`activitySpanId` win, the wire's `content`/`statusCode`/label win, its `metaType` wins where it has one and else the span's does (since 5.28.0), and the merged request carries an `x-kronikol-captured-by: wire + span` pseudo-header so the note says where the arrow came from.

Two records are the same call when caller, service, the **verb** of the label (first word — `Get (Hit)` matches `GET`, `Find ← Trial` matches `Find`) and the last path segment of the URI (the Redis key, the Mongo collection) all agree, and their `[start, end]` intervals overlap by at least the threshold of the *shorter* interval. Matching is greedy by best overlap and strictly one-to-one, so a burst of N near-identical calls pairs off N times instead of collapsing. Two records the ingest already knows to belong to the same test pair before any that are not (3.22.3): a record nobody could identify must not take the twin of one somebody did. Capturers should stamp `capturedBy: "wire"` or `"span"` (`Kronikol.Ingestion.InteractionMerger.WireSource` / `.SpanSource`); without it the source is inferred — a record with a span id and no content is span-like, one with content and no span id is wire-like — and anything ambiguous is left alone. Unmatched records are never dropped.

**Where the merge sits (3.22.3).** After the attribution passes below (content claims, then the window, then phases) and before `DropUnattributed`. A span twin is the last chance to identify a wire record, so a wire record whose claim was contested, which the filter used to remove before the merger ran, now takes its twin's test and stays: on a parallel suite with one long scenario claiming every seeded customer, that was 784 dropped records in one run, and whole scenarios read "MongoDB calls gone" run after run. It does not sit before the passes, because then a record the filter would have removed (a seeder's, another worker's) competes for a span that is not its own, and one that overlaps it as well as the true twin and starts closer wins it: a stranger's payload under the scenario's name. The passes are what say which twin is whose. A merge also never trades a known test for an unknown one: when the span carries no identity (no baggage, or the capturer's fallback id) and the wire record has a real one, the wire record's test stands.

What this cannot bring back is a record with **no twin**. Redis has no OpenTelemetry span in most stacks, so a contested Redis wire record is still dropped.

The merged call takes its twin's phase too when the wire record has none: `--phase-from-steps` runs before the
merge, and a wire record no pass could place had no test to be phased by. Until 4.7.2 such a call kept no
phase.

---

## Attribution without a test id

A capturer on an HTTP hop reads the test identity off the request headers. A capturer on a **database
connection** cannot: the Redis and MongoDB wire protocols have nowhere to put one, and the connection is
pooled besides. Two answers, in order of preference:

**Ingest-time window attribution** (`--attribute-by-window`, `IngestRequest.AttributeByTestWindow`). An
interaction with no `testId` — or with the capturer's placeholder marker, named by
`--attribute-by-window session` / `WindowAttributionFallbackId` — is given to the test whose
`[start.timestamp, end.timestamp]` window contains its own timestamp. The rule is deliberately boring so a
reader can predict it:

- **overlapping windows → the test that started latest wins** (the innermost test in flight);
- a tie on start time resolves to the first window in the file;
- a record in no window is left exactly as it is, so `--fold-unknown` still collects it;
- a **response follows its request** (matched by `requestResponseId`), never its own timestamp: a slow
  query answered after the test's `end` record must not be orphaned or, worse, given to the next test. It
  follows it wherever the two sit in the files, and a response whose request no window holds (or two do,
  under `ExclusiveOnly`) stays unattributed with it. Until 4.14.9 a response read before its request, or
  whose request no window held, was judged on its own timestamp. Only a response whose request is not in
  the capture is judged alone;
- a test killed before its `end` record is bounded by the last timestamp seen for it.

Deterministic, and exactly right for a suite running one worker at a time.

`kronikol ingest` prints how many records the pass attributed, as a line after `Replayed …`, zero included:
`--attribute-by-window: 4 interaction record(s) attributed to a test by time window.` What the window and
claims passes attribute is not a diagnostic. Until 4.7.2 each was one, of kind `UnattributedInteractions`,
and since the query header shows the first message of each kind, a run that also left records unattributed
read as its success line "(×2)". What no pass could attribute is still recorded:
`N interaction record(s) could not be attributed to a test.` Under `ExclusiveOnly` the records two windows held
are recorded when there are any (until 4.7.2 the line was recorded at zero too).

**Content claims for parallel workers** (`IngestRequest.AttributeByClaims`, programmatic). Run before the window pass. A test declares the data it will touch as `claims` on its `start` record (or on a later `claims` record): customer ids, cache-key fragments, anything a captured record's URI or body would literally contain. A claim is matched against a body's text, so name a value (an id) rather than a note's syntax: a MongoDB reply's text changed in 4.19.6, when it became JSON, and a request's in 4.20.0, when a write's documents and statements joined it, so a claim can match them. A record goes to the test whose window contains its timestamp and whose claim appears in it, when exactly one such test exists. It is exact under fully overlapping windows provided concurrent tests touch disjoint data, and it is usually paired with `WindowAttribution = WindowAttributionMode.ExclusiveOnly`, which leaves a record inside two test windows unattributed instead of giving it to whichever test started last. A response takes its request's claim wherever the two sit in the files (until 4.14.9 a response read first was judged alone); one whose request matched no claim is judged on its own content, since a claim names its owner where a timestamp does not.

A record two in-flight tests claim is **contested**: counted, left for the window pass, and under `ExclusiveOnly` usually unattributed after it. The diagnostic names the contest (3.22.3):

```
776 interaction record(s) matched the claims of more than one in-flight test and were left for window attribution; most contested: sweep × worker-a on "cust-111" (512), sweep × worker-b on "cust-222" (264).
```

The top three, by records. The cause is nearly always one test: **a test that claims everything contests everything for as long as it runs.** A sweep over every seeded customer is honest to claim them all, and for its whole window every record of every worker sharing a customer with it is contested. Put such a test in the suite's serial pass, not beside the workers.

**An in-flight registry** (`Kronikol.Extensions.ProxyTap.InFlightIdentityRegistry`) is the live alternative
for concurrent suites — see [[Integration ProxyTap Extension|Integration-ProxyTap-Extension]]. It couples
the database tap to an HTTP tap in the same process, which is why window attribution is the default advice.

### Dropping traffic nobody asked for

A session-wide capturer also sees the seeder, the health probes, the warm-up. `IngestRequest.DropUnattributed`
is a predicate evaluated on every record that is *still* unattributed after the attribution passes and after the wire and span views have been merged — by the same
definition it uses, plus "names a test that does not exist" when `FoldUnknownTestsInto` is set. Returning
`true` discards the record **and its paired response**, so a dropped request never leaves a reply arrow
behind. Drops are counted in `IngestResult.Diagnostics`; a predicate that throws keeps the record and says so.

```csharp
DropUnattributed = record => record.ServiceName == "redis",   // the tee also sees the seeder
```

Programmatic only — there is no CLI flag, because a predicate is not a command-line argument.

### The run window: only this run's traffic

Taps that append for as long as the stack is up, read against a tests file that is per run, fold the
**previous run's** traffic (its test ids are no longer in the tests file) and the stack's start-up into
`--fold-unknown` — which then dwarfs the run it is meant to describe. `--run-window`
(`IngestRequest.DropOutsideRunWindow`) drops every interaction pair whose **request** lies before the run
began or after it ended, before attribution, and counts them as `DroppedOutsideRunWindow`. The window is:

- explicit: `--run-start <iso>` / `--run-end <iso>` (`RunStartedAt` / `RunEndedAt`; each implies the flag);
- else derived from the tests records: **start** = the earliest record of any kind — a host that writes
  `{"event":"testrun","testId":"__run__","status":"started","timestamp":…}` before the runner starts keeps the
  runner's own set-up (a global login) inside the run; **end** = the latest `testrun` marker that is not
  `started` (a reporter's `onEnd` verdict), else **open**, so a run that died never loses its late traffic;
- with no tests records and no explicit start nothing is dropped, and an `Other` diagnostic says why;
- a window that ends before it starts (explicit bounds the wrong way round, or a `RunStartedAt` after the tests
  file's end) is not applied: nothing is dropped, and an `Other` diagnostic says `the run window ends before it
  starts` with both instants (5.2.6; before, it dropped every record, the tests' own calls with them).

A pair is judged on its earliest timestamp, so a late response to an in-run request stays. Traffic inside the
window that belongs to no test — set-up, a health probe — is untouched and still reaches `--fold-unknown` /
`DropUnattributed`.

#### Two runs on one stack (5.3.0)

A stack that stays up for more than one run, a browser suite and then a device suite against the same services,
captures both runs and its own start-up in one file. Read against the browser run's tests file, `--run-window`
used to count all of it as one figure: the start-up's seeding, the device run's calls and the browser run's own
late calls were "26 dropped" where 4 were real losses. Only the host knows what lies outside the window, so it
says so:

- **`--setup-window <start>/<end>`** (`IngestRequest.SetupWindow`) keeps the stack's start-up: a call outside
  the run window that began in this window is kept in one scenario, **Stack start-up** (`--setup-name`,
  `SetupWindow.ScenarioName`), in a feature of its own drawn first. Every call in it has the phase `Setup`, it
  is not a test (counted as none, as the fold scenario is, with the **not a test** badge), and its time is not
  the run's. With `--separate-setup` it is drawn inside the Setup partition, so the page's Setup filter takes
  its calls out as it takes a test's setup.
- **`--other-run <name>=<start>/[<end>]`** (`IngestRequest.OtherRunWindows`, repeatable) leaves another run's
  traffic to that run's report: a call outside the run window that began in its window is not kept, and not
  counted as dropped.

Each call outside the run window is judged once, on its earliest record, in this order: inside the run window,
it is the run's (so a setup window never takes a test's calls, nor a runner's global login after the run's
`testrun` start marker); inside another run's window, it is that run's (the first declared wins an overlap);
inside the setup window, it is kept in the start-up; anywhere else, it is dropped and counted. A capture's step
bars, assertion notes and phase boundaries belong to a test and are never kept in the start-up. Bounds are
inclusive. A run with no end marker and no `--run-end` has an open window; with other runs declared, it is
closed where the first of them that begins after it began begins, and a call that began at that instant is the
other run's.

The entry counts only what no window explains, the figures first, then how many of those records name a test of
this run's tests file (an own call made after the run's verdict, or a clock that disagrees with the tests
file's at the run's edges), then the window:

```
4 interaction record(s) outside the run window dropped that no other window explains: 0 before the run began, 4 after it ended (2 name a test in this run's tests file). The run window: 2026-10-21T10:00:00.0000000+00:00 → 2026-10-21T10:00:11.0000000+00:00.
```

A report whose windows explain everything outside it has no such entry. What the windows explained is the run
doing what it was asked, so it is not a diagnostic: `IngestResult.SetupRecords` and `IngestResult.OtherRunRecords`
carry it for a library host, and `kronikol ingest` prints it right after `Replayed`:

```
--setup-window: 16 interaction record(s) outside the run window kept in "Stack start-up".
--other-run: 6 interaction record(s) outside the run window left to other runs: device 6.
```

A window that ends before it starts, another run with a blank name, or a setup scenario whose name or id is blank,
or whose id is the fold's or (from 5.4.2) a test's in the tests file, is not applied, and an `Other` diagnostic names
it; `kronikol ingest` refuses at parse, with exit 2, each its flags can give (a window the wrong way round, a blank
name). Before 5.4.2 a setup window with a test's id was applied: the start-up's calls joined that test, which was
then taken for the start-up, passed and not a test. With no run window to apply, the entry that says so says the
declared windows were not applied either.

Three things to get right:

- **Take the windows from the clock the taps use.** The run window comes from the tests file's clock, the
  declared windows from the host's and the records from the taps'; a skew moves records across a bound, and
  the entry's count at the run's edges is where it shows.
- **End the setup window where the start-up ends.** Whatever falls in it that no run claims is kept in the
  start-up, another run's late calls among them, unless that run is declared as running up to its last call.
- **Write the `testrun` start marker when the runner starts**, not before the stack starts: a run window that
  starts before the start-up leaves the setup window nothing to take, and the start-up is the run's, as before.

### Phases from steps

`--phase-from-steps` (`IngestRequest.PhaseFromSteps`) gives an interaction the phase of the top-level step
its call started in: `Given`/`Context` → `Setup`, `When`/`Then` (`Action`/`Outcome`) → `Action`,
`And`/`But`/`Conjunction` inherit the previous step's phase. A step's window is its `timestamp` plus its
`durationMs`. A request and its response (the records sharing a `requestResponseId`) take one phase, judged
on the pair's earliest record as `--run-window` judges it, so a response answered after its step ended takes
its request's phase (until 4.7.1 it took none, or the next step's). A record with no `requestResponseId` (or an empty one) is
judged on its own `timestamp`. Only records whose own `phase` is absent or names no phase are touched (`Unknown`,
or a value such as `Teardown`, which until 4.7.1 was kept and then read as `Unknown`), so a capturer that
knows better still wins, half by half, and a phase it wrote on either half is the pair's (the request's, when
both halves carry one). A step's `keywordType` wins over its keyword, which is how a step in any Gherkin language
gets its phase; the Cucumber Messages lane passes each pickle step's type from 4.1.0, so `Angenommen` and
`Wenn` are `Setup` and `Action` there too.

The phase is data: each call's `phase` in `TestRunReport.json`, the XML and YAML files and `kronikol query interactions
--group-by phase`. **It draws nothing.** From 3.0.45 to 4.0.2 this page, the option's documentation and the
command's usage said it made `SeparateSetup` partition an ingested diagram; it never did, because the
partition is drawn at the Setup/Action boundary (the marker `StartAction()` logs), which ingest made only from
a hand-written `kind: marker`, `markerKind: Phase` line. The partition is `--separate-setup`'s, below.

`kronikol ingest` prints how many records took a phase, as a line after `Replayed …`, zero included:
`--phase-from-steps: 4 interaction record(s) took the phase of the step their call started in.` Zero is the
value worth a look: steps written without `durationMs` are instants, so no call falls inside one. The count is
not a diagnostic; until 4.7.1 it was one, of kind `Other`, so every `kronikol query` answer carried it.

### The Setup partition (4.1.0)

`--separate-setup` (`ReportConfigurationOptions.SeparateSetup`) draws a test's setup calls inside a `Setup`
partition, highlighted `#F6F6F6` ([[Phase Aware Tracking|Phase-Aware-Tracking]]). An in-process run draws it at
its boundary, the marker `StartAction()` logs or the one the test's client logs before its first request after
a request made in a `Given` step. An ingest synthesises that boundary for each test:

1. **From the steps:** at the start of the test's first `When`/`Then` step that follows a `Given` step (the
   tests file's top-level steps, phased as above, with `--phase-from-steps` or without it). A call at that
   instant is on the action side.
2. **Else from the calls' phases:** just before the test's first request phased `Action` that follows one
   phased `Setup` (phases the capturer wrote, or `--phase-from-steps` set), for a harness with no steps.
3. **Not at all** when the test's capture carries its own boundary (a `kind: marker`, `markerKind: Phase`
   line, which is drawn where it is), or draws its own step bars (a store projected from an in-process run,
   which drew whatever boundary it had); and not from the steps when no call of the test came before it: as
   in-process, a partition only after something happened in setup. A first step that is a `When` draws none.

Without the flag nothing is added, so every other ingest draws what it drew before 4.1.0 (a boundary also ends
a run of identical calls that `--collapse` would fold). A library caller who set both `SeparateSetup` and
`PhaseFromSteps` gets the partition from 4.1.0, where before it got none.

---

## Resilience: a broken part must not cost you the whole report

### Torn lines: a killed capturer must not cost you the report

A process killed mid-write leaves a truncated last line. By default such a line is **skipped and counted**,
not thrown: `kronikol ingest` prints `N malformed line(s) skipped` with the file, line number and the first
80 characters of each, and every entry appears in `IngestResult.Diagnostics` as `MalformedLine`. A run that
died halfway still produces a report from every complete line.

`--strict` (`IngestRequest.StrictParsing`) restores the old behaviour — a `FormatException` naming the line —
for a pipeline where a producer emitting garbage should be loud.

The readers take an optional collector directly if you need the same tolerance yourself:

```csharp
var malformed = new List<MalformedLine>();
var records = NdjsonInteractionReader.ReadFile(path, malformed);
```

### Diagrams: one broken scenario costs you that scenario

Producing or rendering a diagram can fail for reasons that have nothing to do with the other scenarios — a
node render that timed out, a PlantUML server 5xx, a formatting processor that could not parse one body.
Each scenario's diagram production **and** each render call is isolated: the scenario that failed shows a
red note in place of its picture

```
hnote across <<renderError>> #ffdddd
⚠ diagram could not be generated: TimeoutException: the render process did not answer
end note
```

every other diagram is untouched, and the failure is recorded as a `RenderFailure` diagnostic naming the
scenario. Report *outputs* are isolated the same way: an HTML file, a data file or the component diagram
that cannot be written is recorded as an `OutputFailure` and every other output is still produced.

### Capitalisation: step labels read as sentences

Step and assertion labels arrive from wildly inconsistent producers — a Playwright assertion message, a
LightBDD sub-step, a hand-written `expect(x, "message")`. `ReportConfigurationOptions.CapitaliseStepText`
(default **on**; `--no-capitalise` off) upper-cases the first **letter** of every step and assertion label
that carries **no Gherkin keyword**:

- leading whitespace and marker glyphs (`✓ ✗ ⚠ • -`) are skipped, so `✓ the envelope was empty` becomes
  `✓ The envelope was empty`;
- a label whose first non-marker character is an opening quote or bracket (`" ' ( [ {` and the typographic
  ones) is left **exactly** as it is — the quoted literal is the producer's content, and re-casing it would
  corrupt a locator or an identifier;
- a label whose **first word is a camelCase identifier** (`graphqlErrorMessages reads…`, `iPhone…`) is left alone for
  the same reason, and is not counted as a violation;
- a step **with** a keyword is never touched: the rendered line already starts with the capitalised keyword
  (`Given the mock is armed`) and the author's casing after it is meaningful;
- culture-invariant, Unicode-aware (`é`→`É`, `ł`→`Ł`), idempotent.

**Titles too.** `ReportConfigurationOptions.CapitaliseTitles` (default **on**; the same `--no-capitalise` turns
it off) applies the same helper to every **feature, rule and scenario title** — and to an outline's template
title, so its members still group — so a Gherkin `Scenario: the overview renders` is shown as `The overview
renders` in every view, including the living documentation. Quoted, bracketed, numeric and symbolic titles are
left alone; example display names are never touched. `DiagnosticKind.TitlesNotStartingWithCapital` counts what
is left. Because a scenario's `stableId` is computed from the displayed title (or from the name recorded for it as
`stableIdName`, 5.16.5, which the helper capitalises the same way), a title the rule changes gets a new `stableId`
(titles that already start with a capital are unaffected).

> **`stableId` changed in 3.0.47.** A scenario's example values are now part of the hash. Without them
> every row of a scenario outline sharing a display name hashed identically — measured on the checked-in
> ReqNRoll example: 6 scenarios, 4 distinct ids, with three rows of one outline colliding. Since the
> field is documented as the key for matching a test across runs, and per-row matching is exactly the case
> that matters, they now differ. Parameterised scenarios therefore get new ids once; anything storing them
> historically sees a single discontinuity. Non-parameterised scenarios are unaffected.

> **`stableId` changed again in 3.1.0**, this time for every scenario: the hash is now scoped to the test
> suite, so two projects that both have a `Cake` feature with an `Order a cake` scenario stop minting the
> same id. **An ingested run is unscoped** — the suite is resolved from the test assembly that produced
> the run, and `kronikol ingest` runs in the tool's own directory, which is deliberately never treated as
> a suite (scoping an ingested run to `Kronikol.Tool` would key every capture ever replayed to the program
> that replayed it). So ids from `kronikol ingest` keep the pre-3.1.0 form and stay comparable with the
> reports you already have. To scope them, give the ingest `--suite <name>` (5.15.0), or run the pipeline
> in process and set [`SuiteName`](Report-Configuration) on the `ReportConfigurationOptions` you hand to
> `IngestPipeline`. Either way the first scoped run starts a new history stream.

The rule is applied once, over the finished model, so the HTML, JSON, XML and YAML views of a step cannot
disagree — and the diagram's step bars and ✓/✗ notes go through the same helper
(`Kronikol.Reports.StepText`), so the picture and the step list read alike. What is left over — the quoted
literals it deliberately skips, and anything a producer slipped past it — is reported as
`StepsNotStartingWithCapital` with the first five examples, so the gap is visible instead of merely present.

### Diagnostics

`IngestResult.Diagnostics` is a read-only list of `DiagnosticEntry(Kind, Message, ScenarioId?)`, printed by
`kronikol ingest` and meant to be surfaced by a host (a dashboard, a CI summary):

| Kind | |
|---|---|
| `MalformedLine` | A capture line was skipped (file, line number, first 80 characters). |
| `RenderFailure` | A diagram could not be produced or rendered; that scenario shows the placeholder note. |
| `OutputFailure` | One report output failed; the others were still written. |
| `StepsNotStartingWithCapital` | Labels that still do not read as sentences, with examples. |
| `UnattributedInteractions` | How many records could not be attributed to a test. What a pass did attribute is not a diagnostic (`kronikol ingest` prints the window pass's count). |
| `DroppedUnattributed` | How many records `DropUnattributed` discarded. |
| `DroppedOutsideRunWindow` | How many records lay before the run began or after it ended (`--run-window`) that no declared window explains, how many of them name a test of this run's tests file, then the window. From 5.3.0 the figures come first, so a query answer's one line keeps them, and what `--setup-window` kept and `--other-run` left to other runs is not in it. |
| `TitlesNotStartingWithCapital` | Feature/rule/scenario titles that still start with a lower-case letter, with examples. |
| `AttachmentFailure` | Attachments the report does not hold: not found, there when attached and gone, not copied, a path not usable here, a Cucumber body that could not be written; and files that changed after they were attached. One entry per report, count first (4.27.2). Also a file `--clean-attachments` could not delete. |
| `CaptureDegraded` | A capture component — a tap, a sink — lost or skipped data (a decoder that gave up on a connection, an oversize payload streamed past, export payloads dropped or refused), or a tap could not carry what it was given (a forward or a connect to the real server that failed, an accept that failed), or closed a connection whose caller or peer stalled past a time limit. Raised by the **host** through `HostDiagnostics` / `--diagnostic`, never by the ingest itself. |
| `StepAttributionMismatch` | A step's delimiter did not match the step it should have opened, so the calls up to the next delimiter that does match carry no `stepPath`. Before 5.28.5 this reached no output. |
| `ResultDefaulted` | Scenarios that started and never reported an end took `ResultWhenUnknown` (by default `Passed`) instead of a verdict, and how many. |
| `BackgroundCalls` | Calls made under a scenario's identity after it ended, moved to no scenario and listed in the report's background section; one entry per scenario. |
| `HistoryUnavailable` | Cross-run history was not read or not written: no ledger found, a newer format, a lock held past the retries, or a companion file that could not be read. The message says what to do. |
| `HistoryPartialRun` | The run lacked more than `HistoryPartialThreshold` of the previous run's scenarios and was recorded as partial. |
| `HistoryLedgerDamaged` | Lines of the history ledger could not be parsed and were skipped; `kronikol history verify` says which. |
| `HistoryShapeTemplate` | A `HistoryShapeTemplates` rule did not compile, or timed out, and was skipped; or it holds a `%XX` escape, where the path it is matched against is unescaped (5.17.0). |
| `ReportRotationFailed` | The previous run's files could not be moved to `runs/<run>/`, or a run past `KeepRuns` could not be removed. The message names the file. |
| `OptionNotApplied` | An option was set that the run's configuration ignores, such as a PlantUML theme under browser or Node rendering. The message names it. |
| `Other` | Anything without a dedicated kind yet, e.g. that no run window could be derived, so `--run-window` dropped nothing. |

Empty is the happy path. Report generation is diagnostics, never a reason for a run to fail: nothing here
throws.

### Host diagnostics

The ingest can only report what it sees in the files. The host that ran the capture usually knows more —
a `TcpTap` whose decoder gave up on a connection (every arrow after that moment is missing, and the file
looks healthy), an `OtlpTap` that dropped export payloads, a `ProxyTap` that answered `502`.
`IngestRequest.HostDiagnostics` (`IReadOnlyList<DiagnosticEntry>`, default empty) carries that knowledge
into the report **verbatim**: the entries come first in `IngestResult.Diagnostics`, are listed on the
labs page beside the report (`TestRunReport.labs.html`, 4.6.0), appear in the **Diagnostics** tab of
`TestRunReport.html` (5.0.0, `ShowReportDiagnosticsSection`, on by default, which
`kronikol ingest --no-diagnostics-section` turns off; from 3.21.0 to 4.x a collapsed **"Report diagnostics"**
block, off by default, which `--diagnostics-section` drew), and are in the
top-level `diagnostics` array of `TestRunReport.json` (`{ kind, message, scenarioId }`, described by
`TestRunReport.schema.json`). Every tap exposes the same surface — `TcpTap.Diagnostics()`,
`ProxyTap.Diagnostics()`, `OtlpTap.Diagnostics()` — one `CaptureDegraded` entry per non-zero problem counter,
worded for a report reader, empty while healthy:

```csharp
HostDiagnostics = [.. redisTap.Diagnostics(), .. otlpTap.Diagnostics(), .. proxyTaps.SelectMany(t => t.Diagnostics())],
```

On the command line the same thing is `--diagnostic "<kind>:<message>"` (repeatable). With an empty list
nothing changes: no host entries on the labs page or in the report, an empty `diagnostics` array, the
result exactly as before. Details and the rendering rules: [[Diagnostics-and-Debugging]] → *Host diagnostics*.

---

### First-call warm-up (4.8.0)

An ingested run is marked by the same rule as a .NET run ([Why is my first scenario slow?](Why-Is-My-First-Scenario-Slow)): its data file
carries `warmUp` and `warmUpSeconds`, and the CLI reads them. Several capture or messages files make one run, and no
record says which process served a call, so the rule judges each kind of call's first across all the files: a second
worker's own first call goes unmarked. That only marks less; it never marks a call that was not slowed.

## Design notes

- **Correlation is `Scenario.Id == testId`, byte-for-byte.** `testName` is cosmetic.
- **Order is enqueue order.** The sequence diagram never sorts by timestamp itself; the pipeline sorts for you.
- **Multiple hops of one call chain** (`web→graphql`, `graphql→myDotnetService`) are separate pairs with the same `testId` — they all render in the same scenario, in time order.
- **Parity.** The same schema is the contract for the Java (`Kronikol4J`) and Node (`@kronikol/*`) ports — see `plans/JAVA_PORT_PLAN.md` / `plans/NODE_PORT_PLAN.md` in the repo.
- **The same files also export the other way.** `kronikol export` pushes these NDJSON captures to an OTLP/HTTP collector as OpenTelemetry spans, so the traffic only Kronikol saw shows up in Tempo/Jaeger next to the app's real traces — see [[Exporting to OpenTelemetry]].

## History for ingested runs (3.9.0)

An ingested run writes its reports through the same generator as a live one, so it reads and appends to
the [cross-run history ledger](Cross-Run-History) the same way — resolved from the reports directory
when the ingest is not run inside a repository — and its `Failures.md` and the labs page beside its
report (4.6.0) carry the verdicts. Runs that
were never ingested can still enter the ledger: `kronikol history import` reads Kronikol reports, CTRF
documents (`--from-ctrf`) and Allure results (`--from-allure`), with the stable id computed the way
Kronikol computes its own.
