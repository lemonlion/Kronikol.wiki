> **Example project:** A complete working example is available at [`examples/Example.Api/tests/Example.Api.Tests.Component.TUnit/`](https://github.com/lemonlion/Kronikol/tree/main/examples/Example.Api/tests/Example.Api.Tests.Component.TUnit/).

---

## Overview

This guide walks you through integrating **Kronikol** with **TUnit**. After completing this guide, your TUnit tests will automatically generate:

- **PlantUML sequence diagrams** from HTTP traffic between your service and its dependencies
- **HTML reports** with embedded diagrams
- **YAML specification files**

---

## Prerequisites

- .NET 10.0 SDK or later
- An ASP.NET Core API project to test (your "Service Under Test")
- Basic familiarity with TUnit

---

## Step 1: Create the Test Project

Create a new console project (TUnit requires `OutputType=Exe`):

```bash
dotnet new console -n MyApi.Tests.Component
```

---

## Step 2: Install NuGet Packages

```bash
dotnet add package Kronikol.TUnit
dotnet add package TUnit
dotnet add package Microsoft.AspNetCore.Mvc.Testing
```

Your `<ItemGroup>` should look like this:

```xml
<PropertyGroup>
    <OutputType>Exe</OutputType>
    <IsTestProject>true</IsTestProject>
</PropertyGroup>

<ItemGroup>
    <PackageReference Include="Kronikol.TUnit" Version="5.0.0" />
    <PackageReference Include="TUnit" Version="1.53.0" />
    <PackageReference Include="coverlet.collector" Version="8.0.1">
        <PrivateAssets>all</PrivateAssets>
        <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
</ItemGroup>
```

> **Note:** TUnit uses Microsoft.Testing.Platform (not `Microsoft.NET.Test.Sdk`). The TUnit meta package handles the test runner configuration automatically.

> **TUnit versions:** `Kronikol.TUnit` asks for `TUnit.Core` 1.40.0 or later: TUnit writes the adapter's hooks into it at its build, and written by an older release they do not load on the releases after it. The adapter's own suite runs on the newest 1.x, and in CI on 1.40.0 as well. On TUnit 1.53.0 and later, `[HeadIn]` needs `Kronikol.TUnit` 5.27.8 or later: before it, a test with the attribute failed before it ran (see Troubleshooting).

---

## Step 3: Create the Test Run Setup/Teardown

TUnit uses `[Before(Assembly)]` / `[After(Assembly)]` hooks for global setup and teardown.

Create `Infrastructure/TestRun.cs`:

```csharp
using Kronikol;
using Kronikol.TUnit;
using TUnit.Core;

namespace MyApi.Tests.Component.Infrastructure;

public class TestRun : DiagrammedTestRun
{
    [Before(Assembly)]
    public static void GlobalSetup(AssemblyHookContext context)
    {
        Setup();
        // Optional: start any HTTP fakes here
    }

    [After(Assembly)]
    public static void GlobalTeardown(AssemblyHookContext context)
    {
        EndRunTime = DateTime.UtcNow;

        // Generate reports when the test run ends
        TUnitReportGenerator.CreateStandardReportsWithDiagrams(
            TestContexts,
            StartRunTime,
            EndRunTime,
            new ReportConfigurationOptions
            {
                SpecificationsTitle = "My API Specifications"
            });

        // Optional: dispose HTTP fakes here
    }
}
```

**Key points:**
- `[Before(Assembly)]` and `[After(Assembly)]` run once at the start and end of the test assembly.
- The `AssemblyHookContext` parameter is required by TUnit for assembly-level hooks.
- Call `Setup()` in `[Before(Assembly)]` — this records the `StartRunTime`.

---

## Step 4: Create the Base Fixture

Create `Infrastructure/BaseFixture.cs`:

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.Extensions.DependencyInjection;
using Kronikol.TUnit;

namespace MyApi.Tests.Component.Infrastructure;

public abstract class BaseFixture : DiagrammedComponentTest, IDisposable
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
                services.TrackDependenciesForDiagrams(new TUnitTestTrackingMessageHandlerOptions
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
            new TUnitTestTrackingMessageHandlerOptions
            {
                FixedNameForReceivingService = ServiceUnderTestName
            });
    }

    public void Dispose() => Client.Dispose();
}
```

**Key points:**
- `DiagrammedComponentTest` provides an `[After(Test)]` hook that automatically enqueues the `TestContext` for report collection after each test.
- Only a failed scenario carries an error message and a stack trace: a test skipped with `Skip.Test` carries none (it carried its reason before 4.13.3). A test whose `[Before(Test)]` hook threw has no duration, where it had a negative one.
- A test skipped by attribute, and a test whose class's constructor threw, never reach `[After(Test)]`; since 4.14.4 the report has them too, from `AssemblyHookContext.AllTests` in the `[After(Assembly)]` hook where `TUnitReportGenerator` writes the report. Only tests of classes that derive from `DiagrammedComponentTest` and that the run gave a result are added, so a test a filter left out stays out. They are added only when the report is written with the run's whole `DiagrammedTestRun.TestContexts`, as Step 3 and the templates do: since 4.14.11 a report written for part of the run holds only the tests passed to it.
- `TUnitTestTrackingMessageHandlerOptions` uses TUnit's `TestContext.Current` to resolve the current test's identity.
- TUnit creates a new instance per test by default (no additional configuration needed).

---

## Step 5: Write Test Scenarios

Tests are written as regular TUnit `[Test]` methods. Use the `[Endpoint]` and `[HappyPath]` attributes to add metadata for the report.

### `Scenarios/Cake_Feature.cs`:

```csharp
using Kronikol.TUnit;

