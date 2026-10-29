The `Kronikol.Extensions.BigQuery` package adds Google BigQuery REST API operation tracking to your test diagrams. Instead of showing raw HTTP requests like `POST /bigquery/v2/projects/my-project/queries`, your sequence diagrams show classified operations like `Query: /query` or `Insert: /mydataset/table/mytable`.

> **Using a shared library or abstraction layer?** If your code doesn't use the BigQuery SDK directly — e.g. it goes through a shared data-access library, wrapper, or custom abstraction — this extension won't be able to intercept the underlying calls. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

---

## How It Works

The Google BigQuery .NET SDK (`Google.Cloud.BigQuery.V2`) translates all operations into REST HTTP requests. `BigQueryTrackingMessageHandler` is a `DelegatingHandler` that intercepts these HTTP requests, classifies each one into a BigQuery operation (Query, Insert, Read, List, Create, Delete, Update, Cancel) using the HTTP method and URL path, then logs it to `RequestResponseLogger` with a human-readable label.

Because it logs to the same `RequestResponseLogger` as the standard `TestTrackingMessageHandler`, BigQuery operations appear alongside your HTTP API calls in the same sequence diagram — showing the complete flow from test → API → BigQuery.

---

## Install

```bash
dotnet add package Kronikol.Extensions.BigQuery
```

---

## Client versions and emulators

The package asks for `Google.Cloud.BigQuery.V2` 3.0.0 or later, so a suite can pin whichever 3.x its application
ships with. The package's own suite runs on the newest 3.x, and in CI on 3.0.0 as well. A project that takes the client
only through this package resolves 3.0.0; reference the client yourself for a newer one.

### Base URIs: emulators and gateways

The handler finds the API's own path wherever the client's `BaseUri` puts it, so a call is named the same against
Google's endpoint, the emulator's root (`http://localhost:9050/`, as Testcontainers' `GetEmulatorEndpoint()` returns
it), the emulator's `/bigquery/v2/` path or a gateway's prefix (`http://gateway.local/bq/`). Before 5.27.6 a root or a
prefix drew every call as `Other`, and `Summarised` recorded none of them but an upload's.

The emulator answers a resumable upload, which `UploadCsv` and the other load methods start, with an upload address on
its own bind address, `0.0.0.0`, which the client cannot send to, so the load throws. The diagram draws each failed
`PUT` with the exception's type as its status (`!HttpRequestException`) and its message as the error.

### `ExecuteQuery` and the BigQuery emulator

From 3.12.0 the client runs `ExecuteQuery` and `ExecuteQueryAsync` as one `jobs.query` call
(`POST /projects/{project}/queries`) whenever the query's options allow it, and asks for TIMESTAMP values in
microseconds in the request body. Earlier clients create a job (`POST /projects/{project}/jobs`) and then ask for its
results with that option in the URL. A query keeps the job path on 3.12.0 when it sets a job id or prefix, a priority,
a destination table or another job-only setting.

