Phase-aware tracking lets you configure tracking behavior differently for the **Setup** phase (BDD Given/Arrange) vs the **Action** phase (BDD When-Then/Act-Assert). This is useful for reducing diagram noise — e.g. suppressing verbose database seeding calls during setup while keeping full detail for the action under test.

---

## How It Works

Every tracking extension reads the current **test phase** from an ambient `AsyncLocal` context (`TestPhaseContext.Current`). Based on the phase, each tracker decides:

1. **Whether to track at all** — `TrackDuringSetup` / `TrackDuringAction` (default: both `true`)
2. **What verbosity to use** — `SetupVerbosity` / `ActionVerbosity` override the default `Verbosity` during that phase

If no phase is set (the default for non-BDD frameworks that don't call `StartSetup()`), the phase is `Unknown`. In this case, the `TrackDuringSetup` / `TrackDuringAction` toggles have no effect, and `GetEffectiveVerbosity` returns the base `Verbosity`.

However, **verbosity overrides still work for non-BDD users** via a deferred variant mechanism (see [Non-BDD Phase-Aware Verbosity](#non-bdd-phase-aware-verbosity) below). When overrides are configured and the phase is `Unknown`, each tracker captures both a Setup and an Action variant at log time. The diagram renderer then picks the correct variant based on the position of `StartAction()` — entries before that boundary use the Setup variant, entries after use the Action variant.

### Phase Detection

| Source | How phase is set |
|---|---|
| **BDDfy** | Automatically from `ExecutionOrder`: `SetupState`/`ConsecutiveSetupState` → Setup; `Transition`/`ConsecutiveTransition`/`Assertion`/`ConsecutiveAssertion` → Action. A `TearDownWith` step, and a `Setup` method before any step has said anything, have no keyword and read `Unknown` |
| **LightBDD** | Automatically from the step type: `given` and `setup` → Setup; `when` and `then` → Action; `and`, and a suite's own `but`, continue the step before. A step with no type reads `Unknown` |
| **ReqNRoll** | Automatically in `BeforeStep`, from the type Reqnroll resolves: `Given` → Setup; `When` and `Then` → Action. `And`, `But` and `*` read as the step they continue |
| **StepTracking** | Automatically from step attributes — `[GivenStep]`/`[ButStep]` → Setup; `[WhenStep]`/`[ThenStep]` → Action (see [[Step Tracking]]) |
| **Non-BDD** | Call `TrackingDiagramOverride.StartAction()` to define the boundary. `StartSetup()` is also available but optional. Verbosity overrides work via deferred variants when only `StartAction()` is used. |

### What moves a phase

A step's keyword does two jobs: it is a label, and it can move the test's phase. Since 5.30.3 only one step at a time does the second:

> A test's phase is moved by the outermost step open in its flow that says anything about phases. A keyword under it is a label. A step on a flow that is not the test's own keeps its phase to itself.

> A call reads what its flow holds.

So a `[GivenStep]` inside a When step leaves the rest of the When reading Action, and its own calls too, and a `[WhenStep]` inside a Given leaves the Given reading Setup. A step with no keyword says nothing, so a `[Step]` that wraps a `[GivenStep]` and a `[WhenStep]` still has them move the phase. A Given left running, as in `Task.WhenAll(Given(), When())`, is not above the When, which decides for itself.

A word the rule does not know says nothing either, so a LightBDD step type of a suite's own leaves the decision to the typed steps under it.

A keyword step you start by hand and leave open stays above what follows, so with `TrackDuringSetup = false` a Given left open costs the report the calls after it, with no message. Close the step, or give a step around a whole test no keyword. A keyword step opened by hand in a `[BeforeScenario]` hook and still open makes the scenario's first step a label, and the next one decides.

### Phase in the data file

Every interaction in `TestRunReport.json` carries its `phase` (`Setup`, `Action` or `Unknown`) from
3.0.47 — see [Generated-Reports](Generated-Reports#interaction-fields). Before that, whether a call
happened during setup or during the action under test was visible in the diagram and absent from the data
file, so anything analysing a report had no way to separate the two. `kronikol query http <report> s3/i47`
prints it, and `kronikol query interactions <report> --group-by phase` is the run-level view of
setup-vs-action traffic — calls, errors and timings per phase, in one table. Since 5.19.0 `--phase setup`,
`--phase action` or `--phase unknown` (a call recorded without one) keeps the calls of one phase, on
`interactions` and `values`, so `interactions <report> --phase setup --group-by caller,service` lists what
the setup called and who called it.

---

## Quick Start

### Suppress all tracking during setup

```csharp
new SqlTrackingInterceptorOptions
{
    ServiceName = "OrdersDb",
    Verbosity = SqlTrackingVerbosity.Detailed,
    TrackDuringSetup = false  // ← no SQL tracking during Given/Arrange
}
```

### Use summarised verbosity during setup, detailed during action

```csharp
new SqlTrackingInterceptorOptions
{
    ServiceName = "OrdersDb",
    Verbosity = SqlTrackingVerbosity.Detailed,       // default for Unknown phase
    SetupVerbosity = SqlTrackingVerbosity.Summarised, // less detail during setup
    ActionVerbosity = SqlTrackingVerbosity.Raw         // maximum detail during action
}
```

### Suppress HTTP tracking during setup

```csharp
services.TrackDependenciesForDiagrams(
    new XUnitTestTrackingMessageHandlerOptions
    {
        CallerName = "My API",
        PortsToServiceNames = { { 80, "My API" } },
        TrackDuringSetup = false  // ← no HTTP tracking during setup
    });
```

### Non-BDD: Explicit phase boundaries

For non-BDD tests, you only need `StartAction()` to define the boundary between setup and action. In the diagram, everything before that call is setup and everything after it is action. A call's recorded phase is what its own flow holds, so a `StartAction()` inside an async helper holds until that helper returns.

```csharp
[Fact]
public async Task Create_order_stores_in_database()
{
    // Setup phase — seeding, config, etc.
    await client.PostAsync("/api/seed-data", seedContent);

    TrackingDiagramOverride.StartAction();

    // Action phase — the actual behavior under test
    var response = await client.PostAsync("/api/orders", orderContent);
    response.StatusCode.Should().Be(HttpStatusCode.Created);
}
```

You can optionally call `StartSetup()` first if you want explicit control, but it is not required:

```csharp
[Fact]
public async Task Create_order_stores_in_database()
{
    TrackingDiagramOverride.StartSetup();

    // Explicit setup phase
    await client.PostAsync("/api/seed-data", seedContent);

    TrackingDiagramOverride.StartAction();

    // Action phase
    var response = await client.PostAsync("/api/orders", orderContent);
    response.StatusCode.Should().Be(HttpStatusCode.Created);
}
```

> **BDD frameworks:** You don't need to call `StartSetup()` or `StartAction()` — phase detection is automatic based on the step keyword.

---

## Non-BDD Phase-Aware Verbosity

**v2.27.5+** — Verbosity overrides (`SetupVerbosity` / `ActionVerbosity`) now work correctly for non-BDD test frameworks that don't use `StartSetup()`.

### How It Works

When the test phase is `Unknown` (the normal state for non-BDD tests) **and** at least one verbosity override is configured, each tracker captures two **phase variants** alongside the main log entry:

- **SetupVariant** — the log entry as it would look at `SetupVerbosity`
- **ActionVariant** — the log entry as it would look at `ActionVerbosity`

The diagram renderer then uses `StartAction()` as the boundary: entries logged before `StartAction()` render using their SetupVariant; entries logged after render using their ActionVariant.

Each variant is made at its own verbosity from what the call carried: a Detailed or Raw variant of a tracker whose `Verbosity` is Summarised has the bodies, rows and messages that level shows, and a body that no level in play shows is still not read (since 5.16.1; before, most trackers made every variant from what the base `Verbosity` captured, so such a variant had no body, and the SQL trackers gave every variant the rows note formatted at one detail).

This happens automatically — no additional configuration is needed. The only requirement is a call to `StartAction()` in your test to define the boundary.

### Zero Overhead

Variants are **only** computed when:
1. The test phase is `Unknown` at capture time, **and**
2. At least one of `SetupVerbosity` / `ActionVerbosity` is set

For BDD frameworks (where the phase is always `Setup` or `Action`), or when no verbosity overrides are configured, there is zero additional overhead.

### Example

```csharp
// Configure SQL tracking with different verbosity per phase
var options = new SqlTrackingInterceptorOptions
{
    ServiceName = "OrdersDb",
    Verbosity = SqlTrackingVerbosity.Detailed,
    SetupVerbosity = SqlTrackingVerbosity.Summarised, // setup SQL as its operation alone
    ActionVerbosity = SqlTrackingVerbosity.Raw      // full SQL detail during action
};

[Fact]
public async Task Create_order_stores_in_database()
{
    // These SQL calls will use SetupVerbosity (summarised)
    await SeedTestData();

    TrackingDiagramOverride.StartAction();

    // These SQL calls will use ActionVerbosity (raw detail)
    var order = await CreateOrder();
    order.Should().NotBeNull();
}
```

### Variant Skip Behaviour

If a variant's verbosity is Summarised and the call is one Summarised leaves out (an `Other` operation: SQL that is no recognised statement, a storage call that is no recognised operation), the variant is marked with `Skip = true`. The renderer will omit that entry entirely for that phase. This means you can use verbosity to suppress specific log entries in one phase while showing them in another. While the tracker's own `Verbosity` is Summarised such a call is not recorded at all, so neither variant shows it. To leave every setup call out of a diagram, set `TrackDuringSetup = false`.

---

## Options Reference

### All Extension Options

Every extension options class (except OpenTelemetry) supports these four phase-aware properties:

| Property | Type | Default | Description |
|---|---|---|---|
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is completely suppressed during the Setup phase |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is completely suppressed during the Action phase |
| `SetupVerbosity` | `{ExtVerbosity}?` | `null` | Verbosity override for the Setup phase. `null` = use default `Verbosity` |
| `ActionVerbosity` | `{ExtVerbosity}?` | `null` | Verbosity override for the Action phase. `null` = use default `Verbosity` |

Where `{ExtVerbosity}` is the extension-specific verbosity enum (e.g. `SqlTrackingVerbosity`, `RedisTrackingVerbosity`, `CosmosTrackingVerbosity`, etc.).

### TestTrackingMessageHandlerOptions (HTTP)

The core HTTP tracking handler supports `TrackDuringSetup` and `TrackDuringAction` but does not have verbosity overrides (HTTP tracking doesn't use an enum-based verbosity system):

| Property | Type | Default | Description |
|---|---|---|---|
| `TrackDuringSetup` | `bool` | `true` | When `false`, HTTP requests during Setup are not tracked |
| `TrackDuringAction` | `bool` | `true` | When `false`, HTTP requests during Action are not tracked |

### MediatR Extension

The MediatR extension uses `TrackingProxy` internally and supports `TrackDuringSetup` / `TrackDuringAction` only (no verbosity overrides):

| Property | Type | Default | Description |
|---|---|---|---|
| `TrackDuringSetup` | `bool` | `true` | When `false`, MediatR send/publish tracking is suppressed during Setup |
| `TrackDuringAction` | `bool` | `true` | When `false`, MediatR send/publish tracking is suppressed during Action |

### DispatchProxy Extension

The DispatchProxy extension takes a `TrackingProxyOptions` directly, which has `TrackDuringSetup` and `TrackDuringAction`:

| Property | Type | Default | Description |
|---|---|---|---|
| `TrackDuringSetup` | `bool` | `true` | When `false`, proxy interaction logging is suppressed during Setup |
| `TrackDuringAction` | `bool` | `true` | When `false`, proxy interaction logging is suppressed during Action |

---

## Extensions Supporting Phase-Aware Verbosity

The following extensions support both the enable/disable toggle (`TrackDuringSetup`/`TrackDuringAction`) **and** per-phase verbosity overrides (`SetupVerbosity`/`ActionVerbosity`):

| Extension | Options Class | Verbosity Enum |
|---|---|---|
| EF Core (Relational) | `SqlTrackingInterceptorOptions` | `SqlTrackingVerbosity` |
| Redis | `RedisTrackingDatabaseOptions` | `RedisTrackingVerbosity` |
| Kafka | `KafkaTrackingOptions` | `KafkaTrackingVerbosity` |
| gRPC | `GrpcTrackingOptions` | `GrpcTrackingVerbosity` |
| MassTransit | `MassTransitTrackingOptions` | `MassTransitTrackingVerbosity` |
| MongoDB | `MongoDbTrackingOptions` | `MongoDbTrackingVerbosity` |
| CosmosDB | `CosmosTrackingMessageHandlerOptions` | `CosmosTrackingVerbosity` |
| Elasticsearch | `ElasticsearchTrackingOptions` | `ElasticsearchTrackingVerbosity` |
| Dapper | `DapperTrackingOptions` | `DapperTrackingVerbosity` |
| BigQuery | `BigQueryTrackingMessageHandlerOptions` | `BigQueryTrackingVerbosity` |
| BlobStorage | `BlobTrackingMessageHandlerOptions` | `BlobTrackingVerbosity` |
| CloudStorage | `CloudStorageTrackingMessageHandlerOptions` | `CloudStorageTrackingVerbosity` |
| DynamoDB | `DynamoDbTrackingMessageHandlerOptions` | `DynamoDbTrackingVerbosity` |
| EventBridge | `EventBridgeTrackingMessageHandlerOptions` | `EventBridgeTrackingVerbosity` |
| S3 | `S3TrackingMessageHandlerOptions` | `S3TrackingVerbosity` |
| SNS | `SnsTrackingMessageHandlerOptions` | `SnsTrackingVerbosity` |
| SQS | `SqsTrackingMessageHandlerOptions` | `SqsTrackingVerbosity` |
| StorageQueues | `StorageQueueTrackingMessageHandlerOptions` | `StorageQueueTrackingVerbosity` |
| EventHubs | `EventHubsTrackingOptions` | `EventHubsTrackingVerbosity` |
| PubSub | `PubSubTrackingOptions` | `PubSubTrackingVerbosity` |
| ServiceBus | `ServiceBusTrackingOptions` | `ServiceBusTrackingVerbosity` |
| AtlasDataApi | `AtlasDataApiTrackingMessageHandlerOptions` | `AtlasDataApiTrackingVerbosity` |
| Bigtable | `BigtableTrackingOptions` | `BigtableTrackingVerbosity` |
| Spanner | `SpannerTrackingOptions` | `SpannerTrackingVerbosity` |
| SqlClient, Npgsql, MySqlConnector, Oracle, Sqlite, ClickHouse and ClickHouse.Driver | the package's options (`SqlClientTrackingOptions`, `NpgsqlTrackingOptions`, `MySqlTrackingOptions`, `OracleTrackingOptions`, `SqliteTrackingOptions`, `ClickHouseTrackingOptions`), from `SqlTrackingOptionsBase` | `SqlTrackingVerbosityLevel` |
| Messages | `MessageTrackerOptions` | `MessageTrackerVerbosity` |

> **gRPC note:** If your gRPC calls run inside the SUT's request pipeline (SUT → downstream), phase-aware tracking will only work if test identity can be resolved. **v2.26.0+:** `AddTrackedGrpcClient<TClient>()` auto-resolves `IHttpContextAccessor` from DI. For older versions, set `HttpContextAccessor` on `GrpcTrackingOptions` manually. See [[Integration Grpc Extension › Dual-Resolution Test Identity (HttpContextAccessor)|Integration-Grpc-Extension#dual-resolution-test-identity-httpcontextaccessor]].

In a known phase Service Bus, Event Hubs and Pub/Sub take a message's body from the phase's own verbosity (since 5.16.1; before, the base `Verbosity` decided whether it was captured, so `ActionVerbosity = Detailed` under a Summarised `Verbosity` showed no bodies). The notes only Raw shows, Event Hubs' count of the events a read returned and Pub/Sub's message id, reply and batch bodies, show at Raw alone (before, under a Raw `Verbosity` they showed in a Detailed phase too).

---

## Combining with Setup Separation

Phase-aware tracking works independently from [[Diagram Customisation › Setup Separation|Diagram-Customisation#setup-separation]] (`SeparateSetup = true`). They complement each other:

| Feature | Purpose |
|---|---|
| **Setup Separation** | _Visual_ — wraps setup calls in a coloured partition in the diagram |
| **Phase-Aware Tracking** | _Functional_ — controls _whether_ calls are tracked and at _what verbosity_ |

You can use both together: suppress noisy setup database calls (`TrackDuringSetup = false` on the DB extension) while still showing setup HTTP calls in a partition (`SeparateSetup = true`).

A call's phase does not draw the partition on its own: the partition is drawn at the Setup/Action boundary. For
an ingested run, `kronikol ingest --phase-from-steps` gives each call the phase of the step it started in, and
`--separate-setup` draws the partition, from the steps or from the calls' phases (4.1.0+; see
[[Ingesting External Captures › The Setup partition|Ingesting-External-Captures#the-setup-partition-410]]).

---

## RequestResponseLog Phase Property

Each `RequestResponseLog` entry now includes a `Phase` property (`TestPhase` enum) indicating which phase produced it. This is available in:

- Custom report generators that consume `RequestResponseLog` directly
- The JSON/YAML/XML export formats

---

## How Phase Detection Works Internally

```
Test Step Executes
    │
    ├── A step starts: a step attribute, or a BDD adapter (BDDfy/LightBDD/ReqNRoll)
    │   └── Calls StepCollector.StartStep, with the word for the step's phase
    │       └── If no step open above it in this flow says a phase, it decides:
    │           sets TestPhaseContext.Current in this flow, and the test's own phase
    │
    ├── OR: Non-BDD test
    │   └── Optionally calls TrackingDiagramOverride.StartSetup()
    │   └── Calls TrackingDiagramOverride.StartAction()
    │       └── Sets TestPhaseContext.Current = Action
    │       └── Inserts IsActionStart marker into log queue
    │
    ▼
Tracker intercepts operation (SQL, Redis, HTTP, etc.)
    │
    ├── PhaseConfiguration.ShouldTrack(trackDuringSetup, trackDuringAction)
    │   └── Reads TestPhaseContext.Current
    │   └── Returns false → skip tracking entirely
    │
    ├── PhaseConfiguration.GetEffectiveVerbosity(default, setupOverride, actionOverride)
    │   └── Reads TestPhaseContext.Current
    │   └── Known phase → returns phase-appropriate verbosity
    │   └── Unknown phase → returns default verbosity
    │
    ├── [If phase is Unknown AND overrides configured]
    │   └── AttachVariants() computes SetupVariant + ActionVariant
    │       └── Each variant captures method, URI, content, headers, skip flag
    │       └── Variant verbosity determines content shaping and skip
    │
    └── Logs with Phase = TestPhaseContext.Current on RequestResponseLog
    
    ▼
Renderer (PlantUmlCreator) processes log entries
    │
    ├── Tracks isInActionPhase (starts false, set true at IsActionStart)
    │
    ├── If entry has variants:
    │   └── Before IsActionStart → use SetupVariant
    │   └── After IsActionStart → use ActionVariant
    │   └── If active variant has Skip = true → omit entry
    │
    └── Renders with effective method, URI, content, headers
```

### Step Type to Phase Mapping

| Step Keyword | Phase |
|---|---|
| `Given`, and LightBDD's `setup` | `Setup` |
| `When`, `Then` | `Action` |
| `And`, and a framework's `But` | The phase of the step they continue |
| `[ButStep]` | `Setup`, as it is the Setup flavour. `[ButWhenStep]` is the Action one |
| `null` / unrecognised | Says nothing: the phase stays, and a keyword under it decides |

A step attribute, or a step made by hand through the public `StepCollector.StartStep` overloads, is read by exact word: `Given`, `But`, `When`, `Then` and `ButWhen`.

`PhaseConfiguration.ResolvePhaseFromStepType` reads one word with nothing before it, so it still reads `And` and `But` as `Setup`. A test's steps do not go through it.

---

## Not Supported

- **OpenTelemetry Extension**: The OpenTelemetry extension is a pass-through that captures spans from the OpenTelemetry SDK. It does not have its own tracking loop, so phase-aware configuration does not apply.
