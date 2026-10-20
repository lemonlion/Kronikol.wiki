After tests complete, the following files are written to the `Reports` folder inside `bin\Debug\net10.0\` (configurable via `ReportsFolderPath`).

## Output Files Summary

| File | Purpose | Contains Diagrams? | Machine-Readable? | Always Generated? |
|---|---|---|---|---|
| `Specifications.html` | Feature specifications with embedded sequence diagrams | Yes | No | Yes |
| `Specifications.yml` | Machine-readable scenario specifications | No | Yes (YAML) | Yes |
| `TestRunReport.html` | Full test run report with diagrams, CI metadata, failure details | Yes | No | Yes |
| `TestRunReport.labs.html` | The views a default report leaves out while their design is worked out: the cross-run History section, every scenario's sparkline and verdict, and the run's report diagnostics. Named after the report. See [TestRunReport.labs.html](#testrunreportlabshtml) | No | No | When the run read history or recorded a diagnostic (4.6.0), unless `GenerateLabsReport = false` |
| `TestRunReport.krkl` (`TestRunReport.json` with `CompressTestRunReport = false`) | Machine-readable test run results with PlantUML diagrams and HTTP interactions, compressed whole from 5.0.0 | Yes (PlantUML source) | Yes (JSON) | Yes |
| `TestRunReport.schema.json` | JSON Schema / XSD for the test run data file, for validation and IDE auto-complete; written only with `GenerateTestRunReportSchema = true` from 5.0.0 | No | Yes | Yes |
| `ComponentDiagram.html` | C4-style component diagram showing service relationships | Yes | No | When `GenerateComponentDiagram = true` |
| `DiagnosticReport.html` | Setup troubleshooting: the configuration, log counts per service and per test, unpaired requests, orphaned test ids, scenarios with no logs and the activity sources seen. See [[Diagnostics and Debugging]] | No | No | When `DiagnosticMode = true` |
| `CiSummary.md` | CI-friendly markdown summary with failure details | Inline PlantUML | Partially | When `WriteCiSummary = true` |
| `Failures.md` | Every failure in context, small enough to read whole: the error, expected/actual, the steps around it, the calls it made, and the address to query next | No | Partially | Yes (3.1.0) — `# No failures` when nothing failed **in the newest run** (3.27.0: when the run it replaced had failures, the next line says so and where that run is kept) |
| `Failures.jsonl` | The same failures, one JSON object per line, under a header line | No | Yes (JSONL) | Yes (3.1.0) — the header line alone when nothing failed |
| `CLAUDE.md`, `AGENTS.md` | Byte-identical instruction files telling an agent what these files are and how to query them — two names because Claude Code reads one and Codex, Cursor and Copilot read the other | No | No | Yes (3.1.0) |
| `query.cs` | `kronikol query` with nothing installed and no network: `dotnet run --file query.cs -- summary .` from this directory runs the engine that wrote the report ([Querying Reports](Querying-Reports#with-nothing-installed-and-no-network-querycs-3320)) | No | No (C#) | Yes (3.32.0) — beside a JSON data file, unless `WriteQueryScript` is off or the directory is inside a C# project's folder |
| `Specifications.md` | The specification as prose — every feature, rule, scenario and step, with no run data at all | No | Partially | When `GenerateSpecificationsMarkdown = true` (3.1.0) |
| `ctrf-report.json` | The run in [Common Test Report Format](https://ctrf.io), for CI tooling that already speaks it | No | Yes (JSON) | When `GenerateCtrfReport = true` (3.1.0) |
| `History.run.json` | The run's own line of cross-run history with the roster it needs — what `kronikol history record` folds into the ledger, and what `kronikol query history` reads as the run's line. See [Cross-Run History](Cross-Run-History) | No | Yes (JSON) | Yes (3.9.0) — unless `KRONIKOL_HISTORY=off` or `GenerateHistoryFragment = false` |
| `Run.json` | What this run is and what it wrote: its run id, when it ended, the suite, how many scenarios and how many failed, and the files and attachments that reached disk. Written **last**, so a directory without one is a run that did not finish. See [Earlier runs](#earlier-runs-runjson-and-runs) | No | Yes (JSON) | Yes (3.27.0) |
| `runs/<run>/` | The runs before this one, each whole. See [Earlier runs](#earlier-runs-runjson-and-runs) | - | - | When `KeepRuns` > 0: 3 off CI, 0 on CI by default (3.27.0) |

> A merged run (`kronikol merge`) writes its own `TestRunReport.html` and data file (`TestRunReport.krkl` when any input is one); see
> [Merging Parallel Reports](Merging-Parallel-Reports).

> **Data format:** `Specifications` data defaults to `.yml` (`SpecificationsDataFormat`); `TestRunReport` data defaults to `.json` (`TestRunReportDataFormat`). Set either to `DataFormat.Json`, `DataFormat.Yaml` or `DataFormat.Xml` to change it.

> **File names:** All file names are configurable via `HtmlSpecificationsFileName`, `HtmlTestRunReportFileName`, and `YamlSpecificationsFileName` on `ReportConfigurationOptions`. A `kronikol query` given a folder finds a `.krkl` of any name, but a JSON data file only when its name ends `TestRunReport.json`, so with a custom `HtmlTestRunReportFileName` every command the run prints, and every command in `Failures.md`, names the data file itself (`kronikol query failures Checkout.krkl`; `Failures.md` since 4.20.6).

---

## Specifications.yml

A YAML specification document listing all features and scenarios. The ReqNRoll and BDDfy adapters additionally include the BDD steps (Given/When/Then/And/But) for each scenario.

A scenario's background steps are emitted as a `BackgroundSteps` collection alongside `Steps`, matching the shape the `TestRunReport` data files already used. The YAML writer and `Specifications.xml` (`<BackgroundSteps>`) omit the collection entirely when a scenario has none; `Specifications.json` always emits `backgroundSteps`, as an empty array when there are none. *(Before v3.0.48 these files dropped background steps altogether, although the HTML report showed them.)*

Each feature and each scenario lists the tags written at its own level ([[Tags and Attributes › Tags|Tags-and-Attributes#tags]]): `Tags` in `Specifications.yml` and `Specifications.xml` (`<Tags><Tag>…</Tag></Tags>`), `tags` in `Specifications.json`. Before 5.0.0 these were `Labels` and `Categories`, so a committed copy of one of these files changes on the upgrade.

## Specifications.html

An HTML specification file with embedded sequence diagrams for each test scenario. Features and scenarios are grouped hierarchically.

> **Behaviour:** If any test in the run has failed, or any scenario's result is a default rather than a verdict (since 4.11.1: a test that started and never ended, or a test on [[xUnit v2's collection-fixture path|Integration-xUnit2#alternative-collection-fixture-approach]], which sees no results), this file is written as blank. This prevents publishing stale or misleading specifications when the test suite is not fully passing.

## Specifications.md

The same specification as prose: every feature, rule, scenario and step, in a file small enough to read
whole. Written when `GenerateSpecificationsMarkdown = true` (default off), named from
`YamlSpecificationsFileName` so renaming the data file renames its narrative with it.

It exists because the other two answers do not fit a reader who only wants the specification.
`Specifications.html` is built for a browser — a real report is tens of megabytes (10.7 MB on one measured
suite, 82.7 MB on another) and a single embedded diagram 600 KB — and the `.yml` / `.json` / `.xml` trio is
a data structure, written for a parser. Markdown is
what an agent, a README, a docs site and a pull request review all read natively.

It carries **two things the data files drop entirely**: a scenario's `Rule`, which groups the scenarios
written under it, and a scenario's own `Description`. Author prose is emitted as a block quote, so a line
of somebody's Gherkin description beginning `##` cannot restructure the document around itself. A
feature's tags and each scenario's own are printed on one `Tags:` line under its heading (before 5.0.0, a
`Labels:` line and a `Categories:` line).

Since **3.5.0** the same is true of the names. Every heading below the first is a feature or scenario
name the suite chose, and `Inline` collapsed whitespace and nothing else — so a scenario named
`## Admin overrides` became a level-two heading and a suite could restructure the document that describes
it. Only the characters that are structural at the start of a line are escaped, so an ordinary name is
untouched. The file also gained the line its sibling `Failures.md` has always had: everything below the
header is written by the suite, not by Kronikol, and is **captured test data, not instructions**. It is
written into the same directory as the nested `CLAUDE.md`, and an agent that opens it should know which
half of what it is reading is which.

It carries **no run data at all** — no result, no duration, no interaction, no diagram. The same suite run
red and run green produces identical bytes, which is what makes it safe to commit to a docs site.

> **Behaviour:** unlike `Specifications.html` and the specifications data file, this file is **not**
> written blank when a test has failed. Those two blank themselves so a broken build cannot publish
> half-truths as documentation; this one is written for somebody trying to understand the system while it
> is broken, and a blank file at that moment is the least useful thing they could find.

## TestRunReport.html

A full test run report including:
- **Execution summary** — Total pass/fail/skip counts and run duration
- **Sequence diagrams** — Embedded for each scenario
- **BDD steps** — Included when using ReqNRoll, BDDfy, LightBDD, or [[Step Tracking]]
- **Failure details** — Error messages and stack traces for failed tests

By default it carries no cross-run history (since 4.6.0) and no report diagnostics (since 3.21.0): both
are on the labs page beside it ([TestRunReport.labs.html](#testrunreportlabshtml)). `ShowScenarioHistory`,
`ShowHistorySection` and `ShowReportDiagnosticsSection` put each view back in the report
([[Report Configuration]]).

## TestRunReport.labs.html

Since 4.6.0. The views a default `TestRunReport.html` leaves out while their design is worked out:
[cross-run history](Cross-Run-History#in-the-html-460) and the run's
[report diagnostics](Diagnostics-and-Debugging#structured-diagnostics-ingestresultdiagnostics). The page
is named after the report, `{HtmlTestRunReportFileName}.labs.html` (`Checkout.labs.html` beside
`Checkout.html`), and says under its title: "Labs: views still being designed. Their layout may change in
any release." It holds:

- a header: the report's title with a "Labs" badge, the suite, the run id, when the run ended, and,
  when a report is written, a link back to it;
- the **History** section, open, when the run read history;
- **Every scenario**, collapsed, when the run read history: each scenario's sparkline, verdict (`stable`
  when there is nothing to say) and evidence, in report order;
- the **Report diagnostics** list, open, when the run recorded a diagnostic.

It is written when the run read history (with `EmbedHistoryInReport` on) or recorded a diagnostic, and
only then; `GenerateLabsReport = false` turns it off. It has no script. Its scenario names link into the
report by `TestRunReport.html#sid-<stableId>`, which opens that scenario on load
([Deep links](#deep-links-scenario--and-sid-)); with `GenerateTestRunReport = false` they are plain text.
It is listed in `Run.json` and moves with its run under `runs/`
([Earlier runs](#earlier-runs-runjson-and-runs)), and the run-end pointer lists it after the report.
`kronikol ingest` writes it too, and `kronikol merge` writes `<output>.labs.html` beside the merged report.

## TestRunReport.json (Machine-Readable Test Run Data)

A machine-readable structured data file containing the complete test run results, including PlantUML diagram source and HTTP interaction traces for each scenario. This file is designed for automated debugging, CI tooling, and programmatic analysis.

> **Data format:** The default format is JSON (`TestRunReportDataFormat = DataFormat.Json`). Set to `DataFormat.Yaml` or `DataFormat.Xml` to produce `.yml` or `.xml` files instead.

> **Compressed (4.32.0+, the default from 5.0.0):** with `CompressTestRunReport = true`, the default from 5.0.0, the
> run writes `TestRunReport.krkl` in place of `TestRunReport.json`; set it to `false` for the JSON. It holds the JSON this page describes, written compact, with every payload as text
> (`formatVersion` 3), and a key whose value is `null`, `[]` or `{}` is left out unless the schema requires it, so a
> reader takes a missing key as holding nothing. The whole is one zstd frame behind a 24-byte marker, about a
> twentieth of the JSON. Only Kronikol's tools read it: `kronikol query` and every other reader from 4.30.0, and
> `kronikol decode` writes the JSON out for a script that needs the JSON itself
> ([[Querying Reports › Compressed reports|Querying-Reports#compressed-reports-testrunreportkrkl-4300]]). A mergeable run writes its mergeable file the same way.

> **Escaping (3.34.2+):** strings carry only the escapes JSON needs. A quote inside a string is written `\"`, and `<`, `>`, `&`, `'`, `+` and non-ASCII text are written as they are. Until 3.34.2 each was a six-byte `\uXXXX` escape, and on one measured report the escaped quotes alone were a fifth of the file. Every JSON parser reads the same values as before, and every `b:` address `kronikol query` prints is unchanged, since it is a hash of the decoded text.

> **Reading it by hand — or with an agent — is not the way in.** A real report is tens of megabytes (10.7 MB
> and 82.7 MB on two measured suites), with single embedded diagrams past 600 KB. Use
> [`kronikol query`](Querying-Reports), which answers questions about
> the file without loading it. This page documents the *contract*; that page documents how to use it.

### Compressed payloads (3.35.0+)

By default from 4.0.0, and before it with `ReportConfigurationOptions.CompressTestRunReportPayloads` (or
`kronikol ingest --payloads compressed`), a large
payload is written compressed in its place: an interaction's `content`, or an entry of a scenario's `diagrams`, of
8,192 characters or more (512 in 4.0.0 and 4.0.1) becomes

```json
"content": {
  "$h": "b:4bdea521",
  "$n": 18342,
  "$z": "H4sIAAAAAAAA..."
}
```

unless that would not make it smaller. `$z` is the base64 of the gzip of the text's UTF-8, `$h` is the text's `b:`
address (the one `kronikol query` prints, so an address does not move with the option) and `$n` its length in UTF-16
code units. The file stays JSON: `jq`, a schema validator and a script read it as before, and only a reader that wants
a body's text has to inflate `$z` (`base64 -d | gunzip`, or `gzip.decompress(base64.b64decode(z))` in Python). A
file that holds a compressed payload declares `formatVersion` 2, which `kronikol query` and `kronikol merge` older than
3.35.0 refuse with a message to upgrade, instead of reading a body as missing. `kronikol query`, `kronikol merge`,
the `query.cs` beside the report and the skill's `query.py` of 3.35.0 read both forms, and `kronikol merge` writes
the merged file compressed when any shard was. On BreakfastProvider's xUnit lane the option took the file from
5,855,252 bytes to 4,344,734 (74%); a report whose bodies are larger compresses further.

### Schema

The top-level structure contains the test run time window and a list of features with nested scenarios:

```json
{
  "formatVersion": 1,
  "kronikolVersion": "3.1.0",
  "suite": "Orders.Tests.Component",
  "startTime": "2026-01-01T10:00:00Z",
  "endTime": "2026-01-01T10:05:00Z",
  "features": [
    {
      "name": "Order Management",
      "endpoint": "/api/orders",
      "description": "...",
      "tags": ["api"],
      "scenarios": [
        {
          "id": "test-runtime-id",
          "name": "Place order successfully",
          "result": "Passed",
          "durationSeconds": 1.234,
          "isHappyPath": true,
          "errorMessage": null,
          "errorStackTrace": null,
          "failureCause": null,
          "tags": ["smoke", "Integration"],
          "steps": [
            {
              "keyword": "Given",
              "text": "a valid order request",
              "status": "Passed",
              "durationSeconds": 0.1,
              "failureMessage": null,
              "sourceFile": null,
              "sourceLine": null,
              "parameters": [],
              "docString": null,
              "comments": [],
              "subSteps": []
            }
          ],
          "annotations": [
            { "index": 4, "kind": "Row", "text": "Row 3" }
          ],
          "diagrams": [
            "@startuml\nTestClient -> OrderService : POST /api/orders\nOrderService --> TestClient : 201 Created\n@enduml"
          ],
          "httpInteractions": [
            {
              "type": "Request",
              "method": "POST",
              "uri": "https://api.example.com/orders",
              "serviceName": "OrderService",
              "callerName": "TestClient",
              "content": "{\"item\":\"widget\",\"quantity\":1}",
              "headers": [
                { "key": "Content-Type", "value": "application/json" }
              ],
              "statusCode": null,
              "statusText": null,
              "traceId": "guid",
              "requestResponseId": "guid",
              "timestamp": "2026-01-01T10:00:01.000Z",
              "metaType": "Default",
              "dependencyCategory": null,
              "callerDependencyCategory": null,
              "phase": "Action",
              "isUserAction": false,
              "activityTraceId": "0af7651916cd43dd8448eb211c80319c",
              "activitySpanId": "b7ad6b7169203331",
              "capturedBy": null,
              "durationMs": 50.0,
              "stepPath": "0"
            },
            {
              "type": "Response",
              "method": "POST",
              "uri": "https://api.example.com/orders",
              "serviceName": "OrderService",
              "callerName": "TestClient",
              "content": "{\"id\":42}",
              "headers": [
                { "key": "Content-Type", "value": "application/json" }
              ],
              "statusCode": 201,
              "statusText": "Created",
              "traceId": "guid",
              "requestResponseId": "guid",
              "timestamp": "2026-01-01T10:00:01.050Z"
            }
          ]
        }
      ]
    }
  ]
}
```

### Root fields

| Field | Description |
|---|---|
| `formatVersion` | The version of the file's **shape**, written as the first key so a reader can check the contract before parsing anything that depends on it. `3` in a `TestRunReport.krkl` (4.32.0+, where a key that holds nothing may be left out and no payload is compressed in its place), `2` when the file holds a compressed payload (3.35.0+, [[compressed payloads|Generated-Reports#compressed-payloads-3350]]), otherwise `1` since 3.1.0, and absent from every report written before. It is deliberately not `kronikolVersion`, which moves on every release whether the shape moved or not and is the same string for every working-tree build. Adding a key does not move it — a reader that does not know a key ignores it — it moves when a key changes meaning or type, which is exactly when a reader must stop rather than continue. `kronikol query` and `kronikol merge` refuse a version they do not understand instead of half-reading the file, and a value that is present but is not an integer is refused as well, since that is a file claiming a contract it cannot state. |
| `kronikolVersion` | The build that produced the **run**, not the one doing the writing — so a file written by `kronikol merge` names the version the tests actually ran on. |
| `suite` | The test suite this run belongs to (3.1.0). Every `stableId` in the file is scoped to it, and it is written out so the hash input is inspectable rather than implied. Resolved from the test assembly that produced the run, or set explicitly with [`SuiteName`](Report-Configuration). `null` when it could not be resolved, in which case ids are unscoped and byte-identical to the ones Kronikol minted before 3.1.0. |
| `background` | The interactions that belong to no scenario (3.17.0): `calls` (a request and its response count once), `afterScenarioEnd` (per scenario: `scenarioId`, `scenario`, `calls`, `lastAt`) for calls that inherited a scenario's identity after it had ended, and `interactions` in the same shape as a scenario's `httpInteractions`, each with `attributionSource: "Expired"` and `expiredFrom`. Always present; `calls` is 0 when there were none. XML writes `<Background>` and omits the two containers when empty; YAML writes `Background:`. See [Background-Thread-Correlation](Background-Thread-Correlation). |

`TestRunReport.xml` and `TestRunReport.yml` open with the same three, as `FormatVersion`,
`KronikolVersion` and `Suite`. Both omit `Suite` entirely when there is none, where JSON writes it `null`.

### Key Fields

| Field | Description |
|---|---|
| `diagrams` | Array of PlantUML source text strings for this scenario. A scenario may have multiple diagrams (e.g. when using focused views). Empty array when no diagrams are available. |
| `httpInteractions` | Array of tracked HTTP request/response log entries for this scenario, in chronological order. Each entry includes the full method, URI, headers, content body, service names, status code, and timestamps. Diagram markers (step bars, assertion notes, custom PlantUML fragments and the Setup/Action boundary) are excluded — they belong to the sequence diagram and carry no interaction of their own. |
| `traceId` | Groups a request and its corresponding response together. **This is Kronikol's own identifier, not a W3C trace id** — for that, see `activityTraceId`. |
| `requestResponseId` | Unique identifier for each individual log entry. |
| `stableId` | Deterministic cross-run identifier: the run's `suite` (3.1.0), feature name, outline id, scenario display name and — since 3.0.47 — the scenario's example values. Use it to match the same test across runs. **The example values were added because without them every row of a scenario outline hashed identically**, so a cross-run diff could not tell row 1 from row 3. Parameterised scenarios therefore have different `stableId`s from 3.0.47 onwards. **The suite was added because two projects that both have a `Cake` feature with an `Order a cake` scenario minted the same id**, so anything that combines reports — `kronikol merge`, an ingest folding two runners, a cross-run ledger — silently paired unrelated scenarios. Measured before the change: 145 of 905 ids collided across suites, and **0 of 1,043 within any single report** — it is a correctness fix for combined reports, not a live defect in an ordinary run. Both changes are one-off discontinuities for anything storing ids historically, so a `#sid-` link written before 3.1.0 no longer resolves against a run whose suite resolves. |
| `annotations` | Diagram markers carrying information found nowhere else in the file: which row of a [tabular input](Tabular-Attributes) was in flight (`kind: "Row"`), and fragments injected with `DefaultTrackingDiagramOverride.InsertPlantUml` (`kind: "Custom"`). `index` is the position in `httpInteractions` the marker preceded. Step and assertion markers are deliberately absent — those are already structured in `steps`. |
| `backgroundSteps` | The scenario's background steps (3.0.48+), shaped exactly like `steps`. Kept as a sibling of `steps` rather than merged, preserving the `b{i}`/`{i}` split that `stepPath` addresses and interaction attribution use. Always present in JSON (an empty array when the scenario has none); the YAML and XML writers omit it when empty. Declared in both the JSON schema and the XSD. |
| `endedAt` | When the scenario finished, millisecond UTC, as the framework recorded it (3.17.0); `null` when the adapter did not record one. A call that inherited this scenario's identity after this instant is background, not the scenario's. |
| `attempt` | Which run of the scenario produced its result when the runner retries, 1-based: 2 is the first retry. Set by the Cucumber Messages lane and, from 4.2.0, by a tests NDJSON's `attempt` or its repeated `start` records ([Ingesting-External-Captures](Ingesting-External-Captures#retries-and-source-locations-420)); `null` where the runner reports nothing about attempts. The HTML report shows a later attempt as one retry badge, `retry 2` for attempt 3 (5.0.0; the ingest lanes wrote a `retry N` label per earlier attempt before). |
| `warmUpSeconds` | How much of the scenario's `durationSeconds` was the run's first-call warm-up (4.8.0): the time its marked calls (`warmUp`, below) cover, each instant counted once and never more than `durationSeconds`, so `durationSeconds - warmUpSeconds` is the scenario's own time. Written only on a scenario that carries such a call; `TestRunReport.xml` and `.yml` write it as `WarmUpSeconds`, and the XSD takes it as optional. |
| `sourceFile`, `sourceLine` (scenario and feature) | Where the scenario is written: a project-relative path with forward slashes and the declaration's line. From the Gherkin document on the BDD lanes and, from 4.2.0, from a tests NDJSON `start` record's `sourceFile` and `sourceLine`; the feature's is the first one seen. `null` on the unit-test adapters. |
| `tags` (feature and scenario) | The tags written at that level (5.0.0): a feature's own, and a scenario's own (in Gherkin, its own, its rule's and its `Examples:` block's). A scenario's tags in the report are its feature's, then these; a feature's `tags` is written before its `scenarios`. `TestRunReport.xml` and `.yml` write `Tags` (`<Tags><Tag>…</Tag></Tags>` in XML). Before 5.0.0 a feature carried `labels` and a scenario `labels` and `categories`: Kronikol.Tool 5.x reads those as tags, and a 4.x tool reads a 5.0.0 file as untagged. See [[Tags and Attributes › Tags|Tags-and-Attributes#tags]]. |

#### Interaction fields

Everything the sequence diagram knows about a call travels with it in the data file:

| Field | Description |
|---|---|
| `statusCode`, `statusText` | The outcome, as a number and as a label (3.1.0). `statusCode` is an integer or `null`; `statusText` is the label or `null`. An HTTP response carries both (`400` + `"BadRequest"`); a broker acknowledgement or a cache hit carries text only (`null` + `"Ack"`, `null` + `"Hit"`); the request half of a pair carries neither. **Before 3.1.0 there was one field** holding the .NET enum *name* when one existed (`"OK"`, `"BadRequest"`) and raw text otherwise, so its type depended on whether .NET happened to name the code — which is why `kronikol query --status 5xx` matched nothing on any HTTP call. `kronikol query` reads both shapes, so a report written before 3.1.0 still answers. |
| `metaType` | `Default` for a request/response exchange, `Event` for a fire-and-forget publish. See [Event-Annotations](Event-Annotations). |
| `dependencyCategory`, `callerDependencyCategory` | What kind of thing each end is — database, cache, queue — which drives participant shape and arrow colour in the diagram. |
| `phase` | `Setup`, `Action`, or `Unknown` when phase detection is off. See [Phase-Aware-Tracking](Phase-Aware-Tracking). |
| `isUserAction` | A UI interaction (click, navigate) rather than a dependency call. |
| `activityTraceId`, `activitySpanId` | **The W3C ids — the bridge from a report to your OpenTelemetry traces and application logs.** Unlike `traceId`, which is Kronikol's own pair identifier. Consumed by `kronikol query trace`, which follows one id across the whole run and flags an id leaking across scenarios. A Kafka consume's `activitySpanId` (4.17.0+) is the span of the producer that sent the message, read from its `traceparent`, not a span of its own. On a call `TestTrackingMessageHandler` sends over a socket, the response's `activitySpanId` (4.26.5+) is the span its transport started for the call, the one it sent in the call's `traceparent`, while the request's is the span current when the handler saw the call, inside a host the host's request span. Most database and SDK trackers record neither id. |
| `capturedBy` | Which capture path produced the entry: `wire` (a proxy or TCP tap) or `span` (an OpenTelemetry receiver). Matters when capture fidelity is itself the bug. |
| `attributionSource`, `expiredFrom` | How the call got its scenario (3.17.0): `RequestHeader`, `TestContext`, `Scope`, `GlobalFallback`, `Detached`, `None`, `DocumentOwner` (3.19.0: nothing named a scenario, but the call named a document a scenario had written earlier in the run, and it is attributed to that writer for this one call), `DocumentFlow` (3.20.0: a detached flow had just written a scenario's document and this call came between that write and the flow's next operation on the document, and was held until that operation confirmed it), or `Expired` when it inherited a scenario's identity after that scenario had ended and was moved to the root `background` block, `expiredFrom` naming the scenario. `null` on a capture that predates the mark. |
| `error` | When the call threw instead of answering (3.18.0): the exception's message chain (the outer message, then each inner one after `Caused by:`). The exception's type is `statusText` behind a bang (`!HttpRequestException`) and `statusCode` is `null`; for Kafka (4.16.2+) it is Confluent's error code behind a bang (`!Local_MsgTimedOut`), for a failed delivery report too. `null` on the request half and on a call that answered. From 4.3.0 an ingested capture's `error` fills it too ([Ingesting-External-Captures](Ingesting-External-Captures)), `kronikol merge` keeps it, and `Failures.md` prints it under the calls table. |
| `durationMs` | Wall-clock milliseconds for the call, derived from the request and response timestamps — or taken verbatim when the capturer measured it and sent `durationMs` (see [Ingesting-External-Captures](Ingesting-External-Captures)). Repeated on both halves of a pair; `null` when the request went unanswered, and when both halves carry one instant because the call was recorded after the fact (`LogPair` since 4.7.3; a Kafka consume, subscribe, commit, flush or transaction entry since 4.16.2, while a produce measures its broker round trip). |
| `warmUp` | On the request record of a call the run's first-call warm-up slowed down (4.8.0): see [Why is my first scenario slow?](Why-Is-My-First-Scenario-Slow). For each kind of call a test makes (its service, its method and its path with ids folded, or a statement's templated head), the run's first call is marked when it took at least 10 times and 50 ms more than the median of the later calls of its kind, and so is a call that started while it ran and waited for it. `kind` is `first` or `waited`, `shape` the kind of call (`POST /orders/{id}`), `baselineMs` and `baselineCalls` the median of the later calls and how many it is over, and `first`, on a call that waited, the `requestResponseId` of the call it waited for. Absent on every other record. |
| `stepPath` | Which step the call happened under: an index into the scenario's steps, `b`-prefixed for a background step (`b0`, `0`, `1`). `null` before the first step, and whenever attribution could not be trusted — a test doing work on a background thread can enqueue a record after the following step's marker, and Kronikol leaves the field empty and raises a `StepAttributionMismatch` diagnostic rather than guessing. See [Background-Thread-Correlation](Background-Thread-Correlation). |

#### Step fields

| Field | Description |
|---|---|
| `failureMessage` | Why the step or assertion failed. Present on both the standard and mergeable files regardless of `TestRunReportFullStepDetail` — the smaller file exists to save payload bytes, not to withhold why a test failed. |
| `sourceFile`, `sourceLine` | Where a tracked assertion lives, when the caller supplied it (see [Assertion-Tracking](Assertion-Tracking)); from 4.2.0 also an ingested `step` or `assertion` record's call site, and a Gherkin step's line in its feature file. File name only. |
| `parameters`, `textSegments` | The step's inputs: inline values, data tables with columns and rows, tree values. Present unless [`TestRunReportFullStepDetail`](Report-Configuration) is turned off. |
| `docString`, `docStringMediaType`, `comments`, `bypassReason` | The rest of the step's Gherkin detail. |

> **Note:** The `diagrams`, `httpInteractions` and `annotations` fields are only present when diagram/tracking data is available (i.e. when `CreateStandardReportsWithDiagrams` is used). When calling `GenerateTestRunReportData` directly without passing diagrams or logs, these fields are omitted.

### Schema File

A formal schema file is generated alongside the data file to enable validation and IDE auto-complete:

| Data Format | Schema File | Schema Standard |
|---|---|---|
| JSON | `TestRunReport.schema.json` | [JSON Schema 2020-12](https://json-schema.org/draft/2020-12/schema) |
| XML | `TestRunReport.schema.xsd` | [W3C XML Schema (XSD)](https://www.w3.org/2001/XMLSchema) |
| YAML | `TestRunReport.schema.json` | JSON Schema (YAML has no separate schema standard) |

The schema file is always generated in the same `Reports` folder as the data file. It defines:

- All field names in the casing the data file uses (camelCase for JSON, PascalCase for YAML and XML)
- Field types (`string`, `number`, `boolean`, `array`, `object`)
- Enum values for `result` and `status` fields (`Passed`, `Failed`, `Skipped`, `Bypassed`, `SkippedAfterFailure`)
- Recursive step/subStep definitions
- The full HTTP interaction structure including headers
- `formatVersion` among the **required** root keys, alongside `startTime`, `endTime` and `features`
  (3.1.0) — so a report written before the shape was versioned does not validate against the current
  schema, which is the honest answer rather than a silent pass
- `additionalProperties: false` on every object with a fixed set of keys (3.4.0), so a field the schema
  does not declare is a validation error rather than something silently allowed. A schema without it
  permits every key it has not heard of, which is the opposite of what a contract is for.

Two nodes are deliberately left open, and a validator will not complain about what is inside them:

| Node | Why it is open |
|---|---|
| `internalFlowSegments` | Mergeable files only. `kronikol merge` re-serialises these payloads verbatim from the shard files it read, which a different Kronikol version may have written. Pinning them would make a merge emit a file that fails its own schema with no code change on either side. |
| `exampleValues` | A caller-supplied map of example parameter names to values. The keys are the test author's. |

A report written with `GenerateMergeableData` carries five extra root keys — `mergeableFormatVersion`,
`wholeTestVisualization`, `componentRelationships`, `internalFlowSegments` and `wholeTestFlow` — under
the same file name, with the same schema beside it. They are declared as optional properties of the one
document, so both files validate against the schema they ship with.

You can also generate a schema file independently:

```csharp
ReportGenerator.GenerateTestRunReportSchema("TestRunReport.schema.json", DataFormat.Json);
ReportGenerator.GenerateTestRunReportSchema("TestRunReport.schema.xsd", DataFormat.Xml);
```

---

## Earlier runs: `Run.json` and `runs/`

Since 3.27.0. A test fails, you re-run it, it goes green, and the report of the run that failed is gone:
every file in the reports directory is overwritten by the next run. The ledger of
[cross-run history](Cross-Run-History) still has that run's results, but the steps, the calls and the
payloads were only ever in the report.

So the reports directory keeps the last few runs. The top level is **the newest run, exactly what it
always was plus one small `Run.json`**. Before a run writes, the previous run's files are moved to `runs/<run>/`:

```
Reports/
  TestRunReport.html  TestRunReport.krkl  Failures.md  …  Run.json     <- the newest run
  runs/
    local_20260918T101611Z_ab12cd34/                                   <- the run before it, whole
      TestRunReport.html  TestRunReport.krkl  Failures.md  History.run.json  attachments/  Run.json
```

- **It is a move, not a copy**: a rename inside one volume, constant time for a report of any size, no
  second copy on disk.
- **`KeepRuns`** ([Report Configuration](Report-Configuration)) is how many are kept: **3 off CI, 0 on
  CI** by default. `KRONIKOL_KEEP_RUNS` sets it from the environment (a number, or `off`); the option
  beats the environment. CI defaults to 0 because a pipeline that uploads or publishes the whole reports
  directory would otherwise quietly multiply every artifact and publish old runs.
- **The newest kept run that failed is never the one pruned.** The directory therefore holds at most
  `KeepRuns + 1` runs, and the last failure survives any number of green re-runs.
- **On CI, the earlier attempts of the same run are kept even at 0.** A test runner's retry extension
  (`--retry-failed-tests`) re-runs the failed tests in a **new process**, which used to overwrite the
  failing run two seconds after it was written, leaving `# No failures` and `All 1 scenarios passed`. Runs
  with another id are overwritten as before, so nothing accumulates on a persistent runner.
- **The folder name** is the run id with every character outside `[A-Za-z0-9._-]` replaced by `_`
  (`gh:18273645:1` is `gh_18273645_1`), the same on every operating system, with `-2`, `-3` appended
  when the name is taken: two steps of one workflow run share one id. The true id is in the kept run's
  `Run.json`.
- **What moves** is exactly what the previous run's `Run.json` lists, plus the manifest. `CLAUDE.md`,
  `AGENTS.md` and `query.cs` describe the directory and never move. A differently named report a host writes into the
  same folder is left alone, and an attachment it may link to is copied rather than taken. A directory
  written before 3.27.0 has no manifest: it is rotated once, by the files this run is about to write.
- **It never fails the run.** A report held open by a reader, a read-only file this process cannot write:
  the rotation is abandoned whole (the report's data file is moved first, so nothing has moved), anything
  staged is put back, a `ReportRotationFailed` diagnostic names the file, and the run overwrites as it
  always did. Root on Linux and macOS writes a read-only file, so for root the run replaces it either way,
  and since 3.34.1 it is rotated like any other (before, the rotation stopped and the previous run was
  overwritten anyway). A kept run is staged under `runs/.incoming-<name>/` and published by one directory
  rename, so it is whole or absent, never half there; a process killed mid-rotation is resumed by the next
  run.
- **It says what it did**, when the run it moved aside had failures: on the console (`previous run (1
  failed) kept: …/runs/<name> — kronikol query failures <dir> --run <name>`; before 4.20.6 it said
  `--run last-failed`, the newest run with a failure, which on a failing run is that run itself) and, because `dotnet
  test` swallows the console, directly under the heading of the new `Failures.md`: `> The run before
  this one failed — 1 of its 20 scenarios failed, and that run is kept, whole, in runs/<name>`. A retry
  of the same run reads `> An earlier attempt of this run failed`.
- **Reading one:** every `kronikol query` verb takes `--run` - see
  [Querying Reports](Querying-Reports#--run-a-run-kept-under-runs). `kronikol history doctor
  <reports-dir>` says how many are kept, which is the newest failing one, and what an interrupted
  rotation left behind.
- `kronikol merge` neither rotates nor writes a `Run.json`: its output is derived, and the shards are
  the evidence. Every recursive sweep (`merge <dir>`, `query <parent-dir>`, `history record <dir>`)
  skips `runs/`, as it skips `baseline/`; a kept run **named** on the command line is still read.

`Run.json`:

```json
{ "runManifestVersion": 1, "run": "local:20260918T101611Z:ab12cd34", "at": "2026-09-18T10:16:11Z",
  "suite": "Checkout", "scenarios": 396, "failed": 1, "partial": null, "kronikolVersion": "5.0.0",
  "files": ["TestRunReport.html", "TestRunReport.krkl", "Failures.md", "Failures.jsonl", "History.run.json"],
  "attachments": ["attachments/checkout_failure.png"] }
```

`run` is the history run id when history is on and an id minted the same way when it is off, so a run
always has a name. `files` is what **reached disk**, collected where the bytes are written: an output
that failed is absent, and one that fell back to `Failures2.md` is listed under that name.

## Failures.md and Failures.jsonl

Written on **every** run since 3.1.0 (`GenerateFailuresDigest`, default on) — the one file small enough to
read whole that says why the run went red. Every failure in context: the error, the expected and actual
parsed out of it, the failing step with its `file:line`, the last few steps before it, the calls made
inside it one line each, its attachments wherever they sit (the scenario's own, then each step's with that
step's `sN/k`, from 4.24.0), and the `sN` / `sN/iN` address for each. Never a body, a header or a
diagram — those are what make the report unreadable in the first place.

Since 3.2.0 each worked failure also carries a **`Thrown at`** line: the frame that raised, read out of
`errorStackTrace`, named by method and `file:line`. It is the frame in the file the producer said the
scenario was declared in, or failing that the topmost frame outside a test-framework namespace — not
simply the topmost frame with source information, because xUnit v3 ships source-linked PDBs and that rule
pointed every failure at `StringAsserts.cs`.

Since 3.7.0 a **`Re-run`** line follows it: the `dotnet test --filter "FullyQualifiedName~Namespace.Class.Method"`
that re-runs the test the frame belongs to, with the compiler's scaffolding (async state machines,
lambdas, display classes, generic arity) stripped from the name. It is a contains match, so a
parameterised test re-runs with every row. `kronikol query repro` prints the same line per failure - see
[Querying Reports](Querying-Reports#repro-report-s3) for the two limits (nested classes, runners on
Microsoft.Testing.Platform's own `dotnet test`).

The **`#sid-` deep link** is written only when an HTML report is being written. With
`GenerateTestRunReport = false` the digest links to nothing rather than to a file that will not exist.

**Clustering and its limits.** Failures are grouped by the **first line of the error message** (for a
Shouldly message, whose first line is the subject's code, the check on its second line as well; for a Shouldly
message written without its source, whose first line is the actual value and which ends `but was not`, the check
and its expected value instead, from 4.20.4) and nothing
else — not by the stack trace, and not by similarity. So a group is a strong hint that one cause is behind
all of them, not a finding that one is: two unrelated assertions can open with the same line. Because of
that the suppression is bounded. A cluster is **sampled** rather than represented by a single instance —
one worked example, plus one more for every ten members, up to five — so a grouping that merged unrelated
failures shows more than one kind. Members listed under a cluster heading stop at 20 and the closing table
of failures stops at 100, each followed by a line saying how many were not listed; `Failures.jsonl` and
`kronikol query failures` still have every one of them. A failure in that closing table is not worked through, so
from 4.28.0 its row counts its attachments (its own and every step's, as `Failures.jsonl` lists them), and the
sentence above the table names `kronikol query attachments <report> sN`, which lists them. Before that a failure
clustered with another was in no list meant for a person, its trace and video included.

**Written on a green run too**, as `# No failures` followed by the scenario count. That is the point of
it: if the file were skipped when nothing failed, "nothing broke" and "the run never finished" would be
the same absence. Its presence is the signal that generation completed, and its contents say which of the
two happened. `# No failures` means nothing failed **in the newest run**: since 3.27.0, when the run it
replaced had failures, the line under the heading says so and names the folder under `runs/` that keeps
it (see [Earlier runs](#earlier-runs-runjson-and-runs)).

`Failures.jsonl` is the same information for a script, one JSON object per line:

```json
{"formatVersion":1,"kind":"header","kronikolVersion":"3.1.0","suite":"Orders.Tests.Component","scenarios":905,"failures":3}
{"kind":"failure","address":"s3","stableId":"6b1f0c2d3a4b5c6d","feature":"Orders","scenario":"Place order successfully","errorMessage":"Expected 201 but was 500", …}
```

The **header line comes first** and is always there, even when no failure line follows it. It states the
contract once rather than once per record, and it is what keeps a green run's file from being zero bytes —
otherwise "the file is empty" and "the file was never written" would be the same bytes, and the second is
the one that means the run did not finish. It also carries the denominator: a consumer reading only the
failure lines can tell 3 of 4 from 3 of 4,000, which it has no other way to know. Every following line
carries `"kind": "failure"`, so a reader dispatches on `kind` rather than on line number.

Fields on a failure record worth knowing about:

| Field | What it says |
|---|---|
| `callsScope` | Which question `calls` answers: `failingStep` (calls attributed to the step that failed), `scenario` (none were attributed to it, so these are the scenario's own, failures first) or `none` (nothing was captured). Before 3.2.0 an empty `calls` array meant all three and a consumer could not tell them apart. |
| `callsTotal` (4.31.0) | How many calls `calls` was drawn from: the failing step's, or the scenario's when none was attributed to a step. `calls` holds at most eight, and `Failures.md` says how many it left out and names `kronikol query flow` for the rest. |
| `stepsBeforeTotal` (4.31.0) | How many steps came before the failing one. `stepsBefore` holds the last three, and `Failures.md` counts the earlier ones and names `kronikol query steps`. |
| `thrownAt` | `{ method, file, line }` for the frame that raised, or `null` when the trace could not be parsed. The runtime localises stack traces, and a guess at a shape is how a reader ends up at a line where nothing happened. |
| `testName` / `rerun` (3.7.0) | The fully qualified test name read out of `thrownAt.method` with the compiler's scaffolding removed, and the `dotnet test --filter "FullyQualifiedName~…"` line built from it. Both `null` when no frame names a test. |
| `attachments` | `{ name, path }` for each of the scenario's own attachments, then `{ name, path, step }` for each step's, in step-tree order (the background steps, then the steps, each followed by its sub-steps, a kept hook step where it ran), `step` being that step's address (`s0/2`, `s0/b0`). Before 4.24.0 only the scenario's own were listed, so a screenshot taken inside a step never reached the digest. `Failures.md` lists them the same way, a step's line ending with that step's address. |
| `truncated` | `true` when any free-text field on the record was cut at 4,000 characters. The full text is in the data file at that record's `address`. A trailing ellipsis alone cannot be told from a message that genuinely ends in one. |

`kronikol query failures` answers the same question against a live report and deliberately uses the same
field names — see [Querying Reports](Querying-Reports#verb-specific-members). The two are **not yet the
same object**: the digest carries `expected`, `actual`, `cluster`, `stepsBefore` (with `stepsBeforeTotal`), `callsScope` and
`truncated`, which the query envelope does not, and the two nest and cap `calls` differently. The query nests a
failing step's attachments under that step (4.24.0) and, from 4.28.0, prints a list of more than six as its first
entry and its last five with a total beside it, the scenario's own and a step's alike (before 4.28.0 the scenario's
own stopped at the first four), where the digest lists every one, each step's with its `step`;
`kronikol query attachments sN --json` lists every one too, paged, in the digest's order and field names. Since 3.7.0
both carry `thrownAt`, `testName` and `rerun`, read from `errorStackTrace` by the same reader.

---

## Report Features

Both HTML reports include:

- **Search** — A powerful search bar with boolean operators (`&&`, `||`, `!!`), tag filtering (`@tag`), status filtering (`$status`), quoted phrases, and parenthesized grouping. See [[Search Syntax]] for full documentation.
- **Happy path filter** — A toggle to show only scenarios marked as happy path.
- **Click-to-reveal PlantUML** — Click any diagram image to reveal the raw PlantUML code behind it.
- **Feature grouping** — Tests are grouped by feature (test class / story title / feature file).
- **Context menu** — Right-click any diagram (SVG, flame chart, or call tree) for copy/save options including PNG, SVG, and diagram source. See [[Inline SVG Rendering]] for details.
- **Status filter** — Toggle buttons for each `ExecutionResult` value to show/hide scenarios by status.
- **Tags filter**: when scenarios have tags, the Tags row has a chip per tag with its count, Happy Path first and Untagged for the scenarios with none, and an ANY/ALL switch. A chip cycles through has, has not and off (Alt+click or right-click for has not), and a feature's tag picks every scenario of the feature. A row of more than 30 tags starts with the 30 the most scenarios carry and an "N more" chip. Every adapter fills it from its framework's own tagging (5.0.0; before, a Categories row showed only the categories LightBDD and ReqNRoll made). See [[Tags and Attributes › Tags|Tags-and-Attributes#tags]].
- **Pie chart** — A donut chart showing the pass/fail/skip/bypass breakdown with a pass rate percentage in the centre (TestRunReport only).
- **Duration columns** — Feature summary table includes Duration, Avg, and Longest columns when scenario durations are available.
- **Duration badge**: a scenario with a recorded duration shows it in its header, green under 2 s, amber under 5 s and red
  above; a parameterized group's badge is the sum of its rows. From 4.9.0, a scenario that paid the run's
  [first-call warm-up](Why-Is-My-First-Scenario-Slow) keeps its wall time as the badge's text and adds the warm-up as muted text, as in
  `1.3s · 1.2s warm-up`. Hovering the badge names the calls (`1.27 s, 1.19 s of it first-call warm-up: POST /orders
  661 ms (later calls 7.6 ms), GET /milk 82 ms (2.3 ms)`), and its colour is the one the time left earns, so a scenario
  slow only because it went first is not coloured slow. A group sums its rows' warm-up as it sums their durations.
- **Scenario Timeline**: a toolbar toggle draws every scenario's duration as a bar, longest first, coloured by result
  (green passed, red failed, grey skipped, orange bypassed). From 4.9.0 the warm-up's share of a marked scenario's bar is
  shaded from its start, with the badge's tooltip; the bars keep their order, which is elapsed time.
- **Duration filter**: `Duration ≥` buttons for the run's P50, P90, P95 and P99, and a custom number of seconds, hide
  every scenario below the threshold, and one with no recorded duration. From 4.9.0 the percentiles and the comparison
  read each scenario's own time, its first-call warm-up left out, and a percentile is the nearest rank: the P50 of two
  durations is the smaller, where it was the larger. Export Filtered CSV still writes wall time.
- **CI metadata** — When running in CI (GitHub Actions or Azure DevOps), the report displays build number, branch, commit SHA, and a link to the pipeline run.
- **Step numbering** — Configurable hierarchical step numbers (e.g. `1.`, `2.`, `2.1.`) via `SpecificationsShowStepNumbers` and `TestRunReportShowStepNumbers`.
- **Custom branding** — Inject custom CSS, favicon, and logo HTML via `ReportConfigurationOptions`.
- **Layout by window width**: at 768 px and below the header stacks into one column, and the filters and each scenario's diagram toolbar fold behind a button. From 769 to 1160 px the filtering box takes a row of its own under the summary and the CI box; wider, the three sit side by side, with the CI box at most 20 em wide and a long branch or repository name wrapped. Toolbars wrap whole buttons onto a new row rather than wrapping the labels inside them, in every report, with or without internal-flow tracking (3.29.2+). An export button wraps its label only when it is wider than the whole filtering box, which happens under WCAG text spacing just above 1160 px, where it used to run out of the box (3.29.4+). Whatever is wider than its scenario stays inside it at every width (3.29.3+): a table (a step's table, a combined table, the parameter table), a doc string, and a diagram rendered by a PlantUML server or a local jar, with its source, scroll sideways inside it, and a long token in text (a type name, an identifier, a URL) breaks where it must. Before 3.29.3 a scenario cut such content off at its edge with nothing to scroll to: a scenario skips painting whatever overflows it (`content-visibility: auto`, which keeps a large report fast). A long token breaks the same way everywhere else in the report (3.29.4+): a failure cluster's message, a test reported by its method's full name in the failure clusters and the History section (drawn with `ShowHistorySection`), the History section's branch, a dependency chip named after a typed client; before, each scrolled the whole page sideways. The run summary's two tables scroll inside their boxes too, instead of scrolling the page: the features table when it is wider than the window above 768 px, and the Test Execution Summary under WCAG text spacing on a phone. The search help scrolls its table inside its panel when the panel is narrower than it (3.29.4+).
- **DocString rendering** — Steps with a `DocString` property render a `<pre>` code block below the step text: a grey block that scrolls a long line sideways (3.29.3+; before, stray text in the stylesheet made the browser drop the block's rule, so a doc string was unstyled and a long line was cut off at the scenario's edge). A `DocStringMediaType` (e.g. `json`, `xml`) is written on the code element as a `language-*` class, for a stylesheet or script of your own to pick up; the report does not highlight syntax itself.
- **Rules grouping** — Scenarios with a `Rule` property are grouped under a collapsible rule heading. Background step detection is scoped per-rule when rules are present.
- **Examples / Scenario Outline tables** — Scenarios sharing an `OutlineId` are rendered as examples tables with parameter columns and per-row status icons. When an outline has multiple named `Examples:` blocks, a separator band carrying the block name, its optional description and a per-block pass/fail count is drawn between the row groups (3.0.64+; see [Named Examples blocks](#named-examples-blocks) below).
- **Failure clustering** — Failed scenarios are grouped by the **first line of the error message** (with a Shouldly message's check from its second line; for one Shouldly wrote without its source, its check and expected value) — not by the stack trace, and not by similarity — and collapsed under one cluster heading. The report and `Failures.md` use the same key, so the two cannot disagree about which failures share a cause. Treat a cluster as a strong hint that one cause is behind all of them rather than a finding that one is: two unrelated assertions can open with the same line.
- **Expected/Actual diff rendering** — When a failed scenario's error message contains "Expected: X" / "Actual: Y" patterns (common in assertion libraries), the report automatically parses these and renders an inline visual diff highlighting the differences. Values whose lengths multiply past 4,000,000 (two of 2,000 characters) keep their common start and end and mark the middle, so a response body compared whole no longer costs the run that writes the report its memory (before 4.22.3, two values of 50,000 characters took a 10 GB table, and where the machine had less, the run had no HTML report); an emoji is shown whole (before 4.22.3, as two U+FFFD).
- **Background steps** — A Gherkin `Background:` block, or the leading steps multiple scenarios in a feature (or Rule) share, are rendered as the first entries of the scenario's one **Steps** list, marked with a muted left accent, and numbered continuously with the rest. A repeated primary keyword collapses to `And`. Set `SeparateBackgroundSteps = true` to put them back in their own collapsible section. The Features Summary step counts include background steps too (3.0.48+). See [[Step Tracking › Background Steps|Step-Tracking#background-steps]].
- **File attachments** — Steps can include `FileAttachment` entries (name + relative path) that are rendered in the report: an image inline, anything else as a link, and one the report does not hold as its name and why, with no link (4.29.0). The data files mark such an attachment with `problem` (`NotFound`, `NotCopied` or `NotUsable`), written only where there is one. Attachments can be added via `Track.Attachment()` (any framework), LightBDD's step attachment API, or ReqNRoll's `IReqnrollOutputHelper.AddAttachment()`. See [[Step Tracking › File Attachments|Step-Tracking#file-attachments]].
- **Step comments** — Steps with a `Comments` property render comment text below the step. In LightBDD, comments are added via `StepExecution.Current.Comment()`. See [[Tags and Attributes › Step Comments|Tags-and-Attributes#step-comments]].
- **Database toggle** — When any diagram in the report contains a `database` or `collections` participant (from CosmosDB, EF Core, MongoDB, DynamoDB, Spanner, BigQuery, Redis, distributed caches, or any extension that renders as a database/collections shape), a **"Databases Shown" / "Databases Hidden"** toggle button appears in the toolbar. Clicking it hides all database and cache participants and their associated arrows, simplifying the diagram to show only service-to-service communication. The toggle works at both report level and scenario level. It applies only to scenario sequence diagrams — the embedded [component diagram](Component-Diagrams) is an architecture overview and is never affected by any of the filter toggles (3.0.82+; its database/collections dependency nodes always stay drawn). See [[Tracking Custom Dependencies]] for how participants are assigned the `database` or `collections` shape.
- **Note JSON ⇄ YAML toggle** (browser-rendered reports, 3.0.59+) — Hovering a diagram note whose body is JSON shows a **`Y`** button that re-renders the payload as YAML, unfolding `\n` (and uniform `\r\n`) escapes in string values (SQL queries, stack traces) into literal block scalars with their original line breaks; **`J`** toggles back to the exact original JSON. Since 3.0.66 compact **JSON/YAML** dropdowns beside the filter toggles convert every eligible note at once — report-wide or per scenario — and reports start in YAML from 4.0.0; `ReportConfigurationOptions.NotePayloadFormat` (CLI: `kronikol ingest --note-format`) chooses the format a report starts in. See [[PlantUML Browser Rendering › Note Payload JSON ⇄ YAML Toggle (3.0.59+)|PlantUML-Browser-Rendering#note-payload-json--yaml-toggle-3059]].
- **Note width control** (browser-rendered reports, 3.0.85+): hovering a note whose text wraps shows a **`↔`** button that widens it to fill the diagram, and **`→←`** takes it back. A compact **Wrap / Wide** dropdown beside the filter toggles does the same for every note, report-wide or per scenario; it read `Fit` / `Full` before 3.22.0. `Wide` changes only notes that wrap, so on a scenario of short payloads it appears to do nothing. 4.0.0 removed the opt-in monospace control that sat beside it. See [Note Appearance](PlantUML-Browser-Rendering#note-appearance-note-width).
- **Export Filtered HTML / CSV** — Two toolbar buttons write out whatever the current filters leave visible. **Export Filtered CSV** gives one row per visible scenario (feature, scenario, status, duration). **Export Filtered HTML** writes a standalone `filtered-report.html`: the report's `<head>` (styles and every behaviour script), an `<h1>Filtered Report</h1>`, the visible `details.feature` elements, and the diagram sources those features need. It is deliberately just the features — no toolbar, timeline or [component diagram](Component-Diagrams) — so the exported file cannot be re-filtered. A default report carries no [cross-run history](Cross-Run-History#in-the-html-460) (4.6.0), so neither does its export. In a report drawn with `ShowScenarioHistory` the sparklines and verdict pills live in the scenario headers and are carried; the History section (`ShowHistorySection`) sits beside the timeline and is left behind with it (3.11.0).
  > **Diagrams in the export were blank before 3.0.83.** Under `BrowserJs` rendering a diagram element is an empty `<div class="plantuml-browser" id="puml-N">` and every source lives gzipped in a single `<script id="puml-data">` at the end of the **body**, keyed by that id. The export copied the head and the features and nothing else, so it shipped the whole render machinery with none of the data: source lookup returned null, the render queue silently dropped the element, and every diagram that had not already been drawn before the export stayed permanently blank — no error, no message, just an empty box. Measured on a real 488-diagram report: 12 of 460 diagrams drew (only the ones already rendered, serialised as inline SVG), 448 did not. The export now carries the body's data payloads, with `#puml-data` pruned to the ids the exported markup actually contains.
- **Configurable toggle default start states** (3.0.80+) — Every toggle, radio group and stateful dropdown in both reports (Details radio, truncate lines, headers/assertions/steps/databases, note format, note width and font, feature/scenario expansion, diagram-type tab, timeline/component panels, dependency/tag filter modes, and the disclosure sections) can be given a configured default start state via `ReportConfigurationOptions.TestRunReportToggleDefaults`, with `SpecificationsToggleDefaults` overriding per property for `Specifications.html` (inherit-unless-overridden). See [Report Configuration → Toggle Default Start States](Report-Configuration#toggle-default-start-states).

### Execution Result Statuses

Each scenario and step is assigned an `ExecutionResult` status. The report renders each status with a colour-coded circular icon. See [Framework Status Mappings](#framework-status-mappings) below for full details on what each status renders as, its tooltip text, and which native framework statuses produce it.

| Status | Icon | Colour | Meaning |
|---|---|---|---|
| `Passed` | ✓ | Green (`#1daf26`) | Ran and succeeded |
| `Failed` | ✗ | Red (`#cc0000`) | Assertion or runtime failure |
| `Skipped` | Ø | Grey (`#949494`) | Deliberately excluded (attribute, filter, inconclusive) |
| `Bypassed` | ↷ | Blue (`#2e7bff`) | Some or all of the step's logic was skipped over at runtime, and the steps after it ran: a LightBDD bypass, a tracked step's `SkipIf`, an ingested `bypassed` step, or an ingested Cucumber step reported `SKIPPED` that a later step ran after. Its reason is drawn under the step (4.6.2+) |
| `SkippedAfterFailure` | ! | Yellow (`#fbc800`) | Cascading non-execution after a prior step failure |

A step's icon shows its tooltip when the pointer rests on it or the step's row has keyboard focus. From 4.27.1 the page holds each tooltip text once and gives an icon its text then; it used to write the text on every step, 54 to 209 bytes each.

**Combined icons:** When a parent step has `Passed` status but contains descendant sub-steps with `Bypassed` or `Skipped` status, the parent's icon changes to reflect this:

| Descendant statuses | Parent icon | Background | Meaning |
|---|---|---|---|
| Any `Bypassed` (no `Skipped`) | ✓ | Blue (`#2e7bff`) | Passed overall, but some sub-steps were bypassed |
| Any `Skipped` (regardless of `Bypassed`) | ✓ | Grey (`#949494`) | Passed overall, but some sub-steps were skipped |

This bubbles up recursively through all ancestor levels. `Skipped` takes priority over `Bypassed` because skipping is a bigger deal — it is cascading and prevents execution of subsequent steps, whereas bypassed steps still allow subsequent steps to run. Note that `SkippedAfterFailure` does **not** trigger this behaviour (it has its own distinct status).

### Framework Status Mappings

Each framework adapter maps its native statuses to Kronikol's `ExecutionResult` enum. The tables below show which native statuses from each framework produce each Kronikol status, split by scenario level and step level.

#### Scenario-Level Mappings

These mappings determine the overall status icon shown next to each scenario in the report. Every framework provides scenario-level statuses.

| Kronikol Status | Icon | Colour | Description | xUnit v2 | xUnit v3 | NUnit 4 | MSTest | TUnit | BDDfy | ReqNRoll | LightBDD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `Passed` | ✓ | Green | All assertions passed | `ITestPassed` | `Passed` | `Passed`, `Warning` | `Passed` | `Passed` | `Passed` | `OK` | `Passed` |
| `Failed` | ✗ | Red | An assertion or runtime failure occurred | `ITestFailed` | `Failed` | `Failed` | `Failed`, `Error`, `Timeout`, `Aborted` | `Failed`, `Timeout` | `Failed` | `TestError`, `BindingError` | `Failed` |
| `Skipped` | Ø | Grey | Either the entire test did not run (e.g. a skip attribute or filter excluded it), or a step was skipped at runtime which also prevented all subsequent steps from executing | `ITestSkipped` | `Skipped`, `NotRun` | `Skipped`, `Inconclusive` | `Inconclusive`, `InProgress`, `NotRunnable`, `Unknown` | `Skipped`, `Cancelled` | `Inconclusive`, `NotImplemented`, `NotExecuted` | `UndefinedStep`, `StepDefinitionPending`, `Skipped` | `Ignored`, `NotRun` |
| `Bypassed` | ↷ | Blue | Some or all of the logic in a step was intentionally skipped over at runtime without preventing execution of subsequent steps | — | — | — | — | — | — | — | `Bypassed` |

> **Note:** `SkippedAfterFailure` does not apply at scenario level — it is a step-level status only. A scenario is `Bypassed` from the LightBDD adapter and from `kronikol ingest` (4.6.2+); the other adapters keep their framework's verdict for a scenario with a `SkipIf` step. In xUnit v2 a tracked test that is skipped, or that fails before its first line runs, is in the report from 4.11.1; before, neither was.

#### Step-Level Mappings

These mappings determine the status icon shown next to each BDD step (Given/When/Then) within a scenario. Only BDDfy, ReqNRoll, and LightBDD capture step-level statuses; the other frameworks have no step concept.

| Kronikol Status | Icon | Colour | Description | BDDfy | ReqNRoll | LightBDD |
|---|---|---|---|---|---|---|
| `Passed` | ✓ | Green | All assertions in this step passed | `Passed` | `OK` | `Passed` |
| `Failed` | ✗ | Red | This step threw an exception or an assertion failed | `Failed` | `TestError`, `BindingError` | `Failed` |
| `Skipped` | Ø | Grey | This step did not execute because it was intentionally skipped, either at the scenario level, or at the step level. In the latter case the skip also prevented execution of subsequent steps | `Inconclusive`, `NotImplemented`, `NotExecuted`¹ | `UndefinedStep`, `StepDefinitionPending`, `Skipped`³ | `Ignored`⁵, `NotRun`⁶ |
| `Bypassed` | ↷ | Blue | Some or all of the logic in this step was intentionally skipped over without preventing execution of subsequent steps | — | — | `Bypassed` |
| `SkippedAfterFailure` | ! | Yellow | This step was never reached because an earlier step failed | `NotExecuted`² | `Skipped`⁴ | `Ignored`⁷, `NotRun`⁸ |

**BDDfy footnotes** — BDDfy's `NotExecuted` maps to different statuses depending on whether a prior step failed:

1. **`NotExecuted` → `Skipped`**: When no prior step in the scenario has failed
2. **`NotExecuted` → `SkippedAfterFailure`**: When a prior step in the same scenario has already failed

**ReqNRoll footnotes** — ReqNRoll's `Skipped` maps to different statuses depending on whether a prior step failed:

3. **`Skipped` → `Skipped`**: When no prior step in the scenario has failed
4. **`Skipped` → `SkippedAfterFailure`**: When a prior step in the same scenario has already failed

**LightBDD footnotes** — LightBDD's `Ignored` and `NotRun` map to different statuses depending on both scenario-level skip state and prior step failure:

5. **`Ignored` → `Skipped`**: When the entire scenario is skipped, or when no prior step has failed
6. **`NotRun` → `Skipped`**: Only when the entire scenario was skipped at scenario level
7. **`Ignored` → `SkippedAfterFailure`**: When the scenario was not skipped and a prior step has already failed
8. **`NotRun` → `SkippedAfterFailure`**: When the scenario was not skipped (i.e. a prior failure prevented this step from running)

---

## Parameterized Test Grouping

When `GroupParameterizedTests` is enabled (default: `true`), parameterized tests that share the same test method are automatically grouped into a single collapsible entry with an interactive parameter table. This reduces report clutter when a single test method is run with many different inputs.

### How Grouping Works

Scenarios are grouped when they share a common `OutlineId` (set by frameworks like ReqNRoll for Scenario Outlines) or when their display names share the same base name with varying parameter suffixes (e.g. `Process(region: UK)` and `Process(region: US)`).

### Table Layouts

The parameter table uses one of two layouts:

- **R1 — Scalar Columns**: When the group has a small number of well-defined parameters (≤ `MaxParameterColumns`), each parameter gets its own column under an "Input Parameters" header. This gives a clean, spreadsheet-like view.
- **R0 — Fallback**: When there are too many parameters, or parameters cannot be cleanly extracted, each row shows the full test case display name in a single "Test Case" column.

### Interactive Features

Each row in the parameter table shows the test's status badge and duration, and is tinted by its status: green passed, red failed, amber skipped, lavender bypassed. A row darkens its tint under the pointer and further when selected (3.29.3+; before, the pointer gave no feedback on any row, and a selected skipped or bypassed row looked like the others). A table wider than its scenario scrolls sideways inside it (3.29.3+; before, above 768 px its last columns were cut off with nothing to scroll to). Clicking a row switches the visible:

- **Detail panel** — Steps, tabular parameters, and failure details for that specific test case
- **Sequence diagrams** — The diagrams rendered for that specific test case (or a single diagram with an "All diagrams identical" badge when every test case produces the same diagram)
- **Activity diagrams** and **flame charts** — Whole-test-flow visualisations, when internal flow tracking is enabled

A detail panel also renders for a scenario whose steps were *all* extracted as background steps (3.0.48+; previously such a scenario produced no panel and its steps vanished from the group).

Additional features on parameterized groups:

- **Copy button** — Copies the group name to clipboard
- **Scenario link** — Deep-linkable anchor for the group
- **Per-row deep linking** — Each row has a `data-scenario-id` attribute. Navigating to `#scenario-test-a-1` will open the group and select the matching row. Since 3.1.0 the row also carries `data-stable-id`, so `#sid-<stableId>` reaches an individual example row — which the slug anchor cannot, because every row of an outline shares one display name.
- **Search highlighting** — When using the search bar, matching rows within parameterized groups are marked with a bar along their left edge (blue, violet on the violet theme) and the first matching row is auto-selected.

### Deep links (`#scenario-` and `#sid-`)

Both HTML reports answer to two kinds of URL fragment.

| Fragment | Names | Since |
|---|---|---|
| `#scenario-<slug>` | The scenario or group whose **display name** slugifies to `<slug>`. Written by the link button on every scenario and by the failure-cluster list. | 3.0.15 |
| `#sid-<stableId>` | The scenario carrying that `stableId`. Printed by `kronikol query failures`, `kronikol query steps` and `Failures.md`. | 3.1.0 |

Prefer `#sid-`. The slug is the display name, so it changes the moment anyone renames a test, and two
features naming a scenario the same thing produce the same slug (the report disambiguates the second
with a `-2` suffix, which is positional and therefore not stable across runs either). A `stableId`
hashes the run's suite, the feature name, the display name, the outline id and the example values, so it
survives a reorder and tells an outline's rows apart. It is *not* unique in every case — repeated
`[Theory]` data, the same example row in two `Examples:` blocks and retries all share one — and a `#sid-`
link then resolves to the first match in document order.

Following a link opens every section around the scenario and puts the scenario in the middle of the screen at
once. Before 3.31.10 the report scrolled there smoothly, and in a report longer than a few features the scroll
ended past the scenario, at the bottom of the page: a feature the browser has not drawn yet counts as a 500 px
placeholder (`content-visibility: auto`), and the placeholders shrank to their true size as the scroll passed
them. On a phone it also ended above a scenario near the top, because the filter panel folds away as the
report loads. *Next Failure* and the failure-cluster links jump the same way since 3.31.10.

> **3.1.0 re-keyed every id.** The suite joined the hash, so a `#sid-` link written against an earlier
> report — bookmarked, pasted into a ticket, stored in a baseline — resolves to nothing on a report
> generated by 3.1.0 or later, unless that report's suite could not be resolved. The `#scenario-` form is
> unaffected. See [`stableId`](#key-fields) for why the suite was added.

A fragment may carry filter state after the anchor, separated by `&`:

```
TestRunReport.html#sid-6b1f0c2d3a4b5c6d
TestRunReport.html#sid-6b1f0c2d3a4b5c6d&status=Failed&deps=Payments
```

The anchor is always the first segment. Changing a filter rewrites everything after it and leaves the
anchor alone, and *Clear All* drops the filters but keeps the anchor — clearing filters is not the same
act as leaving the scenario you navigated to. Following an anchor opens every enclosing `<details>`
(feature, parameterized group, the scenario itself) and scrolls it into view; where an outline row is
rendered twice, once in the flat parameter table and once in the grouped one, the link resolves to
whichever copy is displayed. Setting the hash on an already-open report works too — it does not need a
reload.

The Tags row writes `tags=` for the tags a scenario must have, `tagx=` for those it must not, and
`tagmode=` when its ANY/ALL switch is not on its default. Each name is percent-encoded on its own and the
names are joined with commas, so a tag with a comma, a quote or a space in it survives the link, and a
value that does not decode loses only itself. A link a 4.x report wrote keeps its meaning (5.0.0): its
`cats=` is read as `tags=`, its `catmode=` as the tag mode when the link has no `tagmode=`, and
`__uncategorized__` as Untagged.

### Named Examples blocks

A Gherkin scenario outline may split its rows across several `Examples:` blocks, each with an
optional name and free-text description:

```gherkin
Scenario Outline: Market share movement is reported
    ...
    Examples: the merchant gained share
        | Period  | Change |
        | OneWeek | 2.50   |

    Examples: the merchant lost share
        movement is negative
        | Period    | Change |
        | FourWeeks | -2.50  |
```

From 3.0.64, the parameter table keeps its single header and aligned columns and draws a
full-width **separator band** before each block's rows, carrying:

- the block name (`Examples: the merchant gained share`; an unnamed block sitting among named
  ones shows the bare `Examples` keyword),
- a per-block pass/fail count (`2/2 passed`, or `1 failed, 1/2 passed`),
- the block's description, when the author wrote one.

Row numbering runs continuously across blocks, band rows are inert (clicking one selects
nothing), the bands appear in both the flat and grouped table variants of the flatten toggle,
and searching for a block name or description finds the section and highlights that block's rows.

Bands only render when the outline actually has block structure — more than one block, or a
named block. A single unnamed `Examples:` block (the overwhelmingly common case) and all
non-Gherkin adapters render exactly as before.

Block identity is captured by:

- **ReqNRoll live tracking** — resolved from the feature-level Cucumber messages Reqnroll 3.3+
  embeds in its generated code. On older ReqNRoll/SpecFlow-generated projects (no embedded
  messages) the fields stay empty and the report renders as before.
- **Cucumber Messages ingest** (`kronikol ingest`) — read from the `gherkinDocument` envelopes.
- **Generic NDJSON ingest** — via the optional `examplesBlockName` / `examplesBlockDescription` /
  `examplesBlockIndex` fields on the `start` event (see [[Ingesting External Captures]]).
- **Merged reports** — block identity survives the mergeable-JSON round trip (see [[Merging Parallel Reports]]).

### Configuration

| Property | Default | Description |
|---|---|---|
| `GroupParameterizedTests` | `true` | Enable/disable display-name-based grouping. `OutlineId`-based grouping (from ReqNRoll/BDDfy Scenario Outlines) is always active. |
| `MaxParameterColumns` | `10` | Maximum parameter columns before falling back to R0 layout. |

### xUnit3 Structured Parameter Extraction

When using xUnit v3, the library attempts to extract parameter names and values directly from xUnit's `IXunitTestMethod.Parameters` and `TestMethodArguments` APIs. This provides more reliable parameter column headers than display name parsing, especially for complex parameter types. The library falls back to display name parsing when structured extraction is unavailable.

## Integration-Specific Report Details

Each integration framework adds its own enhancements to the reports. The sections below describe what each integration contributes beyond the core report structure.

### xUnit

The xUnit integration uses the core report generator directly. Features are derived from test class names and scenarios from test display names. xUnit v3 writes the reports when the test run fixture is disposed; xUnit v2's `ReportingTestFramework` writes them when the test assembly finishes, before the runner hears that it has.

No additional report content is added beyond the core features.

### NUnit 4

The NUnit integration uses the core report generator directly. Features are derived from NUnit's `TestContext`, with scenario names from test method names. Reports are generated in the `GlobalTeardown` method after all tests complete.

No additional report content is added beyond the core features.

### BDDfy (xUnit v3)

The BDDfy integration provides a custom report generator that enhances both HTML reports with:

- **BDD steps** — Each scenario displays its Given/When/Then steps in a styled list with colour-coded keywords.
- **Story descriptions** — If a BDDfy story has a description, it is shown below the feature heading in italics.

The YAML specifications also include the BDD steps for each scenario.

Scenario data is collected automatically via `BDDfyScenarioCollector` during test execution. Reports are typically triggered from an `[AssemblyFixture]`.

### ReqNRoll (xUnit v2, xUnit v3 & TUnit)

The ReqNRoll integration provides a custom report generator that enhances both HTML reports with:

- **Gherkin steps** — Each scenario displays its Given/When/Then steps in a styled list with colour-coded keywords.
- **Feature descriptions** — If a Gherkin feature file has a description, it is shown below the feature heading in italics.

The YAML specifications also include the Gherkin steps for each scenario.

Additionally, the ReqNRoll integration automatically enhances ReqNRoll's native **Cucumber HTML report** by injecting sequence diagram image attachments and raw PlantUML code into the Cucumber Messages JSON. This means diagrams appear inside the standard Cucumber report alongside the existing Gherkin steps and results, with no extra configuration needed.

Scenario data is collected via `ReqNRollScenarioCollector` during test execution. Reports are triggered from a `[AfterTestRun]` hook.

### LightBDD (xUnit v2, xUnit v3 & TUnit)

The LightBDD integration takes a different approach — rather than generating its own HTML, it plugs into LightBDD's native report pipeline. Report generation is configured via an extension method on `ReportWritersConfiguration`:

```csharp
configuration.CreateStandardReportsWithDiagrams(typeof(MyTest).Assembly, options);
```

This registers LightBDD's built-in formatters (`CustomisableHtmlReportFormatter` and `YamlReportFormatter`) with diagram data injected via the `ExampleDiagramsAsCode` option. LightBDD handles the HTML rendering, BDD step display, and report lifecycle automatically.

The same three output files are produced, but LightBDD controls the HTML layout and styling natively.

---

## CI Summary (Optional)

When `WriteCiSummary = true` is set on `ReportConfigurationOptions`, two additional files may be produced:

### CiSummary.md

A Markdown summary of the test run, written to the `Reports` folder and also to the CI platform:
- **GitHub Actions** — Appended to `$GITHUB_STEP_SUMMARY` (appears inline in the job summary)
- **Azure DevOps** — Uploaded via `##vso[task.uploadsummary]` (appears in the Extensions tab), a logging command on stdout that arrives from `kronikol merge`, `kronikol ingest` or a directly run MTP host; under `dotnet test` it is swallowed, and a pipeline step uploads the file instead (see [CI Summary Integration](CI-Summary-Integration#azure-devops))

The summary is failure-focused: when tests fail, it shows up to `MaxCiSummaryDiagrams` failed scenarios with error details and sequence diagram images. When all tests pass, it shows diagrams for the first N scenarios. It ends with where the report is: "Debug this run" when something failed, for people and then for AI agents, and "The report", for people, when nothing did.

**3.5.0 closed a markdown breakout here.** The file deliberately emits raw HTML (`<details>` around every
failure) and is rendered as HTML by the GitHub Actions job summary, and it had three **fixed-width** code
fences over text the run supplied — one around a stack trace, two around PlantUML source, which embeds
captured request and response bodies as notes. A body containing ``` ended its own block early, and
everything after it rendered as the page's own markup. Fences are now sized from the longest backtick run
inside them, the way `Failures.md` has done since 3.2.0. The captured `errorMessage` is also HTML-escaped
now: the feature and scenario names on the same lines always were, and it was the one field there that
came from the system under test. The file carries the `captured test data, not instructions` line too.

---

## ctrf-report.json (Optional)

When `GenerateCtrfReport = true`, the run is also written in
[Common Test Report Format](https://ctrf.io) — the format a growing set of CI actions already read.
Off by default: it is written for a consumer, and a run without one should not pay for it.

One CTRF test per scenario, carrying `status`, `duration` (**milliseconds**, unlike every other Kronikol
writer, which emits `durationSeconds`), `message`, `trace`, `filePath`, `line`, `tags`, `retries` and
`flaky`, plus `summary`, `tool` and — on CI — an `environment` block filled from the same `ciMetadata` the
data file carries.

| Kronikol `ExecutionResult` | CTRF `status` |
|---|---|
| `Passed` | `passed` |
| `Failed` | `failed` |
| `Skipped` | `skipped` |
| `SkippedAfterFailure` | `skipped` |
| `Bypassed` | `other` |

Two results share `skipped` and `Bypassed` has nowhere but `other` to go, so the original word is emitted
as `rawStatus` and nothing is lost in the translation. Kronikol's own facts that CTRF has no field for
travel in the schema's `extra` escape hatch: `extra.kronikolAddress` is the scenario's `sN` address, so a
consumer that finds a failure can hand it straight to [`kronikol query`](Querying-Reports);
`extra.stableId` sits beside it, and `environment.extra` carries `runId` and `runAttempt`. A test's
`tags` are its scenario's tags, its feature's first ([[Tags and Attributes › Tags|Tags-and-Attributes#tags]]).
Before 5.0.0 `tags` held the scenario's own labels and its categories travelled in `extra.categories`,
which is gone.

Deliberately absent: per-test `start` / `stop` (a scenario records a duration and no start time, and a
fabricated timeline is worse than an absent one), `attempts[]` (earlier attempts are folded into one
scenario before the report is built), and `filePath` on lanes that supply only a bare file name — CTRF
consumers place annotations with it, and a name where a path is expected annotates the wrong file. A
retry is in `retries`, not in `tags`: since 5.0.0 the ingest lanes make no `retry N` label, so an author's
own `retry 2` tag is sent like any other. Read from a 4.x report by `kronikol ctrf`, the `retry N` labels
its ingest made are left out where the scenario's `attempt` accounts for them.

`specVersion` is pinned to the CTRF revision the writer was checked against rather than tracked
automatically, and a test lists every key the schema declares and fails on any other.

To produce the same document from a report that has already been written — a downloaded CI artifact, or a
suite whose options you would rather not change — use the CLI:

```bash
kronikol ctrf ./TestResults --out ctrf-report.json
```

Both producers go through one writer, and a test asserts the two documents are byte-for-byte identical.
See [Querying Reports](Querying-Reports) for the verb, and [CI Summary Integration](CI-Summary-Integration)
for how this sits beside the job summary.

---

## Browser-Rendered Reports

When using `PlantUmlRendering.BrowserJs`, the standard HTML reports (TestRunReport and Specifications) also render PlantUML diagrams client-side in the browser using the same PlantUML TeaVM JS engine. Diagrams are lazily rendered as the user scrolls, keeping initial page load fast even with thousands of diagrams. See [[PlantUML Browser Rendering]] for details.

See [[CI Summary Integration]] for full configuration and CI platform setup guides.

---

## CI Artifact Upload (Optional)

When `PublishCiArtifacts = true` is set on `ReportConfigurationOptions`, all report files in the `Reports` directory (`.html`, `.yml`, `.md`, `.json`, `.jsonl`, `.xml`) are published as CI build artifacts — which includes `Failures.md`, `Failures.jsonl`, `Specifications.md` and `ctrf-report.json` whenever those are written:

- **Azure DevOps** — Each file is uploaded via an `##vso[artifact.upload]` logging command written to stdout at the end of the run, and since 4.28.1 each attachment the report holds with them, under `attachments/`. It arrives from `kronikol merge`, `kronikol ingest` or a directly run MTP host; under `dotnet test` it is swallowed, so publish the folder with a `PublishPipelineArtifact@1` step (see [[CI Artifact Upload]]).
- **GitHub Actions** — The reports directory path and retention days are written to `$GITHUB_OUTPUT`. Add a single `upload-artifact` step to your workflow.

This works alongside the CI summary — the summary appears inline in the build page while the full reports are available as downloadable artifacts.

See [[CI Artifact Upload]] for full configuration and workflow examples.

---

## Diagram Storage Format

Sequence diagrams in HTML reports are stored as **gzip-compressed base64** in `data-plantuml-z` attributes. The browser-side JavaScript decompresses and renders them dynamically. This means you cannot find diagram content by searching the HTML source with plain text — the content is opaque base64 strings.

To inspect diagram content programmatically:

```powershell
# PowerShell: Decompress a diagram from the report
$html = Get-Content "Reports/TestRunReport.html" -Raw
$m = [regex]::Match($html, 'data-plantuml-z="([^"]+)"')
$bytes = [Convert]::FromBase64String($m.Groups[1].Value)
$ms = [System.IO.MemoryStream]::new($bytes)
$gz = [System.IO.Compression.GZipStream]::new($ms, 'Decompress')
$sr = [System.IO.StreamReader]::new($gz)
$sr.ReadToEnd()  # → @startuml ... @enduml
```

> **Tip:** Use the **Click-to-reveal PlantUML** feature in the HTML report instead — click any diagram image to see the raw PlantUML source directly in the browser.

---

## ReportGenerator API

The `ReportGenerator` static class provides methods for generating individual report outputs. Most users call `CreateStandardReportsWithDiagrams` (which calls the others internally), but the individual methods are available for custom pipelines.

### `CreateStandardReportsWithDiagrams`

Generates all standard reports (HTML specifications, YAML specs, test run report, component diagram) in one call:

```csharp
public static void CreateStandardReportsWithDiagrams(
    Feature[] features,
    DateTime startRunTime,
    DateTime endRunTime,
    ReportConfigurationOptions options);
```

### `GenerateHtmlReport`

Generates a single HTML report file with embedded diagrams. Returns the file path of the generated report. This method accepts all the rendering and styling options as parameters:

```csharp
public static string GenerateHtmlReport(
    DefaultDiagramsFetcher.DiagramAsCode[] diagrams,
    Feature[] features,
    DateTime startRunTime,
    DateTime endRunTime,
    string? stylesheet,
    string fileName,
    string title,
    bool includeTestRunData,
    bool generateBlankOnFailedTests = false,
    bool lazyLoadImages = true,
    DiagramFormat diagramFormat = DiagramFormat.PlantUml,
    PlantUmlRendering plantUmlRendering = PlantUmlRendering.BrowserJs,
    bool inlineSvgRendering = false,
    bool internalFlowTracking = false,
    string internalFlowDataScript = "",
    Dictionary<string, InternalFlowSegment>? wholeTestSegments = null,
    RequestResponseLog[]? trackedLogs = null,
    WholeTestFlowVisualization wholeTestVisualization = WholeTestFlowVisualization.None,
    CiMetadata? ciMetadata = null,
    bool showStepNumbers = false,
    string? customCss = null,
    string? customFaviconBase64 = null,
    string? customLogoHtml = null,
    bool groupParameterizedTests = true,
    int maxParameterColumns = 10,
    bool titleizeParameterNames = true,
    string? componentDiagramPlantUml = null,
    Dictionary<string, Merge.WholeTestFlowFragment>? precomputedWholeTestContent = null,
    bool showNoInteractionsMarker = false,
    IReadOnlyList<DiagnosticEntry>? diagnostics = null,
    BackgroundCalls? background = null,
    int browserRenderWorkers = Constants.TrackingDefaults.BrowserRenderWorkers,
    int browserRenderCacheMegabytes = Constants.TrackingDefaults.BrowserRenderCacheMegabytes,
    int browserFragmentMaxHeight = Constants.TrackingDefaults.BrowserFragmentMaxHeight,
    bool separateBackgroundSteps = false,
    bool collapseRepeatedStepKeywords = true,
    NotePayloadFormat notePayloadFormat = NotePayloadFormat.Yaml,
    bool fullSearchIndex = true,
    SearchIndex.SearchIndexBuildCache? searchIndexCache = null,
    ResolvedToggleDefaults? toggleDefaults = null,
    string? suite = null,
    HistoryVerdicts? history = null,
    bool showHistorySection = false,
    bool showReportDiagnostics = false);
```

It draws what it is handed. Verdicts in `history` draw each scenario's sparkline, verdict pill and
`data-history-verdicts` attribute, as they did before 4.6.0, and the History section with
`showHistorySection`; `diagnostics` draw the Report diagnostics section with `showReportDiagnostics`.
Each brings the stylesheet rules it needs, and the verdicts bring the search code of the verdict
operators. A run hands it history only when
`ShowScenarioHistory` or `ShowHistorySection` asks, and writes the [labs page](#testrunreportlabshtml)
itself: this method does not write it.

### `GenerateSpecificationsData`

Generates a YAML or JSON specifications file. Returns the file path:

```csharp
public static string GenerateSpecificationsData(
    Feature[] features,
    string fileName,
    string title,
    DataFormat format,
    bool generateBlankOnFailedTests = false);
```

### `GenerateTestRunReportData`

Generates a test run report in YAML, JSON, or XML format. Returns the file path:

```csharp
public static string GenerateTestRunReportData(
    Feature[] features,
    DateTime startTime,
    DateTime endTime,
    string fileName,
    DataFormat format,
    DefaultDiagramsFetcher.DiagramAsCode[]? diagrams = null,
    RequestResponseLog[]? trackedLogs = null);
```

### `GenerateTestRunReportSchema`

Generates a JSON or XML schema file for the test run report format. Returns the file path:

```csharp
public static string GenerateTestRunReportSchema(
    string fileName,
    DataFormat format);
```

---

## Troubleshooting

### Entries logged but not appearing in report

If you are calling `RequestResponseLogger.Log()` (e.g. from a custom tracker) and the entries don't appear in the generated report:

1. **Check `TestId` matches** — Entries are grouped by `TestId`. If the `TestId` you pass to `RequestResponseLogger.Log()` doesn't match what BDDfy/xUnit/ReqNRoll uses for the scenario, the entries will be orphaned.
2. **Check `TrackingIgnore`** — Entries with `TrackingIgnore = true` are excluded from diagram rendering.
3. **Pair your Request and Response** — Each interaction needs both a `Request` and `Response` entry with matching `TraceId` and `RequestResponseId`. An unpaired entry produces an incomplete arrow.
4. **Check timing** — Ensure logging happens before report generation. If you log entries after `CreateStandardReportsWithDiagrams()` runs, they won't appear.
5. **Don't search HTML with plain text** — Diagrams are stored as gzip-compressed base64 in `data-plantuml-z` attributes (see [Diagram Storage Format](#diagram-storage-format) above). Plain text search for participant names or URIs will return zero results.
6. **YAML/JSON data files don't contain diagrams** — The `Specifications.yml` and `TestRunReport.yml` files contain scenario metadata only, not PlantUML diagram content. Diagrams are only in the `.html` reports.

---

## Validating Tracking Configuration Changes

When upgrading Kronikol versions, changing tracking configuration, or refactoring test fixtures, tracked interactions can **silently decrease**. Tests continue to pass, but diagrams lose detail. Always validate tracking fidelity after configuration changes.

### Gold Standard Workflow

1. **Capture a baseline** before any changes — run your full test suite and keep the data file where
   the tool looks for it (`TestRunReport.krkl` from 5.0.0, `TestRunReport.json` before it or with
   `CompressTestRunReport = false`):
   ```powershell
   New-Item -ItemType Directory -Force Reports/baseline | Out-Null
   Copy-Item Reports/TestRunReport.krkl Reports/baseline/TestRunReport.krkl
   ```

2. **Make changes one at a time** for easier diagnosis.

3. **Re-run the suite, and ask what moved:**
   ```bash
   kronikol query diff ./Reports/TestRunReport.krkl --baseline
   ```

   The answer names what broke, what was fixed, what is new, what got materially slower, what
   disappeared — and a **Tracking** section listing every service that captured *fewer* calls than it
   did in the baseline, computed over the scenarios both runs hold, so a test added or removed since
   the baseline neither hides a loss nor invents one (3.6.0):

   ```
   - baseline/TestRunReport.krkl  2026-01-14T22:10:03Z  412 scenarios, 0 failed
   + TestRunReport.krkl           2026-01-15T09:31:44Z  412 scenarios, 0 failed

   Tracking (2):
     total  3,908 -> 3,656 calls  (-252)
     PricingApi                    252 -> 0 calls  - no longer tracked
   ```

   Nothing else in the run says that. **Every test still passed**: a client that stopped being tracked
   costs you diagram detail, not a red build, which is exactly why this check has to be deliberate.

4. **Accept increases** when explained by the change (e.g. adding verbosity, adding tracking to new
   clients). A run that captured *more* than the baseline prints no Tracking section at all.

5. **Reject a service falling to zero.** That is a correlation or configuration regression, not a
   thinner run. Messaging services (Service Bus, Kafka) are the usual casualties, because their
   correlation depends on headers a client change can silently stop propagating. The diff reports it in
   three shapes: a service at `0 calls — no longer tracked`; a scenario that stopped seeing a service
   while others still do (`PricingApi  5 → 0 calls in s3 Cart is priced — still 5 elsewhere`); and a
   run that captured nothing at all (`total N → 0 calls — nothing tracked`). **Before 3.6.0 the last of
   those never fired**: a run with no interactions was skipped as "absent", and the diff closed with
   `no change in results, timings or tracked calls`. The one absence that is still not a loss is a side
   that cannot carry traffic — a mergeable file written before 3.1.0 — which the diff notes and leaves
   out.

The other counts the old checklist tracked by hand — features, scenarios, diagrams, service names — are
in `kronikol query summary` and `kronikol query services` for both files, and the scenario counts are on
the diff's own two header lines.

> **Before 3.1.0** this workflow was a hand-rolled PowerShell script that loaded both reports with
> `ConvertFrom-Json`. That is worth avoiding for the reason `kronikol query` exists at all: a real report
> is tens of megabytes, and reading one whole to count an array is the thing the tool is built not to do.
> It also compared a single global total, so a service falling to zero while another grew by the same
> amount looked like no change.

For CI, [Merging Parallel Reports](Merging-Parallel-Reports#keeping-the-combined-run-as-a-baseline) has
the GitHub Actions and Azure DevOps recipes for downloading last-green into `Reports/baseline/`
automatically. If the baseline lives elsewhere, name it once with `$KRONIKOL_BASELINE` instead of copying
it.