namespace MyApi.Tests.Component.Scenarios;

[Endpoint("/cake")]
public partial class Cake_Feature
{
    [Test]
    [HappyPath]
    public async Task Calling_Create_Cake_Endpoint_Returns_Cake()
    {
        await Given_a_valid_post_request_for_the_Cake_endpoint();
        await When_the_request_is_sent_to_the_cake_post_endpoint();
        await Then_the_response_should_be_successful();
    }

    [Test]
    public async Task Calling_Create_Cake_Endpoint_Without_Eggs_Returns_Bad_Request()
    {
        await Given_a_valid_post_request_for_the_Cake_endpoint();
        await But_the_request_body_is_missing_eggs();
        await When_the_request_is_sent_to_the_cake_post_endpoint();
        await Then_the_response_http_status_should_be_bad_request();
    }
}
```

### `Scenarios/Cake_Feature.steps.cs`:

```csharp
using System.Net;
using System.Net.Http.Json;
using MyApi.Tests.Component.Infrastructure;

namespace MyApi.Tests.Component.Scenarios;

public partial class Cake_Feature : BaseFixture
{
    private HttpResponseMessage? _response;

    private async Task Given_a_valid_post_request_for_the_Cake_endpoint()
    {
        // Build your request using Client
    }

    private async Task But_the_request_body_is_missing_eggs()
    {
        // Modify request
    }

    private async Task When_the_request_is_sent_to_the_cake_post_endpoint()
    {
        _response = await Client.PostAsJsonAsync("cake", /* request */);
    }

    private async Task Then_the_response_should_be_successful()
    {
        _response!.StatusCode.Should().Be(HttpStatusCode.OK);
    }

    private async Task Then_the_response_http_status_should_be_bad_request()
    {
        _response!.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }
}
```

**Key points:**
- `[Endpoint("/cake")]` — Sets the endpoint label for this feature group in the report. This attribute maps to TUnit's `PropertyAttribute`.
- `[HappyPath]` — Marks a scenario as a happy path (filterable in the HTML report). This maps to TUnit's `CategoryAttribute`. On the class it marks every test in it, and it is not a tag.
- `[Category("smoke")]` on the method gives the scenario the tag `smoke`, and on the class or the assembly gives it to the feature (5.0.0; see [[Tags and Attributes › Tags|Tags-and-Attributes#tags]]).
- Class and method names are converted from underscore-separated / PascalCase to human-readable format in reports. A method's name reads as a sentence, a word written in capitals kept (5.16.5; see [[Step Tracking › Method Name Humanization|Step-Tracking#method-name-humanization]]), and a `DisplayName` is shown as written; their stable ids are as they were.

---

## Step 6: Run the Tests

```bash
dotnet run
```

> **Note:** Since TUnit uses Microsoft.Testing.Platform, you run tests with `dotnet run` instead of `dotnet test`. On the .NET 10 SDK, `dotnet test` in its default (VSTest) mode refuses a Microsoft.Testing.Platform project, with or without `TestingPlatformDotnetTestSupport`; it runs one only in the SDK's Microsoft.Testing.Platform mode, which a `global.json` turns on with `"test": { "runner": "Microsoft.Testing.Platform" }`.

After the tests complete, check the `bin/Debug/net10.0/Reports/` folder:

| File | Description |
|------|-------------|
| `Specifications.html` | HTML specifications with embedded PlantUML sequence diagrams |
| `TestRunReport.html` | HTML test run report with diagrams and execution summary |
| `Specifications.yml` | YAML specifications |

---

## Architecture Summary

```
┌─────────────────────────────────┐
│           TestRun               │  ← [Before(Assembly)] / [After(Assembly)]
│     : DiagrammedTestRun         │     Generates reports in [After(Assembly)]
└─────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│          BaseFixture            │  ← Creates tracked HttpClient
│   : DiagrammedComponentTest     │     Enqueues TestContext via [After(Test)]
│   IDisposable                   │
└─────────────┬───────────────────┘
              │ inherited by
              ▼
