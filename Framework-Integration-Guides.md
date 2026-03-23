# Framework Integration Guides

Each framework has a complete, step-by-step integration guide. The sections below summarise the key concepts for each; follow the links for the full walkthrough.

## xUnit

**Full guide:** [docs/integration-xunit.md](https://github.com/lemonlion/TestTrackingDiagrams/blob/main/docs/integration-xunit.md)

The simplest integration path. Uses xUnit v3 collection fixtures to manage the test lifecycle.

**Key components:**
- `DiagrammedTestRun` — Base class for collection fixture; tracks `StartRunTime`/`EndRunTime` and holds a `ConcurrentQueue<ITestContext>`
- `DiagrammedComponentTest` — Base class for test classes; automatically enqueues `TestContext.Current` on dispose
- `XUnitReportGenerator.CreateStandardReportsWithDiagrams()` — Generates all three report files
- `[HappyPath]` and `[Endpoint("/path")]` attributes for test metadata

---

## NUnit

**Full guide:** [docs/integration-nunit4.md](https://github.com/lemonlion/TestTrackingDiagrams/blob/main/docs/integration-nunit4.md)

Uses NUnit 4's `[SetUpFixture]` for test lifecycle management.

**Key components:**
- `DiagrammedTestRun` — Base class for `[SetUpFixture]` (must be **outside any namespace** for global fixture)
- `DiagrammedComponentTest` — Base class for test fixtures; captures `TestContext.CurrentContext` in `[TearDown]`
- `NUnitReportGenerator.CreateStandardReportsWithDiagrams()` — Generates all three report files
- `[HappyPath]` and `[Endpoint("/path")]` attributes (NUnit `PropertyAttribute` based)

> **Important:** Use `[FixtureLifeCycle(LifeCycle.InstancePerTestCase)]` to ensure each test gets a fresh instance.

---

## BDDfy + xUnit v3

**Full guide:** [docs/integration-bddfy-xunit3.md](https://github.com/lemonlion/TestTrackingDiagrams/blob/main/docs/integration-bddfy-xunit3.md)

BDD with BDDfy's fluent API (`this.Given(...).When(...).Then(...).BDDfy()`). Diagrams are injected into both the BDDfy native HTML report and the TestTrackingDiagrams reports.

**Key components:**
- `BDDfyDiagramsConfigurator.Configure()` — Must be called before tests run; registers BDDfy processors
- `BDDfyScenarioCollector` — Thread-safe collector for scenario metadata
- `BDDfyReportGenerator.CreateStandardReportsWithDiagrams()` — Generates reports with BDD step details
- Tags: `"happy-path"`, `"endpoint:/path"` passed via `.WithTags()`

> **Note:** For xUnit v3, set `<OutputType>Exe</OutputType>` in the test project's csproj.

---

## LightBDD + xUnit v2

**Full guide:** [docs/integration-lightbdd-xunit2.md](https://github.com/lemonlion/TestTrackingDiagrams/blob/main/docs/integration-lightbdd-xunit2.md)

BDD with LightBDD's C# scenario runner (`Runner.RunScenarioAsync(given => ..., when => ..., then => ...)`). Uses xUnit v2.

**Key components:**
- `ReportWritersConfiguration.CreateStandardReportsWithDiagrams()` — Fluent extension for LightBDD's report writer pipeline
- `LightBddTestTrackingMessageHandlerOptions` — Auto-fetches test info from `ScenarioExecutionContext`
- `LightBddDiagramsFetcher` — Wraps diagrams with LightBDD's `DiagramAsCode` type

> **Note:** Requires `[assembly: ClassCollectionBehavior(AllowTestParallelization = false)]`.

---

## ReqNRoll + xUnit v2

**Full guide:** [docs/integration-reqnroll-xunit2.md](https://github.com/lemonlion/TestTrackingDiagrams/blob/main/docs/integration-reqnroll-xunit2.md)

Gherkin-based BDD with `.feature` files and `[Binding]` step definitions.

**Key components:**
- `ReqNRollTrackingHooks` — Auto-registered via `reqnroll.json` binding assembly; captures scenario IDs, steps, and results
- `ReqNRollReportGenerator.CreateStandardReportsWithDiagrams()` — Generates reports with Gherkin step details
- `ReqNRollReportEnhancer` — Additionally enhances ReqNRoll's native HTML report with sequence diagram attachments (when the `html` formatter is enabled in `reqnroll.json`). The standard custom reports are still generated as before
- Tags: `@happy-path`, `@endpoint:/path` in feature files

> **Critical:** Add to `reqnroll.json`:
> ```json
> {
>   "bindingAssemblies": [
>     { "assembly": "TestTrackingDiagrams.ReqNRoll.xUnit2" }
>   ],
>   "formatters": {
>     "html": { "outputFilePath": "reqnroll_report.html" }
>   }
> }
> ```

---

## ReqNRoll + xUnit v3

**Full guide:** [docs/integration-reqnroll-xunit3.md](https://github.com/lemonlion/TestTrackingDiagrams/blob/main/docs/integration-reqnroll-xunit3.md)

Identical to the xUnit v2 variant, but targets the xUnit v3 out-of-process runner.

**Key differences from xUnit v2:**
- References `TestTrackingDiagrams.ReqNRoll.xUnit3` instead of `xUnit2`
- Requires `<OutputType>Exe</OutputType>` in the test project's csproj
- `reqnroll.json` references `TestTrackingDiagrams.ReqNRoll.xUnit3`

> **ReqNRoll HTML report:** Both ReqNRoll packages additionally enhance ReqNRoll's native HTML report with sequence diagrams when the `html` formatter is enabled in `reqnroll.json`. This is in addition to the standard custom reports that are always generated in the Reports directory. See the [ReqNRoll xUnit2 integration guide](https://github.com/lemonlion/TestTrackingDiagrams/blob/main/docs/integration-reqnroll-xunit2.md) for details.
