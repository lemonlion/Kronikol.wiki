> **Example project:** A complete working example is available at [`examples/Example.Api/tests/Example.Api.Tests.Component.LightBDD.xUnit2/`](https://github.com/lemonlion/Kronikol/tree/main/examples/Example.Api/tests/Example.Api.Tests.Component.LightBDD.xUnit2/).

---

## Overview

This guide walks you through integrating **Kronikol** with [LightBDD](https://github.com/LightBDD/LightBDD) using xUnit as the test runner. After completing this guide, your LightBDD tests will automatically generate:

- **PlantUML sequence diagrams** from HTTP traffic between your service and its dependencies
- **HTML reports** with embedded diagrams (integrated into LightBDD's report pipeline)
- **YAML specification files**

LightBDD is a BDD framework that lets you write scenarios as C# method calls (`given => ..., when => ..., then => ...`) using its `Runner.RunScenarioAsync` pattern, with support for composite steps, tabular data, and rich reporting.

---

## Prerequisites

- .NET 10.0 SDK or later
- An ASP.NET Core API project to test (your "Service Under Test")
- Basic familiarity with LightBDD

---

## Step 1: Create the Test Project

Create a new xUnit test project:

```bash
dotnet new xunit -n MyApi.Tests.Component.LightBDD
```

---

## Step 2: Install NuGet Packages

```bash
dotnet add package Kronikol.LightBDD.xUnit2
dotnet add package LightBDD.XUnit2
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Microsoft.NET.Test.Sdk
dotnet add package xunit
dotnet add package xunit.runner.visualstudio
```

Your `<ItemGroup>` should look like this:

```xml
<ItemGroup>
    <PackageReference Include="Kronikol.LightBDD.xUnit2" Version="5.0.0" />
    <PackageReference Include="LightBDD.XUnit2" Version="3.12.0" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.7" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="18.3.0" />
    <PackageReference Include="xunit" Version="2.9.3" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.8.2">
        <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
        <PrivateAssets>all</PrivateAssets>
    </PackageReference>
</ItemGroup>
```

> **LightBDD versions:** `Kronikol.LightBDD.xUnit2` asks for `LightBDD.XUnit2` 3.10.0 or later and `xunit` 2.4.2 or later, the least LightBDD.XUnit2 3.10.0 asks for. Its own suite runs on the newest of each, and in CI on those floors as well.
>
> From 5.27.10 a scenario with `[MemberData]` or `[ClassData]` counts as a test for each row its data gives. Before it, each counted one more, so a whole run looked partial and wrote no Specifications report.

---

## Step 3: Create the LightBDD Scope Configuration

LightBDD requires a "scope attribute" to configure the test run. Create `Infrastructure/ConfiguredLightBddScopeAttribute.cs`:

```csharp
using System.Reflection;
using LightBDD.Core.Configuration;
using LightBDD.Framework.Configuration;
using LightBDD.XUnit2;
using Kronikol;
using Kronikol.LightBDD.xUnit2;

[assembly: ConfiguredLightBddScope]
[assembly: ClassCollectionBehavior(AllowTestParallelization = false)]

namespace MyApi.Tests.Component.LightBDD.Infrastructure;

internal class ConfiguredLightBddScopeAttribute : LightBddScopeAttribute
{
    protected override void OnConfigure(LightBddConfiguration configuration)
    {
        var testAssembly = Assembly.GetAssembly(typeof(ConfiguredLightBddScopeAttribute))!;

        // Wire up Kronikol report generation into LightBDD's report pipeline
        // Note: The legacy configuration.ReportWritersConfiguration().CreateStandardReportsWithDiagrams()
        // overload still works but is deprecated.
        configuration.CreateStandardReportsWithDiagrams(
            new ReportConfigurationOptions
            {
                SpecificationsTitle = "My API Specifications"
            });

        // Optional: Register global setup/teardown for HTTP fakes
        configuration.ExecutionExtensionsConfiguration()
            .RegisterGlobalTearDown("dispose factory", BaseFixture.DisposeFactory)
            .RegisterGlobalSetUp("http fakes", StartHttpFakes, DisposeHttpFakes);
    }

    private void StartHttpFakes() { /* start your HTTP fakes here */ }
    private void DisposeHttpFakes() { /* dispose your HTTP fakes here */ }
}
```

**Key points:**
- `[assembly: ConfiguredLightBddScope]` at the top is required — it tells LightBDD to use this configuration.
- `[assembly: ClassCollectionBehavior(AllowTestParallelization = false)]` ensures tests run sequentially (required for accurate diagram tracking).
- `CreateStandardReportsWithDiagrams` hooks into LightBDD's native report pipeline, so reports are generated automatically when the test run ends.

---

## Step 4: Create the Base Fixture

Create `Infrastructure/BaseFixture.cs`. All your test classes will inherit from this:

```csharp
using LightBDD.XUnit2;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Kronikol.LightBDD.xUnit2;

namespace MyApi.Tests.Component.LightBDD.Infrastructure;

public abstract class BaseFixture : FeatureFixture, IDisposable
{
    private static readonly WebApplicationFactory<Program>? SFactory;
    protected HttpClient Client { get; }

    private const string ServiceUnderTestName = "My API";

    static BaseFixture()
    {
        SFactory = new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
        {
            builder.ConfigureTestServices(services =>
            {
                services.TrackDependenciesForDiagrams(new LightBddTestTrackingMessageHandlerOptions
                {
                    CallerName = ServiceUnderTestName,
                    PortsToServiceNames =
                    {
                        { 80, ServiceUnderTestName },
                        { 5001, "Downstream Service A" }
                    }
                });
            });
        });
    }

    protected BaseFixture()
    {
        Client = SFactory!.CreateTestTrackingClient(
            new LightBddTestTrackingMessageHandlerOptions
            {
                FixedNameForReceivingService = ServiceUnderTestName
            });
    }

    public void Dispose() => Client.Dispose();
    public static void DisposeFactory() => SFactory?.Dispose();
}
```

**Key points:**
- The static constructor creates the `WebApplicationFactory` once for all tests.
- Each test instance gets its own `HttpClient` via the instance constructor.
- The test inherits from `FeatureFixture` (LightBDD's base class for xUnit).
- `LightBddTestTrackingMessageHandlerOptions` automatically resolves the current test context using LightBDD's `ScenarioExecutionContext`.

---

## Step 5: Write a Scenario Feature Class

LightBDD uses partial classes — one file for the scenario definitions, one for the step implementations.

### `Scenarios/Cake_Feature.cs` (scenario definitions):

```csharp
using LightBDD.Framework.Scenarios;
using LightBDD.XUnit2;

namespace MyApi.Tests.Component.LightBDD.Scenarios;

[FeatureDescription("/cake")]
public partial class Cake_Feature
{
    [HappyPath]
    [Scenario]
    public async Task Calling_Create_Cake_Endpoint_Successfully()
    {
        await Runner.RunScenarioAsync(
            given => A_valid_post_request_for_the_Cake_endpoint(),
            when => The_request_is_sent_to_the_cake_post_endpoint(),
            then => The_response_should_be_successful());
    }

    [Scenario]
    public async Task Calling_Create_Cake_Endpoint_Without_Eggs()
    {
        await Runner.RunScenarioAsync(
            given => A_valid_post_request_for_the_Cake_endpoint(),
            but => The_request_body_is_missing_eggs(),
            when => The_request_is_sent_to_the_cake_post_endpoint(),
            then => The_response_http_status_should_be_bad_request());
    }
}
```

### `Scenarios/Cake_Feature.steps.cs` (step implementations):

```csharp
using System.Net;
using System.Net.Http.Json;
using MyApi.Tests.Component.LightBDD.Infrastructure;

namespace MyApi.Tests.Component.LightBDD.Scenarios;

public partial class Cake_Feature : BaseFixture
{
    private HttpResponseMessage? _response;

    private async Task A_valid_post_request_for_the_Cake_endpoint()
    {
        // Set up your request data using Client
    }

    private async Task The_request_body_is_missing_eggs()
    {
        // Modify request
    }

    private async Task The_request_is_sent_to_the_cake_post_endpoint()
    {
        _response = await Client.PostAsJsonAsync("cake", /* your request */);
    }

    private async Task The_response_should_be_successful()
    {
        _response!.StatusCode.Should().Be(HttpStatusCode.OK);
    }

    private async Task The_response_http_status_should_be_bad_request()
    {
        _response!.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }
}
```

**Key points:**
- `[FeatureDescription("/cake")]` sets the endpoint label in the report (equivalent to `@endpoint:/cake` in Gherkin).
- `[HappyPath]` marks a scenario as a happy path (from `Kronikol.LightBDD`, defined in the `Kronikol.LightBDD.Core` package).
- `[Label("smoke")]` and `[ScenarioCategory("smoke")]` on a scenario method give the scenario the tag `smoke`, and `[Label]` on the feature class gives it to the feature (5.0.0; see [[Tags and Attributes › Tags|Tags-and-Attributes#tags]]). `[HappyPath]` sets the happy-path flag and is not a tag.
- Steps are regular `async Task` methods — method names are converted to readable text by LightBDD (underscores become spaces).

---

## Step 6: Run the Tests

```bash
dotnet test
```

After the tests complete, check the `bin/Debug/net10.0/Reports/` folder:

| File | Description |
|------|-------------|
| `Specifications.html` | HTML specifications with embedded PlantUML sequence diagrams |
| `TestRunReport.html` | HTML test run report with diagrams and execution summary |
| `Specifications.yml` | YAML specifications |

---

## Using PlantUML Overrides

LightBDD's adapter provides a `TrackingDiagramOverride` class for customising diagrams within a test:

```csharp
using Kronikol.LightBDD.xUnit2;

// Insert a delimiter between multiple requests in the diagram
TrackingDiagramOverride.InsertTestDelimiter("Step 1");

// Insert raw PlantUML markup
TrackingDiagramOverride.InsertPlantUml("note over MyApi : Custom note");

// Override the start/end of diagram generation
TrackingDiagramOverride.StartOverride();
TrackingDiagramOverride.EndOverride();

// Explicitly mark the boundary between setup and action phases
TrackingDiagramOverride.StartAction();
```

> **Setup separation:** When `SeparateSetup = true` is set on `ReportConfigurationOptions`, the boundary is drawn when a scenario goes from GIVEN steps to WHEN/THEN steps, whichever calls they make. Calls made during GIVEN steps are wrapped in a visual "Setup" partition in the diagram — no manual `StartAction()` call is needed.

> **Tip:** `InsertTestDelimiter` is particularly useful when using [TabularAttributes](https://github.com/lemonlion/LightBdd.TabularAttributes), where a single scenario runs multiple iterations. Insert a delimiter between each iteration to clearly separate them in the diagram.

---

## Customisation Options

### ReportConfigurationOptions

Passed to `CreateStandardReportsWithDiagrams`:

| Property | Default | Description |
|----------|---------|-------------|
| `SpecificationsTitle` | `"Service Specifications"` | Title shown at the top of reports |
| `PlantUmlServerBaseUrl` | `"https://plantuml.com/plantuml"` | PlantUML server URL |
| `HtmlSpecificationsFileName` | `"Specifications"` | Output filename for specs HTML |
| `HtmlTestRunReportFileName` | `"TestRunReport"` | Output filename for test run HTML |
| `YamlSpecificationsFileName` | `"Specifications"` | Output filename for YAML specs |
| `HtmlSpecificationsCustomStyleSheet` | `Stylesheets.VioletThemeStyleSheet` | Custom CSS appended to specs HTML |
| `ExcludedHeaders` | `[]` | HTTP headers to exclude from diagrams |
| `SeparateSetup` | `false` | When `true`, calls made during GIVEN steps are wrapped in a visual "Setup" partition in the diagram |
| `HighlightSetup` | `true` | When `true` (and `SeparateSetup` is enabled), the setup partition is rendered with a background colour |

### LightBddTestTrackingMessageHandlerOptions

| Property | Description |
|----------|-------------|
| `CallerName` | Display name for the service making outgoing HTTP calls |
| `FixedNameForReceivingService` | Display name for the service receiving requests (your SUT) |
| `PortsToServiceNames` | Dictionary mapping port numbers to friendly service names. A call no map names appears as its host and port (`payments.example.com:443`), or `localhost:{port}` when it goes to this machine. |

---

## Faking Downstream Dependencies (Correctly)

When your SUT calls downstream HTTP services, those calls must flow through `TestTrackingMessageHandler` to produce proper HTTP-style diagram arrows (with method, status code, headers, body). **Do not** mock service client interfaces and use `MessageTracker` to manually log HTTP interactions — this produces event-style arrows that are misleading.

Recommended approaches:
- **In-memory fake APIs** — `WebApplicationFactory` instances that serve canned responses (see [[Example Project]])
- **[JustEat HttpClient Interception](https://github.com/justeattakeaway/httpclient-interception)** — handler-level interception, chain with `TestTrackingMessageHandler`
- **[WireMock.Net](https://github.com/WireMock-Net/WireMock.Net)** — real HTTP server on a random port, map in `PortsToServiceNames`

See [[Tracking Dependencies › Faking Dependencies: Getting Proper HTTP Tracking|Tracking-Dependencies#faking-dependencies-getting-proper-http-tracking]] for detailed examples of each approach.

---

## Attachments

A file a step attaches with LightBDD's `StepExecution.Current.AttachFile` is copied into the report's `attachments/` folder, listed in the run's `Run.json` and kept with the run under `runs/` (4.27.2). Before, the report linked LightBDD's own copy by its bare file name: the link worked only while LightBDD's folder was the report's own, the default, and was dead in every kept run. An image is drawn as an image though its LightBDD name has no extension.

## Troubleshooting

### Reports are not generated
- Ensure `[assembly: ConfiguredLightBddScope]` is present at the top of your scope attribute file.
- Ensure `CreateStandardReportsWithDiagrams` is called in `OnConfigure`.
- Check that `AllowTestParallelization = false` is set — parallel tests can cause diagram tracking issues.

### Empty specifications HTML / YAML
If any test has failed, the specifications files will be blank by design (they only generate on a fully passing test run). The `TestRunReport.html` will still be generated.

### `CreateStandardReportsWithDiagrams` requires a `testCountResolver` parameter
If the compiler is asking you for a `Func<Assembly, int> testCountResolver` parameter, you are importing the wrong namespace. The **core** namespace `Kronikol.LightBDD` exposes a lower-level overload that requires this parameter. The **framework-specific** namespace provides an overload that supplies it automatically:

| Wrong namespace | Correct namespace |
|---|---|
| `using Kronikol.LightBDD;` | `using Kronikol.LightBDD.xUnit2;` |

The framework-specific overload internally calls `assembly.CountNumberOfTestsInAssembly()` to count `[Scenario]` methods in your test assembly. This count is used to detect when all tests have completed so reports are written only once at the end of the run, rather than being overwritten after each individual test.
