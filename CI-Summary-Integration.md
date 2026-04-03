## Overview

TestTrackingDiagrams can automatically surface test results and sequence diagrams in your **GitHub Actions job summary** or **Azure DevOps build summary**. This eliminates the need to download artifacts or open the full HTML report to see what happened — failed scenarios, error messages, stack traces, and the corresponding sequence diagrams appear directly in the CI build page.

The feature is **opt-in** via the `WriteCiSummary` property on `ReportConfigurationOptions`.

---

## Quick Start

Add `WriteCiSummary = true` to your report configuration:

```csharp
new ReportConfigurationOptions
{
    WriteCiSummary = true,
    // ... your existing configuration
}
```

That's it. The CI platform is auto-detected. On **GitHub Actions**, the summary is written to `$GITHUB_STEP_SUMMARY`. On **Azure DevOps**, it's uploaded via `##vso[task.uploadsummary]`.

---

## How It Works

### CI Platform Detection

`CiEnvironmentDetector.Detect()` checks environment variables to identify the CI platform:

| Environment Variable | Platform |
|---|---|
| `GITHUB_ACTIONS` | GitHub Actions |
| `TF_BUILD` | Azure DevOps |
| Neither | No CI detected (summary still written to `Reports/CiSummary.md` for local use) |

When both variables are set, GitHub Actions takes precedence.

### Summary Content

The summary is **failure-focused** to stay concise at scale (1000+ tests):

**When tests fail:**
- Summary table with pass/fail/skip counts and duration
- Up to `MaxCiSummaryDiagrams` (default 10) failed scenarios, each with:
  - Error message
  - Stack trace (collapsed)
  - Sequence diagram image (PlantUML server URL)
- No passing scenarios are shown

**When all tests pass:**
- Summary table with counts and duration
- Sequence diagrams for the first `MaxCiSummaryDiagrams` scenarios
- Truncation notice if more scenarios exist

Diagrams are rendered as standard Markdown images (`![diagram](url)`) using the PlantUML server URL that is already generated for the HTML reports.

---

## Output Files

| File | Condition | Description |
|---|---|---|
| `Reports/CiSummary.md` | Always (when `WriteCiSummary = true`) | Markdown summary — also written to the CI platform |
| `Reports/CiSummaryInteractive.html` | Only when `WriteCiSummaryInteractiveHtml = true` | Self-contained HTML with client-side PlantUML JS rendering |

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
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'

      - name: Test
        run: dotnet test

      - name: Upload reports
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-reports
          path: '**/Reports/'
```

No additional workflow configuration is needed — the summary is automatically written to `$GITHUB_STEP_SUMMARY` during test execution. The summary appears in the **Actions** tab under the job summary section.

### What Appears in the Summary

The summary renders inline with full Markdown support including:
- Tables for the pass/fail/skip counts
- Sequence diagram images (loaded from the PlantUML server)
- Collapsed stack traces via `<details>` tags
- Error messages for each failed scenario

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

  - task: PublishBuildArtifacts@1
    condition: always()
    inputs:
      pathToPublish: '**/Reports'
      artifactName: 'test-reports'
```

The summary is automatically uploaded via the `##vso[task.uploadsummary]` logging command. It appears in the **Extensions** tab of the build summary page.

---

## Interactive HTML Artifact