[goccy/bigquery-emulator](https://github.com/goccy/bigquery-emulator) reads the option from the request body from
0.6.1 (April 2024) on. An older emulator answers in seconds, and reading the column throws
`FormatException: The input string '1698364800.0' was not in a correct format.` Testcontainers' `BigQueryBuilder()`
without an image starts `ghcr.io/goccy/bigquery-emulator:0.4`, which is 0.4.4, in every release of the module (the
constructor has been marked obsolete since 4.10.0), so name a newer image:

```csharp
var emulator = new BigQueryBuilder("ghcr.io/goccy/bigquery-emulator:0.8.1").Build();
```

On a module older than 4.10.0, which has no such constructor, use `new BigQueryBuilder().WithImage(...)`.

Three gaps remain in 0.8.1 (checked on 2026-10-27 with clients 3.0.0, 3.11.0 and 3.12.0):

- A TIMESTAMP inside a RECORD, or in a REPEATED field, comes back as text (`2023-10-27 00:00:01.500000+00`) while the
  client asked for microseconds. Reading it throws `FormatException` with any client from 3.6.0, the first to ask for
  microseconds by default, through `ExecuteQuery` and `ListRows` alike
  ([goccy/bigquery-emulator#482](https://github.com/goccy/bigquery-emulator/issues/482); the open fix,
  [#492](https://github.com/goccy/bigquery-emulator/pull/492), does not yet cover a query run as a job).
- A query parameter's declared type is not used
  ([goccy/bigquery-emulator#511](https://github.com/goccy/bigquery-emulator/issues/511)), so `SELECT @p` with a
  TIMESTAMP parameter returns a STRING column.
- `ListRows` on a table returns the rows of the first table of that name in any dataset ([goccy/bigquery-emulator#532](https://github.com/goccy/bigquery-emulator/issues/532)).

The tracking handler records each reply as the emulator sent it and changes nothing the client receives.

---

## Verbosity Levels

The extension supports three verbosity levels that control how much detail appears in the diagrams:

| Level | Method shown | URI shown | Headers | Request body | Response body |
|---|---|---|---|---|---|
| **Raw** | HTTP method (`POST`, `GET`, etc.) | Full BigQuery REST API URI | All except excluded set | Full JSON | Full JSON |
| **Detailed** | Classified operation (`Query`) | Clean path with dataset/resource context (`/mydataset/table/mytable`) | Filtered (noisy Google API headers excluded) | Full JSON | Full JSON |
| **Summarised** | Classified operation (`Query`) | Resource type and name only (`/table/mytable`) | None | None | None |

The default is **Detailed**.

### Diagram Label Examples

| Operation | Raw | Detailed | Summarised |
|---|---|---|---|
| Run a query | `POST: /bigquery/v2/projects/proj/queries` | `Query: /query` | `Query: /query` |
| Get query results | `GET: /bigquery/v2/projects/proj/queries/job123` | `Query: /query/job123` | `Query: /query/job123` |
| Streaming insert | `POST: /bigquery/v2/projects/proj/datasets/ds/tables/tbl/insertAll` | `Insert: /ds/table/tbl` | `Insert: /table/tbl` |
| Read a table | `GET: /bigquery/v2/projects/proj/datasets/ds/tables/tbl` | `Read: /ds/table/tbl` | `Read: /table/tbl` |
| List tables | `GET: /bigquery/v2/projects/proj/datasets/ds/tables` | `List: /ds/table` | `List: /table` |
| Create a dataset | `POST: /bigquery/v2/projects/proj/datasets` | `Create: /dataset` | `Create: /dataset` |
| Delete a table | `DELETE: /bigquery/v2/projects/proj/datasets/ds/tables/tbl` | `Delete: /ds/table/tbl` | `Delete: /table/tbl` |
| Create a job (load) | `POST: /bigquery/v2/projects/proj/jobs` | `Create: /job` | `Create: /job` |
| Cancel a job | `POST: /bigquery/v2/projects/proj/jobs/job456/cancel` | `Cancel: /job/job456` | `Cancel: /job/job456` |
| Read a dataset | `GET: /bigquery/v2/projects/proj/datasets/ds` | `Read: /ds` | `Read: /dataset/ds` |
| List projects | `GET: /bigquery/v2/projects` | `List: /project` | `List: /project` |
| Send a load job's data | `PUT: /upload/bigquery/v2/projects/proj/jobs?uploadType=resumable&upload_id=...` | `Insert: /job` | `Insert: /job` |
| A call the classifier cannot name | `GET: /discovery/v1/apis` | `Other: /discovery/v1/apis` | `Other: /discovery/v1/apis` |

---

## Classified Operations

The classifier recognises these BigQuery operations from the SDK's HTTP traffic. It reads the path from its leftmost
`projects` segment that ends the path or is followed by `datasets`, `jobs`, `queries` or `serviceAccount`, so whatever
base the client was built with comes before it and is passed over. A custom method (`:getIamPolicy`) is split off at
its colon.

| Operation | HTTP Pattern |
|---|---|
| `Query` | `POST /projects/{proj}/queries` or `GET /projects/{proj}/queries/{jobId}` |
| `Insert` | `POST /datasets/{ds}/tables/{tbl}/insertAll`, and a load job's data (`PUT /upload/.../jobs?upload_id=...`) |
| `Read` | `GET` on a specific resource (table, dataset, job, model, routine, row access policy), `GET /projects/{proj}/serviceAccount`, and `POST {resource}:getIamPolicy` or `:testIamPermissions` |
| `List` | `GET` on a collection (`/projects`, `/tables`, `/datasets`, `/jobs`, `/models`, `/routines`, `/tables/{tbl}/data`, `/tables/{tbl}/rowAccessPolicies`) |
| `Create` | `POST` on a collection (`/datasets`, `/tables`, `/jobs`, `/routines`, `/tables/{tbl}/rowAccessPolicies`), and `POST /datasets/{ds}:undelete` |
| `Delete` | `DELETE` on a specific resource, `POST /jobs/{id}/delete`, or `POST /tables/{tbl}/rowAccessPolicies:batchDelete` |
| `Update` | `PUT` or `PATCH` on a specific resource, and `POST {resource}:setIamPolicy` |
| `Cancel` | `POST /jobs/{id}/cancel` |
| `Other` | A path none of these names. Since 5.27.6 every method the generated client declares is named |

In **Summarised** mode an `Other` call is drawn with its API path, as at `Detailed` (5.27.6; earlier releases skipped
it, and said nothing).

### Supported Resource Types

The classifier extracts and tracks these resource types:

| Resource Type | URL Path Segment |
|---|---|
| `query` | `/queries` |
| `dataset` | `/datasets/{id}` |
| `table` | `/datasets/{ds}/tables/{id}` |
| `tabledata` | `/datasets/{ds}/tables/{id}/data` |
| `job` | `/jobs/{id}` |
| `model` | `/datasets/{ds}/models/{id}` |
| `routine` | `/datasets/{ds}/routines/{id}` |
| `rowAccessPolicy` | `/datasets/{ds}/tables/{tbl}/rowAccessPolicies/{id}` |
| `iamPolicy` | `{resource}:getIamPolicy`, `:setIamPolicy`, `:testIamPermissions` on a table, routine or row access policy |
| `project` | `/projects` |
| `serviceAccount` | `/projects/{proj}/serviceAccount` |

The upload endpoint variant (`/upload/bigquery/v2/projects/...`) is also recognised for data loading jobs: the
request that starts the upload is `Create` of a job, and each request that sends its data is `Insert` into it.

---

## Setup

### Option A: With BigQueryClientBuilder (recommended)

Use the `WithTestTracking()` extension method on `BigQueryClientBuilder`:

```csharp
var trackingOptions = new BigQueryTrackingMessageHandlerOptions
{
    ServiceName = "BigQuery",
    CallerName = "My API",
    Verbosity = BigQueryTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
    HttpContextAccessor = httpContextAccessor // optional: enables dual-resolution from HTTP headers
};

var client = new BigQueryClientBuilder
{
    ProjectId = "my-project",
    // Credential = ... (for real BigQuery)
}
.WithTestTracking(trackingOptions)
.Build();
```

`WithTestTracking` sets the builder's `HttpClientFactory` to a `TrackingBigQueryHttpClientFactory` that wraps the default HTTP handler with the tracking handler. The pipeline becomes:

```
BigQueryClient → ConfigurableMessageHandler (auth, retry) → BigQueryTrackingMessageHandler → HttpClientHandler
```

### Option B: In ASP.NET Core Integration Tests

For WebApplicationFactory-based integration tests where BigQuery clients are registered in DI:

```csharp
builder.ConfigureTestServices(services =>
{
    // Remove existing BigQueryClient registration
    var descriptor = services.SingleOrDefault(d => d.ServiceType == typeof(BigQueryClient));
    if (descriptor != null) services.Remove(descriptor);

    // Register tracked client
    services.AddSingleton(sp =>
    {
        var trackingOptions = new BigQueryTrackingMessageHandlerOptions
        {
            ServiceName = "BigQuery",
            CallerName = "My API",
            Verbosity = BigQueryTrackingVerbosity.Detailed,
            CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
        };

        return new BigQueryClientBuilder
        {
            ProjectId = "test-project",
        }
        .WithTestTracking(trackingOptions)
        .Build();
    });
});
```

### Option C: Manual Handler Wiring

If you need full control over the HTTP pipeline, use `BigQueryTrackingMessageHandler` directly:

```csharp
var trackingOptions = new BigQueryTrackingMessageHandlerOptions
{
    ServiceName = "BigQuery",
    CallerName = "My API",
    Verbosity = BigQueryTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = () => ("My Test", testId)
};

var handler = new BigQueryTrackingMessageHandler(trackingOptions, new HttpClientHandler());
// Use handler with your own HTTP pipeline setup
```

---

## Configuration Reference

### `BigQueryTrackingMessageHandlerOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"BigQuery"` | The participant name shown in the diagram for the BigQuery service |
| `CallerName` | `string` | `"Caller"` | The participant name shown for the service making BigQuery calls |
| `Verbosity` | `BigQueryTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. **Required** — if `null`, requests are forwarded but not logged |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the BigQuery package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. `AddBigQueryTestTracking` uses the container's when this is null, and an accessor passed to a constructor takes precedence. `BigQueryTracker` reads it since 4.18.2 |
| `ExcludedHeaders` | `HashSet<string>` | See below | Headers to exclude from diagrams in Raw/Detailed mode |
| `SetupVerbosity` | `BigQueryTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `BigQueryTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |

> **v2.23.0+ Dual-Resolution:** `BigQueryTrackingMessageHandler` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter for resolving test identity from HTTP request headers when running inside the SUT's request pipeline. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

### Default Excluded Headers

The following Google API headers are excluded by default (they add noise without diagnostic value):

- `Authorization`
- `User-Agent`
- `x-goog-api-client`
- `x-goog-request-params`
- `google-cloud-resource-prefix`
- `Cache-Control`

Override `ExcludedHeaders` to customise:

```csharp
new BigQueryTrackingMessageHandlerOptions
{
    ExcludedHeaders = ["Authorization"] // Only exclude Authorization
}
```

---

## Option D: Direct Tracker Usage (v2.24.0+)

If you don't need HTTP-level interception — for example, you want to log BigQuery operations from a gRPC-based pipeline, a shared data layer, or a custom abstraction — use `BigQueryTracker` directly:

```csharp
using Kronikol.Extensions.BigQuery;

var tracker = new BigQueryTracker(new BigQueryTrackingMessageHandlerOptions
{
    ServiceName = "BigQuery",
    CallerName = "OrdersApi",
    Verbosity = BigQueryTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
});

// Classify and log
var request = new HttpRequestMessage(HttpMethod.Post, "/bigquery/v2/projects/my-project/queries");
var op = BigQueryOperationClassifier.Classify(request);
var (reqId, traceId) = tracker.LogRequest(op, "SELECT * FROM dataset.table");

// ... execute BigQuery operation ...

tracker.LogResponse(op, reqId, traceId, "42 rows returned");
```

`BigQueryTracker` implements `ITrackingComponent`, supports phase-aware tracking, and uses the same `BigQueryTrackingMessageHandlerOptions` as the handler.

### Option E: DI Registration (v2.24.0+)

Register a `BigQueryTracker` instance in your DI container:

```csharp
services.AddBigQueryTestTracking(options =>
{
    options.ServiceName = "BigQuery";
    options.CallerName = "OrdersApi";
    options.Verbosity = BigQueryTrackingVerbosity.Detailed;
    options.CurrentTestInfoFetcher = CurrentTestInfo.Fetcher;
});
```

Then inject `BigQueryTracker` where needed in your test setup or custom middleware.

> **Note:** Options D and E are complementary to Options A–C. The HTTP handler (Options A–C) intercepts all BigQuery SDK traffic automatically. The direct tracker (Options D–E) is for scenarios where you intercept at a different layer or want to log custom BigQuery-related events.

---

## Bridging Test Info From HTTP Tracking

If you already use `TestTrackingMessageHandlerOptions` for HTTP tracking and want to share the same test info fetcher with BigQuery tracking:

```csharp
var httpOptions = new TestTrackingMessageHandlerOptions
{
    CurrentTestInfoFetcher = () => (testName, testId),
    CallerName = "My API"
};

var bqOptions = new BigQueryTrackingMessageHandlerOptions
{
    ServiceName = "BigQuery",
    CallerName = httpOptions.CallerName,
    CurrentTestInfoFetcher = httpOptions.CurrentTestInfoFetcher,
    Verbosity = BigQueryTrackingVerbosity.Detailed
};
```

---

## Framework Compatibility

The extension works with all Kronikol framework adapters:

| Framework | Test Info Fetcher Pattern |
|---|---|
| **xUnit3** | `TestContext.Current.Test` → `(TestDisplayName, UniqueID)` |
| **xUnit2** | `ITestOutputHelper` + ambient storage |
| **NUnit4** | `NUnit.Framework.TestContext.CurrentContext` |
| **MSTest** | `MSTest.TestContext` |
| **TUnit** | `TUnit.Core.TestContext.Current` |
| **LightBDD** | `LightBddTestTrackingMessageHandlerOptions` bridge |
| **ReqNRoll** | `ReqNRollTestTrackingMessageHandlerOptions` bridge |
| **BDDfy** | `BDDfyTestTrackingMessageHandlerOptions` bridge |

---

## Invocation Validation

`BigQueryTrackingMessageHandler` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry` on construction. At report generation time, unused components are automatically detected and surfaced as console warnings and in the diagnostic report (when `DiagnosticMode=true`). This never throws or fails tests.

See [[Diagnostics and Debugging]] for full details on the `TrackingComponentRegistry` API.
