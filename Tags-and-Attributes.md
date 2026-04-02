Tags control how scenarios are categorised and filtered in the generated reports.

## Happy Path

Mark a scenario as a "happy path" to support filtering in the HTML reports.

| Framework | How to mark |
|---|---|
| **xUnit** | `[HappyPath]` attribute on the test method |
| **NUnit** | `[HappyPath]` attribute on the test method |
| **MSTest** | `[HappyPath]` attribute on the test method |
| **BDDfy** | `.WithTags("happy-path")` |
| **LightBDD** | `[HappyPath]` attribute on the scenario method (from [LightBDD.Contrib.ReportingEnhancements](https://github.com/AdaskoTheBeAsT/LightBDD.Contrib.ReportingEnhancements)) |
| **ReqNRoll** | `@happy-path` tag on the Gherkin scenario |

In the HTML reports, use the **"Show only happy paths"** toggle to filter the view.

## Endpoint

Associate a feature/test class with an API endpoint. This appears as metadata in the reports.

| Framework | How to set |
|---|---|
| **xUnit** | `[Endpoint("/api/cake")]` attribute on the test class |
| **NUnit** | `[Endpoint("/api/cake")]` attribute on the test fixture class |
| **MSTest** | `[Endpoint("/api/cake")]` attribute on the test class |
| **BDDfy** | `.WithTags("endpoint:/api/cake")` |
| **ReqNRoll** | `@endpoint:/api/cake` tag on the Gherkin `Feature` |
