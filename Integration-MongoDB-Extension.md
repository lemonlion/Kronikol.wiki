The `Kronikol.Extensions.MongoDB` package adds MongoDB operation tracking to your test diagrams using the driver's built-in command monitoring events. Instead of opaque internal database calls, your sequence diagrams show classified operations like `Find ← users` with a clean `mongodb:///mydb/users` URI.

> **Can't change the service?** [[Integration TcpTap Extension]] is the out-of-process alternative: a byte-for-byte TCP tee with an OP_MSG decoder that you point the service's connection string at. It compiles the same classifier source as this page's extension, so `Find ← users: mongodb:///mydb/users` comes out identical — no code change, no driver dependency, any language. Standalone topologies only, and the tap never learns the connection string.

> **Using a shared library or abstraction layer?** If your code doesn't use the MongoDB driver directly — e.g. it goes through a shared repository library, wrapper, or custom abstraction — this extension won't be able to hook into the driver's command monitoring. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

---

## How It Works

The MongoDB .NET driver provides a first-class event subscription API via `MongoClientSettings.ClusterConfigurator`. `MongoDbTrackingSubscriber` subscribes to three events:

- `CommandStartedEvent` — captures the command name, BsonDocument, and database namespace
- `CommandSucceededEvent` — captures the reply and duration
- `CommandFailedEvent` — captures the exception

The subscriber correlates start→success/failure pairs using `RequestId` via a `ConcurrentDictionary`, then logs both a request and response entry to `RequestResponseLogger`. Because it logs to the same logger as the standard `TestTrackingMessageHandler`, MongoDB operations appear alongside your HTTP API calls in the same sequence diagram.

---

## Install

For MongoDB.Driver 3.x:

```bash
dotnet add package Kronikol.Extensions.MongoDB
```

For MongoDB.Driver 2.x, `Kronikol.Extensions.MongoDB.V2` has the same namespace and API, built against the 2.x driver:

```bash
dotnet add package Kronikol.Extensions.MongoDB.V2
```

From 4.20.2 each package asks for a fixed driver version: `Kronikol.Extensions.MongoDB` asks for MongoDB.Driver
3.9.0, the oldest 3.x whose own dependencies carry no known advisory (older ones allow Snappier 1.0.0 and
SharpCompress 0.30.1), and `Kronikol.Extensions.MongoDB.V2` for 2.28.0, the first 2.x with strong-named
assemblies, which code on a later 2.x can compile against. Before, each release asked for the newest driver of the
day it was packed (3.12.0 and 2.30.0 by 4.20.1), so a project that pinned an older driver met NuGet's downgrade
error (NU1605). A project that takes the driver only through Kronikol now resolves 3.9.0 or 2.28.0; reference
MongoDB.Driver yourself for a newer one.

---

## Verbosity Levels

