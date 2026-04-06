# Component Diagrams (C4-style)

TestTrackingDiagrams can aggregate all tracked interactions across your entire test suite to auto-generate a **C4-style component diagram**. This diagram shows every discovered participant (services, event brokers, databases) and their relationships — giving you a high-level architecture overview derived directly from real test traffic.

This feature is **enabled by default** (`GenerateComponentDiagram = true`).

---

## Table of Contents

- [Quick Start](#quick-start)
- [How It Works](#how-it-works)
- [Configuration](#configuration)
  - [Enabling Component Diagrams](#enabling-component-diagrams)
  - [ComponentDiagramOptions](#componentdiagramoptions)
- [Output Files](#output-files)
- [Participant Classification](#participant-classification)
- [Relationship Labels](#relationship-labels)
  - [Stats-Driven Labels](#stats-driven-labels)
  - [Hotspot Colouring](#hotspot-colouring)
  - [Low-Coverage Warnings](#low-coverage-warnings)
- [Customisation](#customisation)
  - [Custom Title](#custom-title)
  - [PlantUML Theme](#plantuml-theme)
  - [Participant Filter](#participant-filter)
  - [Custom Relationship Labels](#custom-relationship-labels)
- [Performance Summary Table](#performance-summary-table)
- [Interactive Focus Mode](#interactive-focus-mode)
- [Diff Mode](#diff-mode)
- [Example Output](#example-output)
- [Integration with PlantUML IKVM](#integration-with-plantuml-ikvm)
- [Performance](#performance)
- [Limitations & Known Behaviours](#limitations--known-behaviours)
- [API Reference](#api-reference)

---

## Quick Start

Add `GenerateComponentDiagram = true` to your `ReportConfigurationOptions` (this is the default):

```csharp
var options = new ReportConfigurationOptions
{
    GenerateComponentDiagram = true  // already the default
};
```

That's it. When your test run completes and reports are generated, a `ComponentDiagram.puml` and `ComponentDiagram.html` file will appear in the `Reports/` directory alongside your existing report files.

---

## How It Works

```
RequestResponseLogger.RequestAndResponseLogs  (all tests, already in memory)
        │
        ▼
ComponentDiagramGenerator.ExtractRelationships()
        │  Filters: ignores responses, override markers, action markers, TrackingIgnore
        │  Groups by: (CallerName, ServiceName, Protocol)
        │  Counts: total calls, distinct test IDs, distinct HTTP methods
        ▼
ComponentDiagramGenerator.GeneratePlantUml()
        │  Classifies participants as Person() or System()
        │  Generates C4 Component PlantUML syntax
        ▼
ComponentDiagramReportGenerator
        │  Writes ComponentDiagram.puml  (raw PlantUML)
        │  Writes ComponentDiagram.html  (HTML wrapper)
        ▼
Reports/ directory
```

1. **Extract** — All `RequestResponseLog` entries accumulated during the test run are filtered to only include meaningful request logs (excluding responses, override markers, action start markers, and ignored logs). They are then grouped by the unique combination of `(CallerName, ServiceName, Protocol)` to discover relationships.

2. **Aggregate** — For each relationship, the generator counts total calls, distinct test IDs (how many tests exercised this path), and the distinct HTTP methods or event types used.

3. **Generate** — The aggregated relationships are converted into PlantUML C4 Component diagram syntax. Participants are classified as `Person()` (pure callers, typically your test client) or `System()` (everything else).

4. **Write** — The PlantUML source is written to a `.puml` file and wrapped in an HTML page for easy viewing.

---

## Configuration

### Enabling Component Diagrams

`GenerateComponentDiagram` defaults to `true`. To disable:

```csharp
var options = new ReportConfigurationOptions
{
    GenerateComponentDiagram = false  // opt out
};
```

To customise the diagram:

```csharp
var options = new ReportConfigurationOptions
{
    ComponentDiagramOptions = new ComponentDiagramOptions
    {
        Title = "My Service Architecture"
    }
};
```

When `GenerateComponentDiagram` is `false`, no component diagram files are generated and there is zero overhead.

### ComponentDiagramOptions

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `FileName` | `string` | `"ComponentDiagram"` | Base filename for the generated `.puml` and `.html` files |
| `EmbedInFeaturesReport` | `bool` | `true` | Reserved for future use — will embed the diagram in the FeaturesReport.html |
| `Title` | `string` | `"Component Diagram"` | The title displayed in the PlantUML diagram and HTML page |
| `PlantUmlTheme` | `string?` | `null` | Optional PlantUML theme name (e.g. `"cerulean"`, `"superhero"`) |
| `ParticipantFilter` | `Func<string, bool>?` | `null` | Predicate to include/exclude participants by name |
| `RelationshipLabelFormatter` | `Func<ComponentRelationship, string>?` | `null` | Custom function to format relationship labels |
| `ShowRelationshipFlows` | `bool` | `true` | Adds a clickable relationship list below the component diagram. Each relationship opens a popup showing the aggregated internal flow (OTel spans) for that caller→service path. Requires `InternalFlowTracking = true`. |
| `RelationshipFlowStyle` | `InternalFlowDiagramStyle` | `ActivityDiagram` | Visual style for relationship flow popups. `ActivityDiagram` shows a PlantUML diagram. `CallTree` shows an HTML nested list. |
| `ShowSystemFlameChart` | `bool` | `true` | Adds a system-level flow section below the component diagram showing a sequential flame chart (capped to top N tests by duration). |
| `LowCoverageThreshold` | `int` | `3` | Relationships with fewer than this many calls are rendered with dashed arrows and labelled as low-coverage. |
| `MaxFlameChartTests` | `int` | `50` | Maximum number of tests shown in the system flame chart. The slowest tests are shown first. |

---

## Output Files

When enabled, two files are generated in the `Reports/` directory:

| File | Description |
|------|-------------|
| `ComponentDiagram.puml` | Raw PlantUML C4 source. This is a plain text file that can be version-controlled and diffed to detect architectural changes between commits. |
| `ComponentDiagram.html` | A standalone HTML page containing the PlantUML source in a collapsible `<details>` element. Can be opened directly in a browser. |

The filenames can be customised via `ComponentDiagramOptions.FileName`.

---

## Participant Classification

Participants are automatically classified based on their role in the tracked interactions:

| Classification | PlantUML element | Rule |
|----------------|-----------------|------|
| **Person** | `Person(alias, "Name")` | The participant **only appears as a `CallerName`** and never as a `ServiceName` in any tracked log. This is typically your test client / SUT caller. |
| **System** | `System(alias, "Name")` | The participant appears as a `ServiceName` in at least one tracked log. This includes your SUT, its downstream dependencies, event brokers, and databases. |

A service that both receives calls and makes downstream calls (e.g. your SUT calling a payment service) is rendered as a `System` because it appears as a `ServiceName`.

---

## Relationship Labels

By default, each relationship label contains:

```
<Protocol>: <Methods> — <CallCount> calls across <TestCount> tests
```

Examples:
- `HTTP: GET, POST — 14 calls across 8 tests`
- `Publish: Publish — 3 calls across 2 tests`
- `CosmosDB: Query, Upsert — 5 calls across 3 tests`

The protocol is determined automatically:
- **HTTP** — For standard HTTP requests (`MetaType == Default`). The distinct HTTP method names (GET, POST, PUT, etc.) are listed.
- **Event/Custom** — For non-HTTP interactions (`MetaType == Event`), the protocol is the string value of the `Method` property on `RequestResponseLog` (e.g. `"Publish"`, `"CosmosDB"`, `"SQL"`).

### Stats-Driven Labels

When request/response timestamp pairs are available, relationship labels automatically include **latency percentiles**:

```
HTTP: GET, POST
P50: 45ms | P95: 120ms | P99: 250ms
14 calls across 8 tests
```

If a relationship has a non-zero error rate, it is also shown:

```
P50: 45ms | P95: 120ms | P99: 250ms | 15% errors
```

Labels are clickable (via `[[#iflow-rel-...]]` PlantUML links) and open the relationship flow popup.

### Hotspot Colouring

Arrows are automatically colour-coded by P95 latency:

| P95 Latency | Colour | Meaning |
|-------------|--------|---------|
| < 50ms | Green | Fast |
| 50ms – 200ms | Orange | Moderate |
| > 200ms | Red | Slow (hotspot) |

This provides an instant visual indicator of which service dependencies are performance bottlenecks.

### Low-Coverage Warnings

Relationships with fewer calls than `LowCoverageThreshold` (default: 3) are rendered with **dashed arrows** (`..>`) instead of solid arrows. This highlights service paths that may not have sufficient test coverage to produce reliable statistics.

---

## Customisation

### Custom Title

```csharp
var options = new ComponentDiagramOptions
{
    Title = "Order Service Architecture"
};
```

### PlantUML Theme

Apply any [built-in PlantUML theme](https://plantuml.com/theme):

```csharp
var options = new ComponentDiagramOptions
{
    PlantUmlTheme = "cerulean"
};
```

This inserts `!theme cerulean` into the generated PlantUML.

### Participant Filter

Exclude specific participants from the component diagram:

```csharp
var options = new ComponentDiagramOptions
{
    // Exclude internal helper services and health check endpoints
    ParticipantFilter = name => name != "InternalHelper" && name != "HealthCheck"
};
```

The filter is a `Func<string, bool>` that receives the participant name. Return `true` to include, `false` to exclude. When a participant is excluded, **all relationships involving that participant** (as either caller or service) are removed.

### Custom Relationship Labels

Override the default label format with a custom formatter:

```csharp
var options = new ComponentDiagramOptions
{
    RelationshipLabelFormatter = rel =>
        $"{rel.Protocol} ({rel.CallCount} calls)"
};
```

The `ComponentRelationship` record passed to the formatter contains:

| Property | Type | Description |
|----------|------|-------------|
| `Caller` | `string` | The calling participant name |
| `Service` | `string` | The receiving participant name |
| `Protocol` | `string` | `"HTTP"` or the event/custom protocol name |
| `Methods` | `HashSet<string>` | Distinct method names (e.g. `GET`, `POST`, `Publish`) |
| `CallCount` | `int` | Total number of calls across all tests |
| `TestCount` | `int` | Number of distinct tests that exercised this relationship |

---

## Example Output

Given a test suite that exercises an Order Service with downstream dependencies:

### Generated PlantUML (`ComponentDiagram.puml`)

```plantuml
@startuml
!include <C4/C4_Component>

title Order Service Architecture

Person(webApp, "WebApp")
System(orderService, "OrderService")
System(paymentService, "PaymentService")
System(kafka, "Kafka")
System(cosmosDb, "CosmosDB")

Rel(webApp, orderService, "[[#iflow-rel-WebApp-OrderService HTTP: GET, POST]]\nP50: 42ms | P95: 120ms | P99: 250ms\n14 calls across 8 tests", $tags="#Orange")
Rel(orderService, paymentService, "[[#iflow-rel-OrderService-PaymentService HTTP: POST]]\nP50: 150ms | P95: 400ms | P99: 500ms | 2% errors\n6 calls across 4 tests", $tags="#Red")
Rel(orderService, kafka, "[[#iflow-rel-OrderService-Kafka Publish: Publish]]\nP50: 5ms | P95: 15ms | P99: 25ms\n3 calls across 2 tests", $tags="#Green")
orderService ..> cosmosDb : "[[#iflow-rel-OrderService-CosmosDB CosmosDB: Query, Upsert]]\nP50: 8ms | P95: 20ms | P99: 40ms\n2 calls across 1 tests"

@enduml
```

In this example:
- The **Kafka** arrow is **green** (P95 < 50ms)
- The **OrderService → WebApp** arrow is **orange** (P95 50–200ms)
- The **PaymentService** arrow is **red** (P95 > 200ms) with error rate shown
- The **CosmosDB** arrow is **dashed** (only 2 calls, below the low-coverage threshold of 3)
- All labels are **clickable** and open relationship flow popups

---

## Relationship Flows

When `ShowRelationshipFlows` is enabled (the default) and `InternalFlowTracking` is enabled, the component diagram HTML page includes:

1. **A clickable relationship list** — Below the component diagram image, each discovered relationship (e.g. "WebApp → OrderService") is listed as a clickable item.
2. **Flow popups** — Clicking a relationship opens a modal popup showing:
   - An aggregated flow diagram (activity diagram or call tree) combining all spans from all tests that exercised that relationship.
   - A summary table showing the top 20 tests sorted by duration, with span count and total duration.

To disable relationship flows:

```csharp
var options = new ReportConfigurationOptions
{
    GenerateComponentDiagram = true,
    ComponentDiagramOptions = new ComponentDiagramOptions
    {
        ShowRelationshipFlows = false
    }
};
```

For test suites with many tests (1500+), the summary table shows the top 20 tests by duration with a "and N more tests" indicator at the bottom.

---

## System Flow

When `ShowSystemFlameChart` is enabled (the default) and `InternalFlowTracking` is enabled, the component diagram page includes an inline **System Flow** section:

- **Flame Chart** — A sequential test flame chart where each test occupies its own horizontal band with a label divider. Spans are rendered as horizontal bars proportional to their duration within each test's time window.
- **Gantt** — A PlantUML Gantt chart showing all spans from all tests.

A toggle button lets you switch between the Flame Chart and Gantt views.

> **Context menu:** When relationship flows or system flame charts are present, the context menu is available on all interactive content in the component diagram HTML. Right-click any activity diagram SVG, flame chart, or call tree for copy/save options. See [[Inline SVG Rendering#context-menu]] for details.

To disable the system flame chart:

```csharp
var options = new ReportConfigurationOptions
{
    GenerateComponentDiagram = true,
    ComponentDiagramOptions = new ComponentDiagramOptions
    {
        ShowSystemFlameChart = false
    }
};
```

---

## Integration with PlantUML IKVM

The component diagram feature works with the standard PlantUML server rendering. If you're using [PlantUML IKVM](Integration-PlantUML-IKVM) for local rendering, the `.puml` file can still be rendered locally using the IKVM renderer, but the component diagram report itself currently outputs raw PlantUML source in the HTML file rather than a rendered image.

Future versions may add support for rendering the component diagram as an image via the local renderer.

---

## Performance

The component diagram feature has **negligible performance impact**:

| Aspect | Impact |
|--------|--------|
| **Data source** | Reads the same `RequestResponseLogger.RequestAndResponseLogs` that are already in memory — no additional data collection |
| **Processing** | Single O(n) pass over log entries with GroupBy — microseconds for typical test suites (100–10,000 logs) |
| **Memory** | Aggregated relationships are O(unique participant pairs), typically < 50 entries |
| **File I/O** | Two small files (`.puml` + `.html`) written in parallel with existing report generation |
| **When disabled** | Zero cost — a single `if` guard at the entry point |

---

## Limitations & Known Behaviours

1. **Request-only aggregation** — Only request logs are counted. Response logs are excluded to avoid double-counting (a request and its response represent a single interaction).

2. **Protocol detection** — HTTP interactions (`MetaType == Default`) are grouped under the `"HTTP"` protocol. Event/message interactions (`MetaType == Event`) use the `Method` value as the protocol name. If multiple event types share the same method name but different service names, they are tracked as separate relationships.

3. **Override and action markers** — `IsOverrideStart`, `IsOverrideEnd`, and `IsActionStart` log entries are excluded from aggregation, consistent with how they're handled in sequence diagrams.

4. **Static data** — The component diagram is generated from `RequestResponseLogger.RequestAndResponseLogs`, which is a static concurrent queue. In test runs where the queue is shared across frameworks or assemblies, all interactions are included.

5. **Browser SVG rendering** — When `PlantUmlRendering.BrowserJs` is used (the default), the component diagram is rendered as an interactive SVG with clickable links and focus mode. When using `PlantUmlRendering.Server`, the diagram is rendered as a static `<img>` tag.

6. **Deprecated Gantt** — `InternalFlowRenderer.RenderGantt()` and `ComponentFlowSegmentBuilder.BuildSystemSegment()` are marked `[Obsolete]`. They have been replaced by the per-test flame chart and performance summary table.

---

## API Reference

### `ComponentDiagramGenerator` (static class)

```csharp
// Extract unique relationships from tracked logs
public static ComponentRelationship[] ExtractRelationships(
    IEnumerable<RequestResponseLog> logs,
    Func<string, bool>? participantFilter = null);

// Generate C4 PlantUML from relationships (with optional stats)
public static string GeneratePlantUml(
    ComponentRelationship[] relationships,
    ComponentDiagramOptions? options = null,
    Dictionary<string, RelationshipStats>? stats = null);
```

### `ComponentDiagramReportGenerator` (static class)

```csharp
// Generate the .puml and .html report files
public static ComponentDiagramResult GenerateComponentDiagramReport(
    IEnumerable<RequestResponseLog> logs,
    ReportConfigurationOptions reportOptions,
    Dictionary<string, InternalFlowSegment>? perBoundarySegments = null,
    Dictionary<string, InternalFlowSegment>? wholeTestSegments = null);
```

### `ComponentDiagramDiffer` (static class)

```csharp
// Compare two sets of relationships to detect changes
public static DiffResult Compare(
    ComponentRelationship[] baseline,
    ComponentRelationship[] current,
    Dictionary<string, RelationshipStats>? baselineStats = null,
    Dictionary<string, RelationshipStats>? currentStats = null);

// Generate a PlantUML diagram highlighting the diff
public static string GenerateDiffPlantUml(DiffResult diff, string title = "Component Diagram Diff");
```

### `DiffResult` (record)

```csharp
public record DiffResult(
    ComponentRelationship[] Added,
    ComponentRelationship[] Removed,
    ComponentRelationship[] Unchanged,
    string[] NewServices,
    string[] RemovedServices,
    StatsChange[] Regressions,
    StatsChange[] Improvements);
```

### `ComponentDiagramResult` (record)

```csharp
public record ComponentDiagramResult(
    string PumlFilePath,    // Absolute path to the generated .puml file
    string HtmlFilePath,    // Absolute path to the generated .html file
    string PlantUml);       // The raw PlantUML string
```

### `ComponentRelationship` (record)

```csharp
public record ComponentRelationship(
    string Caller,              // Calling participant name
    string Service,             // Receiving participant name
    string Protocol,            // "HTTP" or custom protocol name
    HashSet<string> Methods,    // Distinct method names
    int CallCount,              // Total calls across all tests
    int TestCount);             // Distinct test count
```

### `ComponentDiagramOptions` (record)

```csharp
public record ComponentDiagramOptions
{
    public string FileName { get; set; } = "ComponentDiagram";
    public bool EmbedInFeaturesReport { get; set; } = true;
    public string Title { get; set; } = "Component Diagram";
    public string? PlantUmlTheme { get; set; }
    public Func<string, bool>? ParticipantFilter { get; set; }
    public Func<ComponentRelationship, string>? RelationshipLabelFormatter { get; set; }
    public bool ShowRelationshipFlows { get; set; } = true;
    public InternalFlowDiagramStyle RelationshipFlowStyle { get; set; } = InternalFlowDiagramStyle.ActivityDiagram;
    public bool ShowSystemFlameChart { get; set; } = true;
    public int LowCoverageThreshold { get; set; } = 3;
    public int MaxFlameChartTests { get; set; } = 50;
}
```

### `ReportConfigurationOptions` (new properties)

```csharp
public bool GenerateComponentDiagram { get; set; } = true;           // Default: true
public ComponentDiagramOptions? ComponentDiagramOptions { get; set; }  // Default: null
```
