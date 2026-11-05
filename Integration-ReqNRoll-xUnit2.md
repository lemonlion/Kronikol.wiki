> **Example project:** A complete working example is available at [`examples/Example.Api/tests/Example.Api.Tests.Component.ReqNRoll.xUnit2/`](https://github.com/lemonlion/Kronikol/tree/main/examples/Example.Api/tests/Example.Api.Tests.Component.ReqNRoll.xUnit2/).

---

## Overview

This guide walks you through integrating **Kronikol** with [ReqNRoll](https://reqnroll.net/) (the successor to SpecFlow) using **xUnit v2** as the test runner. After completing this guide, your ReqNRoll BDD tests will automatically generate:

- **PlantUML sequence diagrams** from HTTP traffic between your service and its dependencies
- **HTML reports** with embedded diagrams and Gherkin steps (Given/When/Then/And/But)
- **YAML specification files** with Gherkin steps included

> **xUnit v2 vs v3:** This guide is for projects using xUnit v2. If you are using xUnit v3, see the [[Integration ReqNRoll xUnit3]] guide instead. The main differences are the NuGet packages and the absence of `<OutputType>Exe</OutputType>` in this v2 guide.

---

## Prerequisites

- .NET 10.0 SDK or later
- An ASP.NET Core API project to test (your "Service Under Test")
- Basic familiarity with ReqNRoll / SpecFlow and Gherkin syntax

---

## Step 1: Create the Test Project

Create a new xUnit test project:

```bash
dotnet new xunit -n MyApi.Tests.Component.ReqNRoll
```

Your `.csproj` `<PropertyGroup>` should look like this (note: **no** `<OutputType>Exe</OutputType>` — that is only for xUnit v3):

```xml
<PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <IsPackable>false</IsPackable>
    <IsTestProject>true</IsTestProject>
</PropertyGroup>
```

---

## Step 2: Install NuGet Packages

Add the following packages to your test project:

```bash
dotnet add package Kronikol.ReqNRoll.xUnit2
dotnet add package Reqnroll --version 3.3.4
dotnet add package Reqnroll.xUnit --version 3.3.4
dotnet add package xunit --version 2.9.3
dotnet add package xunit.runner.visualstudio --version 2.8.2
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Microsoft.NET.Test.Sdk
```

Your `<ItemGroup>` should look like this:

```xml
<ItemGroup>
    <PackageReference Include="Kronikol.ReqNRoll.xUnit2" Version="5.0.0" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.7" />
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="18.3.0" />
    <PackageReference Include="Reqnroll" Version="3.3.4" />
    <PackageReference Include="Reqnroll.xUnit" Version="3.3.4" />
    <PackageReference Include="xunit" Version="2.9.3" />
    <PackageReference Include="xunit.runner.visualstudio" Version="2.8.2">
        <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
        <PrivateAssets>all</PrivateAssets>
    </PackageReference>
</ItemGroup>
```

> **Note:** `Reqnroll.xUnit` is the xUnit v2 runner. Do **not** use `Reqnroll.xunit.v3` — that is for xUnit v3.

> **Reqnroll versions:** Kronikol's Reqnroll adapters ask for `Reqnroll` 3.0.1 or later, through `Kronikol.ReqNRoll.Core`, so a suite can pin whichever Reqnroll 3.x from 3.0.1 it runs on. The core suite's Reqnroll facts run on the newest 3.x, and in CI on 3.0.1 as well.

---

## Step 3: Add the reqnroll.json Configuration File (Critical)

Create a `reqnroll.json` file in your test project root. **This step is mandatory** — without it, the library's hooks will not be discovered and all tests will fail with `InvalidOperationException: No ReqNRoll scenario is currently executing`.

```json
{
  "$schema": "https://schemas.reqnroll.net/reqnroll-config-latest.json",
  "bindingAssemblies": [
    {
      "assembly": "Kronikol.ReqNRoll.xUnit2"
    }
  ],
  "formatters": {
    "html": { "outputFilePath": "reqnroll_report.html" }
  }
}
```

**Why is this needed?** ReqNRoll only auto-discovers `[Binding]` classes in the test project's own assembly. The library's hooks (`ReqNRollTrackingHooks`, `ReqNRollTestRunHooks`) live in the `Kronikol.ReqNRoll.xUnit2` assembly, so you must explicitly register it.

The `formatters.html` section enables ReqNRoll's native HTML report. When enabled, the library additionally enhances the report with sequence diagram images attached to each scenario — on top of the standard custom reports that are always generated in the Reports directory. See [ReqNRoll Report Enhancement](#reqnroll-report-enhancement) below.

---

## Step 4: Create the Test Setup Hooks

Create a `Hooks/TestSetupHooks.cs` file. This class:

1. Creates a `WebApplicationFactory` for your API and registers diagram tracking
2. Provides each scenario with a tracking-enabled `HttpClient`
3. Generates the reports after all tests complete

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Reqnroll;
using Reqnroll.BoDi;
using Kronikol;
using Kronikol.ReqNRoll.xUnit2;

namespace MyApi.Tests.Component.ReqNRoll.Hooks;

[Binding]
public class TestSetupHooks
{
    private const string ServiceUnderTestName = "My API";

    private static WebApplicationFactory<Program>? _factory;

    [BeforeTestRun]
    public static void BeforeTestRun()
    {
        _factory = new WebApplicationFactory<Program>().WithWebHostBuilder(builder =>
        {
            builder.ConfigureTestServices(services =>
            {
                // Register diagram tracking for all outgoing HTTP calls
                services.TrackDependenciesForDiagrams(new ReqNRollTestTrackingMessageHandlerOptions
                {
                    CallerName = ServiceUnderTestName,
                    // Map ports to friendly service names for diagram labels
                    PortsToServiceNames =
                    {
                        { 80, ServiceUnderTestName },
                        { 5001, "Downstream Service A" },
                        { 5002, "Downstream Service B" }
                    }
                });
            });
        });
    }

    [BeforeScenario]
    public void BeforeScenario(IObjectContainer objectContainer)
    {
        // Create a tracking-enabled HttpClient and register it for injection
        var client = _factory!.CreateTestTrackingClient(
            new ReqNRollTestTrackingMessageHandlerOptions
            {
                FixedNameForReceivingService = ServiceUnderTestName
            });
        objectContainer.RegisterInstanceAs(client);
    }

    [AfterScenario]
    public void AfterScenario(IObjectContainer objectContainer)
    {
        var client = objectContainer.Resolve<HttpClient>();
        client.Dispose();
    }

    [AfterTestRun]
    public static void AfterTestRun()
    {
        // Generate the HTML and YAML reports with diagrams
        ReqNRollReportGenerator.CreateStandardReportsWithDiagrams(
            new ReportConfigurationOptions
            {
                SpecificationsTitle = "My API Specifications"
            });

        _factory?.Dispose();
    }
}
```

### What each hook does:

| Hook | Purpose |
|------|---------|
| `[BeforeTestRun]` | Creates the `WebApplicationFactory` and registers HTTP tracking |
| `[BeforeScenario]` | Creates a fresh tracking `HttpClient` for each scenario and injects it via `IObjectContainer` |
| `[AfterScenario]` | Disposes the `HttpClient` |
| `[AfterTestRun]` | Generates all reports (HTML + YAML) with embedded sequence diagrams |

---

## Step 5: Write a Gherkin Feature File

Create a `.feature` file under a `Features/` directory, e.g. `Features/Cake.feature`:

```gherkin
@endpoint:/cake
Feature: Cake
    As a dessert provider
    I want to create cakes from ingredients
    So that customers can enjoy delicious cakes

@happy-path
Scenario: Calling Create Cake Endpoint Successfully
    Given a valid post request for the Cake endpoint
    When the request is sent to the cake post endpoint
    Then the response should be successful

Scenario: Calling Create Cake Endpoint Without Eggs
    Given a valid post request for the Cake endpoint
    But the request body is missing eggs
    When the request is sent to the cake post endpoint
    Then the response http status should be bad request
```

### Tags that Kronikol uses:

| Tag | Purpose |
|-----|---------|
| `@endpoint:/cake` | Sets the endpoint label on the feature in the report |
| `@happy-path` | Marks the scenario as a "happy path" (highlighted in reports, filterable) |
| any other tag, such as `@smoke` | A tag: a chip in the report's Tags row, kept by `@smoke` in the search. On `Feature:` it is the feature's and counts for every scenario of it, on a `Rule:` it reaches that rule's scenarios, and on a scenario or its `Examples:` block it is the scenario's |
| `@category:smoke` | The tag `smoke`: the prefix is read and dropped (a category before 5.0.0) |

---

## Step 6: Write Step Definitions

Create a `StepDefinitions/CakeStepDefinitions.cs`. Note that the `HttpClient` is constructor-injected by ReqNRoll's DI container (registered by `TestSetupHooks.BeforeScenario`):

```csharp
using System.Net;
using System.Net.Http.Json;
using Reqnroll;

namespace MyApi.Tests.Component.ReqNRoll.StepDefinitions;

[Binding]
public class CakeStepDefinitions
{
    private readonly HttpClient _client;
    private HttpResponseMessage? _response;

    public CakeStepDefinitions(HttpClient client)
    {
        _client = client;
    }

    [Given("a valid post request for the Cake endpoint")]
    public async Task GivenAValidPostRequestForTheCakeEndpoint()
    {
        // Set up your request data
    }

    [Given("the request body is missing eggs")]
    public void GivenTheRequestBodyIsMissingEggs()
    {
        // Modify request to remove eggs
    }

    [When("the request is sent to the cake post endpoint")]
    public async Task WhenTheRequestIsSentToTheCakePostEndpoint()
    {
        _response = await _client.PostAsJsonAsync("cake", /* your request */);
    }

    [Then("the response should be successful")]
    public async Task ThenTheResponseShouldBeSuccessful()
    {
        _response!.StatusCode.Should().Be(HttpStatusCode.OK);
    }

    [Then("the response http status should be bad request")]
    public void ThenTheResponseHttpStatusShouldBeBadRequest()
    {
        _response!.StatusCode.Should().Be(HttpStatusCode.BadRequest);
    }
}
```

---

## Step 7: Run the Tests

```bash
dotnet test
```

After the tests complete, check the `bin/Debug/net10.0/Reports/` folder. You should find three files:

| File | Description |
|------|-------------|
| `Specifications.html` | HTML specifications with embedded PlantUML sequence diagrams |
| `TestRunReport.html` | HTML test run report with diagrams and execution summary |
| `Specifications.yml` | YAML specifications with Gherkin steps |

---

## Report Features (ReqNRoll-specific)

The ReqNRoll adapter produces richer reports than the XUnit/NUnit adapters because it has access to Gherkin metadata:

- **Gherkin steps** — Each scenario in the HTML report shows its Given/When/Then/And/But steps with keyword highlighting
- **Feature descriptions** — The feature description from the `.feature` file is shown under the feature heading (dedented to strip the feature-file indentation)
- **Scenario descriptions** — The free-text description under a `Scenario:` or `Scenario Outline:` line is shown inside the scenario (and on every row of a parameterized group), dedented, searchable, and included in the YAML spec as `Description:`
- **YAML with steps** — The YAML spec includes a `Steps:` array per scenario with the full Gherkin steps

---

## Sub-Steps (Composite Steps)

A Gherkin step can be drawn with sub-steps, as LightBDD draws a composite step. Install `Kronikol.StepTracking` beside this adapter, add `[assembly: TrackSteps]` to the test project, and put `[Step]` on the methods your step definitions call:

```csharp
[Given("a registered customer with a full basket")]
public async Task GivenARegisteredCustomerWithAFullBasket()
{
    await shop.A_customer_is_registered("Alice");   // [Step] methods on a class of your own
    await shop.AddItems(3);
}
```

Each `[Step]` method that runs in a step definition is drawn under its Gherkin step, with its parameters, duration and result, and with the assertions made in it when [[Assertion Tracking]] is installed. A `[Step]` method it calls is drawn a level further in. The setup in full, what the report shows, and the rules (`[Step]` rather than `[GivenStep]` for a sub-step, none in hooks, none that returns a value other than `Task` or `Task<T>`) are in [[Step Tracking › Sub-Steps in Reqnroll Steps|Step-Tracking#sub-steps-in-reqnroll-steps]]. One that runs in a hook with no Gherkin step open is a step of the scenario's own: see [[Step Tracking|Step-Tracking#step-methods-outside-a-framework-step]].

---

## Customisation Options

### ReportConfigurationOptions

Pass these when calling `ReqNRollReportGenerator.CreateStandardReportsWithDiagrams`:

| Property | Default | Description |
|----------|---------|-------------|
| `SpecificationsTitle` | `"Service Specifications"` | Title shown at the top of reports |
| `PlantUmlServerBaseUrl` | `"https://plantuml.com/plantuml"` | PlantUML server URL for diagram rendering |
| `HtmlSpecificationsFileName` | `"Specifications"` | Output filename for the specifications HTML |
| `HtmlTestRunReportFileName` | `"TestRunReport"` | Output filename for the test run HTML |
| `YamlSpecificationsFileName` | `"Specifications"` | Output filename for the YAML specs |
| `HtmlSpecificationsCustomStyleSheet` | `Stylesheets.VioletThemeStyleSheet` | Custom CSS to append to the specifications HTML |
| `ExcludedHeaders` | `[]` | HTTP headers to exclude from diagrams |
| `RequestResponsePostProcessor` | `null` | Post-processing function for request/response content in diagrams |
| `SeparateSetup` | `false` | When `true`, HTTP calls made during GIVEN steps are wrapped in a visual "Setup" partition in the diagram |
| `HighlightSetup` | `true` | When `true` (and `SeparateSetup` is enabled), the setup partition is rendered with a background colour |

### ReqNRollTestTrackingMessageHandlerOptions

Pass these when calling `TrackDependenciesForDiagrams` and `CreateTestTrackingClient`:

| Property | Description |
|----------|-------------|
| `CallerName` | Display name for the service making outgoing HTTP calls |
| `FixedNameForReceivingService` | Display name for the service receiving requests (your SUT) |
| `PortsToServiceNames` | Dictionary mapping port numbers to friendly service names. A call no map names appears as its host and port (`payments.example.com:443`), or `localhost:{port}` when it goes to this machine. |

> **Setup separation:** When `SeparateSetup = true`, the boundary is drawn when a scenario goes from GIVEN steps to WHEN/THEN steps, whichever calls they make. No manual `StartAction()` call is needed.

---

## <a name="reqnroll-report-enhancement"></a>ReqNRoll Report Enhancement

> **Note:** The CUCUMBER_MESSAGES-based report enhancement mechanism (`ReqNRollReportEnhancer`) described in earlier versions of this documentation has been removed from the codebase. The `ReqNRollReportEnhancer` class still exists in the API surface for backward compatibility, but the CUCUMBER_MESSAGES injection logic is no longer present.

The standard custom reports (HTML specifications, HTML test run report, YAML specs) are always generated in the Reports directory. When ReqNRoll's built-in HTML formatter is additionally enabled (via the `formatters.html` section in `reqnroll.json`), it will produce its own native report, but diagram injection into that native report is not currently functional.

### How to enable the native ReqNRoll report (without diagram enhancement)

Add the `formatters` section to your `reqnroll.json`:

```json
{
  "formatters": {
    "html": { "outputFilePath": "reqnroll_report.html" }
  }
}
```

After tests complete, the native ReqNRoll report will be at `bin/Debug/net10.0/reqnroll_report.html`, but it will not contain sequence diagram attachments. Use the Kronikol-generated reports in the `Reports/` directory for diagrams.

---

## Faking Downstream Dependencies (Correctly)

When your SUT calls downstream HTTP services, those calls must flow through `TestTrackingMessageHandler` to produce proper HTTP-style diagram arrows (with method, status code, headers, body). **Do not** mock service client interfaces and use `MessageTracker` to manually log HTTP interactions — this produces event-style arrows that are misleading.

Recommended approaches:
- **In-memory fake APIs** — `WebApplicationFactory` instances that serve canned responses (see [[Example Project]])
- **[JustEat HttpClient Interception](https://github.com/justeattakeaway/httpclient-interception)** — handler-level interception, chain with `TestTrackingMessageHandler`
- **[WireMock.Net](https://github.com/WireMock-Net/WireMock.Net)** — real HTTP server on a random port, map in `PortsToServiceNames`

See [[Tracking Dependencies › Faking Dependencies: Getting Proper HTTP Tracking|Tracking-Dependencies#faking-dependencies-getting-proper-http-tracking]] for detailed examples of each approach.

---

## Advanced Gherkin Features

### Tags

Every Gherkin tag other than Kronikol's own (`@happy-path`, `@endpoint:`) is a tag in the report: it gets a chip in the Tags row, and `@tag` search finds it.

```gherkin
@payments @critical
Feature: Payment Processing

  @refunds
  Rule: Refunds over the limit need an approval

    @slow
    Scenario: A refund over the limit waits for approval
```

- A `Feature:`'s tags are the feature's (Reqnroll's `FeatureInfo.Tags`) and count for every scenario of it, so the scenario above carries `payments`, `critical`, `refunds` and `slow`.
- A `Rule:`'s tags reach that rule's scenarios and no others.
- A scenario's own tags and its `Examples:` block's are the scenario's. The happy path is read from these only.
- Tags that differ only in the case of an ASCII letter are one tag. `@category:payments`, the way to write a category before 5.0.0, is the tag `payments`: the prefix is read and dropped, whatever its case.

Before 5.0.0 a feature's tags were read from its first scenario, which could give one rule's tags to the whole feature. See [[Tags and Attributes › Tags|Tags-and-Attributes#tags]].

### Rule Blocks

Gherkin `Rule` blocks are fully supported. The rule title is captured and included in the generated report data:

```gherkin
Feature: Cake Ordering

  Rule: Cakes must contain at least one ingredient

    Scenario: Order cake with ingredients
      Given a cake with flour and sugar
      When I place the order
      Then the order succeeds
```

### Scenario Outlines

Scenario Outlines with Examples tables are tracked automatically. Each example row produces a separate scenario in the report, with the example values captured:

```gherkin
Scenario Outline: Creating a <flavour> cake
  Given a request for a <flavour> cake with <layers> layers
  When the request is sent
  Then the response contains a <flavour> cake

  Examples:
    | flavour   | layers |
    | chocolate  | 3      |
    | vanilla    | 2      |
```

The `OutlineId` (the scenario title template) and `ExampleValues` dictionary (column→value) are captured and available in the report data.

Each row is named as Gherkin names its pickle (5.4.3): the title with every `<column>` filled from the row's values, one column at a time in the order they are written. The rows above are `Creating a chocolate cake` and `Creating a vanilla cake` wherever a row is listed on its own: a failure's heading in `Failures.md`, the timeline, `kronikol query`, the CTRF report and the test identity a tracked call carries. The outline's grouped heading keeps the title as written, as `OutlineId` does (5.9.1; until then the heading was title-cased, #102). A feature's title is shown as written in its `.feature` file too (5.9.1: `Feature: Month's specials via gRPC` read `Month S Specials Via G RPC`), and its scenarios keep the ids, places and links they had. A placeholder that names no column stays as written, and a title with no placeholder keeps its name. The name is the pickle's own, read from the Gherkin messages Reqnroll embeds in its generated code, and Gherkin's rule gives the same name where those messages are missing, as in a trimmed or AOT-published test project. A row's `stableId` still hashes the title as written with the row's values, so it is the id the row had when it was named by its title, as it was through 5.4.2, and so are its place in the report and its link.

### Step Tables

Data tables attached to steps are captured as `TableText` and included in the report:

```gherkin
Scenario: Create cake with specific ingredients
  Given the following ingredients:
    | Ingredient | Amount |
    | Flour      | 200g   |
    | Sugar      | 100g   |
  When the cake is baked
  Then it should be delicious
```

### DocStrings

Multi-line DocStrings on steps are captured and available in the report data:

```gherkin
Scenario: Create cake from recipe
  Given the following recipe:
    """json
    {
      "name": "Chocolate Cake",
      "ingredients": ["flour", "cocoa", "sugar"]
    }
    """
  When the cake is baked
  Then it should match the recipe
```

The `DocStringMediaType` field exists on the `ScenarioStep` record but is **not currently populated automatically** by the ReqNRoll adapter. It will always be `null`.

---

## Troubleshooting

### "No ReqNRoll scenario is currently executing"
You are missing the `reqnroll.json` file, or it does not list `Kronikol.ReqNRoll.xUnit2` in `bindingAssemblies`. See [Step 3](#step-3-add-the-reqnrolljson-configuration-file-critical).

### Reports folder is empty
- Ensure `[AfterTestRun]` calls `ReqNRollReportGenerator.CreateStandardReportsWithDiagrams`
- If any test has failed, the specifications HTML and YAML files will be blank (by design — they only generate on fully passing runs). The `TestRunReport.html` will still be generated regardless.

### Steps appear twice in the report (duplicate `And` lines with identical durations)
Your `reqnroll.json` lists both `Kronikol.ReqNRoll.xUnit2` and `Kronikol.ReqNRoll.Core` in `bindingAssemblies`, so ReqNRoll discovers the tracking hooks twice (the base class and its framework subclass) and runs every hook on both instances. On Kronikol 3.0.64 or later this is harmless — the hooks detect the duplicate discovery and only the owning instance records anything, so each step is captured once. On earlier versions, upgrade, or remove the `Kronikol.ReqNRoll.Core` entry from `bindingAssemblies` — it has been redundant since 3.0.18, the framework assembly alone is sufficient.

### And/But keywords show as Given/When/Then
Ensure you are using `Kronikol.ReqNRoll.xUnit2` version 1.20.0 or later. Earlier versions used `StepDefinitionType` (which collapses keywords) instead of `StepDefinitionKeyword`.

### Migrating from xUnit v2 to xUnit v3
If you later want to migrate to xUnit v3, see the [[Integration ReqNRoll xUnit3]] guide. The key changes are:
1. Replace `Reqnroll.xUnit` with `Reqnroll.xunit.v3`
2. Replace `xunit` with `xunit.v3`
3. Add `<OutputType>Exe</OutputType>` to your csproj
4. Update `reqnroll.json` to reference `Kronikol.ReqNRoll.xUnit3`
5. Change your `using` statements from `Kronikol.ReqNRoll.xUnit2` to `Kronikol.ReqNRoll.xUnit3`
6. Clean `bin/` and `obj/` directories before building
