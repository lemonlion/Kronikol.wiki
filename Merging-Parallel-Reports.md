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
| `<inputs...>` | One or more files, directories (searched recursively for `*.json`), or glob patterns. Schema files (`*.schema.json`) are ignored, and so is anything under a `baseline` folder — that is last-green kept beside a run for [`kronikol query diff --baseline`](Querying-Reports#diff--bodies-and-runs), not a shard. |
| `-o`, `--output` | Output HTML path. Default: `TestRunReport.html`. The merged data file takes the same name with a `.json` extension. |
| `-t`, `--title` | Report title. Default: `Test Run Report`. |
| `--no-json` | Write the HTML only (since 3.1.0). |
| `-h`, `--help` | Show usage. |

### The merged data file (3.1.0)

`kronikol merge` writes two files, not one: the combined HTML, and beside it the merged
`TestRunReport.json` in the same mergeable format the shards were in. That makes the combined run

- **queryable** — `kronikol query summary|failures|services|interactions|body|diff` all read it, so an
  agent reads one file instead of every shard;
- **re-mergeable** — merging is closed under itself, so a combined file is a valid input to a later
  merge;
- **promotable** — copy it to `<reports>/baseline/TestRunReport.json` and the next run's
  `kronikol query diff --baseline` compares against the whole sharded suite.

The format version does not move. The merged file carries the same keys a shard does, and the traffic
lives under `httpInteractions` — the key the standard report has always used — so an older
`kronikol query` reads it without knowing anything changed.

`--no-json` suppresses it. The data file is written **only after** the HTML render succeeded, and never
over one of the inputs: `kronikol merge ./artifacts -o ./artifacts/runner1.html` would otherwise
overwrite the shard it just read, and the next run of the same command would merge its own output back
in. Merge refuses that write, says so, and still writes the HTML.

### How merging works

- **Features** are grouped by name, so a feature split across runners is recombined; its scenarios are unioned (deduplicated by scenario id). Scenario-outline rows keep their `Examples:` block identity (name, description, index) across the merge, so a split outline reassembles its named-block separator bands (3.0.64+).
- **Component relationships** are re-aggregated across runners (call counts and test counts sum; method sets are unioned), producing **one** merged Component Diagram.
- **Internal-flow** popups and **whole-test-flow** fragments are unioned across runners.
- **Times** use the earliest start and latest end across all runners.
- **CI metadata** is taken from the first runner that captured it (runners in the same workflow share repository, branch and commit).
- **Every input is version-gated before a byte of it is used** (3.1.0). A shard declaring a `formatVersion` or a `mergeableFormatVersion` this build does not understand — or declaring one that is not a number — is refused with a message naming the version, rather than read anyway. The reader had no such gate before 3.1.0: an unrecognised shard was read regardless, and since the merged output is stamped as version 1, whatever shape it really had would be laundered past every reader downstream.

### `stableId` across the merge

The merge rebuilds the model from the shards, so `stableId`s are **recomputed**, not copied. Since 3.1.0
an id is scoped to the test suite, so the merge has to carry the suite through for the recomputed ids to
match the ones the shards themselves printed — and it does, **when every shard agrees on it**.

- **Shards of one sharded run** all resolve the same suite, so the merged file resolves it too and its
  ids are the ids its shards had. An `#sid-` link taken from a shard resolves in the combined report.
- **Shards of different suites** have no single answer, so the merged file carries none and its ids are
  the unscoped form. Inventing one would re-key every scenario to a suite half of them never belonged to;
  unscoped is both the honest answer and the only id scheme two different suites ever shared.
- **Promoting a merged file to `baseline/`** therefore works against another merged file of the same
  shape. `kronikol query diff` matches scenarios on `stableId`, so a scoped run diffed against an
  unscoped baseline still pairs nothing and reads as though every scenario were gone and new.

Before 3.1.0 nothing on the merge path carried a suite at all, so a merged file's ids were always the
unscoped form and matched neither its own shards nor a baseline promoted from it. Setting
[`SuiteName`](Report-Configuration) explicitly on the shards did not help.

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
          path: |
            TestRunReport.html
            TestRunReport.json      # the merged data file - keep it, it is the baseline
          retention-days: 30        # longer than the shards: a baseline outlives the run that made it
```

### Keeping the combined run as a baseline

`kronikol query diff --baseline` looks for `<reports>/baseline/TestRunReport.json` beside the report it
was given, and falls back to `$KRONIKOL_BASELINE`. Both recipes below download the last successful run's
merged data file into that folder before querying, so a PR build can say what its own changes broke.

**GitHub Actions.** `gh run list` finds the last successful run on the default branch; `gh run download`
takes the artifact from it by id.

```yaml
      - name: Fetch last-green baseline
        continue-on-error: true          # the first ever run has nothing to compare against
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          run_id=$(gh run list --branch main --workflow ci.yml --status success \
                     --limit 1 --json databaseId --jq '.[0].databaseId')
          mkdir -p ./Reports/baseline
          gh run download "$run_id" --name combined-report --dir ./Reports/baseline

      - run: kronikol query diff ./Reports/TestRunReport.json --baseline
```

The shards keep `CiArtifactRetentionDays = 1`; only the combined artifact needs the longer retention,
because only it is ever downloaded again. Note that `PublishCiArtifacts` enumerates the reports
directory **top level only**, so a `baseline/` subfolder is not re-uploaded on the next run.

**Azure DevOps.** `DownloadPipelineArtifact` takes `latestFromBranch` directly, so no id lookup is needed.

```yaml
      - task: DownloadPipelineArtifact@2
        continueOnError: true
        inputs:
          source: specific
          project: $(System.TeamProject)
          pipeline: $(System.DefinitionId)
          runVersion: latestFromBranch
          runBranch: refs/heads/main
          artifact: combined-report
          path: $(Build.SourcesDirectory)/Reports/baseline

      - script: kronikol query diff ./Reports/TestRunReport.json --baseline
```

If the baseline is somewhere else entirely, name it once instead of moving it:
`KRONIKOL_BASELINE=/path/to/last-green.json` (a directory holding one report works too).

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

// Since 3.1.0: read-and-merge without rendering, and serialise the result back to the
// mergeable format - which is what the CLI writes beside the HTML.
MergeableReport combined = MergeableReportRenderer.MergeFiles(files);
File.WriteAllText("TestRunReport.json", MergeableReportRenderer.Serialize(combined));
```

---

## Limitations

- The merge produces a combined **`TestRunReport.html`** — the same rich, interactive report a single combined run would generate — and, since 3.1.0, the merged **`TestRunReport.json`** beside it (`--no-json` to opt out). The only constraint is on the *input*: each runner's enriched intermediate data must be in the JSON format (`TestRunReportDataFormat = DataFormat.Json`, the default). `GenerateMergeableData` is ignored for the XML and YAML data formats, since those aren't read back by `kronikol merge`.

> Step rendering in the combined HTML is full-fidelity: inline parameter highlighting, tabular/tree/inline parameters, doc-strings, comments, bypass reasons, substeps and attachments are all carried through the merge.

### What the mergeable file still adds

From 3.0.47 the *standard* `TestRunReport.json` also carries full step detail by default
([`TestRunReportFullStepDetail`](Report-Configuration)), so parameters, text segments, doc strings and
comments are no longer a reason to enable `GenerateMergeableData`. What remains exclusive to the mergeable
file is the run-level data the merge needs to rebuild an HTML report: `componentRelationships`,
precomputed `internalFlowSegments` and the per-scenario `wholeTestFlow` fragments. (`ciMetadata` and
`diagnostics` are in both — the standard file has carried them since 3.1.0.) Enable it when you intend
to merge; the standard file is what you read.

### What a merged report says it ran on

`environment` names the operating system and runtime the tests executed on, and a merge runs on
whichever machine collects the artifacts — not on any of them. So the merged report carries the shards'
environment only when every shard agrees on it. When they do not, or when any shard did not record one,
the key is left out and the run's `diagnostics` gains an entry naming the environments that were seen.
Nothing is invented: the merging machine's own operating system and .NET version never appear.

A shard set built from a target-framework matrix disagrees by construction — `net8.0` and `net10.0`
shards report different runtimes — so for those builds the merged report has no `environment` and one
diagnostic saying why. That is the intended answer rather than a defect: there genuinely is no single
runtime such a run executed on.

`kronikolVersion` works the same way and always has: the merged file reports the version that ran the
tests, not the one merging them.

`kronikol query` reads both, and prints `! mergeable-format report` when the file it was given is in the
superset format — which marks the *format*, not a merge: every shard of a sharded build is one.
Aggregations cross runner boundaries: `kronikol query values merged.json --path '$.status'` and
`kronikol query interactions merged.json --group-by service,status` cover every runner's scenarios in
one table — the cross-runner comparison a merged file exists to enable.

> **Before 3.1.0 that last paragraph was not true, and the file did not say so.** The mergeable writer
> passed no interactions at all, so a mergeable or merged file had zero `httpInteractions` and zero
> `annotations`, and `services`, `interactions`, `http`, `body`, `values`, `flow`, `trace`, `annotations`
> and `grep --in bodies|uris|headers` all came back empty rather than erroring. A shard written by an
> older Kronikol still behaves that way; re-run the suite to get the traffic.

The same CLI also carries `kronikol export` (3.0.60+), which pushes NDJSON interaction captures to an
OTLP collector as OpenTelemetry spans, so a runner's captured traffic can land in Tempo or Jaeger next
to the merged report; see [Exporting to OpenTelemetry](Exporting-to-OpenTelemetry).

---

## See also

- [Report Configuration](Report-Configuration)
- [CI Artifact Upload](CI-Artifact-Upload)
- [Generated Reports](Generated-Reports)
- [Component Diagrams](Component-Diagrams)
