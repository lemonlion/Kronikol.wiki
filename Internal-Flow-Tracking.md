## Internal Flow Tracking

Internal Flow Tracking adds **interactive internal flow visualisation** to your sequence diagrams. When enabled, clicking an arrow in a PlantUML sequence diagram opens a popup showing the internal class/method activity that occurred inside the SUT between that HTTP boundary and the next — captured via OpenTelemetry spans.

This lets you see not just *what* your API called, but *what happened inside* the API while processing each request and response.

> **Setup order:** This page covers the report configuration for Internal Flow Tracking. For the OpenTelemetry exporter setup that captures the spans, see [[Integration OpenTelemetry Extension]] first. Complete that setup, then return here to configure how internal flow data is displayed in your reports.

---

## How It Works

1. **OpenTelemetry spans are captured** during test execution using the `TestTrackingDiagrams.Extensions.OpenTelemetry` package. A custom exporter stores all `Activity` spans in memory.

2. **HTTP boundaries are timestamped** — `TestTrackingMessageHandler` and `MessageTracker` record `Activity.Current?.TraceId`, `Activity.Current?.SpanId`, and `DateTimeOffset.UtcNow` on every request and response log entry.

3. **Segments are built** at report generation time. `InternalFlowSegmentBuilder` correlates the captured OTel spans with the HTTP boundary timestamps, grouping spans into *segments* — one segment per arrow in the sequence diagram. Each segment contains the spans that started between two consecutive HTTP boundaries.

4. **Clickable links are injected** into the PlantUML sequence diagram arrows using PlantUML's `[[link]]` syntax. Each arrow becomes a clickable hyperlink with an `#iflow-{id}` anchor.

5. **A popup script** intercepts clicks on these SVG links. When you click an arrow, it looks up the segment data from `window.__iflowSegments` and displays the internal flow as either a PlantUML activity diagram (rendered in-browser) or an HTML call tree.

> **Note:** Internal Flow Tracking requires `DiagramFormat = DiagramFormat.PlantUml`. It is not supported with Mermaid output.

---

## Prerequisites

1. Configure span capture in your test setup. The simplest approach is a single line:

```csharp
using TestTrackingDiagrams.InternalFlow;

builder.ConfigureTestServices(services =>
{
    services.AddOpenTelemetryForInternalFlowTracking("MyApi.Services");
    // All well-known auto-instrumentation sources are automatic.
});
```

This uses a non-invasive `ActivityListener` that never interferes with existing OpenTelemetry configuration.

Alternatively, if you need full control over the OTel pipeline, install the OpenTelemetry extension package and use the manual approach:

