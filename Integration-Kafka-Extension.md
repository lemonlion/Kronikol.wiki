The `Kronikol.Extensions.Kafka` package adds Apache Kafka produce and consume tracking to your test diagrams. Every produce and consume operation appears as a classified event in your sequence diagrams — showing the complete message flow through Kafka topics.

> **Using a shared library or abstraction layer?** If your code doesn't use the Confluent.Kafka SDK directly — e.g. it goes through MassTransit, a shared messaging library, or a custom abstraction — see the [[MassTransit Extension|Integration-MassTransit-Extension]] or [[Tracking Custom Dependencies]] for alternative approaches including `MessageTracker` and `TrackingProxy<T>`. A library that builds its producers with `DependentProducerBuilder` is covered by build interception from 4.17.0 ([[Dependent Producers|Integration-Kafka-Extension#dependent-producers]]), and a decorator of a library's own client can track it with `KafkaTracker.TrackProduce` and `TrackConsume` ([[Decorating Your Own Kafka Client|Integration-Kafka-Extension#decorating-your-own-kafka-client]]).

---

## How It Works

The extension provides wrapper classes around Confluent.Kafka's `IProducer<TKey,TValue>` and `IConsumer<TKey,TValue>` interfaces. The wrappers intercept produce and consume calls, classify the operation, and log it to `RequestResponseLogger`: a produce and a consume with `MetaType.Event`, and a subscription, a commit, a flush or a transaction call, which move no message, with `MetaType.Default` (since 5.28.1; see [Event-Annotations](Event-Annotations)).

A central `KafkaTracker` (implementing `ITrackingComponent`) handles all logging. The two wrapper classes extract topic, partition, and offset details and delegate to the tracker.

---

## Install

```bash
dotnet add package Kronikol.Extensions.Kafka
```

---

## Client versions

The package asks for `Confluent.Kafka` 2.2.0 or later, so a suite can pin whichever 2.x its application ships with.
The package's own suites run on the newest 2.x, and in CI on 2.2.0 as well. A project that takes the client only
through this package resolves 2.2.0; reference the client yourself for a newer one. The floor is 2.2.0 because the
`IConsumer` of 2.1.0 and 2.1.1 declares a member, `PositionTopicPartitionOffset`, that the tracking consumer does not
implement.

## Verbosity Levels

| Level | Method shown | URI shown | Message content |
|---|---|---|---|
| **Raw** | `ProduceAsync orders-topic[2]@42` | `kafka:///orders-topic/2@42` | Value as the body, key and headers ([[Message Content|Integration-Kafka-Extension#message-content]]) |
| **Detailed** | `Produce → orders-topic` | `kafka:///orders-topic` | Value as the body, key and headers |
| **Summarised** | `Produce` | `kafka:///` | None |

The default is **Detailed**.

### Diagram Label Examples

| Operation | Raw | Detailed | Summarised |
|---|---|---|---|
| Produce (async) | `ProduceAsync orders-topic[2]@42` | `Produce → orders-topic` | `Produce` |
| Produce (sync) | `Produce orders-topic[0]@10` | `Produce → orders-topic` | `Produce` |
| Consume | `Consume orders-topic[0]@42` | `Consume ← orders-topic` | `Consume` |
| Subscribe | `Subscribe orders-topic` | `Subscribe orders-topic` | `Subscribe` |
| Unsubscribe | `Unsubscribe` | `Unsubscribe` | `Unsubscribe` |
| Commit | `Commit` | `Commit` | `Commit` |
| Flush | `Flush` | `Flush` | `Flush` |
| InitTransactions | `InitTransactions` | `InitTransactions` | `Init Txn` |
| BeginTransaction | `BeginTransaction` | `BeginTransaction` | `Begin Txn` |
| CommitTransaction | `CommitTransaction` | `CommitTransaction` | `Commit Txn` |
| AbortTransaction | `AbortTransaction` | `AbortTransaction` | `Abort Txn` |
| SendOffsetsToTransaction | `SendOffsetsToTransaction` | `SendOffsetsToTransaction` | `Send Offsets` |

---

## Classified Operations

| Operation | Trigger | Default |
|---|---|---|
| `ProduceAsync` | `IProducer.ProduceAsync` | Tracked |
| `Produce` | `IProducer.Produce`, with or without a delivery handler: logged when the delivery report arrives, or at the call, without a partition or offset, when the producer's delivery reports are off (4.16.2+) | Tracked |
| `Consume` | `IConsumer.Consume` (non-null, non-EOF result) | Tracked |
| `Subscribe` | `IConsumer.Subscribe` | Opt-in (`TrackSubscribe`) |
| `Unsubscribe` | `IConsumer.Unsubscribe` | Opt-in (`TrackUnsubscribe`) |
| `Commit` | `IConsumer.Commit` (all 3 overloads) | Opt-in (`TrackCommit`) |
| `Flush` | `IProducer.Flush` (both overloads) | Opt-in (`TrackFlush`) |
| `InitTransactions` | `IProducer.InitTransactions` | Opt-in (`TrackTransactions`) |
| `BeginTransaction` | `IProducer.BeginTransaction` | Opt-in (`TrackTransactions`) |
| `CommitTransaction` | `IProducer.CommitTransaction` (both overloads) | Opt-in (`TrackTransactions`) |
| `AbortTransaction` | `IProducer.AbortTransaction` (both overloads) | Opt-in (`TrackTransactions`) |
| `SendOffsetsToTransaction` | `IProducer.SendOffsetsToTransaction` | Opt-in (`TrackTransactions`) |

---

## Setup

### Option A: Wrap the Producer

```csharp
var producerBuilder = new ProducerBuilder<string, string>(config);
var innerProducer = producerBuilder.Build();

var options = new KafkaTrackingOptions
{
    ServiceName = "Kafka",
    CallerName = "My API",
    Verbosity = KafkaTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

var tracker = new KafkaTracker(options);
var producer = new TrackingKafkaProducer<string, string>(innerProducer, tracker, options);
```

### Option B: Wrap the Consumer

```csharp
var consumerBuilder = new ConsumerBuilder<string, string>(config);
var innerConsumer = consumerBuilder.Build();

var tracker = new KafkaTracker(options);
var consumer = new TrackingKafkaConsumer<string, string>(innerConsumer, tracker, options);
```

### Option C: Share a Tracker Across Producer and Consumer

```csharp
var options = new KafkaTrackingOptions
{
    ServiceName = "Kafka",
    CallerName = "My API",
    CurrentTestInfoFetcher = () => /* ... */
};

var tracker = new KafkaTracker(options);

var producer = new TrackingKafkaProducer<string, string>(innerProducer, tracker, options);
var consumer = new TrackingKafkaConsumer<string, string>(innerConsumer, tracker, options);
```

A single `KafkaTracker` instance can be shared across multiple producers and consumers. It handles concurrent access safely.

### Option D: DI Registration

> **v2.23.11+ Recommended:** Use the built-in DI extension methods shown below. They automatically resolve `IHttpContextAccessor` from DI and handle the dual-resolution test identity pattern.

```csharp
// In your test's ConfigureTestServices:

// Decorate existing IProducer<TKey,TValue> registrations with tracking:
services.AddKafkaProducerTestTracking<string, string>(options =>
{
    options.ServiceName = "Kafka";
    options.CallerName = "My API";
    options.Verbosity = KafkaTrackingVerbosity.Detailed;
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});

// Decorate existing IConsumer<TKey,TValue> registrations with tracking:
services.AddKafkaConsumerTestTracking<string, string>(options =>
{
    options.ServiceName = "Kafka";
    options.CallerName = "My API";
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

These methods use `DecorateAll<T>` internally — they find all existing registrations of `IProducer<TKey,TValue>` (or `IConsumer<TKey,TValue>`), replace each with a tracking wrapper, and preserve the original service lifetime. No-op if no matching registrations exist.

**Tip:** If your service code runs inside the SUT's request pipeline (via `WebApplicationFactory`), the tracker automatically resolves test identity from HTTP request headers first, then falls back to `CurrentTestInfoFetcher`. You can simplify this with `TestInfoResolver.CreateHttpFallbackFetcher()`:

```csharp
services.AddKafkaProducerTestTracking<string, string>(options =>
{
    options.ServiceName = "Kafka";
    options.CallerName = "My API";
    // No need for manual httpContext dance — the tracker handles this automatically
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

#### Manual DI Registration (Advanced)

If you need more control (e.g. shared trackers, custom wiring), you can register manually:

```csharp
// In your test's ConfigureTestServices:
var kafkaOptions = new KafkaTrackingOptions
{
    ServiceName = "Kafka",
    CallerName = "My API",
    CurrentTestInfoFetcher = () => /* ... */
};

services.AddSingleton(sp => new KafkaTracker(kafkaOptions, sp.GetService<IHttpContextAccessor>()));

services.AddSingleton<IProducer<string, string>>(sp =>
{
    var tracker = sp.GetRequiredService<KafkaTracker>();
    var inner = new ProducerBuilder<string, string>(config).Build();
    return new TrackingKafkaProducer<string, string>(inner, tracker, kafkaOptions);
});
```

Give the wrapper the same options as the tracker: the wrapper reads its own for the message content, the identity headers and correlation, so a fresh `KafkaTrackingOptions` there ignores what the tracker was configured with.

---

## Configuration Reference

### `KafkaTrackingOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"Kafka"` | The participant name shown in the diagram for the Kafka broker |
| `CallerName` | `string` | `"Caller"` | The participant name shown for the service producing/consuming messages |
| `Verbosity` | `KafkaTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. The request headers come first when `HttpContextAccessor` sees a request |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Kafka package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `TrackProduce` | `bool` | `true` | Whether to track produce operations |
| `TrackConsume` | `bool` | `true` | Whether to track consume operations |
| `TrackSubscribe` | `bool` | `false` | Whether to track subscribe operations |
| `TrackUnsubscribe` | `bool` | `false` | Whether to track unsubscribe operations |
| `TrackCommit` | `bool` | `false` | Whether to track commit operations |
| `TrackFlush` | `bool` | `false` | Whether to track flush operations |
| `TrackTransactions` | `bool` | `false` | Whether to track transactional producer operations (`InitTransactions`, `BeginTransaction`, `CommitTransaction`, `AbortTransaction`, `SendOffsetsToTransaction`) |
| `LogMessageKey` | `bool` | `true` | Whether to include the message key in diagram content |
| `LogMessageValue` | `bool` | `true` | Whether to include the message value in diagram content |
| `SetupVerbosity` | `KafkaTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `KafkaTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |
| `PropagateTestIdentity` | `bool` | `true` | When `true`, producers inject `kronikol-test-name` / `kronikol-test-id` headers and consumers extract them to establish `TestIdentityScope`. See [[Background Thread Correlation › Solution 1b: Automatic Message Header Propagation (v2.34.0+)|Background-Thread-Correlation#solution-1b-automatic-message-header-propagation-v2340]] |
| `PropagateTraceContext` | `bool` | `true` | 4.17.0+. A produced message that carries no `traceparent` is given one naming `Activity.Current` (new ids, not sampled, when no span is current), so a consumer that parents on the message joins the producer's trace. Only where Kronikol's wrapper is the last before Confluent's own producer. See [[Trace Ids and traceparent|Integration-Kafka-Extension#trace-ids-and-traceparent]] |
| `TraceMessageProcessing` | `bool` | `false` | 4.18.0+. The wrappers trace message processing with no change to the consuming code: `Consume` returns with the message's `Kronikol.Kafka` span current and the consume open until the consumer's next call, and a produce runs under a `{topic} publish` span. Best effort; see [[Tracing Message Processing Without Code Changes|Integration-Kafka-Extension#tracing-message-processing-without-code-changes]] |
| `AutoCorrelateOnConsume` | `bool` | `true` | When `true`, consumed messages auto-populate `TestCorrelationStore` for parallel-safe background thread correlation |
| `ConsumeKeyExtractor` | `Func<string, string, string>?` | `null` | Optional custom key extractor for consume correlation |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | 4.11.0+. Resolves the scenario from the test-tracking request headers when a message is produced or consumed inside a host's request pipeline. Pass the host's own (`sp.GetService<IHttpContextAccessor>()`): ASP.NET Core fills an accessor only in a host that registers one (`AddHttpContextAccessor()`, which `TrackDependenciesForDiagrams` calls). An accessor passed to the `KafkaTracker` constructor or to `KafkaTrackingInterceptor` takes precedence, and the `Add*TestTracking` registrations use the container's when this is null. With `PropagateTestIdentity`, a message produced inside a scenario carries that scenario, the one its produce is recorded under, whichever thread the delivery report arrives on (4.16.2+); one produced outside any scenario carries none |

> **v2.23.0+ Dual-Resolution:** `KafkaTracker` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter. When provided, the tracker resolves test identity from HTTP request headers first (propagated by `TestTrackingMessageHandler` through the SUT pipeline), then falls back to `CurrentTestInfoFetcher`. This is essential when Kafka produce/consume operations are triggered inside the SUT's request pipeline via `WebApplicationFactory`, where the test framework's `AsyncLocal<T>` context is not available. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for full details and examples.

### Selective Tracking

You can enable/disable individual operation types:

```csharp
new KafkaTrackingOptions
{
    TrackProduce = true,
    TrackConsume = true,
    TrackSubscribe = true,       // Also show subscribe calls
    TrackUnsubscribe = true,     // Also show unsubscribe calls
    TrackCommit = true,          // Show offset commits
    TrackFlush = false,          // Don't track producer flushes
    TrackTransactions = true,    // Show exactly-once transaction lifecycle
    LogMessageKey = false        // Only show values, not keys
}
```

---

## Message Direction

The extension correctly models message direction in diagrams:

- **Produce** — Shown as outgoing from `CallerName` to `ServiceName`
- **Consume** — Shown as incoming: caller and service names are swapped so the arrow points from the Kafka broker to the consuming service

This means a produce followed by a consume will show the correct bidirectional flow in the sequence diagram.

---

## Message Content

From 4.17.0 a Kafka note shows a message the way an HTTP note shows a request: the value is the body, and the key and the message's headers are the entry's headers.

- **Value**: the body, when `LogMessageValue = true` (default). A JSON value is indented, offered the YAML view and read by `kronikol query` as an HTTP body is.
- **Key**: the entry's `kafka-key` header, when `LogMessageKey = true` (default). The note draws it first, on a line of its own (**Key** order-123), and keeps it in view when the header toggle hides the headers, as it does by default since 4.0.0.
- **Headers**: the message's own headers, drawn below the key in header ink and shown or hidden with the toggle. A produce records the headers the caller's message carried; a consume leaves out the `kronikol-*` headers Kronikol adds.
- **Summarised**: no body and no headers.

| Key or value | Written as |
|---|---|
| `string` | As it is |
| `byte[]` | As a binary HTTP body is: UTF-8 text unless the bytes are binary, else the JSON documents they hold, else `[binary content]` |
| A number, `bool`, `Guid`, `DateTime` or `DateTimeOffset` | Its invariant text, a date in the round-trip `O` format |
| A Google.Protobuf `IMessage` | Its JSON, from `JsonFormatter.Default` (found by reflection: the package takes no reference on Google.Protobuf) |
| Anything else | JSON, as the other trackers serialise an object |
| `null`, `Null` or `Ignore` | Nothing |

A header's value is its bytes as UTF-8 text when they decode as UTF-8, else `[binary content]`. The note cuts a key longer than 120 characters and draws its line breaks as spaces; the report's data keeps the key as it was.

A field of a JSON message is queryable as a request body's is:

```bash
kronikol query values <report> --service Kafka --request --path '$.Status'
```

A value cut at `RequestResponseLogger.MaxContentLength` is no longer JSON, so it gets no YAML view and `values` reads nothing from it, as for an HTTP body.

Before 4.17.0 the content was one line, `Key: order-123, Value: {"amount":99}`.

---

## Consumer Patterns

The extension supports all common Kafka consumer patterns:

### Simple Poll Loop

The most common pattern — call `Consume()` in a loop:

```csharp
while (!cancellationToken.IsCancellationRequested)
{
    var result = consumer.Consume(cancellationToken);
    // process result...
}
```

All three `Consume()` overloads (`int`, `TimeSpan`, `CancellationToken`) are tracked. Null results and partition EOF markers are automatically skipped.

### Consumer Group Lifecycle

Enable `TrackSubscribe`, `TrackUnsubscribe`, and `TrackCommit` to see the full consumer group lifecycle in your diagrams:

```csharp
new KafkaTrackingOptions
{
    TrackSubscribe = true,
    TrackUnsubscribe = true,
    TrackCommit = true,
    // ...
}
```

This will show:
1. `Subscribe orders-topic` — when the consumer joins the group
2. `Consume ← orders-topic` — for each message consumed
3. `Commit` — when offsets are committed
4. `Unsubscribe` — when the consumer leaves the group

### Manual Partition Assignment

If your code uses `Assign()` / `Seek()` instead of `Subscribe()`, the consume tracking still works. `Assign()`, `Seek()`, `Pause()`, and `Resume()` are delegated directly to the inner consumer without tracking (they are partition management, not message operations).

### Transactional Producer (Exactly-Once Semantics)

Enable `TrackTransactions` to see the full transactional lifecycle in your diagrams:

```csharp
new KafkaTrackingOptions
{
    TrackTransactions = true,
    // ...
}
```

This tracks all five transactional producer methods:

1. `InitTransactions` — initialises the transactional producer
2. `BeginTransaction` — starts a new transaction
3. `Produce → orders-topic` — messages within the transaction (always tracked via `TrackProduce`)
4. `SendOffsetsToTransaction` — commits consumer offsets as part of the transaction
5. `CommitTransaction` or `AbortTransaction` — completes the transaction

In Summarised mode, these appear as shortened labels: `Init Txn`, `Begin Txn`, `Commit Txn`, `Abort Txn`, `Send Offsets`.

---

## Internally-Built Consumers and Producers

Many Kafka consumers are built inside `BackgroundService.ExecuteAsync()` using `new ConsumerBuilder<TKey,TValue>(...).Build()` rather than resolved from DI. The standard `AddKafkaConsumerTestTracking` cannot decorate these because there is no `IConsumer` registration in the service collection.

Two additional approaches are provided for this scenario:

### Option E: Static Interceptor (`BuildTracked()` / `Tracked()`)

> **v2.27.9+** Built-in static interceptor with minimal production code change.

The `KafkaTrackingInterceptor` provides a global interception mechanism. In your test setup, enable tracking for the relevant type combination. In production code, replace `.Build()` with `.BuildTracked()` (one-token change per consumer creation site).

**Production code change** (one token):

```csharp
// Before:
using var consumer = new ConsumerBuilder<string, string>(consumerConfig)
    .SetKeyDeserializer(Deserializers.Utf8)
    .SetValueDeserializer(Deserializers.Utf8)
    .Build();

// After:
using var consumer = new ConsumerBuilder<string, string>(consumerConfig)
    .SetKeyDeserializer(Deserializers.Utf8)
    .SetValueDeserializer(Deserializers.Utf8)
    .BuildTracked();   // ← only change; no-op when interceptor is not active
```

**Test setup:**

```csharp
// In your test fixture or ConfigureTestServices:
KafkaTrackingInterceptor.EnableConsumerTracking<string, string>(options =>
{
    options.ServiceName = "Kafka Broker";
    options.CallerName = "My API";
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

The same pattern works for producers:

```csharp
// Production code:
using var producer = new ProducerBuilder<string, string>(config).BuildTracked();

// Test setup:
KafkaTrackingInterceptor.EnableProducerTracking<string, string>(options => { /* ... */ });
```

**Alternatively**, if you cannot change the `.Build()` call, you can wrap an already-built consumer or producer using the `.Tracked()` extension method:

```csharp
var consumer = existingConsumerBuilder.Build().Tracked();
```

**Cleanup:** Call `KafkaTrackingInterceptor.Reset()` in test teardown (e.g. `Dispose()`) to clear all global state between tests.

> **Note:** `BuildTracked()` / `Tracked()` are no-ops when the interceptor is not active — in production there is zero overhead. The interceptor prevents double-wrapping: calling `.Tracked()` on an already-tracked consumer returns the same instance.

### Option F: Consumer / Producer Factory

> **v2.27.9+** Factory interfaces for DI-based consumer/producer creation.

If you prefer a clean DI-based approach, the extension provides factory interfaces that standardise how consumers and producers are created:

- `IKafkaConsumerFactory<TKey, TValue>` — creates `IConsumer<TKey, TValue>` from a `ConsumerConfig` configuration action
- `IKafkaProducerFactory<TKey, TValue>` — creates `IProducer<TKey, TValue>` from a `ProducerConfig` configuration action

**Production code change** (inject factory):

```csharp
public class ReportingKafkaConsumerService(
    IKafkaConsumerFactory<string, string> consumerFactory, // ← inject factory
    IOptions<KafkaConfig> kafkaOptions) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // ... build config ...

        using var consumer = consumerFactory.Create(config =>
        {
            config.BootstrapServers = kafkaConfig.BootstrapServers;
            config.GroupId = "my-group";
            // ... other config ...
        });

        consumer.Subscribe(topic);
        // ... consume loop unchanged ...
    }
}
```

**Test setup:**

```csharp
// In your test's ConfigureTestServices:
services.AddKafkaConsumerFactoryTestTracking<string, string>(options =>
{
    options.ServiceName = "Kafka Broker";
    options.CallerName = "My API";
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

This method:
1. Registers a default `KafkaConsumerFactory<TKey,TValue>` if none exists
2. Decorates it with `TrackingKafkaConsumerFactory<TKey,TValue>` (via `DecorateAll`)
3. Every consumer created through the factory is automatically a `TrackingKafkaConsumer`

The equivalent producer factory method is `AddKafkaProducerFactoryTestTracking<TKey, TValue>()`.

> **Tip:** If your code already has its own factory (e.g. `IProducerFactory`), you can keep using it and `DecorateAll` to wrap it with tracking — the built-in factory is just a convenience for codebases that don't have one yet.

### Choosing an Approach

| Approach | Production Code Change | DI Required | Best For |
|---|---|---|---|
| **Option D** (DI Decoration) | None | `IConsumer`/`IProducer` must be in DI | Standard DI-registered consumers |
| **Option E** (Static Interceptor) | `.Build()` → `.BuildTracked()` | Not required | `BackgroundService` consumers, test-side consumers |
| **Option F** (Factory) | Inject `IKafkaConsumerFactory` | Factory in DI | Clean architecture, multiple consumer creation sites |
| **Option G** (Build Interception) | **None** (the test project sets `<TieredCompilationQuickJit>false</TieredCompilationQuickJit>`) | Not required | Zero-change tracking of internally-built consumers/producers |

### Option G: Automatic Build() Interception (Zero Production Changes)

> **v2.27.16+** Requires the addon package `Kronikol.Extensions.Kafka.BuildInterception`.

This approach intercepts `ConsumerBuilder<TKey,TValue>.Build()`, `ProducerBuilder<TKey,TValue>.Build()` and, from 4.17.0, `DependentProducerBuilder<TKey,TValue>.Build()` at runtime using [Harmony](https://github.com/pardeike/Harmony). When enabled, any call to `.Build()` for an enabled `<TKey,TValue>` pair, anywhere in the process, returns a `TrackingKafkaConsumer` / `TrackingKafkaProducer` wrapping the real instance; every other pair gets the client Confluent's own `Build()` makes. **No production code changes, no DI changes, no `.BuildTracked()` needed.**

This is ideal when your SUT builds consumers inside `BackgroundService.ExecuteAsync()` and you cannot modify the production code:

```csharp
// Production code — completely untouched
public class ReportingKafkaConsumerService : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var consumer = new ConsumerBuilder<string, string>(config)
            .SetKeyDeserializer(Deserializers.Utf8)
            .SetValueDeserializer(Deserializers.Utf8)
            .Build();  // ← Automatically tracked when interceptor is active

        consumer.Subscribe(topic);
        // ... consume loop ...
    }
}
```

**Install:**

```bash
dotnet add package Kronikol.Extensions.Kafka.BuildInterception
```

> This package is **test-only** — add it to your test project, never to the production API project. The Harmony dependency is isolated in this addon and does not affect the core `Kronikol.Extensions.Kafka` package.

The package asks for `Lib.Harmony` 2.4.2 or later: it is the first release that can patch on .NET 10, where every
earlier one throws `PlatformNotSupportedException` ("CoreCLR version 10.0.x is not supported"). The package's own
suite runs on the newest 2.x, and in CI on 2.4.2 as well.

**Test setup:**

```csharp
using Kronikol.Extensions.Kafka.BuildInterception;

// Enable both consumer and producer tracking + patch both Build() methods:
KafkaBuildInterceptor.EnableTracking<string, string>(options =>
{
    options.ServiceName = "Kafka Broker";
    options.CallerName = "My API";
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

Or enable them individually:

```csharp
// Consumer only:
KafkaBuildInterceptor.EnableConsumerTracking<string, string>(options => { /* ... */ });

// Producer only:
KafkaBuildInterceptor.EnableProducerTracking<string, string>(options => { /* ... */ });
```

**Disable / cleanup:**

```csharp
// Stop tracking one type pair: its builders return Confluent's own client again
KafkaBuildInterceptor.DisableConsumerTracking<string, string>();
KafkaBuildInterceptor.DisableProducerTracking<string, string>();

// Stop tracking every pair:
KafkaBuildInterceptor.Reset();
```

From 4.16.2, the patches stay for the life of the process: `Reset()` and `Disable…()` clear tracking only, and a builder of a pair that is not enabled builds exactly what Confluent's `Build()` builds. Call `Reset()` in teardown when a later test must see untracked clients. (Before 4.16.2, `Reset()` removed the patches, which could not restore the code other pairs share; see *How it works internally*.)

**How it works internally:**

1. `EnableConsumerTracking<TKey,TValue>()` registers tracking state in the base `KafkaTrackingInterceptor` (same as Option E), one tracker per pair
2. It makes sure `ConsumerBuilder<,>.Build()` is patched for the pair's *code shape*. The runtime compiles one body of `Build()` for every pair whose arguments are reference types (`<string,string>`, `<Null,string>`, `<string,byte[]>`) and one for every pair with the same value-type arguments (`<int,string>`, `<int,byte[]>`), so a patch on one pair's `Build()` runs for all of them. Kronikol installs one patch per shape, under a lock, before `Enable…` returns
3. The patch builds the builder's own client through Confluent's constructor, so each pair gets a client of its own type and a builder Confluent refuses throws exactly what `Build()` throws, then calls `KafkaTrackingInterceptor.WrapConsumer()` on it, the same wrapping `.BuildTracked()` uses, which wraps only an enabled pair's client
4. `WrapConsumer()` checks for double-wrapping, so using `KafkaBuildInterceptor` together with `.BuildTracked()` is harmless

If the installed Confluent.Kafka has no such constructor, `Enable…()` throws `NotSupportedException` naming the version and the alternatives (`.Tracked()`, `.BuildTracked()`, the `Add…TestTracking` registrations) instead of patching.

**Tiered compilation.** The runtime can recompile a patched `Build()` after its first few dozen calls (about 40 in a test run with pauses between tests), and every client built after that is untracked. Add this to the test project:

```xml
<PropertyGroup>
  <TieredCompilationQuickJit>false</TieredCompilationQuickJit>
</PropertyGroup>
```

or set `DOTNET_TC_QuickJit=0` (or `DOTNET_TieredCompilation=0`) in the test environment; each held 20,000 of 20,000 builds. The environment variable wins over the project setting, and is read as a hexadecimal number, so `DOTNET_TC_QuickJit=false` turns quick JIT *on*. From 4.16.2, `Enable…()` checks these settings as the runtime reads them and, where the patch can be lost, writes one line to standard error and adds a `CaptureDegraded` entry to the report's diagnostics. The cost is a slower start of each test process: measured on Kronikol's own Kafka tests (126 facts), 1.66 s became 2.28 to 2.54 s.

**Enable before the clients are built.** Call `Enable…()` before the code that builds the clients first runs: in a fixture's constructor, or before the host starts. A method is compiled at its first call, and with quick JIT off it is compiled with optimizations, which can inline `Build()` into it; a method compiled before the patch keeps the inlined original, and its builds are untracked. A test method that enables interception and then builds a client in its own body was compiled before its `Enable…()` ran. A Debug build of the test project compiles nothing with optimizations, so it can pass where the same tests built in Release fail (the interceptor's remarks say so from 4.16.4).

**Compatibility:**

- `.BuildTracked()` and `.Tracked()` continue to work as before — they are redundant when the Harmony patch is active but cause no harm
- Different `<TKey, TValue>` combinations are independent from 4.16.2: enabling `<string, string>` gives every other pair its own untracked client. (Before 4.16.2, enabling one pair made the other pairs of its code shape return a client of the enabled pair, which threw `EntryPointNotFoundException` on first use.)
- `DisableConsumerTracking`/`DisableProducerTracking` are independent — disabling consumer tracking does not affect producer tracking


### Dependent Producers

A library that shares one connection between producers of several types builds them with `new DependentProducerBuilder<TKey,TValue>(owner.Handle).Build()`. From 4.17.0, `EnableProducerTracking<TKey,TValue>` (and `EnableTracking`) tracks those producers as it tracks `ProducerBuilder`'s, for each enabled pair. A dependent producer of a pair that is not enabled is not tracked. Confluent reads a dependent producer's delivery-report setting from its owner, so one whose owner turned delivery reports off is logged at the call, without a partition or offset.

---

## Decorating Your Own Kafka Client

A library that builds its Kafka clients behind interfaces of its own can be neither wrapped by `TrackingKafkaProducer` nor reached by build interception. From 4.17.0, `KafkaTracker` gives a decorator of such a client what the wrappers do:

```csharp
public interface IOrderPublisher
{
    Task<DeliveryResult<string, string>> PublishAsync(string topic, Message<string, string> message);
}

public sealed class TrackedOrderPublisher(IOrderPublisher inner, KafkaTracker tracker) : IOrderPublisher
{
    public async Task<DeliveryResult<string, string>> PublishAsync(string topic, Message<string, string> message)
    {
        var produce = tracker.TrackProduce(topic, message, KafkaOperation.ProduceAsync);
        try
        {
            var result = await inner.PublishAsync(topic, produce.Message);
            produce.Delivered(result);
            return result;
        }
        catch (Exception exception)
        {
            produce.Failed(exception);
            throw;
        }
    }
}
```

`TrackProduce` takes the scenario, phase, verbosity, time and trace ids at the call, so the produce is its caller's whichever thread reports the outcome. Hand Kafka `produce.Message`, never the caller's message: it is a copy carrying the identity headers, the Kronikol trace id and, with `PropagateTraceContext` on and none on the message, a `traceparent` (turn the option off when the client you decorate writes its own). Then report the outcome once: `Delivered(DeliveryResult)`, `Delivered(DeliveryReport)` or `produce.Handler(then)` passed as a delivery handler, `Failed(exception)`, or `Sent()` for a producer with delivery reports off. A second report is ignored.

On the consuming side:

```csharp
var result = consumer.Consume(cancellationToken);
using (tracker.TrackConsume(result))
{
    await HandleAsync(result.Message);
}
```

`TrackConsume` returns the scope the message is handled in. It makes the scenario the message's identity headers name current and stores the key's correlation; logs the consume's request when it starts and its response when it is disposed, so the calls the handler makes lie inside the consume (`kronikol query flow` nests them under it) and the consume's duration is the time the message took to handle; and runs the handler under a `Kronikol.Kafka` consumer span, `{topic} process`, whose ids the consume records, so the handler's spans are the span's children and show in the consume arrow's internal-flow popup. The span is a child of the message's `traceparent` when the consume is recorded under the test the message names, and the root of a trace of its own otherwise, never a child of the span the loop polls under; the span current before the scope is current again after it. Disposing ends the message's identity. A null result or a partition end tracks nothing.

`LogProduce` and `LogConsume` (content as the body), `LogSubscribe`, `LogUnsubscribe`, `LogCommit`, `LogFlush` and `LogTransaction` each log one instant under the scenario current at the call, with the trace ids of `Activity.Current`.

Interception and `KafkaTrackingInterceptor` are process-wide: one tracker and one set of options per key and value type, so in a process with several hosts every intercepted client of a pair is drawn with that pair's `CallerName`, whichever host built it. A decorator built per host, with a tracker of its own, draws each host under its own name.

## Tracing Message Processing Without Code Changes

`TrackConsume`'s scope ([[Decorating Your Own Kafka Client|Integration-Kafka-Extension#decorating-your-own-kafka-client]]) needs a line in the consuming code. Where that code cannot change, `KafkaTrackingOptions.TraceMessageProcessing` (4.18.0+, default `false`) has the wrappers do the same, best effort:

```csharp
var options = new KafkaTrackingOptions { TraceMessageProcessing = true, /* ... */ };
```

- **Consume** returns with the message's scope open: its `Kronikol.Kafka` span, `{topic} process`, is current, so the spans the handler starts are its children, and the consume is not answered yet.
- **The scope ends** at the consumer's next `Consume` (at its start, before it waits), `Commit`, `StoreOffset`, `Close` or `Dispose`. The consume is answered then, so its duration runs to that call, and the span current when that call began stays current; when that was the scope's own span, the span current before the scope takes its place. A span that has ended is never left current.
- **A produce** through the wrapper runs under a `{topic} publish` producer span. Where Kronikol adds the `traceparent` (its wrapper the last before Confluent's producer), the header names that span, so a consumer parents on a span that exists. The span ends when the produce call returns.

Where it falls short, and the scope does not:

- `await Task.Run(() => consumer.Consume(ct))` leaves nothing current for the code that awaits it: the span is current only inside the task. The consume is still answered at the next call, but the handler's spans are not the span's children.
- A `Commit` or `StoreOffset` from another thread, such as a commit timer, ends the window there, before the handler may have finished.
- A consumer that hands each message to a worker ends the window at its next poll, before the worker's later spans; `kronikol query trace` and the whole-test flow still have them.

The spans are sampled by Kronikol's listener, not recorded, so an app whose own tracing samples by parent drops the handler's child spans from its exports unless it listens to `Kronikol.Kafka` too.

---

## Wrapper Transparency

Both `TrackingKafkaProducer<TKey,TValue>` and `TrackingKafkaConsumer<TKey,TValue>` fully implement the `IProducer<TKey,TValue>` and `IConsumer<TKey,TValue>` interfaces respectively. All non-tracked methods are delegated directly to the inner instance, making them fully transparent drop-in replacements.

The consumer automatically skips logging for:
- `null` consume results
- Partition EOF results (`result.IsPartitionEOF`)

---

## Invocation Validation

`KafkaTracker` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry` on construction. At report generation time, unused components are automatically detected and surfaced as console warnings and in the diagnostic report (when `DiagnosticMode=true`). This never throws or fails tests.

See [[Diagnostics and Debugging]] for full details on the `TrackingComponentRegistry` API.

---

## Test Identity Propagation (v2.34.0+)

When your application consumes Kafka messages on background threads (e.g. inside a `BackgroundService`), the test framework's `TestContext` is unavailable — making it impossible to determine which test triggered the message. The Kafka extension solves this automatically via **message header propagation**.

### How It Works

1. **Producer side:** `TrackingKafkaProducer` adds these headers to each message produced inside a scenario (from 4.16.2, a message produced outside any scenario gets none, and a header the message already has is kept as it is):
   - `kronikol-test-name` — the human-readable test name
   - `kronikol-test-id` — the unique test identifier
   - `kronikol-trace-id`: from 4.17.0, the Kronikol trace id of the produce, so the consume joins its call ([[Trace Ids and traceparent|Integration-Kafka-Extension#trace-ids-and-traceparent]])

2. **Consumer side:** `TrackingKafkaConsumer` reads these headers from each consumed message and calls `TestIdentityScope.SetFromMessage()`, establishing the test identity on the consumer's thread via `AsyncLocal`.

3. **All subsequent tracking** (HTTP calls, database operations, further message produces) within that consumer's processing scope will correctly resolve to the originating test.

### Example

```csharp
// Test produces a message (headers injected automatically):
await producer.ProduceAsync("orders-topic", new Message<string, string>
{
    Key = "order-123",
    Value = "{\"amount\": 99}"
});

// Application's BackgroundService consumes the message:
// → Headers extracted → TestIdentityScope established
// → Any HTTP/DB/messaging tracking inside the handler resolves to this test
var result = consumer.Consume(cancellationToken);
// TestIdentityScope.Current is now set from the message headers
await ProcessOrder(result.Message.Value);
```

### Disabling Propagation

```csharp
var options = new KafkaTrackingOptions
{
    PropagateTestIdentity = false,  // Headers not injected or extracted
    // ...
};
```

### Header Format

Headers are stored as UTF-8 byte arrays in Confluent.Kafka's `Headers` collection. From 4.16.2 they are added to a copy of your `Message` that is handed to Confluent, never to the `Message` you passed, so a message you produce twice does not collect a pair per produce:

| Header Key | Value |
|---|---|
| `kronikol-test-name` | UTF-8 bytes of the test name |
| `kronikol-test-id` | UTF-8 bytes of the test ID |
| `kronikol-trace-id` | UTF-8 bytes of the produce's Kronikol trace id (4.17.0+) |

These headers are lightweight (typically <200 bytes combined) and have negligible impact on message size.

See [[Background Thread Correlation › Solution 1b: Automatic Message Header Propagation (v2.34.0+)|Background-Thread-Correlation#solution-1b-automatic-message-header-propagation-v2340]] for the full architecture overview.


---

## Trace Ids and `traceparent`

From 4.17.0, Kafka entries record W3C trace and span ids (`activityTraceId`, `activitySpanId`), so `kronikol query trace` follows a message from its produce to its consume, and the internal-flow popups and the whole-test flow can take the spans of its trace:

| Entry | Ids recorded |
|---|---|
| A produce through the wrapper | The last `traceparent` of the message sent: the caller's own, one an instrumentation wrapper inside Kronikol's added, or Kronikol's (below). Else those of `Activity.Current` at the call |
| A consume through the wrapper | The consumed message's last `traceparent`, and only when the consume is recorded under the test the message's identity headers name. Otherwise none, and never the polling loop's `Activity.Current`, which every consume of every test would share |
| `LogProduce` or `LogConsume` called by hand | Those of `Activity.Current` at the call |
| `TrackProduce` | As a produce through the wrapper |
| `TrackConsume` | Those of the `Kronikol.Kafka` span its scope handles the message under: a child of the message's last `traceparent` when the consume is recorded under the test the message names, else the root of a trace of its own ([[Decorating Your Own Kafka Client|Integration-Kafka-Extension#decorating-your-own-kafka-client]]) |

A consume's `activitySpanId` through the wrapper is therefore the producer's span, not one of its own; `TrackConsume`'s is its own span's.

**Adding `traceparent`.** With `PropagateTraceContext` (default `true`), a message produced without a `traceparent` is handed to Confluent with one naming `Activity.Current`: flags `01` when the span is recorded, `00` when it is not (as it is not where only Kronikol listens), and new ids with flags `00` when no span is current. Kronikol adds one only where its wrapper is the last before Confluent's own producer. When another wrapper sits inside it, an instrumentation package's (the usual shape when `AddKafkaProducerTestTracking` decorates a registered producer), that wrapper writes the header and Kronikol records it. A `traceparent` the caller set is kept, and the caller's `Message` is never written to.

**Parsing.** A header is read as the runtime reads one when it parents a span (`ActivityContext.TryParse`): an upper-case id, version `ff`, a zero id or text after the flags makes it count as absent.

**The Kronikol trace id.** A message produced inside a scenario also carries its produce's Kronikol trace id (the report's `traceId`) in a `kronikol-trace-id` header, under `PropagateTestIdentity`. When a host produces it while serving a test's request, that is the request's trace id, and a consume under the message's test takes it, so `kronikol query flow` nests the delivery under the call that published it while that call is open.

**Spans.** A Kafka tracker starts Kronikol's activity listener on its first call, as the HTTP handler does, so a suite that tracks only Kafka captures spans too. A consumer whose processing span is parented on the message (as `Confluent.Kafka.Extensions.Diagnostics` does) puts the handler's spans in the producing test's whole-test flow; one that links to it instead (as OpenTelemetry's contrib package does) does not.
