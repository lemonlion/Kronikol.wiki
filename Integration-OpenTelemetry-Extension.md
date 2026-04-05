## OpenTelemetry Extension

The `TestTrackingDiagrams.Extensions.OpenTelemetry` package and the core `TestTrackingDiagrams` library provide two ways to capture OpenTelemetry spans (`System.Diagnostics.Activity`) during test execution. These spans are used by [[Internal Flow Tracking]] to show what happened *inside* the SUT between HTTP boundaries.

---

## Quick Setup (Recommended)

The easiest way to enable span capture is a single line in `ConfigureTestServices`:

```csharp
builder.ConfigureTestServices(services =>
{
    // ... existing tracking setup ...
    services.AddOpenTelemetryForInternalFlowTracking();
});
```

This is:
- **Non-invasive** — uses a raw `System.Diagnostics.ActivityListener` (BCL), not the OTel SDK
- **Zero interference** — does not touch the SUT's existing OpenTelemetry sampling, exporters, or telemetry assertions
- **Automatic** — subscribes to all well-known auto-instrumentation sources (ASP.NET Core, HttpClient, EF Core, Redis, Cosmos, etc.)
- **No extra packages** — lives in the core `TestTrackingDiagrams` package

To also capture your SUT's custom `ActivitySource`s, pass their names:

```csharp
services.AddOpenTelemetryForInternalFlowTracking("MyApi.Services", "MyApi.Workers");
```

> **Namespace:** `TestTrackingDiagrams.InternalFlow` — you may need to add a `using` directive.

---

## How It Works

### Option A: `AddOpenTelemetryForInternalFlowTracking()` (recommended)

Registers an `InternalFlowActivityListener` — a `System.Diagnostics.ActivityListener` that:

1. **Subscribes** to all well-known auto-instrumentation sources plus any additional sources you specify
2. **Samples with `AllData`** (not `AllDataAndRecorded`) — the `Activity.Recorded` flag stays `false`, so existing OTel exporters that check `Recorded` will skip these activities
3. **Captures completed spans** via `ActivityStopped` into `InternalFlowSpanStore` (a `ConcurrentQueue<Activity>` in the core package)

Because it uses the BCL `ActivityListener` rather than the OTel SDK, it works regardless of whether the SUT configures OpenTelemetry, and never interferes with existing exporters or samplers.

### Option B: `AddTestTrackingExporter()` (manual OTel SDK)

For users who want to add the exporter to their own `TracerProviderBuilder`:

```csharp
services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddSource("MyApi.Services")
        .AddSource("Microsoft.AspNetCore")
        .AddSource("System.Net.Http")
        .AddTestTrackingExporter());
```

This requires the `TestTrackingDiagrams.Extensions.OpenTelemetry` package and gives you full control over the OTel pipeline. The exporter writes to the same `InternalFlowSpanStore` as the listener approach.

