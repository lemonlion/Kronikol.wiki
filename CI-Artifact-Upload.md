## Overview

Kronikol can automatically publish generated report files as CI build artifacts. This is an **opt-in** feature enabled via the `PublishCiArtifacts` property on `ReportConfigurationOptions`.

- **Azure DevOps** — Kronikol writes an `##vso[artifact.upload]` logging command per report file to stdout at the end of the run. From `kronikol merge`, `kronikol ingest` or a directly run MTP host they reach the agent and need no pipeline step. Under `dotnet test` the test host swallows them, so publish the folder with a pipeline step (see [Azure DevOps](#azure-devops)).
- **GitHub Actions** — The library writes `reports-path` and `reports-retention-days` to `$GITHUB_OUTPUT`. You add a single `upload-artifact` step to your workflow to consume these outputs.

---

## Quick Start

Add `PublishCiArtifacts = true` to your report configuration:

```csharp
new ReportConfigurationOptions
{
    PublishCiArtifacts = true,
    // ... your existing configuration
}
```

On **Azure DevOps**, that is all you need when the reports come from `kronikol merge`, `kronikol ingest` or a directly run MTP host; under `dotnet test`, publish the folder with a pipeline step instead (see [Azure DevOps](#azure-devops)). On **GitHub Actions**, add an `upload-artifact` step (see below).

---

## How It Works

### CI Platform Detection

The same `CiEnvironmentDetector.Detect()` used by CI Summary Integration detects the platform:

| Environment Variable | Platform |
|---|---|
| `GITHUB_ACTIONS` | GitHub Actions |
| `TF_BUILD` | Azure DevOps |
| Neither | No CI detected (no artifacts published) |

### Azure DevOps

For each report file in the `Reports` directory, the library writes:

```
##vso[artifact.upload containerfolder=TestReports;artifactname=TestReports]C:\path\to\Reports\TestRunReport.html
```

The Azure DevOps agent acts on these lines when they reach the step's stdout, and uploads each file into the named artifact. Files that don't exist are skipped. Under `dotnet test` they never reach it: the test host swallows what a library writes at the end of a run, at every verbosity.

### GitHub Actions

The library appends two outputs to the `$GITHUB_OUTPUT` file:

```
reports-path=/path/to/Reports
reports-retention-days=1
```

These are consumed by the `actions/upload-artifact@v7` step in your workflow.

---

## What Gets Uploaded

All files in the `Reports` directory with an `.html`, `.yml`, `.md`, `.json`, `.jsonl`, `.xml` or (4.30.0) `.krkl`
extension, and `query.cs` (3.32.0). The directory is enumerated **top level only**, so a subfolder is never uploaded — which is
what makes `Reports/baseline/` a safe place to put last-green. There are two exceptions. The report's own
attachment copies in `Reports/attachments/`, the files it links, are uploaded with it, on Azure DevOps each under
`TestReports/attachments/` (4.28.1; before it the artifact held none of them, and every screenshot in it was a dead
link). An attachment the report does not hold (its `AttachmentFailure` entry) is not uploaded. The other (3.27.0) is
`Reports/runs/`, the [runs kept before this one](Generated-Reports#earlier-runs-runjson-and-runs): on
CI that is empty unless a retry extension or a second workflow step ran again under the same run id
(or `KeepRuns` was set), which is exactly the failing attempt worth keeping. On Azure DevOps each kept
file is uploaded under the folder it has on disk (`TestReports/runs/gh_7_1/…`), so the downloaded
artifact opens with `--run` as the directory does; on GitHub Actions the step is handed the directory
and uploads them with it:

| File | Condition |
|---|---|
| `TestRunReport.html` | Always generated |
| `TestRunReport.labs.html` | When the run read history or recorded a diagnostic, unless `GenerateLabsReport = false` (4.6.0): the cross-run history and report diagnostics views a default `TestRunReport.html` leaves out |
| `TestRunReport.json` | Always generated (`GenerateTestRunReportData`; `.xml`/`.yml` when `TestRunReportDataFormat` says so) |
| `TestRunReport.krkl` | In place of `TestRunReport.json` when `CompressTestRunReport = true` (4.32.0; the default from 5.0.0): the same report, compressed. An upload step that names `TestRunReport.json` finds nothing from 5.0.0: name the `.krkl`, or the folder. `kronikol query` reads it from the downloaded artifact as it reads the JSON |
| `TestRunReport.schema.json` | With `GenerateTestRunReportSchema = true`, the default in 4.x; from 5.0.0 only when asked |
| `Specifications.html` | Always generated |
| `Specifications.yml` | Always generated |
| `Failures.md`, `Failures.jsonl` | Always generated (`GenerateFailuresDigest`) — written on a green run too, so that the file's *absence* means the run did not finish rather than that nothing broke |
| `CLAUDE.md`, `AGENTS.md` | Always generated — identical instruction files telling an agent how to read the rest |
| `query.cs` | When `WriteQueryScript = true`, the default, and the data file is JSON (3.32.0) — `kronikol query` with no tool installed: `dotnet run --file query.cs -- failures .` |
| `CiSummary.md` | When `WriteCiSummary = true` |
| `Specifications.md` | When `GenerateSpecificationsMarkdown = true` |
| `ctrf-report.json` | When `GenerateCtrfReport = true` — the run in [Common Test Report Format](https://ctrf.io), which is the point of uploading it: a downstream action reads it straight out of the artifact |
| `service.json` | When `GenerateServiceCard = true`, the default, and the data file is JSON (5.22.0): the [service card](Service-Card), which a service catalogue or an indexer reads out of the artifact without the report; `Run.json` carries its `behaviourHash` |
| `ComponentDiagram.html` | When `GenerateComponentDiagram = true` |
| `Run.json` | Always generated (3.27.0) — what this run is and which files it wrote; its absence means the run did not finish |
| `History.run.json` | Always generated (`GenerateHistoryFragment`): the run's line of [cross-run history](Cross-Run-History). It rides along here too, but on GitHub Actions the [`kronikol-history` action](https://github.com/lemonlion/Kronikol/tree/main/templates/github-actions/kronikol-history)'s `save` phase uploads it **as an artifact of its own**, kept seven days, for its `record` phase to fold. Its own artifact, because this one keeps one day by default and holds the whole report: a fold re-run the next day would find nothing, and a fold that read this artifact would download every report to reach a file of about 10 KB |

Because the JSON is in the artifact, `kronikol query` can be pointed at a downloaded artifact folder
(`kronikol query failures ./TestReports`) without re-running anything — see [Querying Reports](Querying-Reports).
On GitHub Actions the CI summary's [Debug this run](CI-Summary-Integration#summary-content) section prints that
route for the run: `gh run download <run> --repo <owner/repo> --dir kronikol-<run>`, then
`kronikol query failures kronikol-<run>`. The query finds the report anywhere in the download, and when the
download holds several, as a matrix's or a sharded run's does, it lists each with its size, suite and failure count.
The artifact's `query.cs` answers the same with no tool installed on a machine that has restored the
`Kronikol` version that wrote it, such as a developer's own; anywhere else it says where it looked for the
engine and prints the `dnx` line that fetches it.

### Keeping one artifact as a baseline

`CiArtifactRetentionDays` defaults to 1, which is right for a per-run artifact and wrong for a baseline:
`kronikol query diff --baseline` compares against the last *successful* run, which may be older than
yesterday. Give the artifact you intend to reuse its own longer retention on the upload step rather than
raising `CiArtifactRetentionDays` for everything — on a sharded build that would multiply storage by the
shard count for no benefit, since only the combined artifact is ever downloaded again.
[Merging Parallel Reports](Merging-Parallel-Reports#keeping-the-combined-run-as-a-baseline) has the
GitHub Actions and Azure DevOps recipes.

---

## GitHub Actions

### Example Workflow

```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Setup .NET
        uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '10.0.x'

      - name: Test
        id: test
        run: dotnet test

      - name: Upload reports
        if: ${{ !cancelled() && steps.test.outputs.reports-path != '' }}
        uses: actions/upload-artifact@v7
        with:
          name: test-reports
          path: ${{ steps.test.outputs.reports-path }}
          retention-days: ${{ steps.test.outputs.reports-retention-days }}
          if-no-files-found: ignore
```

> **Note:** The `id: test` is what lets the upload step read the outputs the library writes. `if: ${{ !cancelled() }}`
> uploads the reports when tests fail, which is when they matter most, and skips the upload when the run was
> cancelled. GitHub advises it over `always()`, which runs on a cancelled run too and can hold a workflow until it
> times out. The upload also waits for `reports-path`: a test step that stops before Kronikol writes its report, on
> a build error for example, leaves the output empty, and `upload-artifact` fails on an empty `path` whatever
> `if-no-files-found` says.

**One reports directory per step.** The step's `reports-path` output holds one directory. A `dotnet test` over a
solution runs each Kronikol test project in its own process, each writes its own `reports-path` line, and the
output keeps the last one written, so the upload carries only the project that finished last. Run each project
in a step of its own, each with its own upload and artifact name, or combine the runs with
`kronikol merge <inputs…> --publish-artifacts`, which writes the same two outputs for the merged report.

### Combining with CI Summary

You can enable both CI summary and artifact upload together:

```csharp
new ReportConfigurationOptions
{
    WriteCiSummary = true,
    PublishCiArtifacts = true,
    // ... your existing configuration
}
```

The CI summary appears inline in the job summary, while the full reports are available as downloadable artifacts.

### Link the report on the pull request

An artifact is found from the workflow run's page, a few clicks away from the pull request that caused it. The
[`kronikol-pr-report-link`](https://github.com/lemonlion/Kronikol/tree/main/templates/github-actions/kronikol-pr-report-link)
action keeps one comment on the pull request instead: a line for each lane, linking its newest report, with
when it was uploaded and when it expires. Every run rewrites the comment, so the newest report is always one
click from the PR.

It runs in a job of its own after the job that uploads. The action's README has the job to copy and says why
each part is there:

- **its own job**, so the test job keeps a read-only token, and `needs` waits for the upload;
- **`actions: read` and `pull-requests: write`**, to list the run's artifacts and to write the comment;
- **pull requests from the repository only**, because a fork's token cannot write comments;
- **one concurrency group, with `queue: max`, for every job that links into the comment, in every workflow**, so
  the jobs take turns and none is cancelled while it waits.

Copy the folder into `.github/actions/`, or reference it from the tag of a Kronikol release that carries it (the
first is 3.33.0). A lane that is re-run links its newest upload: re-running all jobs replaces
the earlier attempt's artifact, and re-running failed jobs keeps both, so the upload made last is linked either
way. The links download a zip, need a GitHub sign-in, and expire with the artifact: `CiArtifactRetentionDays`
defaults to one day.

---

## Azure DevOps

### Example Pipeline

```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: UseDotNet@2
    inputs:
      version: '10.0.x'

  - script: dotnet test
    displayName: 'Run tests'

  # Under dotnet test the ##vso[artifact.upload] commands never reach the agent, so the pipeline publishes the
  # reports folder. No publishing task takes a wildcard: name the folder.
  - task: PublishPipelineArtifact@1
    condition: succeededOrFailed()
    inputs:
      targetPath: 'tests/Acceptance/bin/Debug/net10.0/Reports'
      artifact: 'TestReports'
```

Under `dotnet test` the test host swallows the run's stdout, `##vso[artifact.upload]` commands included, so the `PublishPipelineArtifact@1` step publishes the folder; leave `PublishCiArtifacts` off with it. From `kronikol merge`, `kronikol ingest` or a directly run MTP host, which own their stdout, the commands arrive and no publishing task is needed. Either way the artifact appears in the build's **Artifacts** section. The CI summary's Azure DevOps step is under [CI Summary Integration](CI-Summary-Integration#azure-devops).

### Custom Artifact Name

```csharp
new ReportConfigurationOptions
{
    PublishCiArtifacts = true,
    CiArtifactName = "MyServiceReports",
    // ... your existing configuration
}
```

---

## Configuration

| Property | Type | Default | Description |
|---|---|---|---|
| `PublishCiArtifacts` | `bool` | `false` | When `true`, hands the report files to the CI's artifact store after report generation: an `##vso[artifact.upload]` command per file on Azure DevOps, which `dotnet test` swallows, and the `reports-path` and `reports-retention-days` outputs for the job's upload step on GitHub Actions. |
| `CiArtifactName` | `string` | `"TestReports"` | Name of the artifact in the CI system. Used as both `artifactname` and `containerfolder` in Azure DevOps. |
| `CiArtifactRetentionDays` | `int` | `1` | Retention period in days. Written as a `$GITHUB_OUTPUT` variable for GitHub Actions. Azure DevOps uses project-level retention settings (this value is not used). |

---

## Limitations

- **GitHub Actions requires a workflow step** — The library cannot upload artifacts programmatically on GitHub Actions. You must add an `upload-artifact` step to your workflow.
- **Azure DevOps under `dotnet test`** — The upload commands are written to stdout at the end of the run, which the test host swallows, so no artifact arrives. Publish the folder with `PublishPipelineArtifact@1` (see [Azure DevOps](#azure-devops)).
- **Azure DevOps retention** — The `CiArtifactRetentionDays` setting has no effect on Azure DevOps. Artifact retention is controlled by project-level pipeline settings.
- **File existence** — Only files that exist at the time of publishing are uploaded. If report generation fails for a specific file, it is silently skipped.

---

## See Also

- [[CI Summary Integration]] — inline test summaries in CI build pages
- [[Report Configuration]] — all configuration properties
- [[Generated Reports]] — report file descriptions