```bash
dotnet add package TestTrackingDiagrams.Extensions.OpenTelemetry
```

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddOpenTelemetry()
        .WithTracing(tracing => tracing
            .AddSource("MyApi.Services")           // Your SUT's ActivitySource names
            .AddSource("Microsoft.AspNetCore")     // ASP.NET Core auto-instrumentation
            .AddSource("System.Net.Http")          // HttpClient auto-instrumentation
            .AddTestTrackingExporter());            // Captures spans for diagram popups
});
```

> ⚠️ If your project already has OpenTelemetry configured (e.g. via a shared telemetry library), use `AddOpenTelemetryForInternalFlowTracking()` instead — it's guaranteed non-invasive. See [[Integration OpenTelemetry Extension]] for details.

See [[Integration OpenTelemetry Extension]] for full setup details.

---

## Enabling Internal Flow Tracking

Set `InternalFlowTracking = true` on your `ReportConfigurationOptions`:

```csharp
new ReportConfigurationOptions
{
    InternalFlowTracking = true,
    // ... other options
}
```

When `InternalFlowTracking` is enabled, the following are **automatically forced**:

- `InlineSvgRendering = true` — SVG diagrams are embedded inline in the HTML (required for clickable arrows)
- `PlantUmlImageFormat = PlantUmlImageFormat.Svg` — when using `PlantUmlRendering.Server` or `PlantUmlRendering.Local` (required for SVG-based interaction)

> **Note:** `PlantUmlRendering.BrowserJs` already renders inline SVG, so no override is needed for that mode.

---

## Diagram Styles

The popup content can be rendered in two styles, controlled by `InternalFlowDiagramStyle`:

### ActivityDiagram (default)

Renders a PlantUML activity diagram with **swimlanes grouped by ActivitySource name**. Each span appears as an action in its source's swimlane, with duration shown in milliseconds. The activity diagram is rendered client-side using the PlantUML TeaVM JS engine.

```csharp
InternalFlowDiagramStyle = InternalFlowDiagramStyle.ActivityDiagram
```

### CallTree

Renders an **HTML nested list** showing the span parent-child hierarchy as a call tree. Each node shows the source name, span display name, and duration. This is lightweight and doesn't require the PlantUML JS engine.

```csharp
InternalFlowDiagramStyle = InternalFlowDiagramStyle.CallTree
```

### SequenceDiagram

Reserved for future use.

---

## Span Granularity

Control which spans are included using `InternalFlowSpanGranularity`:

| Value | Behaviour | Best for |
|---|---|---|
| `AutoInstrumentation` (default) | Only includes spans from well-known auto-instrumentation sources (ASP.NET Core, HttpClient, EF Core, Redis, Cosmos, etc.) | Most projects — shows framework-level flow without noise |
| `Manual` | Only includes spans from sources listed in `InternalFlowActivitySources` | When you want to show only your own custom activity sources |
| `Full` | Includes all captured spans regardless of source | Debugging or when you need complete visibility |

### Well-Known Auto-Instrumentation Sources

The `AutoInstrumentation` filter recognises these `ActivitySource` names:

- `Microsoft.AspNetCore`
- `System.Net.Http`
- `Microsoft.EntityFrameworkCore`
- `Npgsql`
- `StackExchange.Redis`
- `Azure.Cosmos`
- `Azure.Storage`
- `Microsoft.Azure.Cosmos`
- `OpenTelemetry.Instrumentation.Http`
- `OpenTelemetry.Instrumentation.AspNetCore`
- `OpenTelemetry.Instrumentation.SqlClient`
- `OpenTelemetry.Instrumentation.EntityFrameworkCore`

### Manual Source Filtering

To show only specific activity sources, use `Manual` granularity with `InternalFlowActivitySources`:

```csharp
new ReportConfigurationOptions
{
    InternalFlowTracking = true,
    InternalFlowSpanGranularity = InternalFlowSpanGranularity.Manual,
    InternalFlowActivitySources = ["MyApi.Services", "MyApi.Repositories"]
}
```

---

## Configuration Reference

| Property | Type | Default | Description |
|---|---|---|---|
| `InternalFlowTracking` | `bool` | `false` | Master switch. When `true`, enables internal flow popups on PlantUML sequence diagram arrows. Forces `InlineSvgRendering = true` and `PlantUmlImageFormat.Svg` for Server/Local. |
| `InternalFlowDisplay` | `InternalFlowDisplay` | `Popup` | How the internal flow content is shown. `Popup` shows it in a modal overlay. `Inline` embeds it directly below the diagram. |
| `InternalFlowTrigger` | `InternalFlowTrigger` | `Click` | User interaction that opens the popup. `Click` requires clicking the arrow. `Hover` shows on mouse hover. |
| `InternalFlowDiagramStyle` | `InternalFlowDiagramStyle` | `ActivityDiagram` | Visual style for the internal flow content. `ActivityDiagram` renders a PlantUML activity diagram with swimlanes. `CallTree` renders an HTML nested list. |
| `InternalFlowSpanGranularity` | `InternalFlowSpanGranularity` | `AutoInstrumentation` | Controls which spans are included. `AutoInstrumentation` filters to well-known sources. `Manual` uses `InternalFlowActivitySources`. `Full` includes everything. |
| `InternalFlowActivitySources` | `string[]?` | `null` | Activity source names to include when `InternalFlowSpanGranularity` is `Manual`. Ignored for other granularity settings. |
| `InternalFlowNoDataBehavior` | `InternalFlowNoDataBehavior` | `ShowMessage` | What happens when an arrow has no captured spans. `ShowMessage` shows "No internal activity captured". `HideLink` removes the clickable link. `VisualDistinction` visually marks the arrow differently. |
| `InternalFlowShowFlameChart` | `bool` | `false` | When `true`, adds a flame chart visualisation alongside the main content. |
| `InternalFlowFlameChartPosition` | `InternalFlowFlameChartPosition` | `BehindWithToggle` | Where the flame chart appears. `Underneath` places it below the main content. `BehindWithToggle` shows a toggle button to switch between the main view and the flame chart. |
| `InternalFlowContentStrategy` | `InternalFlowContentStrategy` | `Embedded` | How segment data is stored. `Embedded` includes all data inline in the HTML. `SeparateFragments` writes each segment to a separate file in `InternalFlowFragmentsFolderName`. |
| `InternalFlowFragmentsFolderName` | `string` | `"spans"` | Folder name for separate fragment files when `InternalFlowContentStrategy` is `SeparateFragments`. Relative to the reports folder. |
| `InternalFlowPopupCustomStyleSheet` | `string?` | `null` | Custom CSS injected into the popup. When set, allows overriding or extending the default popup styles. |

---

## No-Data Behaviour

When the OpenTelemetry extension is not installed, or spans are not captured for a particular segment, the `InternalFlowNoDataBehavior` setting controls how empty segments are handled:

| Value | Effect |
|---|---|
| `ShowMessage` (default) | The arrow is still clickable but the popup shows "No internal activity captured for this segment." |
| `HideLink` | The arrow is not clickable — no `[[link]]` is injected for segments without span data. |
| `VisualDistinction` | The arrow is clickable but visually styled differently (e.g. dashed or lighter colour) to indicate no data is available. |

---

## Content Strategy

By default, all segment data is embedded inline in the HTML report as a `<script>` block containing `window.__iflowSegments`. For large test suites with many spans, this can increase file size significantly.

Use `InternalFlowContentStrategy.SeparateFragments` to write each segment's data to a separate file:

```csharp
new ReportConfigurationOptions
{
    InternalFlowTracking = true,
    InternalFlowContentStrategy = InternalFlowContentStrategy.SeparateFragments,
    InternalFlowFragmentsFolderName = "spans"  // default
}
```

This produces files like `Reports/spans/iflow-{guid}.html` that are loaded on demand when the user clicks an arrow.

---

## Full Example

```csharp
// In your test setup (e.g. WebApplicationFactory ConfigureTestServices)