> ⚠️ **Warning:** Adding sources and the exporter to an **existing** `TracerProviderBuilder` causes all exporters on that builder to receive the additional activity data — which can break telemetry assertion tests. See [Projects with Existing OpenTelemetry Configuration](#projects-with-existing-opentelemetry-configuration) below.

---

## When to Use Which

| Scenario | Recommendation |
|---|---|
| **New project** or no existing OTel | Use `AddOpenTelemetryForInternalFlowTracking()` |
| **Existing OTel** but no telemetry assertions | Either works; `AddOpenTelemetryForInternalFlowTracking()` is simpler |
| **Existing OTel with telemetry assertion tests** | Use `AddOpenTelemetryForInternalFlowTracking()` — guaranteed non-invasive |
| **Need full control over TracerProvider** | Use `AddTestTrackingExporter()` on a **separate** `AddOpenTelemetry()` call |

---

## Install

For the recommended approach, no additional package is needed — `AddOpenTelemetryForInternalFlowTracking()` is in the core `TestTrackingDiagrams` package.

For the manual `AddTestTrackingExporter()` approach:

```bash
dotnet add package TestTrackingDiagrams.Extensions.OpenTelemetry
```

**Dependencies:**
- `OpenTelemetry` (1.*)
- `OpenTelemetry.Exporter.InMemory` (>= 1.15.1)
- `TestTrackingDiagrams` (core library)

> **Version alignment:** The OpenTelemetry extension package requires a matching (or newer) version of the core `TestTrackingDiagrams` package. If you're using other TTD packages (CosmosDB, Redis, EF Core, etc.) or a framework package (xUnit3, NUnit, etc.), ensure they are all at the same version. Mixing versions (e.g. OpenTelemetry extension at 2.0.2 with xUnit3 at 2.0.1) will cause NuGet restore failures referencing the core `TestTrackingDiagrams` package.
>
> If you use central package management (`Directory.Packages.props`), you may also need to bump your `OpenTelemetry.Exporter.InMemory` version to >= 1.15.1 to satisfy the transitive dependency. With `TreatWarningsAsErrors` enabled, a version mismatch will produce a build-breaking NU1605 error.

---

## Setup

### Step 1: Configure Span Capture in Your Test Setup

**Recommended approach** — one line, non-invasive:

```csharp
using TestTrackingDiagrams.InternalFlow;

builder.ConfigureTestServices(services =>
{
    services.AddOpenTelemetryForInternalFlowTracking("MyApi.Services");
    // That's it. All well-known sources are automatically included.
});
```

**Manual OTel SDK approach** — for full pipeline control:

```csharp
using TestTrackingDiagrams.Extensions.OpenTelemetry;

builder.ConfigureTestServices(services =>
{
    services.AddOpenTelemetry()
        .WithTracing(tracing => tracing
            .AddSource("MyApi.Services")               // Your custom ActivitySource names
            .AddSource("Microsoft.AspNetCore")         // ASP.NET Core auto-instrumentation
            .AddSource("System.Net.Http")              // HttpClient auto-instrumentation
            .AddSource("Microsoft.EntityFrameworkCore") // EF Core auto-instrumentation
            .AddTestTrackingExporter());                // ← Captures spans for diagrams
});
```

### Projects with Existing OpenTelemetry Configuration

> ⚠️ **This section only applies to the manual `AddTestTrackingExporter()` approach.** The recommended `AddOpenTelemetryForInternalFlowTracking()` method is always non-invasive and never interferes with existing OTel configuration.

If your project already configures OpenTelemetry (e.g. via a shared telemetry library or an existing `TracerProviderBuilder`), **do not** add `.AddTestTrackingExporter()` and the additional activity sources to the existing builder. Adding sources like `Microsoft.AspNetCore`, `System.Net.Http`, etc. to an existing builder causes **all** exporters on that builder to receive the additional activity data — which can break telemetry assertion tests that rely on a specific set of captured activities.

**Recommended approach:** Register a **separate** `AddOpenTelemetry().WithTracing(...)` exclusively for the TTD exporter, keeping the existing builder untouched:

```csharp
builder.ConfigureTestServices(services =>
{
    // ✅ Existing OTel setup — unchanged, feeds your ExportedActivities for telemetry assertions
    services.AddMyTelemetry(options => { ... }, builder => builder
        .AddInMemoryExporter(exportedActivities));

    // ✅ Separate registration for TTD Internal Flow Tracking
    services.AddOpenTelemetry()
        .WithTracing(tracing => tracing
            .AddSource("MyApi.Services")
            .AddSource("Microsoft.AspNetCore")
            .AddSource("System.Net.Http")
            .AddSource("Microsoft.Azure.Cosmos")
            .AddTestTrackingExporter());
});
```

Or even simpler — just use the recommended approach instead:

```csharp
builder.ConfigureTestServices(services =>
{
    // ✅ Existing OTel setup — completely untouched
    services.AddMyTelemetry(options => { ... }, builder => builder
        .AddInMemoryExporter(exportedActivities));

    // ✅ Non-invasive — doesn't touch the TracerProvider at all
    services.AddOpenTelemetryForInternalFlowTracking("MyApi.Services");
});
```

---

### Step 2: Enable Internal Flow Tracking in Report Options

```csharp
new ReportConfigurationOptions
{
    InternalFlowTracking = true,
    // ... other options
}
```

That's it. The captured spans will automatically appear in the sequence diagram popups at report viewing time.

---

## What Activity Sources to Add

You must explicitly register each `ActivitySource` you want to capture. Common sources:

> **Important:** Your SUT's own `ActivitySource` is the most valuable one to add. Without it, the internal flow diagrams will only show framework-level spans (HTTP pipeline, ASP.NET Core middleware, database calls) and not your actual application logic. The auto-instrumentation sources below provide useful context, but it's the custom sources that show *your* business logic flow in the internal flow popups.

| Source | Package | What it captures |
|---|---|---|
| `Microsoft.AspNetCore` | Built-in (ASP.NET Core) | Incoming HTTP request processing |
| `System.Net.Http` | Built-in (.NET) | Outgoing HTTP client calls |
| `Microsoft.EntityFrameworkCore` | Built-in (EF Core) | Database queries and commands |
| `Npgsql` | Npgsql | PostgreSQL-specific operations |
| `StackExchange.Redis` | StackExchange.Redis | Redis operations |
| `Azure.Cosmos` / `Microsoft.Azure.Cosmos` | Azure Cosmos SDK | Cosmos DB operations |
| Your custom sources | Your code | Any custom `ActivitySource` in your SUT |

### Creating Custom Activity Sources

If your SUT uses custom `ActivitySource` instances, add those source names too:

```csharp
// In your SUT code
public static class Telemetry
{
    public static readonly ActivitySource Source = new("MyApi.Services");
}

// In a service method
using var activity = Telemetry.Source.StartActivity("ProcessOrder");
// ... processing logic
```

```csharp
// In your test setup
tracing.AddSource("MyApi.Services")
       .AddTestTrackingExporter();
```

---

## Clearing Spans Between Tests

The span store is static and accumulates spans across all tests in a run. In most cases this is fine — `InternalFlowSegmentBuilder` correlates spans with specific tests using `TraceId`.

If you need to clear spans between tests (e.g. for isolation), call:

```csharp
InternalFlowSpanStore.Clear();               // Core package
// or
TestTrackingSpanStore.Clear();               // Backward-compatible facade (Extensions.OpenTelemetry)
```

---

## API Reference

### Core Package (`TestTrackingDiagrams`)

#### `InternalFlowServiceCollectionExtensions`

| Method | Description |
|---|---|
| `AddOpenTelemetryForInternalFlowTracking(this IServiceCollection, params string[])` | Registers a non-invasive `InternalFlowActivityListener` that captures spans from well-known auto-instrumentation sources plus any additional custom sources. Uses `AllData` sampling — does not set the `Recorded` flag. |

#### `InternalFlowActivityListener`

`IDisposable` class wrapping `System.Diagnostics.ActivityListener`. Created eagerly by `AddOpenTelemetryForInternalFlowTracking()`.

| Member | Description |
|---|---|
| Constructor `(params string[] additionalActivitySources)` | Creates and registers an `ActivityListener` for well-known + custom sources. |
| `Dispose()` | Unregisters the listener. Stops capturing new spans. |

#### `InternalFlowSpanStore`

Static thread-safe store (`ConcurrentQueue<Activity>`) in the core package.

| Member | Description |
|---|---|
| `Add(Activity)` | Enqueues a span. Called by `InternalFlowActivityListener` and `TestTrackingSpanExporter`. |
| `GetSpans()` | Returns a snapshot of all captured `Activity[]` spans. |
| `Clear()` | Clears all captured spans. |

### Extensions Package (`TestTrackingDiagrams.Extensions.OpenTelemetry`)

#### `OpenTelemetryTrackingExtensions`

| Method | Description |
|---|---|
| `AddTestTrackingExporter(this TracerProviderBuilder)` | Registers a `SimpleActivityExportProcessor` with `TestTrackingSpanExporter` to capture all completed spans into `InternalFlowSpanStore`. |

#### `TestTrackingSpanStore` (facade)

Backward-compatible static class that delegates to `InternalFlowSpanStore` in the core package.

| Member | Description |
|---|---|
| `Add(Activity)` | Delegates to `InternalFlowSpanStore.Add()`. |
| `GetSpans()` | Delegates to `InternalFlowSpanStore.GetSpans()`. |
| `Clear()` | Delegates to `InternalFlowSpanStore.Clear()`. |

#### `TestTrackingSpanExporter`

Internal class. Implements `BaseExporter<Activity>` and forwards each completed span to `InternalFlowSpanStore.Add()`.

---

## Architecture

```
Option A: ActivityListener (recommended)      Option B: OTel SDK (manual)

┌────────────────────────────────┐          ┌──────────────────────────────┐
│ InternalFlowActivityListener   │          │ OpenTelemetry TracerProvider  │
│  └─ ShouldListenTo(wellKnown+) │          │  └─ AddSource("...")         │
│  └─ Sample = AllData           │          │  └─ AddTestTrackingExporter  │
│  └─ ActivityStopped callback   │          └──────────┬───────────────────┘
└──────────┬─────────────────────┘                     │
           │                                           ▼
           │                          ┌──────────────────────────────────┐
           │                          │ SimpleActivityExportProcessor     │
           │                          │  └─ TestTrackingSpanExporter     │
           │                          └──────────┬───────────────────────┘
           │                                     │
           ▼                                     ▼
      ┌──────────────────────────────────────────────┐
      │ InternalFlowSpanStore (core package)          │
      │  └─ ConcurrentQueue<Activity>                 │
      │  └─ GetSpans() → Activity[]                   │
      └──────────┬───────────────────────────────────┘
                 │
                 ▼
      ┌──────────────────────────────┐
      │ InternalFlowSpanCollector    │
      │  └─ CollectSpans()           │
      │  └─ FilterSpans(granularity) │
      └──────────────────────────────┘
```

Both paths feed the same `InternalFlowSpanStore` in the core package. `InternalFlowSpanCollector` reads directly from the store (no reflection).

> **No hard dependency:** The recommended `AddOpenTelemetryForInternalFlowTracking()` method lives in the core package and requires zero additional NuGet packages. The `AddTestTrackingExporter()` method requires the `TestTrackingDiagrams.Extensions.OpenTelemetry` package.

---

## Differences from Standard HTTP Tracking

| | `TestTrackingMessageHandler` | `TestTrackingSpanExporter` |
|---|---|---|
| **What it captures** | HTTP request/response pairs between services | All `Activity` spans from registered sources |
| **Where it appears** | Sequence diagram arrows | Internal flow popups (when clicking an arrow) |
| **Granularity** | One entry per HTTP call | One entry per activity span (can be many per HTTP call) |
| **Configuration** | `TestTrackingMessageHandlerOptions` | `TracerProviderBuilder.AddSource()` + `AddTestTrackingExporter()` |
| **Required for diagrams** | Yes — core functionality | No — optional enhancement for internal flow |
