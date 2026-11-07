## MediatR Extension (`Kronikol.Extensions.MediatR`)

The MediatR extension tracks `IMediator.Send()`, `Publish()`, and `CreateStream()` calls in your test diagrams, showing CQRS command/query interactions as sequence diagram arrows with the handler type name as the label.

> **Do you need this?** Probably not. MediatR dispatches are **in-process** calls — they don't cross a service boundary. Without this extension, your WebApplicationFactory tests already capture all the external interactions (HTTP, database, cache, messaging) that produce meaningful diagram arrows. MediatR handler execution also appears in **Internal Flow popups** automatically if you have OpenTelemetry tracing with an `ActivitySource` on your handlers. This extension is only useful when you want to **explicitly show the CQRS dispatch layer** as a separate participant in sequence diagrams — e.g. to document which commands/queries each API endpoint triggers.

> **Using a custom abstraction over MediatR?** If your code doesn't call `IMediator` directly — e.g. it goes through a shared CQRS library or custom dispatch interface — this extension's pipeline behaviour should still fire automatically since it hooks into MediatR's pipeline. If it doesn't, see [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()` and `TrackingProxy<T>`.

### Installation

```
dotnet add package Kronikol.Extensions.MediatR
```

Requires [MediatR](https://www.nuget.org/packages/MediatR) 12.x or later.

---

## Client versions

The package asks for `Microsoft.Extensions.DependencyInjection.Abstractions` 10.0.0 or later, so a suite can pin whichever 10.x its application ships with. The package's own suite runs on the newest 10.x, and in CI on 10.0.0 as well. A project that takes it only through this package resolves 10.0.0; reference it yourself for a newer one. The floor is 10.0.0, the first release of the major, where the suite passes; before 5.27.10 it was 10.0.7, which the Kronikol core's `Microsoft.AspNetCore.Mvc.Testing` asked for.

It asks for `MediatR` 14.0.0 or later, the first release of the major, where the suite passes, and the suite runs on the newest 14.x, and in CI on 14.0.0 as well. Before 5.27.12 it asked for 14.1.0.

## Quick Start

In your test's `WebApplicationFactory` configuration:

```csharp
builder.ConfigureTestServices(services =>
{
    services.TrackMediatorForDiagrams(new MediatorTrackingOptions
    {
        ServiceName = "Application",
        CurrentTestInfoFetcher = () => (testName, testId)
    });
});
```

This replaces the `IMediator` and `ISender` registrations with `TrackingProxy` wrappers. Every `Send()`, `Publish()`, and `CreateStream()` call is logged as a diagram interaction.

---

## API Reference

### `TrackMediatorForDiagrams`

```csharp
services.TrackMediatorForDiagrams(new MediatorTrackingOptions
{
    ServiceName = "Application",          // Participant name in diagrams (default: "Application")
    CallerName = "API",           // Caller participant name (default: "Caller")
    ActivitySourceName = "MyApi.CQRS",    // Optional: creates OTel spans for internal flow
    LogMode = TrackingLogMode.Deferred,   // Immediate or Deferred (default: Immediate)
    CurrentTestInfoFetcher = () => ...,   // Test context fetcher
    SerializerOptions = new TrackingSerializerOptions { MaxDepth = 3 }
});
```

### How It Works

1. Finds the existing `IMediator` registration in the service collection
2. Stores it as a separate internal registration
3. Replaces `IMediator` with a factory that resolves the real mediator, then wraps it in a `TrackingProxy<IMediator>`
4. Also replaces `ISender` to point at the tracked `IMediator` (since `IMediator` extends `ISender`)

---

## Configuration Options

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"Application"` | Target participant name in diagrams |
| `CallerName` | `string` | `"Caller"` | Calling participant name in diagrams |
| `ActivitySourceName` | `string?` | `null` | When set, creates OTel `Activity` spans for each mediator call. After an awaited call, the caller's `Activity.Current` is what it was before it (4.16.1; before, the call's span stayed current in the caller's flow and parented the caller's next call) |
| `LogMode` | `TrackingLogMode` | `Immediate` | `Immediate` for test-thread calls; `Deferred` for SUT-thread calls |
| `CurrentTestInfoFetcher` | `Func<(string, string)>?` | `null` | Provides current test name and ID. Required for `Immediate` mode. |
| `SerializerOptions` | `TrackingSerializerOptions?` | `null` | Controls serialisation of command/query objects and results |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | 4.11.0+. Resolves the scenario from the test-tracking request headers when a request or notification is sent inside a host's request pipeline. In a host, leave it null: `TrackMediatorForDiagrams` takes these options before the host's services are built, and uses the container's accessor, the host's own, when this is null. ASP.NET Core fills an accessor only in a host that registers one (`AddHttpContextAccessor()`, which `TrackDependenciesForDiagrams` calls). Set it to read the headers through another accessor |

> **v2.23.0+ Auto-Resolution:** `TrackMediatorForDiagrams` passes `MediatorTrackingOptions.HttpContextAccessor` (4.11.0+), or else the `IHttpContextAccessor` it resolves from DI (if available), to the underlying `TrackingProxy<IMediator>`. This enables dual-resolution of test identity — HTTP headers are tried first, then `CurrentTestInfoFetcher`. No explicit parameter needed. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

---

## Example Diagram Output

With MediatR tracking enabled, a test that calls:

```csharp
await client.PostAsJsonAsync("/api/orders", orderRequest);
```

Where the API handler does:

```csharp
var result = await mediator.Send(new CreateOrderCommand(request));
```

Produces a sequence diagram showing:

```
Tests  ──────────────────►  Order Service     (POST /api/orders)
Order Service  ──────────►  Application       (IMediator/Send)
Application  ──────────────  Order Service     (200 OK)
Order Service  ──────────────  Tests           (201 Created)
```

The request content shows the serialised `CreateOrderCommand`, and the response content shows the serialised result.

---

## Deferred Mode for WebApplicationFactory

When MediatR runs on the SUT's thread (inside `WebApplicationFactory`), use `Deferred` log mode with a `DeferredLogFlushHandler`:

```csharp
builder.ConfigureTestServices(services =>
{
    services.TrackMediatorForDiagrams(new MediatorTrackingOptions
    {
        ServiceName = "Application",
        LogMode = TrackingLogMode.Deferred
    });
});

// The DeferredLogFlushHandler will flush pending logs after each HTTP response
var client = factory.CreateTestTrackingClient(options, new DeferredLogFlushHandler(options));
```

See [[Integration DispatchProxy Extension › Log Modes|Integration-DispatchProxy-Extension#log-modes]] for more details on Immediate vs Deferred modes.

---

## Combining with Other Tracking

MediatR tracking works alongside all other tracking mechanisms:

- **HTTP tracking** (`TestTrackingMessageHandler`) — Tracks HTTP calls between services
- **CosmosDB tracking** (`CosmosTrackingMessageHandler`) — Tracks database operations
- **Redis tracking** (`RedisTrackingDatabase`) — Tracks cache operations
- **Custom tracking** (`RequestResponseLogger.LogPair()`) — Tracks any other dependency

Each tracking mechanism produces its own arrows in the sequence diagram, building a complete picture of the test's interactions.

## A call that fails

A request whose handler throws is answered with the exception's type behind a bang (`!InvalidOperationException`) and its message chain in `error`, where it was a `500` no service sent (5.34.3, #232), and the sender gets the exception the handler threw, with its stack. A stream (`CreateStream`) is answered when it ends, `N items` or the failure that ended it, where it was answered `200` as soon as it was returned. History's older rules still read the call as the release before recorded it, so a suite that upgrades reads no change there ([[Cross-Run History]]).
