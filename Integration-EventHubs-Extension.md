# Integration: Azure Event Hubs Extension

Track **Azure Event Hubs** operations in your test diagrams using the `Kronikol.Extensions.EventHubs` NuGet package. This extension wraps `EventHubProducerClient` and `EventHubConsumerClient` to intercept send/receive operations.

> **Using a shared library or abstraction layer?** If your code doesn't use the Event Hubs SDK directly — e.g. it goes through MassTransit, a shared messaging library, or a custom abstraction — see the [[MassTransit Extension|Integration-MassTransit-Extension]] or [[Tracking Custom Dependencies]] for alternative approaches including `MessageTracker` and `TrackingProxy<T>`.

## Installation

```
dotnet add package Kronikol.Extensions.EventHubs
```

## Client versions

The package asks for `Azure.Messaging.EventHubs` 5.6.0 or later, so a suite can pin whichever 5.x from 5.6.0 its
application ships with. The package's own suite runs on the newest 5.x, and in CI on 5.6.0 as well. A project that
takes the client only through this package resolves 5.6.0; reference the client yourself for a newer one. The floor is
5.6.0 because the tracking clients take the `Identifier` of the clients they wrap, which 5.6.0 added (see Wrapper
Classes).

## Quick Start

### DI Decoration (Recommended — Zero Prod Changes)

> **v2.27.14+** Use the built-in DI extension methods. They automatically resolve `IHttpContextAccessor` from DI.

```csharp
// In your test's ConfigureTestServices:
services.AddEventHubsTestTracking(options =>
{
    options.ServiceName = "EventHubs";
    options.CallerName = "OrdersApi";
    options.Verbosity = EventHubsTrackingVerbosity.Detailed;
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

This decorates both `EventHubProducerClient` and `EventHubConsumerClient` registrations. You can also decorate them individually:

```csharp
services.AddEventHubsProducerTestTracking(options => { /* ... */ });
services.AddEventHubsConsumerTestTracking(options => { /* ... */ });
```

Uses `DecorateAll<EventHubProducerClient>` / `DecorateAll<EventHubConsumerClient>` internally and preserves the original service lifetime. **No changes to production code required.**

> **Note:** `TrackingEventHubProducerClient` now inherits from `EventHubProducerClient`. The base class properties (`EventHubName`, `FullyQualifiedNamespace`, `IsClosed`) are not virtual in the Azure SDK and are accessed via `new` shadowing — they work correctly when accessed through the tracking type directly, but may throw if accessed through a polymorphic `EventHubProducerClient` reference with no underlying connection. The virtual methods (`SendAsync`, `CreateBatchAsync`, `CloseAsync`, etc.) work correctly in all scenarios.

### Manual Wrapping

```csharp
using Azure.Messaging.EventHubs.Producer;
using Kronikol.Extensions.EventHubs;

var options = new EventHubsTrackingOptions
{
    ServiceName = "EventHubs",
    CallerName = "OrdersApi",
    Verbosity = EventHubsTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = () => (TestContext.CurrentTestName, TestContext.CurrentTestId)
};

var innerClient = new EventHubProducerClient(connectionString, eventHubName);
var producer = new TrackingEventHubProducerClient(innerClient, options);

await producer.SendAsync(new[] { new EventData("order-created") });
```

## How It Works

Azure Event Hubs uses AMQP internally and does **not** expose an HTTP `DelegatingHandler` pipeline. Like the Service Bus and Pub/Sub extensions, this extension uses the **wrapper/decorator pattern** — standalone classes that wrap the SDK client and intercept method calls.

The `EventHubsTracker` (central logging helper) logs a send, a read and a delivery as `RequestResponseMetaType.Event`, and every other call as `Default`. See [Event-Annotations](Event-Annotations).

## Supported Operations

| Operation | Enum Value | Source |
|-----------|-----------|--------|
| Send | `EventHubsOperation.Send` | Single event via `SendAsync` |
| SendBatch | `EventHubsOperation.SendBatch` | Multiple events via `SendAsync` |
| CreateBatch | `EventHubsOperation.CreateBatch` | No wrapper logs it: `CreateBatchAsync` delegates untracked. Call `EventHubsTracker` by hand |
| ReadEvents | `EventHubsOperation.ReadEvents` | `ReadEventsAsync` |
| ReadEventsFromPartition | `EventHubsOperation.ReadEventsFromPartition` | `ReadEventsFromPartitionAsync` |
| GetPartitionIds | `EventHubsOperation.GetPartitionIds` | No wrapper logs it: `GetPartitionIdsAsync` delegates untracked. Call `EventHubsTracker` by hand |
| GetEventHubProperties | `EventHubsOperation.GetEventHubProperties` | No wrapper logs it: call `EventHubsTracker` by hand |
| GetPartitionProperties | `EventHubsOperation.GetPartitionProperties` | No wrapper logs it: call `EventHubsTracker` by hand |
| StartProcessing | `EventHubsOperation.StartProcessing` | No wrapper logs it: call `EventHubsTracker` by hand |
| StopProcessing | `EventHubsOperation.StopProcessing` | No wrapper logs it: call `EventHubsTracker` by hand |
| ProcessEvent | `EventHubsOperation.ProcessEvent` | No wrapper logs it: call `EventHubsTracker` by hand from an event handler |

## Wrapper Classes

### TrackingEventHubProducerClient

Wraps `EventHubProducerClient`:
- `SendAsync(IEnumerable<EventData>)`: tracks single and batch sends
- `SendAsync(IEnumerable<EventData>, SendEventOptions)`: tracks with the partition
- `SendAsync(EventDataBatch)`: tracks batch sends
- `CreateBatchAsync()`: delegates without tracking
- `CloseAsync()` and `DisposeAsync()`: close the client it wraps, untracked
- `Inner` property for direct access to the underlying client

### TrackingEventHubConsumerClient

Wraps `EventHubConsumerClient`:
- `ReadEventsAsync()`, with options, or from the earliest event: logs the request when the read starts, yields the
  events, and logs the response when the read ends, when its caller leaves it, or when it fails, with the failure's
  message
- `ReadEventsFromPartitionAsync()`: the same, with the partition ID
- `GetPartitionIdsAsync()`: delegates directly
- `CloseAsync()` and `DisposeAsync()`: close the client it wraps, untracked
- `Inner` property for direct access

The SDK clients' names, `Identifier` and `IsClosed` are not virtual. From 5.27.3 each wrapper derives from a client built
with the names and identifier of the client it wraps, which never connects and is closed with it, so a wrapper held as
`EventHubProducerClient` or `EventHubConsumerClient`, as dependency injection hands it out, answers as the client it
wraps.

## Verbosity Levels

### `EventHubsTrackingVerbosity.Summarised`

- **Label**: Operation name (e.g. `Send`)
- **Content**: Omitted
- **URI**: `eventhubs:///hub-name`

