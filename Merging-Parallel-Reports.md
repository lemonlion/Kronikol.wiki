## Overview

When a test suite is large, it is often faster to split it across several CI runners that each execute a subset of the tests in parallel. Kronikol can then combine each runner's output into a **single combined `TestRunReport.html`** — with the same information as if every test had run together in one process (including one merged Component Diagram across all runners' traffic, internal-flow popups, and flame charts).

This works in two steps:

1. Each test runner produces an enriched, *mergeable* `TestRunReport.json`.
2. A final job runs `kronikol merge` over all the JSON files to produce the combined report — the HTML,
   the merged data file beside it, and (since 3.6.0) everything else a run writes beside its report:
   `Failures.md`, `CLAUDE.md`, the schema, the pointer in the job log, (since 3.32.0) `query.cs`, and (from 5.22.0)
   `service.json`.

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
| `<inputs...>` | One or more files, directories (searched recursively for `*.json` and, from 4.30.0, `*.krkl`; a shard written both ways is read once: the one its `Run.json` lists, else the newer, 5.2.7), or glob patterns. From 4.30.0 any input may be compressed (a `TestRunReport.krkl`, a bare zstd frame or gzip), told by its first bytes as [`kronikol query`](Querying-Reports#compressed-reports-testrunreportkrkl-4300) tells it, and a damaged one fails the merge as a malformed one does, named with what is wrong with it. Schema files (`*.schema.json`) are ignored; since 5.28.2 so is anything under a folder named `attachments`, as under `runs` and `baseline`, and the merge says how many files it left there, where an attached `openapi.json` stopped the merge; so are the files a run writes beside its report that are not reports, `History.run.json`, `ctrf-report.json`, (3.27.0) `Run.json` and (5.21.0) the [service card](Service-Card) `service.json`, and from 5.21.0 the copy a failed write of one leaves with a 2 before its extension (`History.run2.json`), when a directory sweep finds them (since 3.25.3: before it the first one failed the whole merge with "Not a recognised Kronikol test-run report", so `kronikol merge <reports-dir>` was exit 1 for any history-enabled run; the merge says how many it skipped, and one named explicitly is still read and refused); and so is anything under a `runs` folder (3.27.0: the [runs kept before this one](Generated-Reports#earlier-runs-runjson-and-runs); swept in, a green report gained a kept run's failure - name one explicitly, `kronikol merge Reports/runs/<name>`, to have it read) or a `baseline` folder — that is last-green kept beside a run for [`kronikol query diff --baseline`](Querying-Reports#diff--bodies-and-runs), not a shard. A shard that cannot be opened, held by another process or not readable, ends the merge with `Could not read a report: …` and exit 1 (4.30.0; before, it read `Could not write TestRunReport.html`). |
| `-o`, `--output` | Output HTML path. Default: `TestRunReport.html`. The merged data file takes the same name with a `.json` extension. From 4.32.0 a name ending `.krkl` names the data file, written compressed, and the report beside it takes the same name with `.html` (refused in 4.30.0, which had no writer). The data file is a `.krkl` too when any shard was compressed, so a merged report never loses ground against its shards, and it holds every payload as text whatever the shards held. A data file this process may not write is left as it is, and the merge says `Could not write -o <path>` and exits 1 (a merged `.krkl` from 5.2.7; before, on Linux and macOS it was replaced). |
| `-t`, `--title` | Report title. Default: `Test Run Report`. |
| `--no-json` | Write the HTML only (since 3.1.0): no data file, and none of the files that exist to help somebody read it. The labs page is HTML, so it is still written when the merge has one (4.6.0). |
| `--ci-summary` | Also write `CiSummary.md` and post it to the CI job summary — the GitHub Actions step summary, or an Azure DevOps upload (since 3.6.0). Off, a **failing** merge on CI still posts the short "Debug this run" section, exactly as a failing run does. |
| `--publish-artifacts` | Hand the output directory to the CI artifact upload — the `reports-path` output on GitHub Actions, `artifact.upload` on Azure DevOps (since 3.6.0), with the files the merge carried into `attachments/` (4.28.1). |
| `--history <ledger>` | Read the [cross-run history ledger](Cross-Run-History) and show what it says about the merged run (since 3.11.0): the History section, sparklines and verdicts on the labs page beside the merged report (`<output>.labs.html`, 4.6.0), the history lines in `Failures.md`, the summary in the pointer. From 5.0.0 the merged report has a History tab as well, since the merge renders it with the default options, where `ShowHistorySection` is on; from 4.6.0 to 4.x the merged report carried no history, and before 4.6.0 it drew the History section, sparklines and verdict pills. Never writes to the ledger: folding the shards' `History.run.json` fragments is `kronikol history record`'s job. A ledger that is not there is exit 2; one that cannot be read is exit 1. |
| `--schema` | Also write the merged data file's schema beside it, `<name>.schema.json` (5.0.0; before it the schema was always written). |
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
over one of the inputs: `kronikol merge ./artifacts -o ./artifacts/runner1.json` would otherwise
overwrite the shard it just read, and the next run of the same command would merge its own output back
in. Since 3.6.0 that refusal happens **before a byte is written** and checks both destinations — until
then only the `.json` spelling was compared, so `-o <a-shard>.json` overwrote the shard with half a
megabyte of HTML and then printed a message saying it had been protected.

### Everything else a run writes (3.6.0)

A run ends in a tail of outputs that are not the report, and a merge used to stop at the two files
above — so the one shape of run that is always on CI had none of the things Kronikol builds for CI.
`kronikol merge` now writes, beside the HTML and the data file:

- **`Failures.md` and `Failures.jsonl`** — the [failure digest](Generated-Reports#failuresmd-and-failuresjsonl) for the
  merged run, with each call attributed to the step that made it from the `stepPath` the shards carry.
- **`CLAUDE.md` and `AGENTS.md`** — the agent instruction files, naming the merged report's own file
  names. A file already in the output directory keeps its own text; the block is spliced in.
- **`<name>.schema.json`** — the schema the merged data file validates against, named after `-o`. From 5.0.0 only with `--schema`.
- **`service.json`** (5.22.0): the [service card](Service-Card) of the merged run, the card `kronikol card` writes from
  the merged data file, so a sharded run has one card for all its shards. A merge writes no `Run.json`, so its
  `run.id` and `run.at` are null unless a run's `Run.json` in that folder lists the merged data file.
- **`query.cs`** (3.32.0) — `kronikol query` with no tool installed, running the engine of the
  `Kronikol` version that did the merge: from the output directory, `dotnet run --file query.cs -- failures .`,
  or with the data file's name when it is not `TestRunReport.json` (`-- failures Combined.json`). A `query.cs`
  Kronikol did not write is left alone. See [Querying Reports](Querying-Reports).
- **The labs page**, `<output>.labs.html` (4.6.0), when the merge has something for it: what `--history`
  read, and the merged run's diagnostics (the shards' own and what the merge recorded, such as a shard
  counted once). From 5.0.0 the merged report carries both as well, as its History and Diagnostics tabs; from
  4.6.0 to 4.x it carried neither. See [Generated Reports](Generated-Reports#testrunreportlabshtml).
- **The run-end pointer** on stdout: where the files are, how big the data file is, what failed, and the
  `kronikol query failures` command that explains it. When the data file is not called
  `TestRunReport.json` — `-o Combined.html` gives `Combined.json` — the command names the **file**,
  because `kronikol query <dir>` finds a `TestRunReport.json` (or from 4.30.0 a `TestRunReport.krkl`) and nothing else.
- On CI, for a **failing** merge, the "Debug this run" section in the job summary and the job log, and on
  GitHub Actions the `::notice` annotation — the same two channels a failing run uses. On GitHub Actions the
  section's commands download the run's artifacts and find the merged data file by its name
  (`kronikol query failures "$(find kronikol-<run> -name Combined.json …)"`), since a folder lookup finds a
  `TestRunReport.json` or `TestRunReport.krkl` and nothing else; a merge that runs as a CI step owns its stdout, so on Azure DevOps its
  summary and its artifact upload arrive, where a test run's under `dotnet test` do not.
- With `--ci-summary`, the diagrammed `CiSummary.md`; with `--publish-artifacts`, the artifact upload.

Each output is written on its own, so one that cannot be written costs one file, is reported on stderr,
and never takes the report with it. `--no-json` means the HTML only.

### How merging works

- **Features** are grouped by name, so a feature split across runners is recombined; its scenarios are concatenated. A feature whose name its lane made from a class's name is also paired by the name its ids key on (`nameGenerated`, since 5.18.0), so a shard written with `TitleWords` and one written without it are one feature, named as the first shard names it; a Gherkin feature is paired by its name alone. Scenario-outline rows keep their `Examples:` block identity (name, description, index) across the merge, so a split outline reassembles its named-block separator bands (3.0.64+).
- **Tags** (5.0.0): a merged feature keeps the tags every shard gives it, and a feature tag only some shards give it moves onto those shards' scenarios, so no scenario gains or loses a tag. A 4.x shard's labels and categories are read as its tags, so shards written before and after 5.0.0 merge together. Before 5.0.0 a merged feature kept the first shard's labels. See [[Tags and Attributes › Tags|Tags-and-Attributes#tags]].
- **A shard given twice is counted once** (3.6.0) — the same artifact downloaded into two folders, yesterday's merged file left in the directory being merged, the merge's own output fed back in. What tells a copy from a second run is the scenario's content *including how the run ended*: the same scenario with the same result, timing and message is the same runner's output twice, and its second copy is dropped with everything hung off it — traffic, diagrams, side tables — and a diagnostic saying how many were counted once. A report's own rows that look alike, such as a data-driven test's with one name, one result and no time, are two rows (since 5.28.2): only a later report's copy is a copy. Before 3.6.0 the scenario was deduplicated but its interactions, diagrams and component counts were not, so a re-merge doubled every call count and every diagram. **Two runs of one scenario are both kept**: an overlapping partition, or a failed shard re-run beside its first attempt, differ in result or duration, and first-wins would merge a failing run green. A retried scenario keeps both attempts. Each case is named in the merged file's `diagnostics`.
- **Runtime ids are not trusted across shards** (3.6.0). NUnit's scenario id is a per-process counter, so two shards routinely mint `0-1002` for two different tests; the merge used to deduplicate on it and *delete* one of them — a shard whose test failed merged green. Colliding ids of different scenarios are renumbered (`0-1002#1`), and everything keyed to them travels with the right scenario. `stableId` is unaffected: it is computed from content, and it is what the report prints and every cross-run comparison uses.
- **Component relationships** are re-aggregated across runners (call counts and test counts sum; method sets are unioned), producing **one** merged Component Diagram. A shard that was the same runner's output twice is skipped whole, so the sum stays exact.
- **What this build could not read is defaulted and said** (3.6.0). A scenario `result`, a step `status`, an annotation `kind` or an interaction `type` this build does not understand — a third-party writer, a hand-edited file, version skew between the Kronikol that wrote the shard and the one merging it — is read as the compatible default and recorded in `diagnostics` with the values seen. A step's unreadable status reads as *not recorded* rather than as passed.
- **Internal-flow** popups and **whole-test-flow** fragments are unioned across runners.
- **Times** use the earliest start and latest end across all runners.
- **CI metadata** is taken from the first runner that captured it (runners in the same workflow share repository, branch and commit). Since 3.6.0, shards from **different** CI runs — two commits, two branches — are merged with a diagnostic naming every run seen, and shards from different suites with one saying the merged `stableId`s match neither the shards nor a baseline; both used to happen in silence.
- **Shards written with compressed payloads** (`CompressTestRunReportPayloads`, 3.35.0, on by default from 4.0.0) declare `formatVersion` 2. The merge reads them beside plain shards, and writes the merged file compressed when any shard was, so a merge of plain shards stays readable by the tools that read them.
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

## Memory

Since 5.35.1 `kronikol merge` reads each shard one scenario at a time, so how large a shard can be no longer depends on
what one string can hold. Until then it read each shard's whole JSON into one string, then into a document, then into
the report, so a shard holding more than 1,073,741,791 characters of JSON (a little over 1 GB, which a compressed
`.krkl` of 12 MB can hold) stopped the merge with `Out of memory.` and exit code 134, and nothing was written (#244).

What a merge holds is every shard's scenarios at once, and it builds the same HTML report from them that one run of the
whole suite builds. So it needs about what that run needs, without the test host and the services under test. Measured
on generated shards with no internal-flow data, it needs about 3.4 GiB of .NET heap for each GB of JSON in the shards.
Two shards of 1.10 GB and 0.52 GB of JSON (4,576 scenarios) merged in a Linux container limited to 7,700 MiB, just under
the 7.7 GiB of GitHub's `ubuntu-latest` runner, in 110 seconds, at a peak of 5.71 GiB. In a container .NET caps its heap
at 75% of the container's limit, so that run had little room left. A suite heavy with
[[internal flow|Internal-Flow-Tracking]] needs more for the same size. Before 5.35.2 such a suite also stopped at about
930 MB of merged JSON at BreakfastProvider's share of internal flow, with `Could not write …merged.html`: the page's
internal-flow map had grown past the longest string System.Text.Json writes.

A merge that runs out of memory now says in which phase it ran out, and over which shard, and exits with 1:

```
Ran out of memory reading shard 2 of 2 (/home/runner/shards/2-of-2/TestRunReport.krkl, 466,701,985 bytes of JSON) after
reading 1,102,690,554 bytes of JSON from shard 1. The merge holds every shard's scenarios in memory at once, ...
```

The phases are reading each shard, merging them, carrying their attachments, rendering the HTML report, writing the
merged data file and writing the files beside it. What the merge cannot catch, it cannot name: when the machine itself
runs out, Linux's OOM killer ends the process with exit code 137 and no message. A larger runner is the way out of
either.

With 5.35.0 or earlier, keep each shard under 1 GB of JSON: split the run into more shards. `kronikol query summary
<shard>` prints how much JSON a `.krkl` holds.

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
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
      # Run this shard's subset of the tests (split however you like). Each shard
      # runs on its own runner, so their report files cannot collide; the
      # artifact name below tells them apart. Ensure your ReportConfigurationOptions
      # sets GenerateMergeableData = true.
      - run: dotnet test --filter "Shard=${{ matrix.shard }}"
      - if: ${{ !cancelled() }}       # a shard whose tests failed uploads too: its report matters most
        uses: actions/upload-artifact@v7
        with:
          name: report-shard-${{ matrix.shard }}
          path: '**/Reports/TestRunReport.json'

  merge:
    needs: test
    if: ${{ !cancelled() }}         # merge when shards failed too, not only when every one passed
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-dotnet@v6
      - run: dotnet tool install --global Kronikol.Tool
      - uses: actions/download-artifact@v8
        with:
          path: ./artifacts          # all report-shard-* artifacts land here
      - run: kronikol merge ./artifacts -o TestRunReport.html -t "Combined Test Run"
      - uses: actions/upload-artifact@v7
        with:
          name: combined-report
          path: |
            TestRunReport.html
            # the merged data file - keep it, it is the baseline
            TestRunReport.json
            TestRunReport.schema.json
            # since 3.6.0 the digest, the instruction files and the schema are
            # written beside the merged report, exactly as a run writes them
            Failures.md
            Failures.jsonl
            CLAUDE.md
            AGENTS.md
            # since 3.32.0: kronikol query with no tool installed
            query.cs
            # since 4.6.0, when the merge has history or a diagnostic to show
            TestRunReport.labs.html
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

Since 4.6.0 `Render` follows its options as a run does: history and diagnostics are drawn in the merged
report only where `ShowScenarioHistory`, `ShowHistorySection` and `ShowReportDiagnosticsSection` ask, and
the labs page is written beside it whenever there is history for it (its `history` argument, with
`EmbedHistoryInReport` on) or a diagnostic, unless `GenerateLabsReport = false`. From 5.0.0
`ShowHistorySection` and `ShowReportDiagnosticsSection` are on by default, and `options` left `null` (as
`Render` and `MergeFilesToHtml` take it) means the defaults, so a merged report has the History tab when it is
given history and the Diagnostics tab when the shards recorded a diagnostic. The report's Diagnostics tab (its
Report diagnostics section before 5.0.0) lists the shards' diagnostics (`MergeableReport.Diagnostics`), which it
dropped before 4.6.0. Since 4.14.10 its component diagram takes `DependencyColors` from the options when
`ComponentDiagramOptions` names none, as a run's does; it drew the default palette before.

---

## Limitations

- A merge has no ledger of its own. Without `--history` the merge says nothing about earlier runs, and
  with it the verdicts (on the labs page, in `Failures.md` and in the pointer) are computed from the
  ledger as it stands when the merge runs. Merge before you record: the run has then not been recorded and
  reads against the runs before it, as its own report did. On GitHub Actions and Azure DevOps, in the run's own
  environment and with no `HistoryRunId` of yours, the merged run has the id the run recorded itself under, so a
  merge reads the same after `kronikol history record`. Off CI, on a provider Kronikol does not detect, or with a
  `HistoryRunId` of your own, it has not, so a run recorded first counts as an earlier run. A pull request's merge
  outside that environment, with no `GITHUB_BASE_REF`, reads its own stream. Since 5.27.14 a merge keeps each method as the run wrote it, so a label such as `Delete` no
  longer reads as a changed call against the `Delete` the run recorded. Since 5.19.0 the merged
  run is fingerprinted under the shards' `HistoryShapeTemplates` (below), where it was fingerprinted under
  none against runs recorded under them, and bridged to the patterns the window's runs were recorded under,
  as `kronikol query history` bridges a run; and the read keeps the window and the run before it, where a
  merged run already recorded sent the analysis back to read the whole ledger again.

- The merge produces a combined **`TestRunReport.html`** — the same rich, interactive report a single combined run would generate — and, since 3.1.0, the merged **`TestRunReport.json`** beside it (`--no-json` to opt out). The only constraint is on the *input*: each runner's enriched intermediate data must be in the JSON format (`TestRunReportDataFormat = DataFormat.Json`, the default). `GenerateMergeableData` is ignored for the XML and YAML data formats, since those aren't read back by `kronikol merge`.

> Step rendering in the combined HTML is full-fidelity: inline parameter highlighting, tabular/tree/inline parameters, doc-strings, comments, bypass reasons, substeps and attachments are all carried through the merge. Since 4.26.4 so are the attachment files: each shard's are copied into `attachments/` beside the merged report and linked there (a name two shards use is numbered, and a file with the same bytes is copied once). Before, the merged report kept each shard's own relative links, which named files that were not beside it. From 4.27.2 a shard's file that is not there keeps the path of where it should be in the shard's folder, where before it kept its relative name, which could name another shard's file of the same name beside the merged report; and the merged report says every file it could not carry in one `AttachmentFailure` entry, first in its diagnostics, so its data file, its labs page and `kronikol query`'s `!` line carry it.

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

The run's templating rules (`shapeTemplates`, 5.19.0) are kept the same way: when every shard records the
same [`HistoryShapeTemplates`](Report-Configuration), the merged file carries them, so `kronikol query
interactions --group-by route` and `merge --history` read the merged calls as the shards' runs did. When they
differ, a shard without rules among them, the merged file carries none, and the run's `diagnostics` gains an
entry naming which reports record which rules (`reports 1 and 3 record 1 rule (8f0c2a1d); report 2
records none`), as `kronikol history record` blanks the fingerprints of a run whose shards were fingerprinted
under different rules. Give every shard the same rules.

`kronikol query` reads both, and prints `! mergeable-format report` when the file it was given is in the
superset format — which marks the *format*, not a merge: every shard of a sharded build is one.
Aggregations cross runner boundaries: `kronikol query values merged.json --path '$.status'` and
`kronikol query interactions merged.json --group-by service,status` cover every runner's scenarios in
one table — the cross-runner comparison a merged file exists to enable.

From 4.3.0 the merge also keeps each call's `error`, `attributionSource` and `expiredFrom`, and each
shard's `background` block (the calls of no scenario, the expired ones among them, and the
`afterScenarioEnd` groups computed from them), which every merged report had lost: the reader read none of
them, so the merged file wrote nulls for the three and had no background calls at all. From 4.7.3 the
merged HTML report draws that block as the run's own report does, in a Background calls section it
lacked. Two more merge fixes in 4.7.3: a scenario whose duration was unknown (written as 0) reads back
as unknown, where it read as a measured zero and had a `0ms` badge in the merged report; and when two
shards' runtime ids collide, the merge renames a call's `expiredFrom` with its `testId`, so an expired
call follows its own shard's scenario.

From 4.8.0 each shard's first-call warm-up marks (`warmUp`, `warmUpSeconds`) are carried into the merged file and
never recomputed: every shard is a process that paid its own warm-up, and judging one shard's first call against
another's later ones would mark what neither process saw. Shards written before 4.8.0 carry no marks, and the merged
file has none for them.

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
