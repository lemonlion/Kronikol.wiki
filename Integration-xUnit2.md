> **Example project:** A complete working example is available at [`examples/Example.Api/tests/Example.Api.Tests.Component.xUnit2/`](https://github.com/lemonlion/Kronikol/tree/main/examples/Example.Api/tests/Example.Api.Tests.Component.xUnit2/).

---

## Overview

This guide walks you through integrating **Kronikol** with **xUnit v2** (no BDD framework). After completing this guide, your xUnit v2 tests will automatically generate:

- **PlantUML sequence diagrams** from HTTP traffic between your service and its dependencies
- **HTML reports** with embedded diagrams
- **YAML specification files**

xUnit v2 does not have `TestContext.Current` (introduced in xUnit v3), so this integration uses `AsyncLocal<T>` and a `BeforeAfterTestAttribute` to track the current test identity. A custom `XunitTestFramework` is used to capture test results and generate reports after all tests complete.

---

## Prerequisites

- .NET 10.0 SDK or later
- An ASP.NET Core API project to test (your "Service Under Test")
- Basic familiarity with xUnit v2

---

## Step 1: Create the Test Project

Create a new xUnit v2 test project:

```bash
dotnet new xunit -n MyApi.Tests.Component
```

---

## Step 2: Install NuGet Packages

```bash
dotnet add package Kronikol.xUnit2
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Microsoft.NET.Test.Sdk
dotnet add package xunit
dotnet add package xunit.runner.visualstudio
```

Your `<ItemGroup>` should look like this:

```xml
<ItemGroup>
    <PackageReference Include="Kronikol.xUnit2" Version="5.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.7" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="18.3.0" />
    <PackageReference Include="xunit" Version="2.9.3" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.8.2">
        <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
        <PrivateAssets>all</PrivateAssets>
    </PackageReference>
</ItemGroup>
```

> **xUnit versions:** `Kronikol.xUnit2` asks for `xunit.extensibility.execution` 2.4.0 or later, so a suite can pin whichever xunit 2.x from 2.4.0 it runs on. Its own suite runs on the newest 2.x, and in CI on 2.4.0 as well.

---

## Step 3: Register the Custom Test Framework

xUnit v2's testhost calls `Environment.Exit` when tests finish, giving `ProcessExit` only ~2 seconds — not enough time for report generation. The library provides a custom `XunitTestFramework` that generates reports **before** the testhost exits.

### `GlobalUsings.cs`:

```csharp
global using Xunit;

[assembly: TestFramework(
    "Kronikol.xUnit2.ReportingTestFramework",
    "Kronikol.xUnit2")]
```

The framework also captures each test's result. It makes a test's scenario when xUnit starts the test and pairs the result with it by the test itself, not by name, so every row of a `[Theory]` and every `[Fact(DisplayName = ...)]` gets its own verdict, duration and calls, and a `DisplayName` fact is named after its display name. A test `[TestTracking]` applies to that is skipped, or that fails before its first line runs (in its constructor, `InitializeAsync`, a fixture or a constructor argument nothing provides), is reported too, with the error. From 4.11.1; before, results were matched by method name, which swapped a theory's rows and reported a failing `DisplayName` fact as passed (#123), and those early failures and skips were left out.

Since 4.14.11 a suite that sets xUnit's `methodDisplayOptions` (such as `replaceUnderscoreWithSpace`) gets scenarios named after the test method again; from 4.11.1 until then, such a suite's scenario names kept the namespace and class. A `DisplayName` is used whole, its own dots and parentheses included, and a theory row's arguments follow the name in brackets (`Returns 404 (not found) [id: 1]`). Since 5.16.5 a `DisplayName` is shown as written, its capitals kept (`Order API returns 404 for v1.2`, which read `Order api returns 404 for v1.2` before), and a name xUnit made from the method reads by the rule on [[Step Tracking › Method Name Humanization|Step-Tracking#method-name-humanization]], a word in capitals kept (`GetHTTPResponse` reads `Get HTTP response`). The scenarios keep the stable ids they had.

If your test assembly already names another test framework, keep it and see [[Already using another test framework|Integration-xUnit2#already-using-another-test-framework]].

---

## Step 4: Create the Test Run Collection Fixture

Even though the custom framework handles report generation, a collection fixture is still useful for:
- Starting/stopping HTTP fakes
- Configuring `ReportConfigurationOptions`

### `Infrastructure/TestRun.cs`:

```csharp
using Kronikol;
using Kronikol.xUnit2;

namespace MyApi.Tests.Component.Infrastructure;

public class TestRun : DiagrammedTestRun, IDisposable
{
    public TestRun()
    {
        // Configure report options for the ReportingTestFramework
        ReportLifecycle.Options = new ReportConfigurationOptions
        {
            SpecificationsTitle = "My API Specifications",
            SeparateSetup = true,
        };

        // Optional: start any HTTP fakes here
    }

    public void Dispose()
    {
        EndRunTime = DateTime.UtcNow;
        // Optional: dispose HTTP fakes here
    }
}
```

> **Note:** Reports are generated automatically by `ReportingTestFramework` after all tests complete — you do **not** need to call `XUnit2ReportGenerator.CreateStandardReportsWithDiagrams` in `Dispose()`. If you prefer manual control, see the [Alternative: Collection Fixture Approach](#alternative-collection-fixture-approach) section below.

---

## Step 5: Create the Test Collection Definition

Create a collection definition that ties all your diagrammed tests to the `TestRun` fixture:

### `DiagrammedTestCollection.cs`:

```csharp
using Kronikol.xUnit2;

namespace MyApi.Tests.Component;

[CollectionDefinition(DiagrammedComponentTest.DiagrammedTestCollectionName)]
public class DiagrammedTestCollection : ICollectionFixture<Infrastructure.TestRun> { }
```

---

## Step 6: Create the Base Fixture

Create `Infrastructure/BaseFixture.cs`. All your test classes will inherit from this:

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Kronikol.xUnit2;

namespace MyApi.Tests.Component.Infrastructure;

public abstract class BaseFixture : DiagrammedComponentTest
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
                services.TrackDependenciesForDiagrams(new XUnit2TestTrackingMessageHandlerOptions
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
            new XUnit2TestTrackingMessageHandlerOptions
            {
                FixedNameForReceivingService = ServiceUnderTestName
            });
    }

    protected override void Dispose(bool disposing)
    {
        if (disposing) Client?.Dispose();
        base.Dispose(disposing);
    }
}
```

**Key points:**
- `DiagrammedComponentTest` applies `[Collection("Diagrammed Test Collection")]` and `[TestTracking]` automatically.
- `[TestTracking]` is a `BeforeAfterTestAttribute` that sets the current test identity in `AsyncLocal` before each test, and collects scenario metadata.
- `XUnit2TestTrackingMessageHandlerOptions` reads the current test identity from the `AsyncLocal` context.

---

## Step 7: Write Test Scenarios

Tests are written as regular xUnit `[Fact]` or `[Theory]` methods. Use the `[Endpoint]` and `[HappyPath]` attributes to add metadata for the report. A `[Trait("Category", "smoke")]` on the method gives the scenario the tag `smoke`, and on the class or a base class gives it to the feature (5.0.0; see [[Tags and Attributes › Tags|Tags-and-Attributes#tags]]).

### `Scenarios/Cake_Feature.cs`:

```csharp
using Kronikol.xUnit2;

namespace MyApi.Tests.Component.Scenarios;

[Endpoint("/cake")]
public partial class Cake_Feature
{
    [Fact]
    [HappyPath]
    public async Task Calling_Create_Cake_Endpoint_Returns_Cake()
    {
        await Given_a_valid_post_request_for_the_Cake_endpoint();
        await When_the_request_is_sent_to_the_cake_post_endpoint();
        await Then_the_response_should_be_successful();
    }

    [Fact]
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

---

## Step 8: Run the Tests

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

You can customise diagrams within a test using `TrackingDiagramOverride`:

```csharp
using Kronikol.xUnit2;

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

> **Setup separation:** When `SeparateSetup = true` is set on `ReportConfigurationOptions`, calls made before `StartAction()`, or with [[Step Tracking]] before the first `[WhenStep]` after a `[GivenStep]`, are wrapped in a visual "Setup" partition in the diagram.

---

## Architecture Summary

```
┌─────────────────────────────────┐
│     DiagrammedTestCollection    │  ← Collection definition (one per assembly)
│   ICollectionFixture<TestRun>   │
└─────────────┬───────────────────┘
              │ creates once
              ▼
┌─────────────────────────────────┐
│           TestRun               │  ← Sets ReportLifecycle.Options, starts fakes
│     : DiagrammedTestRun         │
└─────────────────────────────────┘
              │ shared across
              ▼
┌─────────────────────────────────┐
│          BaseFixture            │  ← Creates tracked HttpClient
│   : DiagrammedComponentTest     │     [TestTracking] sets AsyncLocal identity
└─────────────┬───────────────────┘
              │ inherited by
              ▼
┌─────────────────────────────────┐
│  Cake_Feature : BaseFixture     │  ← Your test class with [Fact] methods
└─────────────────────────────────┘
              │ after all tests
              ▼
┌─────────────────────────────────┐
│    ReportingTestFramework       │  ← Custom xUnit framework (via assembly attr)
│  → ReportingTestFrameworkExecutor│     Pairs each result with its test's scenario
│  → writes the reports           │      HTML/YAML/PlantUML, when the test assembly finishes
└─────────────────────────────────┘
```

---

## How xUnit v2 Integration Differs from xUnit v3

| Aspect | xUnit v3 | xUnit v2 |
|--------|----------|----------|
| Test identity | `TestContext.Current` (built-in) | `AsyncLocal<T>` via `[TestTracking]` attribute |
| What the test's identity covers | The test class's constructor, `InitializeAsync`, the test method, `DisposeAsync` and `Dispose` | The test method only, from `[TestTracking]`'s `Before` to its `After` |
| Report generation trigger | `DiagrammedTestRun.Dispose()` | `ReportingTestFramework` (custom `XunitTestFramework`) |
| Result capture | `TestContext.Current.TestState.Result` | The framework's message sink, which pairs each result with its test's scenario by the test object |
| Trait attributes | `ITraitAttribute.GetTraits()` | `ITraitAttribute` + `ITraitDiscoverer` |
| TestContext collection | `ConcurrentQueue<ITestContext>` in `DiagrammedComponentTest.Dispose()`; for a class that implements `IAsyncLifetime`, which xUnit v3 disposes only through `DisposeAsync`, the base class captures such a test after it runs (since 4.13.3) | A scenario per tracked test, made when xUnit starts it; `[TestTracking]`'s `Before` ties the test's calls to it |
| Package reference | `xunit.v3` | `xunit` (v2) |

---

## Already using another test framework

An assembly has one `[assembly: TestFramework]`. If yours already names another framework, such as
Xunit.Extensions.AssemblyFixture's, Xunit.DependencyInjection's or Meziantou.Xunit.ParallelTestFramework's, keep it and
wrap the executor it creates with `WithKronikolReporting()` (4.12.0+). The run writes the reports `ReportingTestFramework`
writes, each test with its own result, with the options in `ReportLifecycle.Options`.

### A framework you can subclass

Xunit.Extensions.AssemblyFixture, in place of its own `[assembly: TestFramework(...)]` line:

```csharp
using System.Reflection;
using Kronikol.xUnit2;
using Xunit;
using Xunit.Abstractions;
using Xunit.Extensions.AssemblyFixture;

[assembly: TestFramework("MyTests.ReportingAssemblyFixtureFramework", "MyTests")]

namespace MyTests;

public sealed class ReportingAssemblyFixtureFramework(IMessageSink messageSink) : AssemblyFixtureFramework(messageSink)
{
    protected override ITestFrameworkExecutor CreateExecutor(AssemblyName assemblyName) =>
        base.CreateExecutor(assemblyName).WithKronikolReporting();
}
```

The attribute's second argument is the assembly that holds the class: your test project's assembly name.

### A sealed framework

Xunit.DependencyInjection's framework class is sealed, so a framework of your own holds it and wraps the executor it
hands out. Derive it from `LongLivedMarshalByRefObject`: xunit.analyzers fails the build with xUnit3000 for a test
framework, executor or message sink that does not.

```csharp
[assembly: TestFramework("MyTests.KronikolDependencyInjectionFramework", "MyTests")]

public sealed class KronikolDependencyInjectionFramework(IMessageSink messageSink) : LongLivedMarshalByRefObject, ITestFramework
{
    private readonly DependencyInjectionTestFramework _inner = new(messageSink);

    public ISourceInformationProvider SourceInformationProvider
    {
        set => _inner.SourceInformationProvider = value;
    }

    public ITestFrameworkDiscoverer GetDiscoverer(IAssemblyInfo assembly) => _inner.GetDiscoverer(assembly);

    public ITestFrameworkExecutor GetExecutor(AssemblyName assemblyName) =>
        _inner.GetExecutor(assemblyName).WithKronikolReporting();

    public void Dispose() => _inner.Dispose();
}
```

### A package that writes the attribute for you

Some packages generate their `[assembly: TestFramework]` when the project builds. Switch theirs off in the project file
and register your own framework as above:

| Package | Project property |
|---|---|
| Xunit.DependencyInjection | `<EnableXunitDependencyInjectionDefaultTestFrameworkAttribute>false</EnableXunitDependencyInjectionDefaultTestFrameworkAttribute>` |
| Meziantou.Xunit.ParallelTestFramework | `<IncludeMeziantouXunitParallelTestFramework>false</IncludeMeziantouXunitParallelTestFramework>` |

Xunit.DependencyInjection finds its startup class as `<assembly name>.Startup` unless
`<XunitStartupFullName>` names another.

### What the wrapper turns on

- **Synchronous message reporting**, for the run, on a copy of the runner's options. xUnit then tells Kronikol that a
  test has started on the test's own flow, before its constructor, which is how Kronikol hands the test its scenario and
  pairs each result with its own test. Over 2,000 trivial facts it cost nothing measurable: xUnit's own time was 0.841 s
  with it and 0.827 s without.
- **One ordered queue to the runner.** With synchronous reporting and collections in parallel, every test thread would
  call the runner's sink at once, which the runners are not written for. The wrapper passes each message on from one
  thread, in order, as xUnit's own message bus does.
- **Reports written as the run ends.** They are written when the test assembly finishes, before the runner hears that it
  has, since the runner lets the test host exit once it has. A framework's executor usually returns from `RunTests`
  before its tests have run, so nothing waits on that.

A framework whose assembly runner keeps xUnit's asynchronous message bus whatever the options say still gets its results,
paired by test method in the order the tests started, and the report's diagnostics say so: a theory's rows that ran in
parallel could show each other's results.

### ReqNRoll and LightBDD

Reqnroll.xUnit and LightBDD register a test framework of their own. Their suites use [[Kronikol.ReqNRoll.xUnit2|Integration-ReqNRoll-xUnit2]]
and [[Kronikol.LightBDD.xUnit2|Integration-LightBDD-xUnit2]], which write their reports from the library's own end-of-run hook
and need none of this.

---

## Alternative: Collection Fixture Approach

If you prefer not to use the custom test framework, you can generate reports in `TestRun.Dispose()` instead. Note that with this approach:
- No test's result reaches the report: xUnit v2 shows results only to the test framework. Every scenario is reported as Passed and marked as a default rather than a verdict, with a `ResultDefaulted` diagnostic that `Failures.md` quotes, and `Specifications.html` is written blank (from 4.11.1; before, each read as a plain pass)
- Tests that are skipped or fail before their first line runs are not in the report, and a theory's rows all take one name, their method's or its `DisplayName` (as written, 5.16.5; before, a `DisplayName` was not read on this path)
- Report generation may be truncated if the testhost exits too quickly

```csharp
public class TestRun : DiagrammedTestRun, IDisposable
{
    public void Dispose()
    {
        EndRunTime = DateTime.UtcNow;

        XUnit2ReportGenerator.CreateStandardReportsWithDiagrams(
            StartRunTime,
            EndRunTime,
            new ReportConfigurationOptions
            {
                SpecificationsTitle = "My API Specifications"
            });
    }
}
```

For this approach, do **not** add the `[assembly: TestFramework(...)]` attribute. A suite whose attribute names another framework gets each test's own result by wrapping that framework's executor instead: see [[Already using another test framework|Integration-xUnit2#already-using-another-test-framework]].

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

### XUnit2TestTrackingMessageHandlerOptions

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

## Troubleshooting

### Reports folder is empty
- Ensure you have `[assembly: TestFramework("Kronikol.xUnit2.ReportingTestFramework", "Kronikol.xUnit2")]` in your project. A suite whose `TestFramework` attribute already names another framework uses `WithKronikolReporting()` on that framework's executor instead: see [[Already using another test framework|Integration-xUnit2#already-using-another-test-framework]].
- `ReportLifecycle.Options` is optional: when it is not set, the reports go to `Reports` beside the test assembly.
- Look for `kronikol-error.log` beside the test assembly: a failure while writing the reports is written there, and never fails the run.
- Alternatively, if using the collection fixture approach, ensure `TestRun.Dispose()` calls `XUnit2ReportGenerator.CreateStandardReportsWithDiagrams`.

### Tests are not showing in the report
- Make sure each test class inherits from `DiagrammedComponentTest` (which applies `[TestTracking]`), or manually apply `[TestTracking]` to your test classes or assembly.
- Only tests `[TestTracking]` applies to are reported: on the method, on the class or a base class, on the collection definition or on the assembly, as xUnit applies it.

### AsyncLocal not flowing correctly
- `AsyncLocal` flows through `await` calls and through `WebApplicationFactory`'s `TestServer`. If you spawn new threads manually, the value may not propagate — use `async`/`await` instead.

### Calls made in a test class's constructor or `Dispose` are not in the diagram
xUnit v2 runs a test class's constructor and `IAsyncLifetime.InitializeAsync` before `[TestTracking]`'s `Before`, and `DisposeAsync` and `Dispose` after its `After`, so calls made there belong to no test, as calls from a fixture do. They go to a `TestIdentityScope` or `TestIdentityScope.GlobalFallback` when one names a test, and are otherwise not drawn (with `RequestResponseLogger.CaptureBackground` on, they are listed as background calls). To draw them in the test's diagram, make them from the test method. Before 4.13.1 each such call was logged under a new random id that no scenario owned: it vanished from the report, and a scope or fallback set for it had no effect.

### All test results show as "Passed"
- This happens when not using the `ReportingTestFramework`, or, in a suite whose `TestFramework` attribute names another framework, `WithKronikolReporting()` on that framework's executor (see [[Already using another test framework|Integration-xUnit2#already-using-another-test-framework]]): xUnit v2 shows a test's result only to the test framework. From 4.11.1 such results are marked as defaults rather than verdicts: the report's diagnostics and `Failures.md` say so, and `Specifications.html` is blank.

### Empty specifications HTML / YAML
If any test has failed, or any result is a default rather than a verdict (from 4.11.1), the specifications files will be blank by design. The `TestRunReport.html` will still be generated.

---

## Retrofitting into an Existing Project

The steps above assume a greenfield test project. If you're integrating Kronikol into an existing test suite that already has a shared `WebApplicationFactory`, custom fixtures, a `[Collection]` definition, and custom `DelegatingHandler`s, you don't need to restructure — you can add Kronikol incrementally.

### 1. Add `TestRun` to Your Existing Collection

You don't need to create a new `DiagrammedTestCollection`. Add `ICollectionFixture<TestRun>` to your **existing** collection definition:

```csharp
[CollectionDefinition("My Existing Collection")]
public class MyTestCollection
    : ICollectionFixture<MyExistingFixture>,
      ICollectionFixture<TestRun>   // ← add this
{ }
```

### 2. Use Assembly-Level `[TestTracking]` Instead of Inheriting `DiagrammedComponentTest`

If your tests already inherit from a base class and you can't change that inheritance chain, apply `[TestTracking]` at the assembly level instead:

```csharp
// GlobalUsings.cs
[assembly: TestTracking]
[assembly: TestFramework(
    "Kronikol.xUnit2.ReportingTestFramework",
    "Kronikol.xUnit2")]
```

This is functionally equivalent to inheriting from `DiagrammedComponentTest` — it sets the `AsyncLocal` test identity before each test and collects scenario metadata.

If the assembly already has an `[assembly: TestFramework]`, leave out the `TestFramework` attribute above (C# allows one, and a second fails the build with CS0579) and see [[Already using another test framework|Integration-xUnit2#already-using-another-test-framework]] instead.

### 3. Chain the Tracking Handler with Existing Handlers

If your existing setup uses `CreateDefaultClient` with custom `DelegatingHandler`s, add `TestTrackingMessageHandler` as the first handler:

```csharp
var trackingHandler = new TestTrackingMessageHandler(
    new XUnit2TestTrackingMessageHandlerOptions
    {
        FixedNameForReceivingService = "My API"
    });

Client = factory.CreateDefaultClient(trackingHandler, existingHandler1, existingHandler2);
```

### 4. Wire `MessageTracker` into Existing Fakes

Register `MessageTracker` via `TrackMessagesForDiagrams` in `ConfigureTestServices`, then resolve it from DI in your existing fake infrastructure. If your fakes are created before DI is built, read the tracker from the DI-resolved parent at send time rather than capturing it at construction time. See [[Event Annotations › Tips for Tracking In-Memory Message Brokers|Event-Annotations#tips-for-tracking-in-memory-message-brokers]] for details.

### 5. Adopt Incrementally

You don't need to wire everything at once. A practical adoption order:

1. **HTTP tracking** — Add `TrackDependenciesForDiagrams` + `CreateTestTrackingClient` to get sequence diagrams for HTTP traffic
2. **Cosmos DB** — Add `CosmosTrackingMessageHandler` to see database operations in diagrams
3. **Messaging** — Add `MessageTracker` to see Service Bus / event interactions
4. **Report polish** — Add `[Endpoint]`, `[HappyPath]`, `SeparateSetup`, CI summary, etc.
