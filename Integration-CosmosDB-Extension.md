The `TestTrackingDiagrams.Extensions.CosmosDB` package adds Azure Cosmos DB SDK operation tracking to your test diagrams. Instead of showing raw HTTP requests like `POST /dbs/abc123/colls/xyz789/docs`, your sequence diagrams show classified operations like `Read: /colls/orders/docs/order-1` or `Query: /orders`.

> **Using a shared library or abstraction layer?** If your code doesn't use the Cosmos DB SDK directly — e.g. it goes through a shared repository library, wrapper, or custom abstraction — this extension won't be able to intercept the underlying calls. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

---

## How It Works

The Azure Cosmos DB SDK translates all operations into HTTP requests internally. `CosmosTrackingMessageHandler` is a `DelegatingHandler` that intercepts these HTTP requests, classifies each one into a Cosmos operation (Create, Read, Query, Upsert, etc.) using the HTTP method, URL path, and headers, then logs it to `RequestResponseLogger` with a human-readable label.

Because it logs to the same `RequestResponseLogger` as the standard `TestTrackingMessageHandler`, Cosmos operations appear alongside your HTTP API calls in the same sequence diagram — showing the complete flow from test → API → Cosmos DB.

> **Important:** This requires `ConnectionMode.Gateway`. Cosmos DB's Direct mode uses a custom TCP protocol (RNTBD) that bypasses `HttpMessageHandler` entirely. All setup methods in this package force Gateway mode automatically.

---

## Install

```bash
dotnet add package TestTrackingDiagrams.Extensions.CosmosDB
```

---

## Verbosity Levels

The extension supports three verbosity levels that control how much detail appears in the diagrams:

| Level | Method shown | URI shown | Headers | Request body | Response body |
|---|---|---|---|---|---|
| **Raw** | HTTP method (`POST`, `GET`, etc.) | Full SDK URI (with `_rid`-encoded paths) | All except excluded set | Full JSON | Full JSON |
| **Detailed** | Classified operation (`Read`) | Clean path without database (`/colls/orders/docs/order-1`) | Filtered (noisy Cosmos headers excluded) | SQL text for queries, full JSON for others | Full JSON |
| **Summarised** | Classified operation (`Read`) | Collection name only (`/orders`) | None | SQL text for queries only | None |

The default is **Detailed**.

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
| `Batch` | `POST /colls/{id}` with batch content type |
| `Other` | SDK metadata requests (partition key ranges, collection reads, etc.) |

In **Summarised** mode, `Other` operations (SDK metadata) are silently skipped.

---

## Setup

> **Which `TestContext`?** The examples below use **xUnit v3's** `Xunit.TestContext` — it's ambient, so `TestContext.Current` is always available during test execution with no extra setup. If you're using a different framework (xUnit v2, NUnit, MSTest, TUnit, LightBDD), see [`CurrentTestInfoFetcher` by Framework](#currenttestinfofetcher-by-framework) below for the equivalent snippet.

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
                    CallingServiceName = "My API",
                    Verbosity = CosmosTrackingVerbosity.Detailed,
                    // xUnit v3: Xunit.TestContext — ambient, always available during test execution
                    // For other frameworks, see 'CurrentTestInfoFetcher by Framework' below
                    CurrentTestInfoFetcher = () =>
                    {
                        var test = TestContext.Current.Test;
                        return test is not null
                            ? (test.TestDisplayName, test.UniqueID)
                            : ("Unknown", "unknown");
                    }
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
    CallingServiceName = "My API",
    Verbosity = CosmosTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = () =>
    {
        var test = TestContext.Current.Test;
        return test is not null
            ? (test.TestDisplayName, test.UniqueID)
            : ("Unknown", "unknown");
    }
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
    CallingServiceName = "My API",
    Verbosity = CosmosTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = () =>
    {
        var test = TestContext.Current.Test;
        return test is not null
            ? (test.TestDisplayName, test.UniqueID)
            : ("Unknown", "unknown");
    }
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

### Option D: With CosmosClientOptions Extension (Real Cosmos or Emulator)

For use against a real Cosmos DB instance or the Microsoft Cosmos DB Emulator:

```csharp
var trackingOptions = new CosmosTrackingMessageHandlerOptions
{
    ServiceName = "CosmosDB",
    CallingServiceName = "My API",
    Verbosity = CosmosTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = () =>
    {
        var test = TestContext.Current.Test;
        return test is not null
            ? (test.TestDisplayName, test.UniqueID)
            : ("Unknown", "unknown");
    }
};

var clientOptions = new CosmosClientOptions();
clientOptions.WithTestTracking(trackingOptions);

// Or, for the emulator with self-signed certs:
clientOptions.WithTestTrackingAndCustomSslValidation(trackingOptions);

var client = new CosmosClient(connectionString, clientOptions);
```

