## OpenTelemetry Extension

The `TestTrackingDiagrams.Extensions.OpenTelemetry` package captures OpenTelemetry spans (via `System.Diagnostics.Activity`) during test execution and stores them in memory. These spans are used by [[Internal Flow Tracking]] to show what happened *inside* the SUT between HTTP boundaries.

---

## How It Works

The package provides three components:

1. **`TestTrackingSpanExporter`** — A custom `BaseExporter<Activity>` that receives completed spans from the OpenTelemetry SDK and stores them in memory.

2. **`TestTrackingSpanStore`** — A thread-safe static store (`ConcurrentQueue<Activity>`) that holds all captured spans. At report generation time, `InternalFlowSpanCollector` loads spans from this store via reflection (no hard dependency required in the core library).

3. **`AddTestTrackingExporter()`** — A `TracerProviderBuilder` extension method that registers the exporter with a `SimpleActivityExportProcessor` for immediate span capture.

---

## Install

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

### Step 1: Configure OpenTelemetry in Your Test Setup

Add `AddTestTrackingExporter()` to your OpenTelemetry tracing pipeline. You also need to add the activity sources you want to capture spans from:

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

> ⚠️ **Warning:** If your project already configures OpenTelemetry (e.g. via a shared telemetry library or an existing `TracerProviderBuilder`), **do not** add `.AddTestTrackingExporter()` and the additional activity sources to the existing builder. Adding sources like `Microsoft.AspNetCore`, `System.Net.Http`, etc. to an existing builder causes **all** exporters on that builder to receive the additional activity data — which can break telemetry assertion tests that rely on a specific set of captured activities.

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

Multiple `AddOpenTelemetry().WithTracing(...)` registrations are safe — the OpenTelemetry SDK merges them. The TTD exporter only receives spans from the sources you register on its builder.

**Callback-based TracerProviderBuilder:** Many enterprise projects configure OpenTelemetry through shared libraries that accept an `Action<TracerProviderBuilder>` callback rather than calling `AddOpenTelemetry()` directly. You might be tempted to add `.AddTestTrackingExporter()` to this callback, which works but means the TTD activity sources propagate to all exporters on that builder. The separate registration pattern above avoids this.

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
TestTrackingSpanStore.Clear();
```

---

## API Reference

### `OpenTelemetryTrackingExtensions`

| Method | Description |
|---|---|
| `AddTestTrackingExporter(this TracerProviderBuilder)` | Registers a `SimpleActivityExportProcessor` with `TestTrackingSpanExporter` to capture all completed spans into `TestTrackingSpanStore`. |

### `TestTrackingSpanStore`

| Member | Description |
|---|---|
| `GetSpans()` | Returns all captured `Activity[]` spans. Called by `InternalFlowSpanCollector` at report generation time. |
| `Clear()` | Clears all captured spans from the store. |

### `TestTrackingSpanExporter`

Internal class. Implements `BaseExporter<Activity>` and forwards each completed span to `TestTrackingSpanStore.Add()`.

---

## Architecture

```
┌─────────────────────────────┐
│ OpenTelemetry TracerProvider │
│  └─ AddSource("...")        │
│  └─ AddTestTrackingExporter │
└──────────┬──────────────────┘
           │
           ▼
┌──────────────────────────────┐
│ SimpleActivityExportProcessor │
│  └─ TestTrackingSpanExporter │
│     └─ Export(batch)         │
└──────────┬───────────────────┘
           │
           ▼
┌──────────────────────────────┐
│ TestTrackingSpanStore        │
│  └─ ConcurrentQueue<Activity>│
│  └─ GetSpans() → Activity[] │
└──────────┬───────────────────┘
           │ (reflection at report time)
           ▼
┌──────────────────────────────┐
│ InternalFlowSpanCollector    │
│  └─ CollectSpans()           │
│  └─ FilterSpans(granularity) │
└──────────────────────────────┘
```

> **No hard dependency:** The core `TestTrackingDiagrams` library loads `TestTrackingSpanStore` via reflection (`Type.GetType()`). If the OpenTelemetry extension package is not installed, `InternalFlowSpanCollector.CollectSpans()` returns an empty array and internal flow popups show "No internal activity captured."

---

## Differences from Standard HTTP Tracking

| | `TestTrackingMessageHandler` | `TestTrackingSpanExporter` |
|---|---|---|
| **What it captures** | HTTP request/response pairs between services | All `Activity` spans from registered sources |
| **Where it appears** | Sequence diagram arrows | Internal flow popups (when clicking an arrow) |
| **Granularity** | One entry per HTTP call | One entry per activity span (can be many per HTTP call) |
| **Configuration** | `TestTrackingMessageHandlerOptions` | `TracerProviderBuilder.AddSource()` + `AddTestTrackingExporter()` |
| **Required for diagrams** | Yes — core functionality | No — optional enhancement for internal flow |
