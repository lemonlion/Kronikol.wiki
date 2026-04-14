HTTP tracking is the core mechanism that captures all HTTP traffic for diagram generation. There are two sides to track:

1. **Outgoing calls from the SUT** — Calls your API makes to its downstream dependencies
2. **Incoming calls to the SUT** — Calls your test makes to the API under test

> This page covers the basic setup using `TrackDependenciesForDiagrams()` and the options reference. If your project uses named clients, typed clients, existing DelegatingHandler chains, or other advanced `HttpClient` patterns, see [[Tracking Dependencies]] for a step-by-step guide covering every common pattern.

## Registering Tracking in DI

Inside your `WebApplicationFactory` configuration, register tracking for **outgoing** calls from the SUT:

```csharp
builder.ConfigureServices(services =>
{
    services.TrackDependenciesForDiagrams(
        new XUnitTestTrackingMessageHandlerOptions
        {
            CallingServiceName = "My API",
            PortsToServiceNames =
            {
                { 80, "My API" },
                { 5001, "Auth Service" },
                { 5002, "Payment Service" }
            }
        });
});
```

This registers:
- `TestTrackingMessageHandlerOptions` as a singleton
- `IHttpContextAccessor` for extracting tracking headers from incoming requests
- `IHttpClientFactory` as `TestTrackingHttpClientFactory` (returns `HttpClient` instances with the tracking `DelegatingHandler`)

## TestTrackingMessageHandlerOptions

| Property | Type | Default | Description |
|---|---|---|---|
| `PortsToServiceNames` | `Dictionary<int, string>` | `{}` | Maps port numbers to human-readable service names for the diagram. When the SUT makes an HTTP call to `localhost:5001`, the diagram will show the target as the mapped name. Unmapped ports will appear as `localhost_80`, `localhost_5001`, etc. |
| `FixedNameForReceivingService` | `string?` | `null` | If set, all requests handled by this handler are labelled with this fixed name (useful for the test-to-SUT client). |
| `CallingServiceName` | `string` | `"Caller"` | The name shown in the diagram for the service making the call. |
| `HeadersToForward` | `IEnumerable<string>` | `[]` | Additional HTTP headers to forward from incoming requests to outgoing requests (propagated through the call chain). |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Delegate that returns the current test's name and unique ID. Each framework-specific options class sets this automatically. |

> **Framework-specific options classes** (`XUnitTestTrackingMessageHandlerOptions`, `NUnitTestTrackingMessageHandlerOptions`, `BDDfyTestTrackingMessageHandlerOptions`, `LightBddTestTrackingMessageHandlerOptions`, `ReqNRollTestTrackingMessageHandlerOptions`) extend `TestTrackingMessageHandlerOptions` and auto-populate `CurrentTestInfoFetcher` from the framework's test context.

> **⚠️ Startup HTTP calls:** `XUnitTestTrackingMessageHandlerOptions` (and `XUnit2TestTrackingMessageHandlerOptions`) set `CurrentTestInfoFetcher` to read from the test context. If your SUT makes HTTP calls **during startup** — e.g. hosted services fetching configuration, health checks, warm-up requests — the fetcher will execute when no test is active, causing a `NullReferenceException` (because `TestContext.Current.Test` is `null` outside of test execution). The exception is caught internally by the tracking handler, so **tests still pass** but the affected tests produce **no diagrams**.
>
> If this affects you, use the base `TestTrackingMessageHandlerOptions` with a null-safe delegate instead:
>
> ```csharp
> services.TrackDependenciesForDiagrams(new TestTrackingMessageHandlerOptions
> {
>     CallingServiceName = "My API",
>     PortsToServiceNames = { { 80, "My API" }, { 5001, "Auth Service" } },
>     CurrentTestInfoFetcher = () =>
>     {
>         var testContext = TestContext.Current;
>         var test = testContext?.Test;
>         if (test is null)
>             return ("Unknown", "Unknown");
>         return (test.TestDisplayName, test.UniqueID);
>     },
> });
> ```
>
> See also: [[Tracking Dependencies — Gotcha: HTTP Calls During HttpClient Construction|Tracking-Dependencies#gotcha-http-calls-triggered-during-httpclient-construction]] for a related pitfall when HTTP calls are made during `HttpClient` construction (not just app startup).

## Non-HttpClient Dependencies

Not all dependencies use `IHttpClientFactory`. For dependencies with their own HTTP internals:

- **Azure Cosmos DB SDK** — Uses its own `HttpClient` internally. Use `TestTrackingDiagrams.Extensions.CosmosDB` which provides `CosmosTrackingMessageHandler`. See [[Integration CosmosDB Extension]].
- **EF Core / Relational databases** — EF Core uses ADO.NET `DbCommand` internally, not `HttpClient`. Use `TestTrackingDiagrams.Extensions.EfCore.Relational` which provides `SqlTrackingInterceptor` — a `DbCommandInterceptor` that classifies SQL operations and shows them as `Select: /ordersdb/Users`, `Insert: /ordersdb/Orders`, etc. Works with SQL Server, PostgreSQL, MySQL, SQLite, Oracle, and Spanner. See [[Integration EF Core Relational Extension]].
- **Non-HTTP interactions** (Kafka, Service Bus, etc.) — Use `MessageTracker`. See [[Event & Message Tracking|Event-Annotations]].

## Creating a Tracking Client

To track **incoming** calls from the test to the SUT, create the test's `HttpClient` via the `CreateTestTrackingClient()` extension method:

```csharp
HttpClient client = factory.CreateTestTrackingClient(
    new XUnitTestTrackingMessageHandlerOptions
    {
        FixedNameForReceivingService = "My API"
    });
```

This wraps the `WebApplicationFactory`'s `HttpClient` in a `TestTrackingMessageHandler` so that all calls from the test to the SUT appear in the diagrams.

### Chaining with Existing DelegatingHandlers

If your test suite already has custom `DelegatingHandler`s on the test-to-SUT client (e.g. a handler that waits for background processing to complete after each request), you can chain them with `TestTrackingMessageHandler` by passing both handlers to `CreateDefaultClient`:

```csharp
var trackingHandler = new TestTrackingMessageHandler(
    new XUnit2TestTrackingMessageHandlerOptions
    {
        FixedNameForReceivingService = "My API"
    });

HttpClient client = factory.CreateDefaultClient(trackingHandler, new MyBackgroundWorkHandler());
```

> **Ordering:** The tracking handler should generally be **first** (outermost) so it captures the full request/response including any modifications made by subsequent handlers.
