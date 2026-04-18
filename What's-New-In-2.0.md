# What's New in 2.0

Version 2.0 is a ground-up transformation of TestTrackingDiagrams. What started as a simple "generate PlantUML sequence diagrams from HTTP traffic" tool is now a **complete test reporting platform** — with an interactive HTML report, advanced filtering, multi-framework BDD support, database extension tracking, and a whole new component diagram system.

Here's what's new, starting with the features we think you'll find most useful.

---

## 1. Interactive HTML Report with Filtering Toolbar

**The single biggest change in 2.0.** The generated HTML report is no longer a static dump of diagrams — it's now a fully interactive single-page application with a powerful filtering toolbar.

![Report overview showing the filtering toolbar with status, duration, dependency, and category filters](images/whats-new-report-overview.png)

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

![Search bar with live filtering](images/whats-new-search.png)

### Examples:

| Query | What it finds |
|---|---|
| `order` | Any scenario containing "order" in its name, steps, or tags |
| `@tag:Smoke` | Only scenarios tagged with `Smoke` |
| `$status:failed` | Only failed scenarios |
| `payment && stripe` | Scenarios mentioning both "payment" AND "stripe" |
| `order \|\| payment` | Scenarios mentioning "order" OR "payment" |
| `!!cancelled` | Scenarios NOT mentioning "cancelled" |
| `(order \|\| payment) && $status:failed` | Failed scenarios about orders or payments |

Adjacent words are automatically ANDed — typing `order payment` is the same as `order && payment`.

> **Use case:** Your team owns the payments domain. In a shared test report with 500+ scenarios, type `@category:Payments && $status:failed` to see only your team's failures. Or search `Stripe` to see every scenario that talks to Stripe.

See [[Search Syntax]] for the full reference.

---

## 3. Parameterized Test Grouping

If you use `[Theory]`, `[TestCase]`, `Scenario Outline`, or similar parameterized patterns, the report automatically groups test cases into interactive tables — instead of dumping 50 nearly-identical scenarios as separate entries.

![Parameterized test table showing Order validation with Amount, Currency, Region columns and per-row status/duration](images/whats-new-param-table.png)

### Features:

- **Automatic column extraction** — Parameters are detected from display names (or from xUnit v3's structured API) and shown as table columns
- **Status & duration per row** — Each parameter combination shows its pass/fail status and execution time
- **Click any row** to expand its sequence diagram below the table
- **Failed rows highlighted** in red with expandable error details
- **Deep-linkable** — Navigate to `#scenario-test-name-3` to open the group and highlight row 3

> **Use case:** You have a `[Theory]` with 20 currency/amount combinations for order validation. Instead of scrolling through 20 identical-looking scenarios, you see one table with all parameter combinations. Row 17 is red — click it to see the diagram for the failing `EUR/APAC` combination.

---

## 4. BDD Step Visualization with Keyword Highlighting

Scenarios now display their full step-by-step execution with **Given/When/Then/And/But** keyword highlighting, status icons, and per-step duration.

![Scenario steps with BDD keywords, status icons, and durations](images/whats-new-scenario-steps.png)

Supported across all BDD frameworks:
- **ReqNRoll** (Given/When/Then from Gherkin `.feature` files)
- **LightBDD** (Given/When/Then from code)
- **BDDfy** (Given/When/Then from method names or fluent API)

Steps also capture:
- **Tables** (Gherkin data tables shown inline)
- **DocStrings** (multi-line text blocks with media type)
- **Comments** (annotations)
- **Collapsible sub-steps** (for LightBDD composite steps)

> **Use case:** A new team member opens the report and reads `Given the Orders API is running → And Stock Service has 50 units → When I create an order → Then the order is confirmed` — they immediately understand the business flow without reading test code.

---

## 5. Sequence Diagrams with Interactive Controls

The diagrams themselves have been completely overhauled with interactive controls that let you tune detail level on the fly.

![Sequence diagram with interactive details/headers controls, showing a full order creation flow through Orders API, Stock Service, Cosmos DB, and EventGrid](images/whats-new-sequence-diagram.png)

### Diagram controls:

- **Details: Expanded / Collapsed / Truncated** — Toggle between full request/response payloads, collapsed arrows, or truncated to N lines (configurable dropdown)
- **Headers: Shown / Hidden** — Show or hide HTTP headers from all notes
- **Double-click to zoom** — Double-click any diagram to toggle full-width zoom with a floating close button
- **Right-click context menu** — Copy PlantUML source, save as PNG/SVG (with or without transparency), copy note text, open in new tab
- **Step numbering** — Each arrow is numbered sequentially so you can reference "step 4" in discussions
- **Collapsible notes** — Long JSON payloads auto-truncate with expand/collapse buttons on hover

> **Use case:** In a pull request review, you share the report link. The reviewer zooms into the sequence diagram, sees that step 4 now calls a new `PUT /stock/reserve` endpoint, right-clicks to copy the PlantUML source, and pastes it into the PR comment for discussion.

---

## 6. Database & Cache Tracking Extensions

2.0 adds purpose-built extensions for tracking database and cache interactions alongside your HTTP calls — so your sequence diagrams show the **complete** picture.

![Sequence diagram showing Orders API calling Stock Service, Cosmos DB (Create Item), and EventGrid (OrderCreated) — all in one diagram](images/whats-new-database-tracking.png)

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

## 7. Component Diagrams

Automatically generated from your test suite's tracked interactions. Shows which services talk to which, with what protocols, and how often.

![Report showing expanded features with scenario steps and sequence diagrams revealing service-to-service relationships](images/whats-new-component-diagram.png)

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

## 8. Internal Flow Tracking (OpenTelemetry)

See **what happens inside your service** between diagram arrows. Internal flow tracking captures OpenTelemetry spans and renders them as activity diagrams or flame charts, accessible via clickable links on each arrow.

![Internal flow visualization showing Activity and Flame Chart toggle buttons, with an activity diagram tracing HTTP GET /api/orders (150ms) into SELECT * FROM Orders (60ms)](images/whats-new-internal-flow.png)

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

## 9. CI/CD Integration

![CI Test Run Summary showing test execution metadata, filtering toolbar, and results overview](images/whats-new-ci-summary.png)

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

## 10. Machine-Readable Report Formats

Reports are now generated in multiple formats for programmatic consumption:

![Test Run Report showing features summary table, execution summary with pie chart, and filtering toolbar](images/whats-new-machine-readable.png)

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

## 11. DispatchProxy & MediatR Tracking

Track **any interface** in your DI container without writing a decorator:

![Report showing tracked service dependencies (OrderService, PaymentGateway) appearing as filter buttons in the toolbar](images/whats-new-dispatch-proxy.png)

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

## 12. DiagramFocus (Field Highlighting)

Highlight the fields that matter in JSON payloads. Focused fields appear **bold and colored**; everything else fades to light gray.

![Sequence diagram with request/response payloads showing focused field highlighting in notes between service participants](images/whats-new-diagram-focus.png)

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

## 13. Failure Diagnostics

Failed scenarios now have enhanced error visualization:

![Failed scenario showing parameterized rows with failure highlighting and sequence diagram](images/whats-new-failed-scenario.png)

- **"Next Failure" button** — Jump through failures one by one with a floating red button (see bottom-right)
- **Failure clustering** — When multiple tests fail with similar error messages, they're grouped together so you can identify the root cause
- **Expected/actual diff rendering** — Assertion errors from xUnit, NUnit, FluentAssertions, and Shouldly are parsed to show expected vs actual values side-by-side
- **Red feature titles** — Features containing any failure are immediately visible with red headings
- **Error stack traces** — Full stack traces are included and collapsible

> **Use case:** 8 out of 200 tests fail. Click "Next Failure" to cycle through them. Failure clustering reveals they all fail with "Connection refused to Stock Service:5001" — it's an infrastructure issue, not 8 separate bugs.

---

## 14. Category Filtering

Tag tests with `@category:` prefixes and filter by category in the report toolbar.

![Category filter showing Smoke category selected, filtering to only smoke test scenarios](images/whats-new-category-filter.png)

```gherkin
@category:Smoke
@category:Payments
Feature: Payment Processing
```

```csharp
[Category("Smoke")]  // NUnit
[Trait("Category", "Payments")]  // xUnit
```

Categories appear as toggle buttons in the filtering toolbar with OR/All modes.

> **Use case:** Your QA team tags BVT tests as `@category:Smoke`. Before a release, they open the report, click `Smoke` in the category filter, and verify all smoke tests pass — in 2 seconds, without scrolling through hundreds of non-smoke scenarios.

---

## 15. Violet Theme & Report Polish

The default report now uses a clean **violet theme** with:

![Full report showing Features Summary table with per-feature statistics, Test Execution Summary with 80% pie chart, comprehensive Filtering toolbar with status, duration, dependency, and category filters](images/whats-new-violet-theme.png)
- **Pass-rate pie chart** with percentage
- **Test Execution Summary** panel with start/end times and scenario counts
- **Features Summary** collapsible section
- **Scenario Timeline** showing execution timeline
- **Responsive two-column layout** — summary on the left, filtering on the right
- **Lazy-loaded diagrams** — only rendered when scrolled into view (via IntersectionObserver)
- **Custom branding** — set a custom favicon, logo HTML, and CSS

---

## 16. Browser-Side PlantUML Rendering (Default)

Diagrams are now rendered **client-side in the browser** by default using the official PlantUML TeaVM JavaScript engine. This means:

![Sequence diagram rendered directly in the browser as SVG, showing interactive controls for Details and Headers](images/whats-new-browser-rendering.png)

- **No PlantUML server needed** — works offline, in air-gapped environments, behind firewalls
- **No Java needed** — no JRE installation required
- **Instant report generation** — the HTML file is created in milliseconds (diagram images are rendered when you open the report)
- **Doubled size limits** — supports diagrams up to 16,384px height and 8,000 encoded characters

The old server-side rendering is still available via `PlantUmlRendering.Server`.

> **Use case:** Your CI pipeline runs in a locked-down environment with no internet access. Client-side rendering means reports work without any external PlantUML server.

---

## 17. Broad Framework Support

2.0 supports **6 test frameworks** and **3 BDD frameworks** — all generating the same rich report:

![Report summary showing features, scenarios, pass rates, and duration statistics — identical output regardless of which test framework generated it](images/whats-new-framework-report.png)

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

## 18. PlantUML IKVM & Node.js Local Rendering

Two new options for fully local diagram rendering without any server:

![PlantUML sequence diagram rendered locally — identical visual output whether rendered via IKVM, Node.js, or browser-side JavaScript](images/whats-new-ikvm-rendering.png)

- **IKVM** — Runs PlantUML's Java code in-process via IKVM. Produces identical output to the Java version. Great for CI pipelines that need pre-rendered images.
- **Node.js** — Renders PlantUML via the official JavaScript engine using a Node.js subprocess. Requires `node` on PATH.

```csharp
options.PlantUmlRendering = PlantUmlRendering.Local;
options.LocalDiagramRenderer = IkvmPlantUmlRenderer.Render;
```

---

## 19. Scenario Timeline

A new "Scenario Timeline" button in the toolbar opens a visual timeline showing when each scenario started and ended, how long it took, and whether it ran in parallel with other scenarios.

![Scenario Timeline panel showing horizontal bars for each test — green for passed, red for failed — with duration labels, visible after clicking the Scenario Timeline button](images/whats-new-scenario-timeline.png)

> **Use case:** You suspect test parallelism is causing flaky failures. Open the timeline and see that `CreateOrder` and `DeleteOrder` overlap — they're running in parallel and sharing state.

---

## 20. Export Filtered HTML & CSV

After applying filters (e.g. `Failed` + `Payment API`), export the filtered view:

![Report toolbar showing Export Filtered HTML and Export Filtered CSV buttons alongside the full filtering toolbar with status, duration, dependency, and category filters](images/whats-new-export.png)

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
