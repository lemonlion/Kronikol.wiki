The `Kronikol.Extensions.MassTransit` package adds MassTransit message tracking to your test diagrams. Send, Publish, and Consume operations appear as classified events in your sequence diagrams — showing the complete message flow across your services.

Because MassTransit is transport-agnostic, this single extension covers **RabbitMQ**, **Azure Service Bus**, **Amazon SQS**, and all other MassTransit-supported transports.

> **Using a custom messaging abstraction on top of MassTransit?** If your code doesn't call `ISendEndpointProvider`, `IPublishEndpoint`, or consume via MassTransit consumers directly — e.g. it goes through a shared messaging library or custom abstraction that wraps MassTransit — this extension's observers should still fire automatically since they hook into the MassTransit pipeline. If they don't (e.g. your abstraction bypasses MassTransit entirely), see [[Tracking Custom Dependencies]] for alternative approaches including `MessageTracker` and `TrackingProxy<T>`.

---

## How It Works

MassTransit provides observer interfaces (`ISendObserver`, `IPublishObserver`, `IConsumeObserver`) that fire on every message operation. The extension implements these observers to capture and classify each operation, then logs it to `RequestResponseLogger`: a send, a publish and a consume with `MetaType.Event`, and a fault with `MetaType.Default`, as it holds an exception and no message (since 5.28.1).

A central `MassTransitTracker` (implementing `ITrackingComponent`) handles all logging. The three observer classes are thin adapters that extract context properties and delegate to the tracker.

---

## Install

```bash
dotnet add package Kronikol.Extensions.MassTransit
```

---

## Client versions

The package asks for `MassTransit` 9.0.0 or later, so a suite can pin whichever 9.x from 9.0.0 its application ships
with. The package's own suite runs on the newest 9.x, and in CI on 9.0.0 as well. A project that takes the client only
through this package resolves 9.0.0; reference the client yourself for a newer one. The floor is 9.0.0, the first of the
major, where the suite passes. Before 5.27.12 the package asked for 9.1.0.

## Verbosity Levels

| Level | Method shown | URI shown | Headers | Message body |
|---|---|---|---|---|
| **Raw** | `Send OrderCreated → rabbitmq://localhost/orders` | Transport URI | N/A | Full JSON |
| **Detailed** | `Send OrderCreated` | `masstransit:///orders-queue` | N/A | Full JSON |
| **Summarised** | `→ OrderCreated` (send/publish) or `← OrderCreated` (consume) | `masstransit:///OrderCreated` | N/A | None |

The default is **Detailed**.

### Diagram Label Examples

| Operation | Raw | Detailed | Summarised |
|---|---|---|---|
| Send message | `Send OrderCreated → rabbitmq://localhost/orders` | `Send OrderCreated` | `→ OrderCreated` |
| Publish event | `Publish UserRegistered → rabbitmq://localhost/events` | `Publish UserRegistered` | `→ UserRegistered` |
| Consume message | `Consume OrderCreated → rabbitmq://localhost/orders` | `Consume OrderCreated` | `← OrderCreated` |
| Send fault | `SendFault OrderCreated → rabbitmq://localhost/orders` | `Send Fault OrderCreated` | `SendFault` |

---

## Classified Operations

| Operation | Trigger |
|---|---|
| `Send` | `ISendObserver.PostSend` |
| `Publish` | `IPublishObserver.PostPublish` |
| `Consume` | `IConsumeObserver.PostConsume` |
| `SendFault` | `ISendObserver.SendFault` |
| `PublishFault` | `IPublishObserver.PublishFault` |
| `ConsumeFault` | `IConsumeObserver.ConsumeFault` |

---

## Setup

### Option A: Bus Configuration Extension (Recommended)

```csharp
services.AddMassTransit(cfg =>
{
    cfg.UsingRabbitMq((ctx, rabbit) =>
    {
        rabbit.WithTestTracking(new MassTransitTrackingOptions
        {
            ServiceName = "RabbitMQ",
            CallerName = "My API",
            Verbosity = MassTransitTrackingVerbosity.Detailed,
            CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
        });

        rabbit.ConfigureEndpoints(ctx);
    });
});
```

`WithTestTracking` connects all three observers (send, publish, consume) to the bus and returns a `MassTransitTracker` instance.

### Option B: With Azure Service Bus Transport

```csharp
services.AddMassTransit(cfg =>
{
    cfg.UsingAzureServiceBus((ctx, sb) =>
    {
        sb.WithTestTracking(new MassTransitTrackingOptions
        {
            ServiceName = "ServiceBus",
            CallerName = "My API",
            CurrentTestInfoFetcher = () => /* ... */
        });

        sb.ConfigureEndpoints(ctx);
    });
});
```

### Option C: With In-Memory Transport (Test Harness)

```csharp
services.AddMassTransit(cfg =>
{
    cfg.UsingInMemory((ctx, mem) =>
    {
        mem.WithTestTracking(new MassTransitTrackingOptions
        {
            ServiceName = "MessageBus",
            CallerName = "My API",
            CurrentTestInfoFetcher = () => /* ... */
        });

        mem.ConfigureEndpoints(ctx);
    });
});
```