// === Recommended: One-liner (no extra NuGet package needed) ===
builder.ConfigureTestServices(services =>
{
    services.AddOpenTelemetryForInternalFlowTracking(
        "MyApi.Services",                    // Your SUT's custom ActivitySource(s)
        "Microsoft.EntityFrameworkCore");    // Additional sources beyond the well-known defaults
    // Well-known sources (Microsoft.AspNetCore, System.Net.Http, etc.) are captured automatically.
});

// === Alternative: Manual OTel SDK (requires TestTrackingDiagrams.Extensions.OpenTelemetry) ===
// builder.ConfigureTestServices(services =>
// {
//     services.AddOpenTelemetry()
//         .WithTracing(tracing => tracing
//             .AddSource("MyApi.Services")
//             .AddSource("Microsoft.AspNetCore")
//             .AddSource("System.Net.Http")
//             .AddSource("Microsoft.EntityFrameworkCore")
//             .AddTestTrackingExporter());
// });

// In your report generation
var options = new ReportConfigurationOptions
{
    InternalFlowTracking = true,
    InternalFlowDiagramStyle = InternalFlowDiagramStyle.ActivityDiagram,
    InternalFlowSpanGranularity = InternalFlowSpanGranularity.AutoInstrumentation,
    InternalFlowNoDataBehavior = InternalFlowNoDataBehavior.ShowMessage,
    PlantUmlRendering = PlantUmlRendering.BrowserJs  // Recommended for internal flow
};
```

When you open the HTML report and click a sequence diagram arrow, a popup will show the internal flow activity that occurred inside your SUT during that segment of the request processing.

---

## Architecture

```
Test Execution                                    Report Generation
                                                  
┌──────────────────────────────┐                  ┌──────────────────────────────┐
│                              │                  │ InternalFlowSpanCollector    │
│ Option A (Recommended):      │                  │  └─ Reads spans directly     │
│ ActivityListener (BCL)       │                  │     from InternalFlowSpanStore│
│  └─ AddOpenTelemetryFor      │                  │     (no reflection)          │
│     InternalFlowTracking()   │                  │                              │
│  └─ AllData sampling ────────┼──┐               │ InternalFlowSegmentBuilder   │
│     (non-invasive)           │  │               │  └─ Correlates spans with    │
│                              │  │               │     HTTP boundary timestamps │
│ Option B (Manual):           │  │               │                              │
│ OTel TracerProvider          │  │               │ InternalFlowRenderer         │
│  └─ AddTestTrackingExporter()│  │               │  └─ ActivityDiagram or       │
│  └─ TestTrackingSpanExporter ┼──┤               │     CallTree output          │
│                              │  │               │                              │
│ Both paths write to:         │  ▼               │ InternalFlowHtmlGenerator    │
│  InternalFlowSpanStore ◄─────┼──┘               │  └─ window.__iflowSegments   │
│  (core package, static)      │                  │     JSON data block          │
│                              │                  │                              │
│ TestTrackingMessageHandler ──┼──────────────►   │ DiagramContextMenu           │
│  └─ Timestamps + TraceId     │                  │  └─ Popup JS/CSS for         │
│     on RequestResponseLog    │                  │     interactive arrows       │
└──────────────────────────────┘                  └──────────────────────────────┘
```

---

## Requirements and Limitations

- **PlantUML only** — Internal Flow Tracking requires `DiagramFormat.PlantUml`. Mermaid does not support clickable links with the same mechanism.
- **Inline SVG required** — The feature relies on injecting `[[link]]` anchors into PlantUML arrows and intercepting them in the rendered SVG. This requires inline SVG rendering (automatically enabled).
- **OpenTelemetry package optional** — The core package includes `InternalFlowSpanStore` and `InternalFlowActivityListener`, so no external package is needed for the recommended one-liner approach. The `TestTrackingDiagrams.Extensions.OpenTelemetry` package is only needed if you want manual OTel SDK exporter control via `AddTestTrackingExporter()`. If no spans are captured, internal flow arrows will show "No internal activity captured" (or behave according to `InternalFlowNoDataBehavior`).
- **Span correlation by timestamp** — Spans are correlated with HTTP boundaries using timestamps, not parent-child span relationships. This means spans are grouped into the segment whose HTTP boundary immediately precedes them.