`WithTestTracking` forces `ConnectionMode.Gateway` because Direct mode bypasses `HttpMessageHandler`.

`WithTestTrackingAndCustomSslValidation` additionally configures `ServerCertificateCustomValidationCallback` to accept self-signed certificates (useful for the local Microsoft Cosmos DB Emulator).

---

## Configuration Reference

### `CosmosTrackingMessageHandlerOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"CosmosDB"` | The participant name shown in the diagram for the Cosmos DB service |
| `CallingServiceName` | `string` | `"Caller"` | The participant name shown for the service making Cosmos calls |
| `Verbosity` | `CosmosTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. **Required** — if `null`, requests are forwarded but not logged |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Optional — returns the current BDD step type (Given/When/Then) |

> **v2.23.0+ Dual-Resolution:** `CosmosTrackingMessageHandler` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter. When provided, the handler resolves test identity from HTTP request headers first (propagated by `TestTrackingMessageHandler` through the SUT pipeline), then falls back to `CurrentTestInfoFetcher`. This is essential when Cosmos DB operations are triggered inside the SUT's request pipeline via `WebApplicationFactory`, where the test framework's `AsyncLocal<T>` context is not available. See [[HTTP Tracking Setup#Dual-Resolution Test Identity (v2.23.0+)]] for full details and examples.
| `ExcludedHeaders` | `HashSet<string>` | See below | Headers to exclude from diagrams in Raw/Detailed mode |
| `SetupVerbosity` | `CosmosTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `CosmosTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |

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

The `CurrentTestInfoFetcher` delegate must return the current test's name and unique ID. How you obtain this depends on your test framework:

**xUnit v3:**

`TestContext` here is `Xunit.TestContext` — it's ambient in xUnit v3, so `TestContext.Current` is always available during test execution without any constructor injection or attribute. It's `null` only outside test execution (e.g. during app startup).

```csharp
CurrentTestInfoFetcher = () =>
{
    var test = TestContext.Current.Test;
    return test is not null
        ? (test.TestDisplayName, test.UniqueID)
        : ("Unknown", "unknown");
}
```

> **Why the null guard?** `TestContext.Current.Test` is `null` when the Cosmos SDK makes HTTP calls outside of test execution (e.g. during startup, hosted service warm-up, or `CosmosClient` initialisation). Without the guard, projects with `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` will get CS8602. The tracking handler already handles a `null` fetcher result gracefully — it forwards the request without logging.

**xUnit v2 (with TestTrackingDiagrams.xUnit2):**
```csharp
using TestTrackingDiagrams.xUnit2;

CurrentTestInfoFetcher = () => XUnit2TestTrackingContext.GetCurrentTestInfo()
```

**NUnit:**

`TestContext` here is `NUnit.Framework.TestContext`.

```csharp
CurrentTestInfoFetcher = () =>
{
    var test = TestContext.CurrentContext.Test;
    return (test.FullName, test.ID);
}
```

**LightBDD:**
```csharp
CurrentTestInfoFetcher = () =>
{
    var ctx = ScenarioExecutionContext.CurrentScenario;
    return (ctx.Info.Name.ToString(), ctx.Info.RuntimeId);
}
```

**TUnit:**

`TestContext` here is `TUnit.Core.TestContext`.

```csharp
CurrentTestInfoFetcher = () =>
{
    var ctx = TestContext.Current!;
    return (ctx.Metadata.DisplayName, ctx.Id);
}
```

**MSTest:**

MSTest injects `TestContext` as a property on the test class (`Microsoft.VisualStudio.TestTools.UnitTesting.TestContext`). You'll need to capture it so the delegate can access it:

```csharp
// In your test class:
public TestContext TestContext { get; set; }

// Then in setup:
CurrentTestInfoFetcher = () =>
    (TestContext.TestName!, TestContext.FullyQualifiedTestClassName + "." + TestContext.TestName)
```

**ReqNRoll:**

ReqNRoll users don't need to set `CurrentTestInfoFetcher` manually — the library's `[BeforeScenario]` hook sets it automatically via `ReqNRollTestContext`. Just use the built-in context:

```csharp
using TestTrackingDiagrams.ReqNRoll;

CurrentTestInfoFetcher = () => ReqNRollTestContext.CurrentTestInfo
    ?? ("Unknown", "unknown")
```

> **Note:** If you're already using `ReqNRollTestTrackingMessageHandlerOptions` for your main HTTP tracking, `CurrentTestInfoFetcher` is wired automatically — you only need the snippet above for standalone extensions like CosmosDB that use their own options class.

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