### Option D: Manual Observer Registration

If you need more control:

```csharp
var options = new MassTransitTrackingOptions
{
    ServiceName = "RabbitMQ",
    CallerName = "My API",
    CurrentTestInfoFetcher = () => /* ... */
};

var tracker = new MassTransitTracker(options);

services.AddMassTransit(cfg =>
{
    cfg.UsingRabbitMq((ctx, rabbit) =>
    {
        rabbit.ConnectSendObserver(new TrackingSendObserver(tracker, options));
        rabbit.ConnectPublishObserver(new TrackingPublishObserver(tracker, options));
        rabbit.ConnectConsumeObserver(new TrackingConsumeObserver(tracker, options));

        rabbit.ConfigureEndpoints(ctx);
    });
});
```

---

## Configuration Reference

### `MassTransitTrackingOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"MassTransit"` | The participant name shown in the diagram for the message bus |
| `CallerName` | `string` | `"Caller"` | The participant name shown for the service making/receiving messages |
| `Verbosity` | `MassTransitTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. **Required** — if `null`, messages are not logged |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the MassTransit package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. The package has no DI registration, so nothing resolves it for you: in a host, set it to the host's own accessor where you configure the bus. A sent or published message carries the scenario its send is recorded under. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] |
| `TrackSend` | `bool` | `true` | Whether to track `ISendObserver` events |
| `TrackPublish` | `bool` | `true` | Whether to track `IPublishObserver` events |
| `TrackConsume` | `bool` | `true` | Whether to track `IConsumeObserver` events |
| `LogMessageBody` | `bool` | `true` | Whether to serialize and include message bodies in diagrams |
| `LogFaults` | `bool` | `true` | Whether to log a fault record (an exception), which is a call, not an event. On a failed send it is the only record |
| `SetupVerbosity` | `MassTransitTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `MassTransitTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |
| `PropagateTestIdentity` | `bool` | `true` | When `true`, send/publish observers inject `kronikol-test-name` / `kronikol-test-id` into transport headers and consume observers extract them to establish `TestIdentityScope`. See [[Background Thread Correlation › Solution 1b: Automatic Message Header Propagation (v2.34.0+)|Background-Thread-Correlation#solution-1b-automatic-message-header-propagation-v2340]] |

> **v2.23.0+ Dual-Resolution:** `MassTransitTracker` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter for resolving test identity from HTTP request headers when running inside the SUT's request pipeline. **v2.26.3+:** Set `HttpContextAccessor` on `MassTransitTrackingOptions` instead — the tracker reads it automatically. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

### Selective Tracking

You can enable/disable individual observer types:

```csharp
new MassTransitTrackingOptions
{
    TrackSend = true,
    TrackPublish = true,
    TrackConsume = false,  // Don't track consumer side
    LogFaults = false       // Don't log fault records
}
```

---

## Message Direction

The extension correctly models message direction in diagrams:

- **Send/Publish** — Shown as outgoing from `CallerName` to `ServiceName`
- **Consume** — Shown as incoming: caller and service names are swapped so the arrow points from the bus to the consuming service

This means a publish followed by a consume will show the correct bidirectional flow in the sequence diagram.

---

## Invocation Validation

`MassTransitTracker` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry` on construction. At report generation time, unused components are automatically detected and surfaced as console warnings and in the diagnostic report (when `DiagnosticMode=true`). This never throws or fails tests.

See [[Diagnostics and Debugging]] for full details on the `TrackingComponentRegistry` API.

---

## Test Identity Propagation (v2.34.0+)

When your application consumes MassTransit messages on background threads, the test framework's `TestContext` is unavailable. The extension solves this automatically via **transport header propagation**.

### How It Works

1. **Send/Publish side:** `TrackingSendObserver` and `TrackingPublishObserver` inject `kronikol-test-name` and `kronikol-test-id` into transport headers via `context.Headers.Set()` in `PreSend`/`PrePublish`.
2. **Consume side:** `TrackingConsumeObserver` reads these headers via `context.Headers.Get<string>()` in `PreConsume` and calls `TestIdentityScope.SetFromMessage()`.
3. **All subsequent tracking** within the consumer resolves to the originating test.

### Disabling Propagation

```csharp
var options = new MassTransitTrackingOptions
{
    PropagateTestIdentity = false,
    // ...
};
```

See [[Background Thread Correlation › Solution 1b: Automatic Message Header Propagation (v2.34.0+)|Background-Thread-Correlation#solution-1b-automatic-message-header-propagation-v2340]] for the full architecture overview.

## A call that fails

A send, a publish or a consume that faults is drawn as a second call, `Send Fault {T}`, `Publish Fault {T}` or `Consume Fault {T}`, with the status `Fault` and the exception's message as its request. From 5.34.3 its answer carries the message chain in `error` as well, the reason every failed answer has (#232).
