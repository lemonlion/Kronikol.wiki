# What's New in 2.0

Version 2.0 is a ground-up transformation of TestTrackingDiagrams. What started as a simple "generate PlantUML sequence diagrams from HTTP traffic" tool is now a **complete test reporting platform** — with an interactive HTML report, advanced filtering, multi-framework BDD support, database extension tracking, and a whole new component diagram system.

Here's what's new, starting with the features we think you'll find most useful.

---

## 1. Interactive HTML Report with Filtering Toolbar

**The single biggest change in 2.0.** The generated HTML report is no longer a static dump of diagrams — it's now a fully interactive single-page application with a powerful filtering toolbar.

![Interactive report demo showing filtering by status, dependency, duration percentiles, happy paths, and category toggles](images/whats-new-feature01-report.gif)

### What you can do:

- **Filter by status** — Click `Passed`, `Failed`, `Skipped`, or `Bypassed` to instantly show only scenarios with that status
- **Filter by dependency** — Click service names (e.g. `Orders API`, `Stock Service`, `Stripe Gateway`) to show only scenarios that interact with those services. Toggle `AND`/`OR` to require all selected dependencies or any of them
- **Filter by duration** — One-click P50/P90/P95/P99 percentile buttons to find your slowest tests, or enter a custom threshold
- **Filter by category** — Tag your tests with `@category:Payments`, `@category:Smoke`, etc. and filter by those categories in the report
- **Happy Paths Only** — Instantly isolate the "golden path" scenarios for stakeholder reviews
- **Full-text search** — Search across scenario names, step text, tag names, endpoint paths — everything
- **Export** — Export the currently filtered view as a standalone HTML file or CSV

> **Use case:** After a CI run with 200 tests, 3 failures and multiple slow tests, you can click `Failed` to jump straight to the failures, then click `P95` to find performance regressions — all without leaving the report page.

---

## 2. Advanced Boolean Search Engine

The search bar isn't just text matching. It supports a full boolean query language with operators, tag/status prefixes, and parentheses for complex expressions.

![Search demo showing text search, @tag:Smoke, $status:failed, boolean AND/OR operators, and search help](images/whats-new-feature02-search.gif)

### Examples:

| Query | What it finds |
|---|---|
| `order` | Any scenario containing "order" in its name, steps, or tags |
| `@tag:Smoke` | Only scenarios tagged with `Smoke` |
| `$status:failed` | Only failed scenarios |
| `order && !!delete` | Scenarios mentioning "order" but NOT "delete" |
| `order \|\| payment` | Scenarios mentioning "order" OR "payment" |
| `!!cancelled` | Scenarios NOT mentioning "cancelled" |
| `(order \|\| payment) && $status:failed` | Failed scenarios about orders or payments |

Adjacent words are automatically ANDed — typing `order payment` is the same as `order && payment`. The explicit `&&` operator is useful when combining with `||`, `!!`, tags, or status filters.

> **Use case:** Your team owns the payments domain. In a shared test report with 500+ scenarios, type `@category:Payments && $status:failed` to see only your team's failures. Or search `Stripe` to see every scenario that talks to Stripe.

See [[Search Syntax]] for the full reference.

---

## 3. Parameterized Test Grouping

If you use `[Theory]`/`[InlineData]`/`[MemberData]`/`[ClassData]` (xUnit), `[TestCase]` (NUnit), `[Arguments]` (TUnit), `Scenario Outline` (ReqNRoll/Gherkin), or similar parameterized patterns, the report automatically groups test cases into interactive tables — instead of dumping 50 nearly-identical scenarios as separate entries.

![Parameterized test table showing grouped rows with per-row status, clicking to expand diagrams, and failed row highlighting](images/whats-new-feature03-params.gif)

### Features:

