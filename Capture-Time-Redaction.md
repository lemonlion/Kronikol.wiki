## Render-time vs capture-time

Kronikol has two kinds of "hide this":

| Mechanism | Where it acts | What it protects |
|---|---|---|
| `ReportConfigurationOptions.ExcludedHeaders`, `RequestResponsePostProcessor` / `MidProcessor`, the `Request/Response…FormattingProcessor` delegates | **Render time** — only the PlantUML diagram note | Diagram hygiene. The raw `Headers` / `Content` are still stored and still serialised verbatim into `TestRunReport.json`, the mergeable JSON, and any NDJSON sink. See [[Filtering and Redacting Diagram Content]]. |
| **`RequestResponseLogger.Redaction` (`CaptureRedaction`)** | **Capture time** — before an entry is enqueued | The security boundary. A redacted value never reaches the in-memory store or any file derived from it. |

"Any file derived from it" is the whole list, not just the data file: the HTML reports
(`TestRunReport.html`, `Specifications.html`, `DiagnosticReport.html`, and from 4.6.0 the labs page beside
the report, `TestRunReport.labs.html`, which carries scenario names, diagnostic messages and the failure
text its history shows), `TestRunReport.json` and its `.yml` / `.xml` siblings, the mergeable JSON, any
NDJSON sink, `CiSummary.md`, `Failures.md` /
`Failures.jsonl`, and `ctrf-report.json` — the last two carry failure messages and stack traces
verbatim, which is exactly what makes them useful and exactly why the boundary has to be at capture.
(`Specifications.md` is the one exception: it carries no captured content at all, only feature and
step text.)

If a credential must not land on disk, **redact at capture**. Treat `ExcludedHeaders` as cosmetic.

---

## Enable the secure preset

```csharp
using Kronikol.Tracking;

// Once per process (e.g. in your test pipeline startup / report hook).
RequestResponseLogger.Redaction = CaptureRedaction.Secrets();
```

`CaptureRedaction.Secrets()` replaces the values of the well-known credential headers with `[REDACTED]` (case-insensitive): `authorization`, `proxy-authorization`, `cookie`, `set-cookie`, `x-api-key`, `x-auth-token`, `api-key`, `x-amz-security-token`, `x-goog-api-key` (`CaptureRedaction.DefaultSecretHeaders`).

### Options

```csharp
RequestResponseLogger.Redaction = new CaptureRedaction(["authorization", "x-internal-token"])
{
    Replacement = "***",        // what replaces a redacted value (default "[REDACTED]")
    DropHeaders = true,         // remove the header instead of replacing its value (default false)
}
.RedactContent(@"Bearer\s+[A-Za-z0-9\-_\.]+", "Bearer ***")   // regex over request/response bodies
.RedactContent(@"Password=[^;]+", "Password=***");
```

- `Headers` — the denylist (mutable `HashSet<string>`, case-insensitive).
- `ContentPatterns` / `RedactContent(...)` — regular expressions applied to `Content`, to each phase variant's
  content, and to the call's `Error`, where a capturer keeps a service's own failure message (a MongoDB duplicate
  key's message names the key; since 4.20.5); every match is replaced.
- `Custom` — a final `Func<RequestResponseLog, RequestResponseLog?>` hook: rewrite anything, or return `null` to **drop** the entry entirely (e.g. health-check noise).
- Phase variants (`SetupVariant` / `ActionVariant`) are redacted with the same rules.

Redaction runs before `MaxContentLength` truncation, so a secret near the end of a long body is still scrubbed.

---

## Where else it applies

- **`kronikol ingest`** replays NDJSON through `RequestResponseLogger.Log`, so a raw capture file produced elsewhere is still redacted on the way into the report (the CLI enables the secure preset by default; `--no-redact` / `--redact-header` adjust it).
- **`kronikol export`** (3.0.60+) pushes the same NDJSON captures to an OTLP collector as OpenTelemetry spans, and applies `CaptureRedaction` by default before anything is mapped (`--no-redact` / `--redact-header` mirror ingest exactly). See [[Exporting to OpenTelemetry]].
- **`Kronikol.Extensions.ProxyTap`** has its own capture-time denylist (`ProxyTapOptions.SecretDenylist`, default `DefaultSecretHeaders`) applied before any sink — including an NDJSON file sink, which the global hook would not see. See [[Integration ProxyTap Extension]].
- The mergeable JSON (`GenerateMergeableData = true`) is not payload-free. It carries everything the data file does
  (each scenario's captured calls with their headers and bodies, and each diagram's source), plus what a merge needs
  to rebuild the report. Capture-time redaction applies to it as to every other file, so share it only where the data
  file could go.

---

## Verifying

Check through the tool, which reads every payload whether or not the file stores it compressed:

```bash
hits=$(kronikol query grep <reports-dir> "my-secret-token" --in bodies,uris,steps,assertions,names,errors,headers,notes --count)
test "$hits" = 0
```

`--in` names every target because the default set leaves out headers and diagram notes. `--count` prints the number
of hits, and the command exits 0 either way, so the check compares the number. See [[Querying Reports]].

`TestRunReport.krkl`, the data file a run writes from 5.0.0 (`CompressTestRunReport`, 4.32.0+), is compressed whole:
its bytes hold no text to search, so a text check of them passes whatever the file holds. Check it through
`kronikol query grep` as above, or write its JSON out with `kronikol decode` and check that.

`TestRunReport.html` and `Specifications.html` are written compressed from 5.6.0
([[Generated Reports › The compressed page|Generated-Reports#the-compressed-page-560]]), so a text search of them (a
`grep`, a secret scan over the reports folder) finds nothing and passes whatever they hold. Check the data file with
`kronikol query grep` as above, or write the plain page with `kronikol decode TestRunReport.html -o plain.html` and
search that. Even the plain page holds the diagram sources, and the bodies their notes show, in gzip and base64, as
every page before 5.6.0 did, so a search of it sees the page's own text and not those.

An assertion inside a test can read the data file as text only where nothing in it is compressed: the run has to
write `TestRunReport.json`, with payload compression off. `CompressTestRunReportPayloads`, on by default since 4.0.0,
stores every body and diagram source of 8,192 characters or more gzipped, where a text search cannot see it. It is
obsolete from 5.0.0 (warning CS0618) until v6 removes it, so the line that turns it off needs the warning suppressed:

```csharp
options.CompressTestRunReport = false;         // TestRunReport.json, not the compressed TestRunReport.krkl
#pragma warning disable CS0618                 // obsolete from 5.0.0
options.CompressTestRunReportPayloads = false; // every body and diagram stays plain text in the data file
#pragma warning restore CS0618
// ... run the tests and write the report ...
var json = File.ReadAllText(Path.Combine(ReportGenerator.ResolveReportsDirectory(options), "TestRunReport.json"));
Assert.DoesNotContain("my-secret-token", json);
```

## The history ledger (3.9.0)

The [cross-run history ledger](Cross-Run-History) is derived from the same captured data, so it is
listed here beside the other derived files. It never holds a request or response body. It holds scenario
names, feature names, source locations, the first line of each failure message (and a Shouldly message's
check, from its second line) — or a hash of it when
`HistoryErrorKeys = false` — URI *shapes* with ids, timestamps and bare numbers templated away
(`/orders/{id}`), call counts, durations, and the branch name and commit sha of each run. Redaction
applied at capture time reaches it the same way it reaches everything else: what was never captured
cannot be fingerprinted.