| Level | Label shown | URI shown | Request content | Response content |
|---|---|---|---|---|
| **Raw** | `Find mydb.users filter={...}` | `mongodb:///mydb/users` | The whole command, as JSON | The whole reply, as JSON |
| **Detailed** | `Find ← users` | `mongodb:///mydb/users` | The command as JSON, without its name or the driver's fields: a find's filter, sort and limit, an insert's documents, an update's statements (since 4.20.0; before, the filter only) | The reply as JSON: the documents, or the counts and ids (see [Response Payload Capture](#response-payload-capture-v2370)) |
| **Summarised** | `Find` | `mongodb:///mydb` | None | As at **Detailed**; none when `LogResponseContent` is `false`, and then a failed command's note is the server's message alone (since 4.20.5) |

The default is **Detailed**.

---

## Classified Operations

| Category | Operations |
|---|---|
| **CRUD** | `Find`, `Insert`, `Update`, `Delete` |
| **Aggregation** | `Aggregate`, `Count`, `Distinct` |
| **Atomic** | `FindAndModify` |
| **Batch** | `BulkWrite` |
| **DDL** | `CreateIndex`, `DropIndex`, `CreateCollection`, `DropCollection`, `RenameCollection` |
| **Metadata** | `ListCollections`, `ListDatabases`, `ListIndexes` |
| **Change Streams** | `Watch` (detected via `$changeStream` in aggregate pipeline) |
| **Transactions** | `CommitTransaction`, `AbortTransaction` |
| **Admin** | `DropDatabase`, `ServerStatus`, `DbStats`, `CollStats` |
| **Legacy** | `MapReduce` |
| **Cursor** | `GetMore` (disabled by default) |
| **Fallback** | `Other` (unrecognised commands) |

### Directional Arrows

In **Detailed** verbosity, labels include directional arrows indicating the data flow:

| Direction | Arrow | Examples |
|---|---|---|
| Read | `←` | `Find ← users`, `Aggregate ← orders`, `Count ← items`, `Distinct ← items`, `Watch ← orders`, `GetMore ← users`, `ListIndexes ← users` |
| Write | `→` | `Insert (×5) → users`, `Update → orders`, `Delete → orders`, `BulkWrite → users`, `CreateIndex → users`, `DropCollection → temp` |
| Read-modify-write | `↔` | `FindAndModify ↔ users` |
| No collection | _(none)_ | `ServerStatus`, `CommitTransaction`, `DropDatabase` |

### Pipeline Stage Annotations

For `Aggregate` and `Watch` operations, the label includes the pipeline stage names when available. For example:

- `Aggregate ($match, $group, $sort) ← orders`
- `Watch ($changeStream) ← orders`

### GridFS Detection

Collections ending in `.files` or `.chunks` are automatically annotated with `(GridFS)`:

- `Find ← uploads.files (GridFS)`

### Document Count Annotation

Insert operations with multiple documents include a count:

- `Insert (×5) → users`

### Collection Name Extraction

The collection name is extracted from the first element of the BsonDocument command. For example:
- `{ "find": "users", "filter": {...} }` → collection = `users`
- `{ "insert": "orders", "documents": [...] }` → collection = `orders`
- `{ "aggregate": 1, "pipeline": [...] }` → database-level aggregate, collection = null
- `{ "getMore": 8402291234, "collection": "users" }` → collection = `users`. A getMore's own element holds the cursor id, so it names its collection in `collection` (read since 4.19.6; before, a getMore was drawn against no collection)

---

## Setup

### Option A: With MongoClientSettings Extension (Recommended)

```csharp
var trackingOptions = new MongoDbTrackingOptions
{
    ServiceName = "MongoDB",
    CallerName = "My API",
    Verbosity = MongoDbTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

var settings = MongoClientSettings.FromConnectionString("mongodb://localhost:27017");
settings.WithTestTracking(trackingOptions);

var client = new MongoClient(settings);
```

`WithTestTracking` chains a tracking subscriber into `ClusterConfigurator` without replacing any existing configurator. This requires no production code changes.

### Option B: Manual Subscriber Setup

If you need more control:

```csharp
var trackingOptions = new MongoDbTrackingOptions
{
    ServiceName = "MongoDB",
    CallerName = "My API",
    Verbosity = MongoDbTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

var subscriber = new MongoDbTrackingSubscriber(trackingOptions);

var settings = MongoClientSettings.FromConnectionString("mongodb://localhost:27017");
settings.ClusterConfigurator = builder => subscriber.Subscribe(builder);

var client = new MongoClient(settings);
```

### Option C: In DI-based Tests (WebApplicationFactory)

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddSingleton<IMongoClient>(sp =>
    {
        var trackingOptions = new MongoDbTrackingOptions
        {
            ServiceName = "MongoDB",
            CallerName = "My API",
            Verbosity = MongoDbTrackingVerbosity.Detailed,
            CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
            HttpContextAccessor = sp.GetService<IHttpContextAccessor>()
        };

        var settings = MongoClientSettings.FromConnectionString("mongodb://localhost:27017");
        settings.WithTestTracking(trackingOptions);

        return new MongoClient(settings);
    });
});
```

The host runs its commands in its own request pipeline, where TestServer does not carry the test's async context, so `CurrentTestInfo.Fetcher` cannot name the scenario there. `HttpContextAccessor` (4.10.0+) lets each command take the scenario from the test-tracking headers of the request it serves. Pass the host's own (`sp.GetService<IHttpContextAccessor>()`): ASP.NET Core fills an accessor only in a host that registers one (`AddHttpContextAccessor()`, which `TrackDependenciesForDiagrams` calls). On earlier versions, build a `MongoDbTrackingSubscriber` with the accessor and subscribe it yourself, as Option B does: `new MongoDbTrackingSubscriber(trackingOptions, sp.GetService<IHttpContextAccessor>())`.

### Option D: DI Extension Method (v2.26.0+)

`AddMongoDbTestTracking` registers a `MongoDbTrackingSubscriber` singleton, with the options' `HttpContextAccessor` (4.10.0+) or else the container's. It records nothing until a client subscribes it, so the client's registration must do that:

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddMongoDbTestTracking(options =>
    {
        options.ServiceName = "MongoDB";
        options.Verbosity = MongoDbTrackingVerbosity.Detailed;
    });

    services.AddSingleton<IMongoClient>(sp =>
    {
        var subscriber = sp.GetRequiredService<MongoDbTrackingSubscriber>();
        var settings = MongoClientSettings.FromConnectionString("mongodb://localhost:27017");
        var existing = settings.ClusterConfigurator;
        settings.ClusterConfigurator = cb => { existing?.Invoke(cb); subscriber.Subscribe(cb); };
        return new MongoClient(settings);
    });
});
```