### `EventHubsTrackingVerbosity.Detailed`

- **Label**: Contextual (e.g. `Send → telemetry`, `Read ← telemetry[2]`)
- **Content**: Event body included
- **URI**: `eventhubs:///hub-name/partition-id` when applicable

### `EventHubsTrackingVerbosity.Raw`

- **Label**: Full details (e.g. `Send hub=telemetry partition=1 count=3`)
- **Content**: Full event data; a read's response shows how many events it read (`Events: 3`), for a read from one
  partition as for a read from all (from 5.27.3)
- **URI**: `eventhubs:///hub-name/partition-id`

## Configuration Options

```csharp
new EventHubsTrackingOptions
{
    ServiceName = "EventHubs",
    CallerName = "OrdersApi",
    Verbosity = EventHubsTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = () => (testName, testId),
}
```

### `EventHubsTrackingOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"EventHubs"` | Display name in diagrams for the Event Hubs service |
| `CallerName` | `string` | `"Caller"` | Calling service name in diagrams |
| `Verbosity` | `EventHubsTrackingVerbosity` | `Detailed` | Verbosity level (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Required: provides test context for log correlation |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Event Hubs package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. Auto-resolved by DI extensions (v2.26.3+). See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] |
| `SetupVerbosity` | `EventHubsTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `EventHubsTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |
| `PropagateTestIdentity` | `bool` | `true` | When `true`, producers inject `kronikol-test-name` / `kronikol-test-id` into `EventData.Properties` and consumers extract them to establish `TestIdentityScope`. See [[Background Thread Correlation › Solution 1b: Automatic Message Header Propagation (v2.34.0+)|Background-Thread-Correlation#solution-1b-automatic-message-header-propagation-v2340]] |
| `AutoCorrelateOnConsume` | `bool` | `true` | When `true`, consumed events auto-populate `TestCorrelationStore` for parallel-safe background thread correlation |

> **v2.23.0+ Dual-Resolution:** `EventHubsTracker` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter for resolving test identity from HTTP request headers when running inside the SUT's request pipeline. **v2.26.3+:** Set `HttpContextAccessor` on `EventHubsTrackingOptions` instead — the tracker reads it automatically. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

## ITrackingComponent

`EventHubsTracker` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry`. This provides:

- `ComponentName`: `"EventHubsTracker ({ServiceName})"`
- `WasInvoked`: `true` after first operation
- `InvocationCount`: Total operations tracked

## URI Scheme

```
eventhubs:///telemetry          (hub-level operations)
eventhubs:///telemetry/2        (partition-specific operations)
```

---

## Test Identity Propagation (v2.34.0+)

When your application processes Event Hubs events on background threads (e.g. inside an `EventProcessorClient`), the test framework's `TestContext` is unavailable. The extension solves this automatically via **EventData.Properties propagation**.

### How It Works

1. **Producer side:** `TrackingEventHubProducerClient` injects `kronikol-test-name` and `kronikol-test-id` into each event's `Properties` dictionary before sending.
2. **Consumer side:** `TrackingEventHubConsumerClient` reads these properties from each received event and calls `TestIdentityScope.SetFromMessage()`.
3. **All subsequent tracking** within the event handler resolves to the originating test.

### Disabling Propagation

```csharp
var options = new EventHubsTrackingOptions
{
    PropagateTestIdentity = false,
    // ...
};
```

See [[Background Thread Correlation › Solution 1b: Automatic Message Header Propagation (v2.34.0+)|Background-Thread-Correlation#solution-1b-automatic-message-header-propagation-v2340]] for the full architecture overview.

## A call that fails

A send or a read that throws is answered `!` and the exception's type, with its message chain in `error`, and keeps the message as its note (5.34.3, #232); before, it had no status, as a success has none. A read whose reader cannot be made, as the inner `ReadEventsAsync` throws when it is called, is answered too, where it had no answer. History's older rules still read the call as the release before recorded it, so a suite that upgrades reads no change there ([[Cross-Run History]]).

## See Also

- [[Integration: ServiceBus Extension|Integration-ServiceBus-Extension]]
- [[Integration: PubSub Extension|Integration-PubSub-Extension]]
- [[Integration: SQS Extension|Integration-SQS-Extension]]
