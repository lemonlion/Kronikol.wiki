Track **Google Cloud Spanner** operations in your test diagrams using the `Kronikol.Extensions.Spanner` NuGet package. This extension supports **gRPC interception** (recommended), **ADO.NET wrapping**, and **manual tracking**.

> **Using a shared library or abstraction layer?** If your code doesn't use the Spanner SDK directly — e.g. it goes through a shared data-access library, wrapper, or custom abstraction — this extension won't be able to intercept the underlying calls. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

> **Using Spanner-specific methods like `CreateInsertCommand`, `CreateSelectCommand`, `CreateInsertOrUpdateCommand`?** Option A (ADO.NET Wrapping) only intercepts commands created via `DbConnection.CreateCommand()` with raw SQL. Spanner-specific factory methods bypass `CreateDbCommand()` and will **not** be tracked. Use **Option D** (gRPC Interception) instead — it tracks all operations regardless of which `SpannerConnection` method was used.

### Installation

```
dotnet add package Kronikol.Extensions.Spanner
```

---

### Client versions

The package asks for `Google.Cloud.Spanner.Data` and `Google.Cloud.Spanner.V1` 5.0.0 or later, and for
`Grpc.Core.Api` 2.66.0 or later, the least Spanner.Data 5.0.0 needs, so a suite can pin whichever 5.x its application
ships with. The package's own suite runs on the newest 5.x, and in CI on 5.0.0 as well. A project that takes the client
only through this package resolves 5.0.0; reference the client yourself for a newer one.

### How It Works

Google Cloud Spanner has two .NET client libraries:

1. **ADO.NET** (`Google.Cloud.Spanner.Data`) — `SpannerConnection`, `SpannerCommand`, standard `DbCommand.ExecuteReader()` etc.
2. **Low-level gRPC** (`Google.Cloud.Spanner.V1`) — `SpannerClient`, direct RPC calls like `ExecuteSql`, `Read`, `Commit`.

This extension provides two interception paths:

- **`SpannerTrackingInterceptor`** (v2.27.0+) intercepts at the gRPC transport layer via `SpannerSettings.Interceptor`. Captures **all** operations including Spanner-specific methods. **Recommended.**
- `TrackingSpannerConnection` wraps `DbConnection` and intercepts SQL commands created via `CreateCommand()` only.

`SpannerTracker` provides direct `LogRequest`/`LogResponse` pairing for manual logging when needed.

All paths use `SpannerOperationClassifier` to classify operations and `SpannerTracker` to log to `RequestResponseLogger` with `DependencyCategory: "Spanner"`. A statement is a call, so it logs `RequestResponseMetaType.Default` (it logged `Event` before 5.27.14).

---

### Supported Operations

| Operation | SQL Pattern | gRPC Method |
|-----------|------------|-------------|
| `Query` | `SELECT ...` | `ExecuteSql`, `ExecuteStreamingSql` carrying a SELECT, or a statement that begins with none of the other keywords (a `WITH` query, say) |
| `Read` | — | `Read` |
| `StreamingRead` | — | `StreamingRead` |
| `Insert` | `INSERT INTO ...` | `ExecuteSql` or `ExecuteStreamingSql` carrying the statement, or a `Commit` whose first mutation inserts |
| `Update` | `UPDATE ...` | `ExecuteSql` or `ExecuteStreamingSql` carrying the statement, or a `Commit` whose first mutation updates |
| `Delete` | `DELETE FROM ...` | `ExecuteSql` or `ExecuteStreamingSql` carrying the statement, or a `Commit` whose first mutation deletes |
| `InsertOrUpdate` | — | Mutation-based |
| `Replace` | — | Mutation-based |
| `Commit` | — | `Commit` |
| `Rollback` | — | `Rollback` |
| `BeginTransaction` | — | `BeginTransaction` |
| `BatchDml` | — | `ExecuteBatchDml` |
| `PartitionQuery` | — | `PartitionQuery` |
| `PartitionRead` | — | `PartitionRead` |
| `Ddl` | `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE` | — |
| `CreateSession` | — | `CreateSession`, `BatchCreateSessions` |
| `DeleteSession` | — | `DeleteSession` |