┌─────────────────────────────────┐
│  Cake_Feature : BaseFixture     │  ← Your test class with [Test] methods
└─────────────────────────────────┘
```

---

## Using PlantUML Overrides

You can customise diagrams within a test using `TrackingDiagramOverride`:

```csharp
using Kronikol.TUnit;

// Insert a delimiter between multiple requests in the diagram
TrackingDiagramOverride.InsertTestDelimiter("Step 1");

// Insert raw PlantUML markup
TrackingDiagramOverride.InsertPlantUml("note over MyApi : Custom note");

// Override the start/end of diagram generation
TrackingDiagramOverride.StartOverride();
TrackingDiagramOverride.EndOverride();

// Explicitly mark the beginning of the setup phase (produces a visual separator in the diagram)
TrackingDiagramOverride.StartSetup();

// Explicitly mark the boundary between setup and action phases
TrackingDiagramOverride.StartAction();
```

> **Setup separation:** When `SeparateSetup = true` is set on `ReportConfigurationOptions`, calls made before `StartAction()`, or with [[Step Tracking]] before the first `[WhenStep]` after a `[GivenStep]`, are wrapped in a visual "Setup" partition in the diagram. Call `StartSetup()` to explicitly mark the beginning of the setup phase.

---

### `CurrentTestInfo`

The `Kronikol.TUnit` package provides a `CurrentTestInfo` static class whose `Fetcher` property returns a `Func<(string Name, string Id)>` delegate that resolves the current test's identity. This is used by all extension `CurrentTestInfoFetcher` options:

```csharp
using Kronikol.TUnit;