Option C does the same in one place.

---

## Configuration Reference

### `MongoDbTrackingOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"MongoDB"` | The participant name shown in the diagram for the MongoDB service |
| `CallerName` | `string` | `"Caller"` | The participant name shown for the service making MongoDB calls |
| `Verbosity` | `MongoDbTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. The request headers come first when `HttpContextAccessor` sees a request; a command that nothing names a scenario for is not recorded |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Not read by the MongoDB subscriber: the Setup and Action options act on the phase the framework adapter sets |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | 4.10.0+. Resolves the scenario from the test-tracking request headers when a command runs inside a host's request pipeline. Pass the host's own (`sp.GetService<IHttpContextAccessor>()`): ASP.NET Core fills an accessor only in a host that registers one (`AddHttpContextAccessor()`, which `TrackDependenciesForDiagrams` calls). An accessor passed to the `MongoDbTrackingSubscriber` constructor takes precedence, and `AddMongoDbTestTracking` uses the container's when this is null |
| `ExcludedOperations` | `HashSet<MongoDbOperation>` | `[]` | Operations to suppress from tracking entirely (e.g. suppress `ListDatabases` or `ServerStatus` noise) |
| `LogFilterText` | `bool` | `true` | When `true`, the **Detailed** request note is the command as JSON, without its name and without the driver's own fields (`$db`, `lsid`, `txnNumber`, `$clusterTime`, the transaction's and the read and write concerns' fields, the API version, `ordered` when it is `true`); before 4.20.0, the filter alone. When `false`, there is no request note at **Detailed** |
| `AutoCorrelateWrites` | `bool` | `true` | When `true`, tracked write operations (Insert, Update, FindAndModify) auto-populate `TestCorrelationStore` for parallel-safe background thread correlation (e.g. Change Stream attribution). See [Change Stream Correlation](#change-stream-correlation) |
| `AttributeByDocumentOwner` | `bool` | `true` | When `true` (3.19.0), a command that names a document (a filter, update, findAndModify or delete by `_id`) and resolved no scenario is attributed to the scenario that last wrote the document, per call, with `attributionSource: "DocumentOwner"`. Reads the store `AutoCorrelateWrites` fills. From 3.20.0 a `findAndModify` that names no `_id` is attributed by the document the reply names, and the detached flow that wrote such a document keeps the scenario for what it does until its next command on a document that is not the scenario's (`DocumentFlow`), held until that command confirms it. See [Document ownership](#document-ownership) |
| `LogResponseContent` | `bool` | `true` | Include the documents a reply returns (a cursor's batch, a findAndModify's `value`, a distinct's `values`) in its note (v2.37.3+). With `false` they are left out and the rest of the reply stays (since 4.19.6; before, only `n`, `nModified` and `nUpserted` did), a client bulkWrite's failed operations included (since 4.20.5), and at **Summarised** a reply has no note. At **Raw** the whole reply is always shown |
| `MaxResponseDocuments` | `int` | `10` | How many documents of a cursor's batch (a find's `firstBatch`, a getMore's `nextBatch`) a note holds; `... (N more documents not shown)` follows on its own line (v2.37.0+). A distinct's `values`, and a write's `writeErrors` and `upserted`, keep as many entries, with `... (N more)` after them (since 4.20.5; before, they were whole) |
| `MaxRequestDocuments` | `int` | `10` | How many entries of a request's documents (an insert's) or statements (an update's, a delete's, a client bulkWrite's) a request note holds; `... (N more documents not shown)` or `... (N more)` follows on its own line (4.20.0+) |
| `IgnoredCommands` | `HashSet<string>` | See below | Commands to ignore entirely (not logged even when test info is available) |
| `TrackGetMore` | `bool` | `false` | Whether to track `getMore` cursor continuation commands |
| `SetupVerbosity` | `MongoDbTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `MongoDbTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |

> **Dual-Resolution:** the subscriber resolves test identity from the HTTP request headers when a command runs inside the SUT's request pipeline, through an `IHttpContextAccessor`: the one passed to the `MongoDbTrackingSubscriber` constructor (v2.23.0+), else `MongoDbTrackingOptions.HttpContextAccessor` (4.10.0+). `AddMongoDbTestTracking` passes the options' accessor, else the container's. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

### Default Ignored Commands

These MongoDB internal/handshake commands are ignored by default:

- `isMaster`, `hello` — server handshake
- `saslStart`, `saslContinue` — authentication
- `ping` — health check
- `buildInfo` — server metadata
- `getLastError` — legacy error check
- `killCursors` — cursor cleanup
- `endSessions` — session cleanup

Override `IgnoredCommands` to customise:

```csharp
new MongoDbTrackingOptions
{
    IgnoredCommands = ["isMaster", "hello"] // Only ignore these two
}
```

---

## ITrackingComponent

`MongoDbTrackingSubscriber` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry`. The invocation count increments for every command (including ignored ones), so you can verify MongoDB was actually contacted:

```csharp
var subscriber = new MongoDbTrackingSubscriber(options);

// ... run test ...

Assert.True(subscriber.WasInvoked);
Assert.Equal(3, subscriber.InvocationCount);
```

Or use `TrackingComponentRegistry.GetUnusedComponents()` to find services that were wired up but never called.

---

## Response Payload Capture (v2.37.0+)

A reply's note is JSON (since 4.19.6), on driver 2.x and 3.x alike:

- A cursor's batch (a find's or an aggregate's `firstBatch`, a getMore's `nextBatch`) is the documents as an array, `[]` when there are none, held to `MaxResponseDocuments`.
- Any other reply is the reply without the server's bookkeeping (`ok`, `$clusterTime`, `operationTime`, `electionId` and `opTime`, and on a sharded cluster `recoveryToken`, `retriedStmtIds`, `readOnly` and `$replData`). An update is `{ "n" : 1, "nModified" : 0 }`, an upsert names the new `_id` under `upserted`, a findAndModify holds `lastErrorObject` and `value` (`"value" : null` when it took nothing), and a distinct its `values`. A cursor beside other fields is replaced by its batch.
- A reply with nothing but bookkeeping has no note, and `serverStatus`, `dbStats` and `collStats` replies are left out at **Detailed** and **Summarised**.
- Values are MongoDB relaxed extended JSON, the same bytes whichever driver the host runs: `{ "$oid" : "…" }`, `{ "$date" : "2024-01-01T00:00:00.123Z" }`, a GUID as `{ "$uuid" : "…" }`, and a binary over 256 bytes as `"[binary: 261,120 bytes, subtype 00]"`. A document keeps the driver's spacing on one line, so a redaction pattern written for the driver's text (`"email" : "…"`) matches it. The diagram re-indents it and offers the YAML view.
- At **Raw** the note is the whole reply, bookkeeping and large binaries included, in the same JSON.

Before 4.19.6 the note was `n=…, nModified=…` text with the batch after it in the driver's own syntax (the mongo shell's on driver 2.x), which the YAML view and `kronikol query` could not read.

What `--where` can compare in a note depends on how the application maps its data, not on Kronikol: by default MongoDB.Driver 2.x stores a C# `decimal` as a string (`"1000.50"`) and 3.x as a Decimal128, which the note writes `{ "$numberDecimal" : "1000.50" }`. Neither is a JSON number, so an ordering such as `--where '$.Amount > 500'` counts it as not a number and leaves it out (see [[Querying Reports|Querying-Reports]]).

### Failures

A command the server refused is drawn as a failure (`500`), and its note is the server's reply without the bookkeeping: `{ "errmsg" : "unknown operator: $bogus", "code" : 2, "codeName" : "BadValue" }`. Since 4.19.6 so is a write error, which the server sends as `ok: 1` with `writeErrors` or a `writeConcernError`, and a client `bulkWrite` whose reply counts `nErrors`; before, a duplicate key was drawn `OK`. The call's error is the server's `errmsg` (for a write error, the first one), so `Failures.md` and `kronikol query` say why it failed. A failure that brought no reply, such as a timeout, keeps the driver's message. The server's message can quote what the command carried (a duplicate key names the key that collided), so `CaptureRedaction`'s content patterns run over the call's error as they run over its notes (since 4.20.5; from 4.19.6 to 4.20.2 the error kept what a pattern hid in the note). A write the server refused claims no document for the scenario (since 4.20.5; before, a duplicate-key insert claimed another scenario's document).

A failure the client met with no reply from the server, such as a dropped connection or a timeout, is answered `!` and the exception's type, with its message chain in `error`, where it was a `500` no server sent (5.34.3, #232). History's older rules still read the call as the release before recorded it, so a suite that upgrades reads no change there ([[Cross-Run History]]).

No exception from the subscriber reaches the driver (since 4.19.6). A command it cannot record is left out of the diagrams, and the report says so once, as a `CaptureDegraded` diagnostic.

