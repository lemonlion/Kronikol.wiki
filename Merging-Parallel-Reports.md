## Overview

When a test suite is large, it is often faster to split it across several CI runners that each execute a subset of the tests in parallel. Kronikol can then combine each runner's output into a **single combined `TestRunReport.html`** — with the same information as if every test had run together in one process (including one merged Component Diagram across all runners' traffic, internal-flow popups, and flame charts).

This works in two steps:

1. Each test runner produces an enriched, *mergeable* `TestRunReport.json`.
2. A final job runs `kronikol merge` over all the JSON files to produce the combined HTML report.

---

## 1. Emit mergeable data from each runner

Enable [`GenerateMergeableData`](Report-Configuration) in your report configuration:

```csharp
new ReportConfigurationOptions
{
    GenerateMergeableData = true,
    // ...your other options
}
```

Each runner's `TestRunReport.json` is then enriched with everything needed to rebuild a full report later:

- Features, scenarios, steps, results, durations and errors
- Per-scenario sequence/activity diagram source
- The run's **component-diagram relationships**
- Precomputed **internal-flow** segment data and **whole-test-flow** fragments
- **CI metadata** (commit, branch, run link)

> The mergeable file is larger than the standard report because it embeds the precomputed diagram/flame payloads. It is only produced when the data format is JSON (the default).

Upload each runner's `TestRunReport.json` as a build artifact (see [CI Artifact Upload](CI-Artifact-Upload)). Give each runner's artifact a distinct name/path so they don't overwrite one another.

---

## 2. Combine with `kronikol merge`

Install the CLI tool (a standard .NET global/local tool):

```bash
dotnet tool install --global Kronikol.Tool
```

Then, in a job that runs after all the test runners have finished and their artifacts have been downloaded into one folder:

```bash
kronikol merge ./artifacts -o TestRunReport.html -t "Nightly Build"
```

### Arguments

| Argument | Description |
| --- | --- |
| `<inputs...>` | One or more files, directories (searched recursively for `*.json`), or glob patterns. Schema files (`*.schema.json`) are ignored. |
| `-o`, `--output` | Output HTML path. Default: `TestRunReport.html`. |
| `-t`, `--title` | Report title. Default: `Test Run Report`. |
| `-h`, `--help` | Show usage. |

### How merging works

- **Features** are grouped by name, so a feature split across runners is recombined; its scenarios are unioned (deduplicated by scenario id). Scenario-outline rows keep their `Examples:` block identity (name, description, index) across the merge, so a split outline reassembles its named-block separator bands (3.0.64+).
- **Component relationships** are re-aggregated across runners (call counts and test counts sum; method sets are unioned), producing **one** merged Component Diagram.
- **Internal-flow** popups and **whole-test-flow** fragments are unioned across runners.
- **Times** use the earliest start and latest end across all runners.
- **CI metadata** is taken from the first runner that captured it (runners in the same workflow share repository, branch and commit).

---

## GitHub Actions example

```yaml
jobs:
  test:
    strategy:
      matrix:
        shard: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-dotnet@v5
      # Run this shard's subset of the tests (split however you like).
      - run: dotnet test --filter "Shard=${{ matrix.shard }}"
        env:
          # Ensure your ReportConfigurationOptions sets GenerateMergeableData = true.
          KRONIKOL_SHARD: ${{ matrix.shard }}
      - uses: actions/upload-artifact@v5
        with:
          name: report-shard-${{ matrix.shard }}
          path: '**/Reports/TestRunReport.json'

  merge:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-dotnet@v5
      - run: dotnet tool install --global Kronikol.Tool
      - uses: actions/download-artifact@v5
        with:
          path: ./artifacts          # all report-shard-* artifacts land here
      - run: kronikol merge ./artifacts -o TestRunReport.html -t "Combined Test Run"
      - uses: actions/upload-artifact@v5
        with:
          name: combined-report
          path: TestRunReport.html
```

---

## Programmatic API

If you'd rather merge from your own code instead of the CLI:

```csharp
using Kronikol.Reports.Merge;

// One-liner: read JSON files, merge, render combined HTML.
MergeableReportRenderer.MergeFilesToHtml(
    new[] { "artifacts/runner1/TestRunReport.json", "artifacts/runner2/TestRunReport.json" },
    "TestRunReport.html",
    title: "Combined Test Run");

// Or step-by-step for full control:
var reports = files.Select(MergeableReportReader.ReadFile).ToList();
var merged = MergeableReportMerger.Merge(reports);
MergeableReportRenderer.Render(merged, "TestRunReport.html");
```

---

## Limitations

- The merge always produces a combined **`TestRunReport.html`** — the same rich, interactive report a single combined run would generate. The only constraint is on the *input*: each runner's enriched intermediate data must be in the JSON format (`TestRunReportDataFormat = DataFormat.Json`, the default). `GenerateMergeableData` is ignored for the XML and YAML data formats, since those aren't read back by `kronikol merge`.

> Step rendering in the combined HTML is full-fidelity: inline parameter highlighting, tabular/tree/inline parameters, doc-strings, comments, bypass reasons, substeps and attachments are all carried through the merge.

### What the mergeable file still adds

From 3.0.47 the *standard* `TestRunReport.json` also carries full step detail by default
([`TestRunReportFullStepDetail`](Report-Configuration)), so parameters, text segments, doc strings and
comments are no longer a reason to enable `GenerateMergeableData`. What remains exclusive to the mergeable
file is the run-level data the merge needs to rebuild an HTML report: `componentRelationships`,
precomputed `internalFlowSegments`, the per-scenario `wholeTestFlow` fragments and `ciMetadata`. Enable it
when you intend to merge; the standard file is what you read.

`kronikol query` reads both, and prints a header line when the file it was given is a merged one.
Aggregations cross runner boundaries for free: `kronikol query values merged.json --path '$.status'` and
`kronikol query interactions merged.json --group-by service,status` cover every runner's scenarios in
one table — the cross-runner comparison a merged file exists to enable.

The same CLI also carries `kronikol export` (3.0.60+), which pushes NDJSON interaction captures to an
OTLP collector as OpenTelemetry spans, so a runner's captured traffic can land in Tempo or Jaeger next
to the merged report; see [Exporting to OpenTelemetry](Exporting-to-OpenTelemetry).

---

## See also

- [Report Configuration](Report-Configuration)
- [CI Artifact Upload](CI-Artifact-Upload)
- [Generated Reports](Generated-Reports)
- [Component Diagrams](Component-Diagrams)
