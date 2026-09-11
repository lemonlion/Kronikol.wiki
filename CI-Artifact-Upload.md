## Overview

Kronikol can automatically publish generated report files as CI build artifacts. This is an **opt-in** feature enabled via the `PublishCiArtifacts` property on `ReportConfigurationOptions`.

- **Azure DevOps** — Reports are uploaded via `##vso[artifact.upload]` logging commands during test execution. No additional pipeline steps are needed.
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

On **Azure DevOps**, that's all you need — artifacts are uploaded automatically. On **GitHub Actions**, add an `upload-artifact` step (see below).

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

The Azure DevOps agent intercepts these stdout lines and uploads each file into the named artifact. Files that don't exist are skipped.

### GitHub Actions

The library appends two outputs to the `$GITHUB_OUTPUT` file:

```
reports-path=/path/to/Reports
reports-retention-days=1
```

These are consumed by the `actions/upload-artifact@v5` step in your workflow.

---

## What Gets Uploaded

All files in the `Reports` directory with an `.html`, `.yml`, `.md`, `.json` or `.xml` extension:

| File | Condition |
|---|---|
| `TestRunReport.html` | Always generated |
| `TestRunReport.json` | Always generated (`GenerateTestRunReportData`; `.xml`/`.yml` when `TestRunReportDataFormat` says so) |
| `TestRunReport.schema.json` | Always generated (`GenerateTestRunReportSchema`) |
| `Specifications.html` | Always generated |
| `Specifications.yml` | Always generated |
| `CiSummary.md` | When `WriteCiSummary = true` |
| `ComponentDiagram.html` | When `GenerateComponentDiagram = true` |

Because the JSON is in the artifact, `kronikol query` can be pointed at a downloaded artifact folder
(`kronikol query failures ./TestReports`) without re-running anything — see [Querying Reports](Querying-Reports).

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
      - uses: actions/checkout@v5

      - name: Setup .NET
        uses: actions/setup-dotnet@v5
        with:
          dotnet-version: '10.0.x'

      - name: Test
        id: test
        run: dotnet test

      - name: Upload reports
        if: always()
        uses: actions/upload-artifact@v5
        with:
          name: test-reports
          path: ${{ steps.test.outputs.reports-path }}
          retention-days: ${{ steps.test.outputs.reports-retention-days }}
          if-no-files-found: ignore
```

> **Note:** The `id: test` is essential — it allows the `upload-artifact` step to read the outputs set by the library. The `if: always()` ensures artifacts are uploaded even when tests fail.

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
```

No `PublishBuildArtifacts` task is needed — the `##vso[artifact.upload]` commands handle everything. The artifacts appear in the build's **Artifacts** section.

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
| `PublishCiArtifacts` | `bool` | `false` | When `true`, publishes report files as CI artifacts after report generation. |
| `CiArtifactName` | `string` | `"TestReports"` | Name of the artifact in the CI system. Used as both `artifactname` and `containerfolder` in Azure DevOps. |
| `CiArtifactRetentionDays` | `int` | `1` | Retention period in days. Written as a `$GITHUB_OUTPUT` variable for GitHub Actions. Azure DevOps uses project-level retention settings (this value is not used). |

---

## Limitations

- **GitHub Actions requires a workflow step** — The library cannot upload artifacts programmatically on GitHub Actions. You must add an `upload-artifact` step to your workflow.
- **Azure DevOps retention** — The `CiArtifactRetentionDays` setting has no effect on Azure DevOps. Artifact retention is controlled by project-level pipeline settings.
- **File existence** — Only files that exist at the time of publishing are uploaded. If report generation fails for a specific file, it is silently skipped.

---

## See Also

- [[CI Summary Integration]] — inline test summaries in CI build pages
- [[Report Configuration]] — all configuration properties
- [[Generated Reports]] — report file descriptions