### Tuning Response Output

```csharp
new MongoDbTrackingOptions
{
    Verbosity = MongoDbTrackingVerbosity.Summarised,
    LogResponseContent = true,          // default: the documents a reply returns
    MaxResponseDocuments = 10           // capture up to 10 documents (default: 10)
}
```

> **Note:** MongoDB uses `MaxResponseDocuments` instead of `MaxResponseRows` since responses contain BSON documents rather than tabular rows.

---

## Document ownership

A document a scenario wrote is the scenario's (3.19.0). Every attributed write (Insert, Update, FindAndModify)
records its document in `TestCorrelationStore` when `AutoCorrelateWrites` is on. When a later command on that
document resolves no scenario at all, such as a hosted service detached from every test
(`DetachHostedServicesFromTestIdentity`, 3.17.0) claiming, retrying and failing an outbox row, the subscriber
attributes that one command to the document's last attributed writer, with `attributionSource: "DocumentOwner"`
in the data files. The poll before the claim stays the host's, while the claim and the updates land where the
seed did. A command that already has a scenario is never re-attributed, a command that names no single `_id`
is never a candidate (except the claim by filter, below), and a command attributed this way after its owner's
scenario ended expires like an inherited one (see [[Background Thread Correlation]]).
`AttributeByDocumentOwner = false` switches it off.

**The claim by filter (3.20.0).** `findAndModify({status: Pending} -> {status: Processing})` is the idiomatic
claim, and it names no document until the server answers with the one it took. The subscriber defers such a
command's request half (when the flow had no scenario of its own) until the reply, attributes both halves by
the document the reply names, and keeps the request's original time and phase. A claim that took nothing is
nobody's.

**The owner window (3.20.0).** After a write attributed this way (an update, delete or findAndModify of the
scenario's document, or the claim above), the detached flow keeps the scenario for every call it makes that
names no document, the dispatch between the claim and the status update through any tracked client, with
`attributionSource: "DocumentFlow"`, until its next command on a document that is not the scenario's: another
scenario's document, or a find, aggregate or count naming no `_id`, which is the poll. Those calls are held
until a command on the scenario's document confirms them and dropped otherwise, so two workers interleaving
in one flow never hand a call to the wrong scenario. A find by `_id` confirms a window and never opens one; a
command on a document nobody owns, or a multi-document write, leaves it as it is. Only a detached flow holds
a window, an operation in `ExcludedOperations` is invisible to it, and the store registers only attributed
writers. See [[Background Thread Correlation]].

Before 3.19.0 the store was never fed: the classifier named a document only from a top-level `filter`, which
no write command carries. A single inserted document (`documents[0]._id`), a single update by `_id`
(`updates[0].q._id`) and a `findAndModify` by `_id` (`query._id`) now name their document.

## Change Stream Correlation

If your application uses MongoDB Change Streams, background processing generates tracking entries on threads where test context is unavailable. `ChangeStreamCorrelation` attributes change items back to the originating test using `TestCorrelationStore`.

When `AutoCorrelateWrites` is `true` (the default), every tracked write (Insert, Update, FindAndModify) populates `TestCorrelationStore` with the document ID. When the Change Stream processes that document, `ChangeStreamCorrelation` looks up the test identity from the store. Before 3.19.0 no write reached the store (see [Document ownership](#document-ownership)).

### `ChangeStreamCorrelation.Wrap<T>()`

Wraps a single-item Change Stream handler:

```csharp
ChangeStreamCorrelation.Wrap<MyDocument>(
    async (item, ct) =>
    {
        await ProcessChange(item);
    },
    serviceName: "MongoDB",
    idSelector: doc => doc.Id)
```

### `ChangeStreamCorrelation.WrapBatch<T>()`

Wraps a batch handler:

```csharp
ChangeStreamCorrelation.WrapBatch<MyDocument>(
    async (items, ct) =>
    {
        foreach (var item in items)
            await ProcessChange(item);
    },
    serviceName: "MongoDB",
    idSelector: doc => doc.Id)
```

See [[Background Thread Correlation]] and [[Parallel-Safe Background Correlation]] for more details on the correlation system.

---

## Event Correlation

The subscriber uses `ConcurrentDictionary<int, PendingOperation>` keyed by `RequestId` to correlate `CommandStartedEvent` → `CommandSucceededEvent`/`CommandFailedEvent`. This handles concurrent operations correctly — multiple in-flight commands on different connections don't interfere with each other.

If a `CommandSucceededEvent` or `CommandFailedEvent` arrives without a matching `CommandStartedEvent` (e.g., due to race conditions or late subscription), it is silently ignored.