---

### Verbosity Levels

#### `SpannerTrackingVerbosity.Summarised`

- **Label**: Short keyword (e.g. `SELECT`, `INSERT`, `Commit`)
- **Request content**: Omitted
- **Response content**: Row counts, column names, row previews (when `LogResponseContent = true`); none through the server observer
- **URI**: `spanner:///TableName` or `spanner:///unknown`

#### `SpannerTrackingVerbosity.Detailed`

- **Label**: Operation with table name (e.g. `SELECT FROM Users`, `INSERT INTO Orders`)
- **Request content**: SQL text (if `LogSqlText = true`), through the ADO.NET wrapper, the gRPC interceptor and the server observer (`SpannerTracker.CreateServerObservers`) alike. Before 4.16.1 the interceptor and the observer sent the SQL text whatever `LogSqlText` said. Both show a read as `Read table: {table}` and a commit as its mutations (`INSERT Orders; UPDATE Users`)
- **Response content**: Row counts, column names, row previews (when `LogResponseContent = true`); none through the server observer
- **URI**: `spanner:///TableName`

#### `SpannerTrackingVerbosity.Raw`

- **Label**: a statement's SQL keyword (`Select`, `Insert`, `Update`, `Delete`, `Create`, `Alter` or `Drop`; `Spanner` when it begins with any other word). Through the gRPC interceptor and the server observer, a call other than `ExecuteSql` and `ExecuteStreamingSql` is labelled with its operation instead (`Read`, `StreamingRead`, `BatchDml`, `BeginTransaction` and so on), and a commit with the kind of its first mutation (`Insert`, `InsertOrUpdate`, …), or `Commit` when it has none
- **Request content**: a statement's SQL text, whatever `LogSqlText` says (`LogParameters` is obsolete and not read). Through the ADO.NET wrapper the statement's parameters follow on a new line (`-- Parameters: name=value, …`); through the gRPC interceptor and the server observer there are none, a batch shows its statements, a read `Read table: {table}` and a commit its mutations (`INSERT Orders; UPDATE Users`)
- **Response content** (when `LogResponseContent = true`): through the ADO.NET wrapper, and for the gRPC interceptor's streaming reads (`ExecuteStreamingSql`, `StreamingRead`), row counts, column names and row previews as `ResponseDetail` sets them; for the interceptor's other calls, the response message as JSON; through the server observer, none. Since 4.16.1 a `google.protobuf.Any` in that JSON, such as a failed batch statement's `google.rpc.Status` details, is written as its `"@type"` and `"@value"`; before, writing one threw, which failed the application's call whenever `Verbosity`, `SetupVerbosity` or `ActionVerbosity` was `Raw`
- **URI**: `spanner:///databaseId/TableName` through the gRPC interceptor, which takes the database id from the request; `spanner:///unknown/TableName` through the ADO.NET wrapper and the server observer, which have no database id

Response content is shown at **all** verbosity levels when `LogResponseContent = true` (the default). With `LogResponseContent = false`, through the ADO.NET wrapper a query's or a scalar's response arrow has no note, and a command that changed rows still says how many, except at **Summarised**; through the gRPC interceptor no response has a note, at any level. A call that fails keeps status `Error` and its message, the message left out at **Summarised** when `LogResponseContent = false`.

