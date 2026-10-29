The `Kronikol.Extensions.CosmosDB` package adds Azure Cosmos DB SDK operation tracking to your test diagrams. Instead of showing raw HTTP requests like `POST /dbs/abc123/colls/xyz789/docs`, your sequence diagrams show classified operations like `Read: /colls/orders/docs/order-1` or `Query: /orders`.

> **Using a shared library or abstraction layer?** If your code doesn't use the Cosmos DB SDK directly — e.g. it goes through a shared repository library, wrapper, or custom abstraction — this extension won't be able to intercept the underlying calls. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

---

## How It Works

The Azure Cosmos DB SDK translates all operations into HTTP requests internally. `CosmosTrackingMessageHandler` is a `DelegatingHandler` that intercepts these HTTP requests, classifies each one into a Cosmos operation (Create, Read, Query, Upsert, etc.) using the HTTP method, URL path, and headers, then logs it to `RequestResponseLogger` with a human-readable label.

Because it logs to the same `RequestResponseLogger` as the standard `TestTrackingMessageHandler`, Cosmos operations appear alongside your HTTP API calls in the same sequence diagram — showing the complete flow from test → API → Cosmos DB.

> **Important:** This requires `ConnectionMode.Gateway`. Cosmos DB's Direct mode uses a custom TCP protocol (RNTBD) that bypasses `HttpMessageHandler` entirely. All setup methods in this package force Gateway mode automatically.

---

## Install

```bash
dotnet add package Kronikol.Extensions.CosmosDB
```

---

## Client versions

The package asks for `Microsoft.Azure.Cosmos` 3.46.0 or later, so a suite can pin whichever 3.x from 3.46.0 its application
ships with. The package's own suite runs on the newest 3.x, and in CI on 3.46.0 as well. A project that takes the
client only through this package resolves 3.46.0; reference the client yourself for a newer one. The floor is 3.46.0
because earlier releases ask for Newtonsoft.Json 10.0.2, under GHSA-5crp-9r3c-p9vr (high), and 3.46.0 asks for none;
the suite passes from 3.9.0.