options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
```

---

## Customisation Options

### ReportConfigurationOptions

| Property | Default | Description |
|----------|---------|-------------|
| `SpecificationsTitle` | `"Service Specifications"` | Title shown at the top of reports |
| `PlantUmlServerBaseUrl` | `"https://plantuml.com/plantuml"` | PlantUML server URL |
| `HtmlSpecificationsFileName` | `"Specifications"` | Output filename for specs HTML |
| `HtmlTestRunReportFileName` | `"TestRunReport"` | Output filename for test run HTML |
| `YamlSpecificationsFileName` | `"Specifications"` | Output filename for YAML specs |
| `HtmlSpecificationsCustomStyleSheet` | `Stylesheets.VioletThemeStyleSheet` | Custom CSS appended to specs HTML |
| `ExcludedHeaders` | `[]` | HTTP headers to exclude from diagrams |
| `SeparateSetup` | `false` | When `true`, HTTP calls made before `StartAction()` are wrapped in a visual "Setup" partition in the diagram |
| `HighlightSetup` | `true` | When `true` (and `SeparateSetup` is enabled), the setup partition is rendered with a background colour |

### TUnitTestTrackingMessageHandlerOptions

| Property | Description |
|----------|-------------|
| `CallerName` | Display name for the service making outgoing HTTP calls |
| `FixedNameForReceivingService` | Display name for the service receiving requests |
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

## Differences from xUnit v3

If you're migrating from xUnit v3, the key changes are:

| Aspect | xUnit v3 | TUnit |
|--------|---------|------|
| **Package** | `Kronikol.xUnit3` | `Kronikol.TUnit` |
| **Test runner** | xUnit v3 (out-of-process) | TUnit (Microsoft.Testing.Platform) |
| **Test attribute** | `[Fact]` / `[Theory]` | `[Test]` |
| **Lifecycle** | Collection fixture (`ICollectionFixture<T>`) | `[Before(Assembly)]` / `[After(Assembly)]` hooks |
| **Constructor safety** | Guaranteed (fixture init blocks constructors) | **Not** guaranteed — must self-initialize |
| **Base class** | `DiagrammedComponentTest` (enqueues `TestContext` via `IDisposable.Dispose`, or after the test for a class that implements `IAsyncLifetime`) | `DiagrammedComponentTest` (enqueues `TestContext` via `[After(Test)]` hook) |
| **Options type** | `XUnitTestTrackingMessageHandlerOptions` | `TUnitTestTrackingMessageHandlerOptions` |
| **Report generator** | `XUnitReportGenerator` | `TUnitReportGenerator` |
| **Test SDK** | `Microsoft.NET.Test.Sdk` + `xunit.v3` | Not needed (TUnit handles this) |
| **Output type** | `<OutputType>Exe</OutputType>` | `<OutputType>Exe</OutputType>` (handled by TUnit metapackage) |
| **Execution** | `dotnet test` | `dotnet run` (`dotnet test` only in the .NET 10 SDK's Microsoft.Testing.Platform mode) |
| **Namespace** | `Kronikol.xUnit3` | `Kronikol.TUnit` |

---

## Troubleshooting

### `TypeLoadException`: `get_DeferEnumeration` in `HeadInAttribute`
TUnit 1.53.0 added a member to the interface `[HeadIn]` implemented, so with `Kronikol.TUnit` before 5.27.8 every test of a class that uses `[HeadIn]` fails with "Method 'get_DeferEnumeration' in type 'Kronikol.TabularAttributes.HeadInAttribute' ... does not have an implementation". Update `Kronikol.TUnit` to 5.27.8 or later; its `[HeadIn]` takes the interface through TUnit's own base class, which implements what TUnit adds.

### Reports folder is empty
- Ensure `[After(Assembly)]` calls `TUnitReportGenerator.CreateStandardReportsWithDiagrams`.
- Ensure your test classes inherit from `BaseFixture` (which inherits from `DiagrammedComponentTest`).
- Ensure `[Before(Assembly)]` calls `Setup()` to record `StartRunTime`.

### Tests are not showing in the report
- Make sure each test class inherits from `DiagrammedComponentTest` (directly or via `BaseFixture`). The base class provides an `[After(Test)]` hook that enqueues the `TestContext` for report collection.

### Empty specifications HTML / YAML
If any test has failed, the specifications files will be blank by design. The `TestRunReport.html` will still be generated.

### Most diagrams are missing / only a few scenarios appear in the report

This is usually caused by `TestContext.Current` being `null` when the tracking handler invokes the fetcher. However, this is **by design** — when the fetcher throws, the handler catches the exception and forwards the request without tracking. The handler instance is **not** broken; subsequent requests (during actual test execution) will resolve `TestContext.Current` normally and produce diagrams.

Common causes of genuinely missing diagrams:
- Test classes don't inherit from `DiagrammedComponentTest` (so `TestContext` is never enqueued)
- `CreateTestTrackingClient` isn't used (so the outer handler doesn't attach test identity headers)
- `TrackDependenciesForDiagrams` isn't called in `ConfigureTestServices` (so the inner handler doesn't log requests)

> **Note:** Do **not** replace `CurrentTestInfo.Fetcher` with a non-throwing variant. The exception is the correct signal — it tells the tracking infrastructure to skip unattributable traffic and allows `TestInfoResolver` to fall through to `TestIdentityScope.Current` / `GlobalFallback` when running on background threads that have an explicit scope set.

### `[Before(Assembly)]` does not block test constructors

Unlike xUnit's `ICollectionFixture<T>` (which guarantees the fixture is fully initialized before any test constructor runs), TUnit's `[Before(Assembly)]` runs before test **methods** but doesn't guarantee execution before test class **constructors**.

If your `[Before(Assembly)]` hook starts infrastructure (e.g. in-memory database servers, HTTP fakes) and your `BaseFixture` static constructor reads that infrastructure, you may hit `NullReferenceException` on some tests because the constructor ran before the hook finished.

**Fix:** Don't rely on `[Before(Assembly)]` for infrastructure that the static factory constructor needs. Instead, initialize it defensively inside the factory creation:

```csharp
static BaseFixture()
{
    // Initialize infrastructure HERE, not in [Before(Assembly)]
    if (_fakeServer is null)
    {
        _fakeServer = new FakeServer();
        _fakeServer.Start();
    }

    SFactory = new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
    {
        builder.ConfigureTestServices(services =>
        {
            services.ConfigureWithFakeServer(_fakeServer);
        });
    });
}
```

Or use a `Lazy<WebApplicationFactory<T>>` pattern that defers creation until first test access.