Set `WriteCiSummaryInteractiveHtml = true` to generate a self-contained HTML file that renders PlantUML diagrams **client-side** using the [PlantUML JS engine](https://plantuml.github.io/plantuml/js-plantuml/github-integration-poc.html) (a TeaVM-compiled version of PlantUML that runs in the browser).

```csharp
new ReportConfigurationOptions
{
    WriteCiSummary = true,
    WriteCiSummaryInteractiveHtml = true,
    // ... your existing configuration
}
```

This produces `Reports/CiSummaryInteractive.html` which:
- Loads `plantuml.js` and `viz-global.js` from the official PlantUML CDN (`plantuml.github.io/plantuml/js-plantuml/`)
- Embeds raw PlantUML source in `data-source` attributes
- Lazily renders diagrams via `IntersectionObserver` as they scroll within 200px of the viewport — diagrams outside the viewport are not rendered until needed
- Requires **no PlantUML server** — works offline once downloaded
- Can be uploaded as a build artifact and opened in any browser

The interactive HTML follows the same failure-focused logic as the Markdown summary.

---

## Configuration

| Property | Type | Default | Description |
|---|---|---|---|
| `WriteCiSummary` | `bool` | `false` | When `true`, generates a Markdown CI summary and writes it to the detected CI platform (GitHub Actions or Azure DevOps). The summary is also saved to `Reports/CiSummary.md`. |
| `MaxCiSummaryDiagrams` | `int` | `10` | Maximum number of sequence diagrams to include in the CI summary. When failing: caps the number of failed scenarios shown. When passing: caps the number of showcase diagrams. |
| `WriteCiSummaryInteractiveHtml` | `bool` | `false` | When `true` (and `WriteCiSummary` is `true`), generates `Reports/CiSummaryInteractive.html` — a self-contained HTML file with client-side PlantUML rendering via the PlantUML JS engine. |

---

## Example Output

### All Tests Passing (1,023 scenarios)

```markdown
# Test Run Summary

| Metric | Value |
|---|---|
| Status | ✅ Passed |
| Scenarios | 1,023 |
| Passed | 1,023 |
| Failed | 0 |
| Skipped | 0 |
| Duration | 4m 12s |

## Sequence Diagrams

### Order Processing — Create order happy path

![diagram](https://plantuml.com/plantuml/png/SoWkIImg...)

### Order Processing — Cancel order

![diagram](https://plantuml.com/plantuml/png/SoWkIImg...)

...

*1,013 more scenario(s) not shown — see full report*
```

### 3 Failures Out of 1,023

```markdown
# Test Run Summary

| Metric | Value |
|---|---|
| Status | ❌ Failed |
| Scenarios | 1,023 |
| Passed | 1,019 |
| Failed | 3 |
| Skipped | 1 |
| Duration | 4m 12s |

## ❌ Failed Scenarios (3)

### Order Processing — Duplicate order returns 409

**Error:** Expected 409 Conflict but received 500 Internal Server Error

<details><summary>Stack Trace</summary>

at OrderTests.Duplicate_order_returns_409() in OrderTests.cs:line 42

</details>

![diagram](https://plantuml.com/plantuml/png/SoWkIImg...)
```

---

## Limitations

- **Diagram images require network access** — The Markdown summary uses PlantUML server URLs. If the CI runner cannot reach the PlantUML server, images will appear as broken links. Use the interactive HTML artifact (`WriteCiSummaryInteractiveHtml = true`) for offline rendering.
- **GitHub step summary size limit** — GitHub Actions imposes a 1 MB limit per step summary. The failure-focused design keeps summaries small (typically 2–10 KB), but very large numbers of failures with long stack traces could approach the limit. Adjust `MaxCiSummaryDiagrams` to cap output.
- **Azure DevOps rendering** — Azure DevOps renders Markdown summaries with slightly different styling than GitHub. The content is the same but may look different.
- **No inline base64 images** — Both GitHub and Azure DevOps strip `data:` URIs from Markdown for security. Diagrams must use external URLs.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Summary not appearing in GitHub Actions | `GITHUB_STEP_SUMMARY` env var not set | Ensure you're running on a GitHub Actions runner (not a self-hosted runner that lacks this variable) |
| Summary not appearing in Azure DevOps | `##vso[task.uploadsummary]` not processed | Check the build log for the `##vso` command. Ensure the markdown file path is valid and accessible |
| Broken diagram images | PlantUML server unreachable from CI | Use `WriteCiSummaryInteractiveHtml = true` for offline rendering, or point `PlantUmlServerBaseUrl` to a reachable server |
| Summary too large | Too many failed scenarios with long stack traces | Reduce `MaxCiSummaryDiagrams` |
| Summary appears but no diagrams | No `DiagramAsCode` entries matched scenario IDs | Ensure HTTP tracking is configured correctly — see [[Tracking Dependencies]] |
