Track **Google Cloud Bigtable** operations in your test diagrams using the `Kronikol.Extensions.Bigtable` NuGet package. This extension wraps `BigtableClient` to capture row-level operations with table name extraction and configurable verbosity.

> **Using a shared library or abstraction layer?** If your code doesn't use the Bigtable SDK directly — e.g. it goes through a shared data-access library, wrapper, or custom abstraction — this extension won't be able to intercept the underlying calls. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

### Installation

```
dotnet add package Kronikol.Extensions.Bigtable
```

---

### Client versions

The package asks for `Google.Cloud.Bigtable.V2` 3.0.0 or later, so a suite can pin whichever 3.x its application ships
with. The package's own suite runs on the newest 3.x, and in CI on 3.0.0 as well. A project that takes the client only
through this package resolves 3.0.0; reference the client yourself for a newer one.

### How It Works

Google Cloud Bigtable uses gRPC internally, so `DelegatingHandler` interception is not viable. Instead, this extension uses a **tracker/classifier pattern**:

- `BigtableTracker` implements `ITrackingComponent` and handles request/response logging with `DependencyCategory: "Bigtable"`, and logs `RequestResponseMetaType.Default` (it logged `Event` before 5.27.14)
- `BigtableOperationClassifier` classifies method calls into operation types and generates diagram labels

---

### Supported Operations

| Operation | Enum Value | Description |
|-----------|-----------|-------------|
| Read rows | `BigtableOperation.ReadRows` | Read one or more rows with optional filters |
| Mutate single row | `BigtableOperation.MutateRow` | Apply mutations to a single row |
| Mutate multiple rows | `BigtableOperation.MutateRows` | Batch mutations across multiple rows |
| Check and mutate | `BigtableOperation.CheckAndMutateRow` | Conditional mutation (read-modify-write) |
| Read-modify-write | `BigtableOperation.ReadModifyWriteRow` | Atomic read-modify-write on a single row |
| Sample row keys | `BigtableOperation.SampleRowKeys` | Get a sample of row keys for splitting |
| Fallback | `Other` | Unrecognised methods |

---

### Verbosity Levels

#### `BigtableTrackingVerbosity.Summarised`

- **Label**: Short operation name (e.g. `ReadRows`, `MutateRow`, `CheckAndMutate`)
- **Content**: Omitted
- **URI**: `bigtable:///my-table`

#### `BigtableTrackingVerbosity.Detailed`

- **Label**: Operation with table name (e.g. `ReadRows ← my-table`, `MutateRow → my-table`, `MutateRows (×5) → my-table`)
- **Content**: Included
- **URI**: `bigtable:///my-table` (short name extracted from full resource path)

#### `BigtableTrackingVerbosity.Raw`

- **Label**: Full info including resource paths and row keys
- **Content**: Full details
- **URI**: `bigtable:///projects/p/instances/i/tables/my-table`

---

### Resource Name Extraction

Bigtable uses full resource paths like `projects/my-project/instances/my-instance/tables/my-table`. At Detailed and Summarised verbosity, the short table name is extracted:

- `projects/my-project/instances/my-instance/tables/my-table` → `my-table`

---

### Setup

#### Option A: Direct Tracker Usage

```csharp
using Kronikol.Extensions.Bigtable;

var tracker = new BigtableTracker(new BigtableTrackingOptions
{
    ServiceName = "Bigtable",
    CallerName = "OrdersApi",
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
});

// Classify and log
var op = BigtableOperationClassifier.Classify("ReadRows", tableName);
var (reqId, traceId) = tracker.LogRequest(op, "filter expression");

// ... execute Bigtable operation ...

tracker.LogResponse(op, reqId, traceId, "5 rows returned");
```

#### Option B: DI Registration

```csharp
services.AddBigtableTestTracking(options =>
{
    options.ServiceName = "Bigtable";
    options.CallerName = "OrdersApi";
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

Then inject `BigtableTracker` where needed.

---

### Configuration

#### `BigtableTrackingOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"Bigtable"` | Display name in diagrams for the Bigtable service |
| `CallerName` | `string` | `"Caller"` | Calling service name in diagrams |
| `Verbosity` | `BigtableTrackingVerbosity` | `Detailed` | Verbosity level (`Raw`, `Detailed`, `Summarised`) |
| `ExcludedOperations` | `HashSet<BigtableOperation>` | `[]` | Operations to suppress entirely (e.g. `[BigtableOperation.SampleRowKeys]`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Provides test context for log correlation. The request headers come first when `HttpContextAccessor` sees a request |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Bigtable package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `SetupVerbosity` | `BigtableTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `BigtableTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | 4.11.0+. Resolves the scenario from the test-tracking request headers when a call is tracked inside a host's request pipeline. Pass the host's own (`sp.GetService<IHttpContextAccessor>()`): ASP.NET Core fills an accessor only in a host that registers one (`AddHttpContextAccessor()`, which `TrackDependenciesForDiagrams` calls). An accessor passed to the `BigtableTracker` constructor takes precedence, and `AddBigtableTestTracking` uses the container's when this is null |

---

### Diagram Label Examples

| Operation | Raw | Detailed | Summarised |
|---|---|---|---|
| Read rows | `ReadRows table=projects/p/instances/i/tables/users row=` | `ReadRows ← users` | `ReadRows` |
| Mutate single row | `MutateRow table=projects/p/instances/i/tables/users row=user123` | `MutateRow → users` | `MutateRow` |
| Mutate batch (5 rows) | `MutateRows table=projects/p/instances/i/tables/users row=` | `MutateRows (×5) → users` | `MutateRow` |
| Check and mutate | `CheckAndMutateRow table=.../users row=user123` | `CheckAndMutate → users` | `CheckAndMutate` |
| Read-modify-write | `ReadModifyWriteRow table=.../users row=user123` | `ReadModifyWrite → users` | `ReadModifyWrite` |
| Sample row keys | `SampleRowKeys table=.../users row=` | `SampleRowKeys ← users` | `SampleRowKeys` |

---

### ITrackingComponent

`BigtableTracker` implements `ITrackingComponent` and auto-registers:

- `ComponentName`: `"BigtableTracker ({ServiceName})"`
- `WasInvoked`: `true` after first operation
- `InvocationCount`: Total operations logged

---

### See Also

- [[Integration Spanner Extension]]
- [[Integration BigQuery Extension]]
- [[Integration CosmosDB Extension]]
- [[Integration DynamoDB Extension]]