Since 5.15.1 a streamed read through the gRPC interceptor (`ExecuteStreamingSql`, `StreamingRead`) that fails is drawn so too, and with `LogResponseContent = false` it is answered when its stream ends. Before, a streamed read that failed was drawn as an answer (4.4.1 drew the interceptor's unary calls so), and with `LogResponseContent = false` every streamed read was answered as its call started, before its stream was read.

Since 4.16.1 a phase whose `SetupVerbosity` or `ActionVerbosity` differs from `Verbosity` gets that verbosity's own request content through the ADO.NET wrapper, the gRPC interceptor and the server observer alike (before, the interceptor and the observer gave such a phase none when `Verbosity` was `Summarised`, and the ADO.NET wrapper gave a `Detailed` phase the Raw content, parameters included, when `Verbosity` was `Raw`).

**A call that fails is drawn with its error** (since 4.4.1), through the ADO.NET wrapper and through the gRPC interceptor: a response arrow with status `Error`, with the exception's message as its note, and the exception reaches your code unchanged. Before 4.4.1 a failed statement through the wrapper left a request with no response, and the interceptor drew a failed call as an answer with no status and no content. Since 4.16.1 the server observer draws a call whose gRPC status is not `OK` the same way, a response with status `Error`, with the status's name (`NotFound`, for example) as its note, whether or not it paired the response with its request; before, it drew such a call as an answer with no status and no content.

---

### Choosing a Setup Option

| Option | Approach | Tracks Spanner-specific methods | Works with real Spanner | WebApplicationFactory | Requires prod code changes | Best for |
|--------|----------|------|------|------|------|------|
| **A** | ADO.NET wrapping | No — only `CreateCommand()` with raw SQL | Yes | Yes | Yes (return `DbConnection`) | Code using raw SQL via `DbCommand` |
| **B** | Manual tracker | Yes (you log manually) | Yes | Yes | No | Full control, custom logging |
| **C** | DI registration | Registers tracker only | Yes | Yes | No | Used with B or D |
| **D** ⭐ | gRPC interception | **Yes — all operations** | **Yes** | **Yes** (with `IHttpContextAccessor`) | **No** | **Recommended for most users** |

---

### Setup

#### Option A: ADO.NET Wrapping (SpannerConnection)

> ⚠️ This only intercepts commands created via `DbConnection.CreateCommand()` with raw SQL. Spanner-specific methods like `CreateInsertCommand`, `CreateSelectCommand`, `CreateInsertOrUpdateCommand` are **not** tracked. Use **Option D** for full coverage.

Wrap your `SpannerConnection` (or any `DbConnection`) with `WithTestTracking()`:

```csharp
using Kronikol.Extensions.Spanner;

var connection = new SpannerConnection(connectionString);
var trackingConnection = connection.WithTestTracking(new SpannerTrackingOptions
{
    ServiceName = "Spanner",
    CallerName = "OrdersApi",
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
});

// Use trackingConnection in place of connection
using var cmd = trackingConnection.CreateCommand();
cmd.CommandText = "SELECT * FROM Users WHERE Id = @id";
// ...
```

The tracking connection creates `TrackingSpannerCommand` wrappers that intercept `ExecuteReader`, `ExecuteNonQuery`, and `ExecuteScalar` (both sync and async).

#### Option B: Direct Tracker Usage (gRPC / manual)

> **Prefer Option D** for automatic tracking. Use Option B when you need full control over what is logged, or when integrating with a custom gRPC client.

For low-level `SpannerClient` usage or manual logging:

```csharp
using Kronikol.Extensions.Spanner;

var tracker = new SpannerTracker(new SpannerTrackingOptions
{
    ServiceName = "Spanner",
    CallerName = "OrdersApi",
    CurrentTestInfoFetcher = () => (testName, testId)
});

// Classify and log
var op = SpannerOperationClassifier.ClassifyGrpc("ExecuteSql", "Users", databaseId);
var (reqId, traceId) = tracker.LogRequest(op, "SELECT * FROM Users");

// ... execute operation ...

tracker.LogResponse(op, reqId, traceId, "5 rows returned");
```

#### Option C: DI Registration

> This registers `SpannerTracker` in DI. Combine with **Option D** (gRPC interception) to enable automatic operation capture.

```csharp
services.AddSpannerTestTracking(options =>
{
    options.ServiceName = "Spanner";
    options.CallerName = "OrdersApi";
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

Then inject `SpannerTracker` where needed.

#### Option D: gRPC Interception (Recommended) — v2.27.0+

Intercepts at the gRPC transport layer underneath `SpannerConnection` via `SpannerSettings.Interceptor`. Captures **all** operations — `CreateInsertCommand`, `CreateSelectCommand`, mutations, DML, DDL, transactions — regardless of which `SpannerConnection` method was used. **Zero production code changes required.**

##### How It Works

```
SpannerConnection (sealed — unchanged)
  └── CreateInsertCommand / CreateSelectCommand / CreateCommand / etc.
       └── Internal SpannerClient
            └── gRPC CallInvoker
                 └── SpannerTrackingInterceptor ← intercepts here
                      ├── Classifies: method name + SQL + table from protobuf
                      ├── Logs to SpannerTracker
                      └── Forwards to real gRPC channel
```

##### Basic Setup

```csharp
using Kronikol.Extensions.Spanner;

var builder = new SpannerConnectionStringBuilder
{
    DataSource = "projects/my-project/instances/my-instance/databases/my-db"
};

builder.WithTestTracking(new SpannerTrackingOptions
{
    ServiceName = "Spanner",
    CallerName = "OrdersApi",
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
});

var connection = new SpannerConnection(builder);
// All operations — including CreateInsertCommand, CreateSelectCommand — are now tracked
```

##### DI Setup (WebApplicationFactory)

> ⚠️ **Important:** In `WebApplicationFactory` / `TestServer` scenarios, `AsyncLocal`-based test identity (e.g. `CurrentTestInfo.Fetcher`) does **not** propagate through the TestServer's HTTP request pipeline to the gRPC interceptor. You **must** pass `IHttpContextAccessor` so the interceptor reads test identity from HTTP headers (propagated by `TestTrackingMessageHandler`). Without this, the interceptor fires but silently skips all operations because it cannot determine which test is running.

```csharp
var trackingOptions = new SpannerTrackingOptions
{
    ServiceName = "Spanner",
    CallerName = "OrdersApi",
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

// Create the builder inside the DI factory so IHttpContextAccessor is available
services.AddSingleton<ISpannerConnectionFactory>(sp =>
{
    var httpContextAccessor = sp.GetService<IHttpContextAccessor>();
    var builder = new SpannerConnectionStringBuilder { DataSource = "..." }
        .WithTestTracking(trackingOptions, httpContextAccessor);
    return new TrackedFactory(() => new SpannerConnection(builder));
});
```

The `IHttpContextAccessor` overload (v2.27.3+) resolves test identity in this order:
1. `IHttpContextAccessor` → reads `test-tracking-current-test-name` / `test-tracking-current-test-id` headers set by `TestTrackingMessageHandler`
2. Falls back to `CurrentTestInfoFetcher` (AsyncLocal) — works when called from the test thread directly

##### With Spanner.InMemoryEmulator

> ⚠️ When using `EmulatorDetection.EmulatorOnly`, you **must** set the `SPANNER_EMULATOR_HOST` environment variable and **must not** set `Host`/`Port` on the builder — the SDK forbids an explicit endpoint when the emulator env var is present.

```csharp
var server = new FakeSpannerServer();
server.Start();

// Set emulator env var — required by the SDK's SpannerClientBuilder
Environment.SetEnvironmentVariable("SPANNER_EMULATOR_HOST", $"localhost:{server.Port}");

var trackingOptions = new SpannerTrackingOptions
{
    ServiceName = "Spanner",
    CallerName = "OrdersApi",
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
    ExcludedOperations =
    {
        SpannerOperation.CreateSession,
        SpannerOperation.DeleteSession,
        SpannerOperation.BeginTransaction
    }
};

// In a WebApplicationFactory, create inside a DI factory to access IHttpContextAccessor:
services.AddSingleton<ISpannerConnectionFactory>(sp =>
{
    var httpContextAccessor = sp.GetService<IHttpContextAccessor>();
    var builder = new SpannerConnectionStringBuilder
    {
        DataSource = server.DataSource,
        EmulatorDetection = EmulatorDetection.EmulatorOnly
    }.WithTestTracking(trackingOptions, httpContextAccessor);
    return new MyConnectionFactory(builder);
});
```

For **non-WebApplicationFactory** scenarios (e.g. direct test usage), the simpler form without `IHttpContextAccessor` works. From 4.11.0 it also reads `SpannerTrackingOptions.HttpContextAccessor`, as does `connection.WithTestTracking(options)`:

```csharp
var builder = new SpannerConnectionStringBuilder
{
    DataSource = server.DataSource,
    EmulatorDetection = EmulatorDetection.EmulatorOnly
}.WithTestTracking(trackingOptions);

var connection = new SpannerConnection(builder);
```

##### What Gets Captured

| SpannerConnection Method | gRPC Method Intercepted | Extracted Data |
|--------------------------|------------------------|----------------|
| `CreateInsertCommand("Users")` | `Commit` (mutation) | Table: Users, Op: Insert |
| `CreateSelectCommand(sql)` | `ExecuteSql` | SQL text, table from SQL |
| `CreateInsertOrUpdateCommand("Users")` | `Commit` (mutation) | Table: Users, Op: InsertOrUpdate |
| `CreateUpdateCommand("Users")` | `Commit` (mutation) | Table: Users, Op: Update |
| `CreateDeleteCommand("Users", keys)` | `Commit` (mutation) | Table: Users, Op: Delete |
| `CreateDmlCommand(sql)` | `ExecuteSql` | SQL text, table from SQL |
| `CreateReadCommand(table, ...)` | `Read` | Table name |
| `CreateBatchDmlCommand()` | `ExecuteBatchDml` | SQL text per statement |
| `connection.CreateCommand()` + raw SQL | `ExecuteSql` | SQL text, table from SQL |

##### Excluding Noisy Operations

Session and transaction management generates many gRPC calls. Exclude them for cleaner diagrams:

```csharp
options.ExcludedOperations = new HashSet<SpannerOperation>
{
    SpannerOperation.CreateSession,
    SpannerOperation.DeleteSession,
    SpannerOperation.BeginTransaction
};
```

##### Technical Detail: SessionPoolManager

`WithTestTracking` creates a custom `SessionPoolManager` via `SessionPoolManager.CreateWithSettings(new SessionPoolOptions(), settings)` where `settings.Interceptor` is set to a `SpannerTrackingInterceptor`. This is the documented public API of the Spanner SDK — not a hack or reflection. The `SessionPoolManager` is assigned to `builder.SessionPoolManager`, which `SpannerConnection` uses to create its internal `SpannerClient`.

---

### Configuration

#### `SpannerTrackingOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"Spanner"` | Display name in diagrams for the Spanner service |
| `CallerName` | `string` | `"Caller"` | Calling service name in diagrams |
| `Verbosity` | `SpannerTrackingVerbosity` | `Detailed` | Verbosity level (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Provides test context for log correlation. The request headers come first when `HttpContextAccessor` sees a request |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Spanner package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `LogSqlText` | `bool` | `true` | Include SQL text in logged content (Detailed mode) |
| `LogParameters` | `bool` | `false` | ~~Include command parameters in logged content (Raw mode)~~ **Obsolete** — Raw verbosity now always includes parameters. This property is no longer used |
| `ExcludedOperations` | `HashSet<SpannerOperation>` | `[]` | Operations to skip (e.g. `CreateSession`, `DeleteSession`) |
| `SetupVerbosity` | `SpannerTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `SpannerTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action |
| `LogResponseContent` | `bool` | `true` | Include response data in diagram response arrows at all verbosity levels (v2.37.3+). With `false`, through the ADO.NET wrapper a query's or a scalar's response arrow has no note and a command that changed rows still says how many, except at Summarised; through the gRPC interceptor no response has a note. A call that fails keeps status `Error` |
| `MaxResponseRows` | `int` | `10` | Maximum rows to capture in response content |
| `ResponseDetail` | `SpannerResponseDetail` | *(follows verbosity)* | Level of detail for response content: `RowCountOnly`, `RowCountAndColumns`, or `FullRows`; unset = `FullRows` at Raw/Detailed, `RowCountAndColumns` at Summarised |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | 4.11.0+. Resolves the scenario from the test-tracking request headers when a statement runs inside a host's request pipeline. Pass the host's own (`sp.GetService<IHttpContextAccessor>()`): ASP.NET Core fills an accessor only in a host that registers one (`AddHttpContextAccessor()`, which `TrackDependenciesForDiagrams` calls). `AddSpannerTestTracking` uses the container's when this is null, and an accessor passed to a constructor takes precedence |

---

### Spanner vs Dapper Extension

If you already use the [[Integration Dapper Extension]], it can also intercept `SpannerConnection` queries (since `SpannerConnection` is a `DbConnection`). The key difference:

| | Spanner Extension | Dapper Extension |
|---|---|---|
| **Classification** | Spanner-specific (Read, StreamingRead, Mutations, DDL, Partitioned ops) | Generic SQL (SELECT, INSERT, UPDATE, DELETE) |
| **gRPC support** | Yes (SpannerClient wrapping + classifier) | No |
| **Dependency category** | `Spanner` | `SQL` |
| **URI scheme** | `spanner:///` | `sql:///` |

Use the Spanner extension when you want Spanner-specific operation visibility. Use the Dapper extension if you only need basic SQL classification.

---

### Response Payload Capture (v2.36.5+)

Response arrows in diagrams show actual data instead of being empty. The `ResponseDetail` option controls the level of detail:

| `ResponseDetail` | Example output |
|---|---|
| `RowCountOnly` | `3 rows` |
| `RowCountAndColumns` *(default at Summarised verbosity)* | `3 rows [Name, Email, CreatedAt]` |
| `FullRows` *(default at Raw/Detailed verbosity)* | JSON row preview (up to `MaxResponseRows`) |

Streaming responses (`ExecuteStreamingSql`, `StreamingRead`) are accumulated and logged after stream completion or disposal. `CommitResponse` and `ExecuteBatchDmlResponse` are also formatted.

### Tuning Response Output

```csharp
new SpannerTrackingOptions
{
    Verbosity = SpannerTrackingVerbosity.Summarised,
    LogResponseContent = true,                                  // default — show response data
    ResponseDetail = SpannerResponseDetail.RowCountOnly,        // just "3 rows" instead of column names
    MaxResponseRows = 10                                        // capture up to 10 rows (default: 10)
}
```

---

### ITrackingComponent

`SpannerTracker` and `TrackingSpannerConnection` both implement `ITrackingComponent` and auto-register:

- `ComponentName`: `"SpannerTracker ({ServiceName})"`
- `WasInvoked`: `true` after first operation
- `InvocationCount`: Total operations logged

---

### See Also

- [[Integration Grpc Extension]] — gRPC interception patterns (generic)
- [[Integration Dapper Extension]]
- [[Integration BigQuery Extension]]
- [[Integration Bigtable Extension]]
- [[Integration CosmosDB Extension]]
- [[Phase-Aware Tracking]] — per-phase verbosity overrides
- [Spanner.InMemoryEmulator](https://github.com/lemonlion/Spanner.InMemoryEmulator) — in-memory fake for testing

## A call that fails

A call that fails is answered `Error`, as before, with its reason now in `error` too (5.34.3, #232). A call that fails with anything but an `RpcException`, and a synchronous throw in the interceptor, are answered as well, where they had no answer, and a stream that faults with an exception that is not gRPC's is answered as failed, where it read as a success. History's older rules still read the call as the release before recorded it, so a suite that upgrades reads no change there ([[Cross-Run History]]).