- **Automatic column extraction** — Parameters are detected from display names (or from xUnit v3's structured API) and shown as table columns
- **Status & duration per row** — Each parameter combination shows its pass/fail status and execution time
- **Click any row** to expand its sequence diagram below the table
- **Failed rows highlighted** in red with expandable error details
- **Deep-linkable** — Navigate to `#scenario-test-name-3` to open the group and highlight row 3

> **Use case:** You have a `[Theory]` with 20 currency/amount combinations for order validation. Instead of scrolling through 20 identical-looking scenarios, you see one table with all parameter combinations. Row 17 is red — click it to see the diagram for the failing `EUR/APAC` combination.

---

## 4. Sequence Diagrams with Interactive Controls

The diagrams themselves have been completely overhauled with interactive controls that let you tune detail level on the fly.

![Sequence diagram demo showing Details toggle (Expanded/Collapsed/Truncated), Headers toggle (Shown/Hidden), double-click zoom, and right-click context menu](images/whats-new-feature05-diagrams.gif)

### Diagram controls:

- **Details: Expanded / Collapsed / Truncated** — Toggle between full request/response payloads, collapsed arrows, or truncated to N lines (configurable dropdown)
- **Headers: Shown / Hidden** — Show or hide HTTP headers from all notes
- **Double-click to zoom** — Double-click any diagram to toggle full-width zoom with a floating close button
- **Right-click context menu** — Copy PlantUML source, save as PNG/SVG (with or without transparency), copy note text, open in new tab
- **Step numbering** — Each arrow is numbered sequentially so you can reference "step 4" in discussions
- **Collapsible notes** — Long JSON payloads auto-truncate with expand/collapse buttons on hover

> **Use case:** In a pull request review, you share the report link. The reviewer zooms into the sequence diagram, sees that step 4 now calls a new `PUT /stock/reserve` endpoint, right-clicks to copy the PlantUML source, and pastes it into the PR comment for discussion.

---

## 5. Database & Cache Tracking Extensions

2.0 adds purpose-built extensions for tracking database and cache interactions alongside your HTTP calls — so your sequence diagrams show the **complete** picture.

![Sequence diagram showing Orders API calling Stock Service, Cosmos DB (Create Item), and EventGrid (OrderCreated) — with a red arrow highlighting the Cosmos DB participant](images/whats-new-database-tracking.png)

### CosmosDB Extension

```csharp
services.AddCosmosClientWithTestTracking(options);
```

Automatically classifies Cosmos SDK operations into `Create Item`, `Query`, `Upsert`, `Patch`, etc. with three verbosity levels. See [[Integration CosmosDB Extension]].

### EF Core Extension

```csharp
optionsBuilder.WithSqlTestTracking(options);
```

Intercepts SQL commands via `DbCommandInterceptor` and classifies them as `Select: /ordersdb/Users`, `Insert: /ordersdb/Orders`, etc. Works with SQL Server, PostgreSQL, MySQL, SQLite, and Oracle. See [[Integration EF Core Relational Extension]].

### Redis Extension

```csharp
IDatabase trackedDb = db.WithRedisTestTracking(options);
```

Wraps StackExchange.Redis `IDatabase` and classifies operations with **cache hit/miss detection**: `Get (Hit)`, `Get (Miss)`, `HashSet`, `Expire`, etc. See [[Integration Redis Extension]].

### Azure Blob Storage Extension

Tracks Blob Storage operations (`Upload`, `Download`, `Delete`, `List`) via a `DelegatingHandler` on the `BlobServiceClient`.

> **Use case:** Your API receives a request, queries Cosmos DB, checks Redis cache, updates SQL Server, and publishes to EventGrid. Before 2.0, your diagram showed the HTTP call in and the HTTP call to EventGrid — the database interactions were invisible. Now they all appear in the same diagram, in order, with full payloads.

---

## 6. Component Diagrams

Automatically generated from your test suite's tracked interactions. Shows which services talk to which, with what protocols, and how often.

![Component diagram showing service-to-service relationships extracted from test interactions](images/whats-new-component-diagram.png)

### Performance Analytics

Component diagrams include relationship-level performance statistics:
- **Call count & test count** per relationship
- **Latency percentiles** (P50, P95, P99) per relationship
- **Error rate** per service
- **Endpoint breakdown** — which specific endpoints on each service are called

### Diff Mode

Compare component diagrams across test runs to detect architectural changes:
- **New relationships** shown in green
- **Removed relationships** shown in red (dashed)
- **Performance regressions** when P95 latency increases by >20%
- **Performance improvements** when P95 latency decreases by >20%

> **Use case:** In your CI pipeline, compare today's component diagram against yesterday's. A new green arrow from `Orders API → Fraud Service` tells you someone added a new dependency. A red P95 regression on `Orders API → Stock Service` tells you something got slower.

See [[Component Diagrams]] for the full reference.

---

## 7. Internal Flow Tracking (OpenTelemetry)

See **what happens inside your service** between diagram arrows. Internal flow tracking captures OpenTelemetry spans and renders them as activity diagrams or flame charts, accessible via clickable links on each arrow.

![Internal flow demo showing Activity diagram with 10 spans, toggling to Flame Chart view, and zooming into flame chart bars](images/whats-new-feature08-internal-flow.gif)

```csharp
// Zero config — auto-starts when TestTrackingMessageHandler is created
services.TrackDependenciesForDiagrams(options);
```

The library automatically captures spans from well-known instrumentation sources (ASP.NET Core, HttpClient, EF Core, etc.) and renders them as:
- **Activity diagrams** — swimlane-style flow of internal operations
- **Flame charts** — latency visualization showing which spans are slow

> **Use case:** A test calls `POST /api/orders`. The sequence diagram shows the external HTTP calls, but you want to know *why* it took 1.2 seconds. Click the internal flow link on the arrow and see that 900ms is spent in `SqlClient` executing a SELECT, 200ms in `HttpClient` calling the stock service, and 100ms in serialization.

See [[Internal Flow Tracking]] for configuration details.

---

## 8. CI/CD Integration

![CI summary showing test execution status table, failed scenario details with embedded sequence diagrams, and GitHub Actions styling](images/whats-new-ci-summary.png)

### GitHub Actions & Azure DevOps Summaries

Automatically generates a **Markdown summary** with embedded sequence diagrams that appears directly in your CI job summary — no need to download artifacts.

```csharp
options.WriteCiSummary = true;
```

Failed scenarios show their sequence diagrams inline with red error highlighting. Passed scenarios show a green checkmark. A link to the full HTML report is included at the top.

### CI Artifact Upload

Publish report files as CI artifacts automatically:

```csharp
options.PublishCiArtifacts = true;
```

See [[CI Summary Integration]] and [[CI Artifact Upload]].

> **Use case:** A CI build fails. You open the GitHub Actions summary and immediately see the failing scenario's sequence diagram — the Stock Service returned a `503`. You didn't have to download any files, open any reports, or click any links.

---

## 9. Machine-Readable Report Formats

Reports are now generated in multiple formats for programmatic consumption:

![TestRunReport.json shown in a dark-themed JSON viewer with syntax-highlighted keys, values, and expandable sections](images/whats-new-feature10-json.gif)

| File | Format | Purpose |
|---|---|---|
| `Specifications.html` | HTML | Interactive human-readable report |
| `Specifications.yml` | YAML | Machine-readable test specifications |
| `TestRunReport.html` | HTML | Test run metadata with embedded diagrams |
| `TestRunReport.json` | JSON | Machine-readable test run data with diagrams and HTTP interactions |
| `TestRunReport.schema.json` | JSON Schema | Schema for programmatic validation |

The JSON/YAML files include full scenario metadata, step details, categories, execution times, and (optionally) embedded PlantUML diagram sources and HTTP interaction logs.

> **Use case:** Build a dashboard that reads `TestRunReport.json` from every CI run and plots test count, pass rate, and P95 duration over time. Or generate a requirements traceability matrix from `Specifications.yml` by mapping `@category:REQ-123` to requirement IDs.

---

## 10. DispatchProxy & MediatR Tracking

Track **any interface** in your DI container without writing a decorator:

![Sequence diagram showing MediatR command pipeline with Send: CreateOrderCommand and Publish: OrderCreatedEvent arrows, with a red arrow highlighting the MediatR participant](images/whats-new-mediatr-tracking.png)

```csharp
// Track all IPaymentGateway calls
services.ReplaceWithTracked<IPaymentGateway>(options);

// Track all MediatR commands/queries
services.TrackMediatorForDiagrams(options);
```

Both use `DispatchProxy` under the hood to intercept interface method calls, serialize arguments and return values, and log them to the diagram. MediatR commands appear as `Send: CreateOrderCommand`, queries as `Send: GetOrderQuery`.

> **Use case:** Your service uses MediatR for CQRS. You want the diagram to show `Test → API → Application [Send: CreateOrderCommand] → Database`. With one line of code, every MediatR `Send` and `Publish` appears in the diagram.

See [[Integration DispatchProxy Extension]] and [[Integration MediatR Extension]].

---

## 11. DiagramFocus (Field Highlighting)

Highlight the fields that matter in JSON payloads. Focused fields appear **bold and colored**; everything else fades to light gray.

![Sequence diagram with request/response payloads showing focused field highlighting — status and totalAmount bold and blue, all other fields faded to light gray](images/whats-new-diagram-focus.png)

```csharp
var response = await client
    .WithDiagramFocus()
    .OnResponse<OrderResponse>(x => x.Status, x => x.TotalAmount)
    .PostAsJsonAsync("/api/orders", request);
```

In the diagram, the response note shows `status` and `totalAmount` in bold blue, with all other fields in light gray smaller text. Your team immediately sees what the test is actually asserting on.

> **Use case:** A test sends a 30-field request and receives a 50-field response. Without focus, the diagram is a wall of JSON. With focus on `status` and `totalAmount`, the reviewer sees exactly what matters at a glance.

See [[Content Formatting#DiagramFocus (Field Highlighting)]].

---

## 12. Failure Diagnostics

Failed scenarios now have enhanced error visualization:

![Failure diagnostics demo showing Next Failure button navigation, failed scenario expansion with error details and stack traces, and failure clustering](images/whats-new-feature13-failures.gif)

- **"Next Failure" button** — Jump through failures one by one with a floating red button (see bottom-right)
- **Failure clustering** — When multiple tests fail with similar error messages, they're grouped together so you can identify the root cause
- **Expected/actual diff rendering** — Assertion errors from xUnit, NUnit, FluentAssertions, and Shouldly are parsed to show expected vs actual values side-by-side
- **Red feature titles** — Features containing any failure are immediately visible with red headings
- **Error stack traces** — Full stack traces are included and collapsible

> **Use case:** 8 out of 200 tests fail. Click "Next Failure" to cycle through them. Failure clustering reveals they all fail with "Connection refused to Stock Service:5001" — it's an infrastructure issue, not 8 separate bugs.

---

## 13. Browser-Side PlantUML Rendering (Default)

Diagrams are now rendered **client-side in the browser** by default using the official PlantUML TeaVM JavaScript engine. This means:

- **No PlantUML server needed** — works offline, in air-gapped environments, behind firewalls
- **No Java needed** — no JRE installation required
- **Instant report generation** — the HTML file is created in milliseconds (diagram images are rendered when you open the report)
- **Doubled size limits** — supports diagrams up to 16,384px height and 8,000 encoded characters

The old server-side rendering is still available via `PlantUmlRendering.Server`.

> **Use case:** Your CI pipeline runs in a locked-down environment with no internet access. Client-side rendering means reports work without any external PlantUML server.

---

## 14. Broad Framework Support

2.0 supports **6 test frameworks** and **3 BDD frameworks** — all generating the same rich report:

**xUnit v3:**

![xUnit v3 report with expanded features and sequence diagrams](images/whats-new-framework-xunit.png)

**ReqNRoll (Gherkin BDD):**

![ReqNRoll report with Gherkin-style scenario steps and sequence diagrams](images/whats-new-framework-reqnroll.png)

**LightBDD (Code-first BDD):**

![LightBDD report with code-first BDD steps and sequence diagrams](images/whats-new-framework-lightbdd.png)

| Framework | Package |
|---|---|
| xUnit v3 | `TestTrackingDiagrams.xUnit3` |
| xUnit v2 | `TestTrackingDiagrams.xUnit2` |
| NUnit 4 | `TestTrackingDiagrams.NUnit4` |
| MSTest | `TestTrackingDiagrams.MSTest` |
| TUnit | `TestTrackingDiagrams.TUnit` |
| BDDfy + xUnit v3 | `TestTrackingDiagrams.BDDfy.xUnit3` |
| LightBDD + xUnit2/xUnit3/TUnit | `TestTrackingDiagrams.LightBDD.*` |
| ReqNRoll + xUnit2/xUnit3/TUnit | `TestTrackingDiagrams.ReqNRoll.*` |

> **New in 2.0:** MSTest, TUnit, LightBDD.TUnit, ReqNRoll.TUnit, and LightBDD.xUnit3 were all added during the 2.0 cycle. xUnit2 was also added (the original library only supported xUnit v3).

---

## 15. Scenario Timeline

A new "Scenario Timeline" button in the toolbar opens a visual timeline showing when each scenario started and ended, how long it took, and whether it ran in parallel with other scenarios.

![Scenario Timeline panel showing horizontal bars for each test — green for passed, red for failed — with duration labels and the Expand All Features button at the top](images/whats-new-scenario-timeline.png)

> **Use case:** You suspect test parallelism is causing flaky failures. Open the timeline and see that `CreateOrder` and `DeleteOrder` overlap — they're running in parallel and sharing state.

---

## 16. Export Filtered HTML & CSV

After applying filters (e.g. `Failed` + `Payment API`), export the filtered view:

![Export demo showing filter application, Export Filtered HTML button click, brief download screen, and exported file opening](images/whats-new-feature20-export.gif)

- **Export Filtered HTML** — A standalone HTML file containing only the visible scenarios, complete with working diagrams
- **Export Filtered CSV** — A CSV file with scenario names, status, duration, categories, and endpoints

> **Use case:** Generate a "failures only" HTML report from CI and attach it to the bug ticket. Or export a CSV of all scenarios touching the Payment API and share it with the payments team.

---

## Upgrading from 1.x

The core API is largely backward-compatible. Key changes:

1. **Report file names changed** — `FeaturesReport.html` → `Specifications.html`, `TestRunReport.html` is now the test-run-data report
2. **Default rendering changed** — `PlantUmlRendering.BrowserJs` is now the default (was `Server`)
3. **Humanizer dependency removed** — String casing is now handled internally via `StringCasing`
4. **Per-framework extension methods deprecated** — Use the core `WebApplicationFactoryExtensions` and `ServiceCollectionExtensions` instead
5. **New report options** — Many new `ReportConfigurationOptions` properties with sensible defaults

See [[Report Configuration]] for the full configuration reference.

---

## Upgrading from 2.27.x to 2.28.x

### `CallingServiceName` renamed to `CallerName`

The `CallingServiceName` property has been renamed to `CallerName` across all options classes for consistency. The old property still works (compiler warning CS0618) but will be removed in a future major version.

**Affected classes:**

| Class | Package |
|-------|---------|
| `TestTrackingMessageHandlerOptions` | `TestTrackingDiagrams` |
| `XUnitTestTrackingMessageHandlerOptions` | `TestTrackingDiagrams.xUnit3` |
| `MessageTrackerOptions` | `TestTrackingDiagrams` |
| `CosmosTrackingMessageHandlerOptions` | `TestTrackingDiagrams.Extensions.CosmosDB` |

**Migration recipe:**

```
Find:    .CallingServiceName =
Replace: .CallerName =
```

### All packages must be upgraded simultaneously

Do not upgrade individual TTD packages. Upgrading `TestTrackingDiagrams` to 2.28.x while leaving extension packages on 2.27.x (or vice versa) may cause `MissingMethodException` at runtime due to constructor signature changes.

**Verify all packages are aligned:**

```xml
<PackageVersion Include="TestTrackingDiagrams.xUnit3" Version="2.28.13" />
<PackageVersion Include="TestTrackingDiagrams.Extensions.CosmosDB" Version="2.28.13" />
<PackageVersion Include="TestTrackingDiagrams.Extensions.Redis" Version="2.28.13" />
<!-- All must match -->
```