Against the vnext-preview Linux emulator, a query on 3.46.0 fails in the client itself ("Unknown JsonNodeType:
Unknown"), with Kronikol or without it, while 3.63.3's query works: a suite on that emulator needs a newer client than
the floor.

## Verbosity Levels

The extension supports three verbosity levels that control how much detail appears in the diagrams:

| Level | Method shown | URI shown | Headers | Request body | Response body |
|---|---|---|---|---|---|
| **Raw** | HTTP method (`POST`, `GET`, etc.) | Full SDK URI (with `_rid`-encoded paths) | All except excluded set | Full JSON | Full JSON |
| **Detailed** | Classified operation (`Read`) | Clean path without database (`/colls/orders/docs/order-1`) | Filtered (noisy Cosmos headers excluded) | SQL text for queries, full JSON for others | Full JSON |
| **Summarised** | Classified operation (`Read`) | Collection name only (`/orders`) | None | SQL text for queries only | Full JSON |

The default is **Detailed**. **Detailed** and **Raw** always show the response body, and `LogResponseContent` (default `true`) decides whether **Summarised** shows it too: with `LogResponseContent = false` a response at **Summarised** has no note, and at the other levels nothing changes. A create's or an upsert's reply is still read for the document id `AutoCorrelateWrites` correlates (since 5.15.1; before, such a write at **Summarised** with `LogResponseContent = false` was not correlated, so a change feed's work on the document was not attributed to the test).

A phase whose `SetupVerbosity` or `ActionVerbosity` differs from `Verbosity` gets its own level's notes, as this table gives them, when the phase is not yet known as the call is made (since 5.15.1; before, such a phase was given the notes of `Verbosity`, so a **Detailed** or **Raw** phase of a **Summarised** handler had no request body, nor a response body while `LogResponseContent` was `false`, and a **Summarised** phase gave a query no text).

### Diagram Label Examples

| Operation | Raw | Detailed | Summarised |
|---|---|---|---|
| Create a document | `POST: /dbs/mydb/colls/orders/docs` | `Create: /colls/orders` | `Create: /orders` |
| Read a document | `GET: /dbs/mydb/colls/orders/docs/order-1` | `Read: /colls/orders/docs/order-1` | `Read: /orders` |
| Query documents | `POST: /dbs/mydb/colls/orders/docs` | `Query: /colls/orders` | `Query: /orders` |
| Upsert a document | `POST: /dbs/mydb/colls/orders/docs` | `Upsert: /colls/orders` | `Upsert: /orders` |
| Delete a document | `DELETE: /dbs/mydb/colls/orders/docs/order-1` | `Delete: /colls/orders/docs/order-1` | `Delete: /orders` |
| Replace a document | `PUT: /dbs/mydb/colls/orders/docs/order-1` | `Replace: /colls/orders/docs/order-1` | `Replace: /orders` |
| Patch a document | `PATCH: /dbs/mydb/colls/orders/docs/order-1` | `Patch: /colls/orders/docs/order-1` | `Patch: /orders` |
| List documents | `GET: /dbs/mydb/colls/orders/docs` | `List: /colls/orders` | `List: /orders` |
| Execute stored proc | `POST: /dbs/mydb/colls/orders/sprocs/mysproc` | `ExecStoredProc: /colls/orders/sprocs/mysproc` | `ExecStoredProc: /orders` |
| Batch operation | `POST: /dbs/mydb/colls/orders/docs` | `Batch: /colls/orders` | `Batch: /orders` |
| SDK metadata | `GET: /dbs/mydb/colls/orders/pkranges` | `Other: /colls/orders` | *(skipped)* |
| Query plan (fetched before a query) | `POST: /dbs/mydb/colls/orders/docs` | `Other: /colls/orders` | *(skipped)* |

---

## Classified Operations

The classifier recognises these Cosmos operations from the SDK's HTTP traffic:

| Operation | HTTP Pattern |
|---|---|
| `Create` | `POST /docs` (no upsert or query headers) |
| `Read` | `GET /docs/{id}` |
| `Replace` | `PUT /docs/{id}` |
| `Patch` | `PATCH /docs/{id}` |
| `Delete` | `DELETE /docs/{id}` |
| `Upsert` | `POST /docs` with `x-ms-documentdb-is-upsert: true` |
| `Query` | `POST /docs` with `x-ms-documentdb-isquery: true` |
| `List` | `GET /docs` (no document ID) |
| `ExecStoredProc` | `POST /sprocs/{id}` |
| `Batch` | `POST /docs/{resourceId}` |
| `Other` | SDK metadata requests (partition key ranges, collection reads, etc.) and the query-plan fetch the SDK makes before running a query (`POST /docs` with `x-ms-cosmos-is-query-plan-request: True`); before 3.15.1 the plan fetch read as `Create` |

In **Summarised** mode, `Other` operations (SDK metadata and query-plan fetches) are silently skipped.

---

## Setup

> **Which `TestContext`?** The examples below use **xUnit v3's** `Xunit.TestContext` — it's ambient, so `TestContext.Current` is always available during test execution with no extra setup. If you're using a different framework (xUnit v2, NUnit, MSTest, TUnit, LightBDD), see [`CurrentTestInfoFetcher` by Framework](#currenttestinfofetcher-by-framework) below for the equivalent snippet.

`CosmosTrackingMessageHandler` is a standard `DelegatingHandler` — it works with **any** Cosmos DB backend: [CosmosDB.InMemoryEmulator](https://github.com/lemonlion/CosmosDB.InMemoryEmulator), the [Microsoft Azure Cosmos DB Emulator](https://learn.microsoft.com/en-us/azure/cosmos-db/emulator), a [Testcontainers](https://testcontainers.com/modules/azure-cosmos-db/) instance, or a real Azure Cosmos DB account. Choose the setup option that matches your test infrastructure.

> **Recommendation:** [CosmosDB.InMemoryEmulator](https://github.com/lemonlion/CosmosDB.InMemoryEmulator) gives you the fastest feedback loop — instant startup, no Docker, no network, and sub-millisecond operations. It also has first-class integration with this tracking extension via `WithHttpMessageHandlerWrapper` / `WrapHandler`. That said, the tracking handler itself is backend-agnostic and works identically regardless of what's behind it.

### Option A: With CosmosDB.InMemoryEmulator — DI (recommended)

If you use [CosmosDB.InMemoryEmulator](https://github.com/lemonlion/CosmosDB.InMemoryEmulator) with the `UseInMemoryCosmosDB()` DI extension, use `WithHttpMessageHandlerWrapper` to insert the tracking handler:

> **Requires** CosmosDB.InMemoryEmulator **2.0.5** or later (the version that added `WithHttpMessageHandlerWrapper`). Options B and C below require **3.0.0** or later.

```csharp
builder.ConfigureTestServices(services =>
{
    services.UseInMemoryCosmosDB(options => options
        .AddContainer("orders", "/customerId")
        .AddContainer("customers", "/id")
        .WithHttpMessageHandlerWrapper(fakeHandler =>
            new CosmosTrackingMessageHandler(
                new CosmosTrackingMessageHandlerOptions
                {
                    ServiceName = "CosmosDB",
                    CallerName = "My API",
                    Verbosity = CosmosTrackingVerbosity.Detailed,
                    // xUnit v3: Xunit.TestContext — ambient, always available during test execution
                    // For other frameworks, see 'CurrentTestInfoFetcher by Framework' below
                    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
                },
                fakeHandler)));
});
```

The pipeline becomes:

```
CosmosClient → CosmosTrackingMessageHandler → FakeCosmosHandler → InMemoryContainer
```

The tracking handler intercepts and logs every operation, then forwards the request to `FakeCosmosHandler` which serves in-memory responses.

### Option B: With CosmosDB.InMemoryEmulator — Single Container (Manual)

If you use `InMemoryCosmos` directly with a single container, use the `wrapHandler` parameter:

```csharp
var trackingOptions = new CosmosTrackingMessageHandlerOptions
{
    ServiceName = "CosmosDB",
    CallerName = "My API",
    Verbosity = CosmosTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

using var cosmos = InMemoryCosmos.Create("orders", "/customerId",
    wrapHandler: h => new CosmosTrackingMessageHandler(trackingOptions, h));

var client = cosmos.Client;
var container = cosmos.Container;
```

### Option C: With CosmosDB.InMemoryEmulator — Multi-Container (Manual)

For enterprise codebases with multiple Cosmos containers, use the `InMemoryCosmos.Builder()` with `.WrapHandler()` to insert the tracking handler around the internal routing handler:

```csharp
var trackingOptions = new CosmosTrackingMessageHandlerOptions
{
    ServiceName = "CosmosDB",
    CallerName = "My API",
    Verbosity = CosmosTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

using var cosmos = InMemoryCosmos.Builder()
    .AddContainer("orders", "/customerId")
    .AddContainer("customers", "/id")
    .AddContainer("products", "/categoryId")
    .WrapHandler(h => new CosmosTrackingMessageHandler(trackingOptions, h))
    .Build();

var client = cosmos.Client;
var orders = cosmos.Containers["orders"];
var customers = cosmos.Containers["customers"];
var products = cosmos.Containers["products"];
```

The pipeline becomes:

```
CosmosClient → CosmosTrackingMessageHandler → RoutingHandler → FakeCosmosHandler[orders]    → InMemoryContainer
                                                              → FakeCosmosHandler[customers] → InMemoryContainer
                                                              → FakeCosmosHandler[products]  → InMemoryContainer
```

> **Key point:** `.WrapHandler()` wraps the internal routing handler, not individual `FakeCosmosHandler` instances. This means all container traffic flows through a single tracking handler and appears in the diagrams with the correct container name in the label (e.g. `Create: /colls/orders`, `Query: /customers`).

> **Deferred `HttpContextAccessor` assignment (v2.26.3+):** When using `WrapHandler` inside a collection fixture constructor, DI doesn't exist yet — `IHttpContextAccessor` is only available after the `WebApplicationFactory` builds its service provider. Assign it after the factory is ready:
>
> ```csharp
> // In fixture constructor — DI doesn't exist yet:
> _trackingOptions = new CosmosTrackingMessageHandlerOptions
> {
>     ServiceName = "CosmosDB",
>     CallerName = "My API",
>     CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
>     // HttpContextAccessor NOT set here
> };
>
> _cosmos = InMemoryCosmos.Builder()
>     .AddContainer("orders", "/id")
>     .WrapHandler(h => new CosmosTrackingMessageHandler(_trackingOptions, h))
>     .Build();
>
> // Later, after WebApplicationFactory is built:
> _trackingOptions.HttpContextAccessor = WebFactory.Services.GetRequiredService<IHttpContextAccessor>();
> ```
>
> This works because the handler reads `HttpContextAccessor` from the options object at invocation time, not at construction time.

### Option D: Real Cosmos DB or Microsoft Emulator — Manual Client

For use against a real Azure Cosmos DB account or the [Microsoft Cosmos DB Emulator](https://learn.microsoft.com/en-us/azure/cosmos-db/emulator):

```csharp
var trackingOptions = new CosmosTrackingMessageHandlerOptions
{
    ServiceName = "CosmosDB",
    CallerName = "My API",
    Verbosity = CosmosTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

var clientOptions = new CosmosClientOptions();
clientOptions.WithTestTracking(trackingOptions);

var client = new CosmosClient(connectionString, clientOptions);
```

For the Microsoft Cosmos DB Emulator (which uses self-signed certificates):

```csharp
var clientOptions = new CosmosClientOptions();
clientOptions.WithTestTrackingAndCustomSslValidation(trackingOptions);

var client = new CosmosClient(
    "AccountEndpoint=https://localhost:8081/;AccountKey=C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw==",
    clientOptions);
```

`WithTestTracking` forces `ConnectionMode.Gateway` because Direct mode bypasses `HttpMessageHandler`.

`WithTestTrackingAndCustomSslValidation` additionally configures `ServerCertificateCustomValidationCallback` to accept self-signed certificates.

The pipeline becomes:

```
CosmosClient → CosmosTrackingMessageHandler → HttpClientHandler → Azure Cosmos DB (or Emulator)
```

### Option E: Real Cosmos DB or Microsoft Emulator — DI with `WebApplicationFactory`

If your production code registers `CosmosClient` in DI and you're using `WebApplicationFactory`, replace the client registration in `ConfigureTestServices`:

```csharp
builder.ConfigureTestServices(services =>
{
    // Remove the existing CosmosClient registration
    var descriptor = services.SingleOrDefault(d => d.ServiceType == typeof(CosmosClient));
    if (descriptor is not null) services.Remove(descriptor);

    var trackingOptions = new CosmosTrackingMessageHandlerOptions
    {
        ServiceName = "CosmosDB",
        CallerName = "My API",
        Verbosity = CosmosTrackingVerbosity.Detailed,
        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
    };

    // Option 1: Against a real Azure Cosmos DB account
    services.AddSingleton(_ =>
    {
        var clientOptions = new CosmosClientOptions();
        clientOptions.WithTestTracking(trackingOptions);
        return new CosmosClient(connectionString, clientOptions);
    });

    // Option 2: Against the Microsoft Cosmos DB Emulator (self-signed certs)
    services.AddSingleton(_ =>
    {
        var clientOptions = new CosmosClientOptions();
        clientOptions.WithTestTrackingAndCustomSslValidation(trackingOptions);
        return new CosmosClient(
            "AccountEndpoint=https://localhost:8081/;AccountKey=C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw==",
            clientOptions);
    });
});
```

> **Tip:** If you're using Testcontainers to spin up the Cosmos emulator, use the container's connection string in place of the hardcoded emulator endpoint above. The tracking integration is identical.

### Option F: Testcontainers Cosmos DB Emulator

If you use [Testcontainers](https://testcontainers.com/modules/azure-cosmos-db/) to manage a Cosmos DB emulator container per test run:

```csharp
public class CosmosFixture : IAsyncLifetime
{
    private readonly CosmosDbEmulatorContainer _container =
        new CosmosDbEmulatorBuilder().Build();

    public CosmosClient Client { get; private set; } = null!;

    public async ValueTask InitializeAsync()
    {
        await _container.StartAsync();

        var trackingOptions = new CosmosTrackingMessageHandlerOptions
        {
            ServiceName = "CosmosDB",
            CallerName = "My API",
            Verbosity = CosmosTrackingVerbosity.Detailed,
            CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
        };

        var clientOptions = new CosmosClientOptions();
        clientOptions.WithTestTrackingAndCustomSslValidation(trackingOptions);

        Client = new CosmosClient(_container.GetConnectionString(), clientOptions);
    }

    public async ValueTask DisposeAsync()
    {
        Client.Dispose();
        await _container.DisposeAsync();
    }
}
```

Then share it across tests via xUnit's `IClassFixture<CosmosFixture>` or `ICollectionFixture<CosmosFixture>`.

---

## Configuration Reference

### `CosmosTrackingMessageHandlerOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"CosmosDB"` | The participant name shown in the diagram for the Cosmos DB service |
| `CallerName` | `string` | `"Caller"` | The participant name shown for the service making Cosmos calls |
| `Verbosity` | `CosmosTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. **Required** — if `null`, requests are forwarded but not logged |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Cosmos DB package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. Auto-resolved by DI extensions (v2.26.3+). See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] |
| `ExcludedHeaders` | `HashSet<string>` | See below | Headers to exclude from diagrams in Raw/Detailed mode |
| `SetupVerbosity` | `CosmosTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `CosmosTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |
| `AutoCorrelateWrites` | `bool` | `true` | When `true`, tracked write operations (Create, Upsert, Replace) auto-populate `TestCorrelationStore` for parallel-safe background thread correlation (e.g. Change Feed Processor attribution). See [Change Feed Correlation](#change-feed-correlation) |
| `ChangeFeedKeyExtractor` | `Func<string, string, string>?` | `null` | Optional custom key extractor for Change Feed correlation. When `null`, uses the default key format `cosmos:{ServiceName}:{documentId}` |
| `AttributeByDocumentOwner` | `bool` | `true` | When `true` (3.19.0), a document operation (a read, replace, patch or delete by id) that resolved no scenario is attributed to the scenario that last wrote the document, per call, with `attributionSource: "DocumentOwner"`. Reads the store `AutoCorrelateWrites` fills, through `ChangeFeedKeyExtractor` when one is set. From 3.20.0 the detached flow that wrote such a document also keeps the scenario for what it does until its next operation on a document that is not the scenario's (`DocumentFlow`), held until that operation confirms it. See [Document ownership](#document-ownership) |
| `LogResponseContent` | `bool` | `true` | Whether a response at **Summarised** shows the HTTP response body; **Detailed** and **Raw** always show it. With `false` a response at **Summarised** has no note |

> **v2.23.0+ Dual-Resolution:** `CosmosTrackingMessageHandler` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter. When provided, the handler resolves test identity from HTTP request headers first (propagated by `TestTrackingMessageHandler` through the SUT pipeline), then falls back to `CurrentTestInfoFetcher`. **v2.26.3+:** Set `HttpContextAccessor` on `CosmosTrackingMessageHandlerOptions` instead — the tracker reads it automatically. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for full details and examples.

### Default Excluded Headers

The following Cosmos SDK headers are excluded by default (they add noise without diagnostic value):

- `Authorization`
- `x-ms-date`
- `x-ms-version`
- `x-ms-session-token`
- `User-Agent`
- `Cache-Control`
- `x-ms-cosmos-sdk-supportedcapabilities`
- `x-ms-cosmos-internal-operation-type`

Override `ExcludedHeaders` to customise:

```csharp
new CosmosTrackingMessageHandlerOptions
{
    ExcludedHeaders = ["Authorization", "x-ms-date"] // Only exclude these two
}
```

### `CurrentTestInfoFetcher` by Framework

Every framework package provides a `CurrentTestInfo` static class with a `Fetcher` property. The syntax is identical regardless of framework — just make sure you have the correct `using` directive for your framework package:

```csharp
CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
```

| Framework | Package / `using` directive |
|---|---|
| **xUnit v3** | `using Kronikol.xUnit3;` |
| **xUnit v2** | `using Kronikol.xUnit2;` |
| **NUnit 4** | `using Kronikol.NUnit4;` |
| **MSTest** | `using Kronikol.MSTest;` |
| **TUnit** | `using Kronikol.TUnit;` |
| **LightBDD** | `using Kronikol.LightBDD;` |
| **ReqNRoll** | `using Kronikol.ReqNRoll;` |
| **BDDfy** | `using Kronikol.BDDfy.xUnit3;` |

> **Note:** If you're already using a framework-specific options class (e.g. `XUnitTestTrackingMessageHandlerOptions`) for your main HTTP tracking, `CurrentTestInfoFetcher` is wired automatically — you only need `CurrentTestInfo.Fetcher` for standalone extensions like CosmosDB that use their own options class.

---

## Extension Methods

### `CosmosClientOptions.WithTestTracking()`

```csharp
public static CosmosClientOptions WithTestTracking(
    this CosmosClientOptions options,
    CosmosTrackingMessageHandlerOptions trackingOptions,
    HttpMessageHandler? innerHandler = null)
```

Configures `CosmosClientOptions` to use `CosmosTrackingMessageHandler`. Forces `ConnectionMode.Gateway`. The optional `innerHandler` parameter sets the inner handler (defaults to `HttpClientHandler`).

### `CosmosClientOptions.WithTestTrackingAndCustomSslValidation()`

```csharp
public static CosmosClientOptions WithTestTrackingAndCustomSslValidation(
    this CosmosClientOptions options,
    CosmosTrackingMessageHandlerOptions trackingOptions)
```

Same as `WithTestTracking` but configures `ServerCertificateCustomValidationCallback` to accept all certificates.

---

## Architecture

### Single Container / Direct Handler

```
┌──────────────┐                ┌───────────────────────────────┐              ┌──────────────────────┐
│  Cosmos SDK  │ ── HTTP ──►    │ CosmosTrackingMessageHandler  │ ── HTTP ──►  │  Inner Handler       │
│  (real)      │ ◄── HTTP ──    │  • Classifies operation       │ ◄── HTTP ──  │  (FakeCosmosHandler  │
│              │                │  • Logs to RequestResponseLog │              │   or HttpClientHandler)
└──────────────┘                └───────────────────────────────┘              └──────────────────────┘
                                         │
                                         ▼
                               ┌──────────────────────┐
                               │ RequestResponseLogger │
                               │  (shared with other   │
                               │   tracking handlers)  │
                               └──────────────────────┘
```

### Multi-Container with Routing Handler

```
┌──────────────┐              ┌───────────────────────────────┐              ┌────────────────┐
│  Cosmos SDK  │ ── HTTP ──►  │ CosmosTrackingMessageHandler  │ ── HTTP ──►  │ RoutingHandler │
│  (real)      │ ◄── HTTP ──  │  • Classifies operation       │ ◄── HTTP ──  │  (routes by    │
│              │              │  • Logs to RequestResponseLog │              │   container)   │
└──────────────┘              └───────────────────────────────┘              └──────┬─────────┘
                                       │                                           │
                                       ▼                                    ┌──────┴───────┐
                             ┌──────────────────────┐              ┌────────┴────┐  ┌───────┴──────┐
                             │ RequestResponseLogger │              │FakeHandler  │  │FakeHandler   │
                             │  (shared with other   │              │ [orders]    │  │ [customers]  │
                             │   tracking handlers)  │              └─────────────┘  └──────────────┘
                             └──────────────────────┘
```

The `CosmosTrackingMessageHandler` logs to the same `RequestResponseLogger` used by `TestTrackingMessageHandler`. This means Cosmos operations appear alongside your HTTP API calls in the same sequence diagram.

---

## Differences from TestTrackingMessageHandler

| | `TestTrackingMessageHandler` | `CosmosTrackingMessageHandler` |
|---|---|---|
| **Target** | HTTP calls between services | Cosmos DB SDK internal HTTP calls |
| **Method label** | HTTP method (`GET`, `POST`) | Classified operation (`Read`, `Create`) |
| **URI** | Real URL | Clean path (database stripped, collection/resource path retained) |
| **Service name resolution** | Port-based (`PortsToServiceNames`) | Fixed (`ServiceName` property) |
| **Header forwarding** | Propagates tracking headers downstream | Does not forward headers (SDK manages its own headers) |
| **DiagramFocus** | Supported | Not supported (SDK-initiated calls aren't from user code) |
| **Metadata filtering** | None | `Other` operations skipped in Summarised mode |

---

## Invocation Validation

`CosmosTrackingMessageHandler` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry` on construction. At report generation time, unused components are automatically detected and surfaced as console warnings and in the diagnostic report (when `DiagnosticMode=true`). This never throws or fails tests.

See [[Diagnostics and Debugging]] for full details on the `TrackingComponentRegistry` API.

---

## Using with CosmosDB.InMemoryEmulator

[`CosmosDB.InMemoryEmulator`](https://github.com/lemonlion/CosmosDB.InMemoryEmulator) provides a `FakeCosmosHandler` that operates at the HTTP message handler level — exactly where `CosmosTrackingMessageHandler` sits. The two libraries compose naturally via `WrapHandler()`:

```csharp
var builder = InMemoryCosmos.Builder();
builder.AddContainer("event-stream", "/streamId");
builder.AddContainer("materialized-view", "/streamId");

// Insert CosmosTrackingMessageHandler into the handler chain
builder.WrapHandler(handler => new CosmosTrackingMessageHandler(
    new CosmosTrackingMessageHandlerOptions
    {
        ServiceName = "CosmosDB",
        CallerName = "My Service",
        Verbosity = CosmosTrackingVerbosity.Summarised,
        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
    },
    handler));  // handler = the FakeCosmosHandler from InMemoryEmulator

var result = builder.Build();
var cosmosClient = result.Client;
```

### Two-Phase `HttpContextAccessor` Setup

When the `CosmosClient` is created **before** the `WebApplicationFactory` builds its DI container (the standard pattern with `InMemoryEmulator`), `IHttpContextAccessor` can't be set at construction time. Set it after the host is built:

```csharp
// Phase 1: Create CosmosClient (before DI exists)
var trackingOptions = new CosmosTrackingMessageHandlerOptions
{
    ServiceName = "CosmosDB",
    CallerName = "My Service",
    Verbosity = CosmosTrackingVerbosity.Summarised,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
    // HttpContextAccessor = ??? — can't set yet
};
builder.WrapHandler(handler => new CosmosTrackingMessageHandler(trackingOptions, handler));
var cosmos = builder.Build();

// Phase 2: After WebApplicationFactory is initialized
trackingOptions.HttpContextAccessor =
    WebFactory.Services.GetRequiredService<IHttpContextAccessor>();
```

> **Tip:** `CosmosTrackingMessageHandlerOptions` is a mutable record — setting `HttpContextAccessor` after construction is the designed pattern for this scenario.

### Recommended Verbosity

Use `CosmosTrackingVerbosity.Summarised` with `LogResponseContent = false` for InMemoryEmulator tests. The emulator's HTTP bodies are synthetic (generated by its handler), not real Cosmos wire protocol: `Detailed` and `Raw` always show them, and `Summarised` shows the response body too unless `LogResponseContent` is `false`. `Summarised` shows clean operation labels (Read, Create, Query, etc.) without the noise.

### Fault Injection Visibility

When using `FakeCosmosHandler.FaultInjector` to simulate failures (429 Too Many Requests, 503 Service Unavailable), the injected responses are fully visible in diagrams because `CosmosTrackingMessageHandler` wraps the fake handler — it sees both the outgoing request and the faulted response:

```
Test -> API: GET /merchants/{id}
API -> CosmosDB: Query: event-stream
API <-- CosmosDB: 429 Too Many Requests
Test <-- API: 500 Internal Server Error
```

To expose fault injection from a fixture, use `InMemoryCosmosResult.GetHandler()`:

```csharp
public class CosmosDbFixture
{
    private InMemoryCosmosResult? _cosmos;

    public void SetFaultInjector(Func<HttpRequestMessage, HttpResponseMessage?>? injector)
    {
        // GetHandler() returns the FakeCosmosHandler directly,
        // bypassing any tracking wrapper
        _cosmos?.GetHandler("orders").FaultInjector = injector;
    }
}
```

Then in tests:

```csharp
[Fact]
public async Task Returns_500_when_Cosmos_throttles()
{
    _fixture.SetFaultInjector(_ =>
        new HttpResponseMessage((HttpStatusCode)429)
        {
            Content = new StringContent("{}"),
            Headers = { RetryAfter = new RetryConditionHeaderValue(TimeSpan.FromMilliseconds(1)) }
        });

    try
    {
        var response = await Client.GetAsync("/api/orders/123");
        response.StatusCode.Should().Be(HttpStatusCode.InternalServerError);
    }
    finally
    {
        _fixture.SetFaultInjector(null); // Always clear in finally
    }
}
```

### Document ownership

A document a scenario wrote is the scenario's (3.19.0). Every attributed write (Create, Upsert, Replace)
already records its document in `TestCorrelationStore` when `AutoCorrelateWrites` is on. When a later
operation on that document resolves no scenario at all, such as a hosted service detached from every test
(`DetachHostedServicesFromTestIdentity`, 3.17.0) claiming, retrying and failing an outbox row, the handler
attributes that one call to the document's last attributed writer, with `attributionSource: "DocumentOwner"`
in the data files. The poll before the claim stays the host's, while the claim and the updates land where
the seed did. A call that already has a scenario is never re-attributed, a query names no document and is
never a candidate, and a call attributed this way after its owner's scenario ended expires like an inherited
one (see [[Background Thread Correlation]]). `AttributeByDocumentOwner = false` switches it off;
`ChangeFeedKeyExtractor`, when set, shapes the key on both sides.

**The owner window (3.20.0).** After a write attributed this way (a replace, patch, upsert or delete of the
scenario's document), the detached flow keeps the scenario for every call it makes that names no document,
the dispatch between the claim and the status update through any tracked client, with `attributionSource:
"DocumentFlow"`, until its next operation on a document that is not the scenario's: another scenario's
document, or a query, which names none. Those calls are held until an operation on the scenario's document
confirms them and dropped otherwise, so two workers interleaving in one flow never hand a call to the wrong
scenario. A read confirms a window and never opens one; an operation on a document nobody owns leaves it as
it is. Only a detached flow holds a window (`DetachHostedServicesFromTestIdentity`, which
`AddTestTrackingContextPropagation` calls), and the store registers only attributed writers. See
[[Background Thread Correlation]].

### Change Feed Correlation

If your application uses a Change Feed Processor, background polling generates tracking entries on threads where `TestContext.Current` is unavailable. This extension provides `ChangeFeedCorrelation` to attribute change items back to the originating test using `TestCorrelationStore`.

When `AutoCorrelateWrites` is `true` (the default), every tracked write (Create, Upsert, Replace) populates `TestCorrelationStore` with the document ID. When the Change Feed processes that document, `ChangeFeedCorrelation` looks up the test identity from the store.

#### `ChangeFeedCorrelation.Wrap<T>()`

Wraps a Change Feed Processor delegate to establish `TestIdentityScope` for each batch of change items:

```csharp
var processor = container.GetChangeFeedProcessorBuilder<MyDocument>(
        "processor",
        ChangeFeedCorrelation.Wrap<MyDocument>(
            async (changes, ct) =>
            {
                foreach (var change in changes)
                    await ProcessChange(change);
            },
            serviceName: "CosmosDB",
            idSelector: doc => doc.Id))  // optional — defaults to "id" property
    .Build();
```

#### `ChangeFeedCorrelation.WrapJson()`

For `JsonElement`-based change feeds:

```csharp
ChangeFeedCorrelation.WrapJson(
    async (changes, ct) => { /* process changes */ },
    serviceName: "CosmosDB")
```

See [[Background Thread Correlation]] and [[Parallel-Safe Background Correlation]] for more details on the correlation system.
