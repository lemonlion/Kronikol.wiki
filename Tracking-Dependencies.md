This page explains how TestTrackingDiagrams captures HTTP traffic between your service under test (SUT) and its downstream dependencies, and how to configure tracking for every common `HttpClient` pattern.

## How Tracking Works

TestTrackingDiagrams works by intercepting HTTP traffic at the `HttpClient` level using a `DelegatingHandler` called `TestTrackingMessageHandler`. When the SUT makes an outgoing HTTP call, the handler:

1. Adds correlation headers to the request (`TraceId`, `CurrentTestName`, `CurrentTestId`, `CallerName`)
2. Logs the full request (method, URL, headers, body)
3. Passes the request through to the actual destination
4. Logs the full response (status code, headers, body)
5. Forwards tracking headers downstream so multi-hop calls are correlated

This captured data is then used to generate PlantUML sequence diagrams showing exactly what happened during each test.

### The Key Requirement: Same-Process Execution

> **TestTrackingDiagrams requires that the SUT runs in the same process as the tests.** This is the standard setup when using `WebApplicationFactory<T>` from `Microsoft.AspNetCore.Mvc.Testing` — it hosts your API in-memory within the test process.
>
> This means tracking **will not work** if your tests are calling a separately running SUT (e.g. an API deployed to a staging environment, a Docker container on a different port, or a service started in a separate terminal). In those scenarios, the test framework has no way to replace or wrap the SUT's internal `HttpClient` instances.
>
> The one exception is the **test-to-SUT client** itself: you can always wrap that in a `TestTrackingMessageHandler` regardless of where the SUT runs. But you won't see any of the SUT's outgoing calls to its dependencies in the diagrams.

### What About External/Fake Dependencies?

The downstream services that your SUT calls **do not** need to be in-memory or faked. They can be:

- **In-memory fake APIs** spun up using `WebApplicationFactory` (as in the Example.Api project)
- **WireMock** or similar HTTP stub servers
- **Real external services** running locally, in Docker, or remotely
- **JustEat.HttpClientInterception** or other handler-level fakes

It doesn't matter where the dependent service lives — what matters is that the SUT's outgoing `HttpClient` goes through a `TestTrackingMessageHandler`. The handler intercepts the call, logs it, and then passes it through to whatever is actually listening at the target URL.

## Tracking Two Sides of the Traffic

Every integration test has two categories of HTTP traffic to track:

```
┌─────────┐          ┌─────────────┐          ┌────────────────────┐
│  Test    │ ──(1)──▶ │  SUT (API)  │ ──(2)──▶ │  Dependencies      │
│  Runner  │ ◀─────── │  in-memory  │ ◀─────── │  (real or faked)   │
└─────────┘          └─────────────┘          └────────────────────┘
```

1. **Incoming: Test → SUT** — Use `CreateTestTrackingClient()` on the `WebApplicationFactory` (see [[HTTP Tracking Setup#Creating a Tracking Client]]). This wraps the test's `HttpClient` in a `TestTrackingMessageHandler` so the call from the test to the SUT appears in diagrams.

2. **Outgoing: SUT → Dependencies** — Override the SUT's `IHttpClientFactory` (or individual `HttpClient` registrations) in `ConfigureTestServices` so that all outgoing calls go through a `TestTrackingMessageHandler`. **This is the part that varies depending on how your project uses `HttpClient`.**

The rest of this page focuses on **(2)** — how to intercept the SUT's outgoing calls for each `HttpClient` pattern.

---

## Pattern 1: Basic `IHttpClientFactory` (The Simplest Case)

**When your SUT does this:**

```csharp
// In Program.cs / Startup.cs
builder.Services.AddHttpClient();
```

```csharp
// In a controller or service
public class MyController(IHttpClientFactory factory)
{
    public async Task<string> GetData()
    {
        var client = factory.CreateClient();
        client.BaseAddress = new Uri("http://some-service");
        return await client.GetStringAsync("/data");
    }
}
```

This is the simplest case. Your SUT calls `IHttpClientFactory.CreateClient()` to get anonymous `HttpClient` instances.

### How to Track

Replace the entire `IHttpClientFactory` with `TestTrackingHttpClientFactory`:

```csharp
var factory = new WebApplicationFactory<Program>()
    .WithWebHostBuilder(builder =>
    {
        builder.ConfigureTestServices(services =>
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
    });
```

> **Framework-specific options classes:** The examples on this page use `XUnitTestTrackingMessageHandlerOptions` (for xUnit v3), but each supported test framework has its own equivalent that auto-populates the test context. Use the one that matches your framework:
> - **xUnit v3** → `XUnitTestTrackingMessageHandlerOptions`
> - **NUnit 4** → `NUnitTestTrackingMessageHandlerOptions`
> - **BDDfy + xUnit 3** → `BDDfyTestTrackingMessageHandlerOptions`
> - **LightBDD + xUnit 2** → `LightBddTestTrackingMessageHandlerOptions`
> - **ReqNRoll + xUnit 2** → `ReqNRollTestTrackingMessageHandlerOptions` (from `TestTrackingDiagrams.ReqNRoll.xUnit2`)
> - **ReqNRoll + xUnit 3** → `ReqNRollTestTrackingMessageHandlerOptions` (from `TestTrackingDiagrams.ReqNRoll.xUnit3`)
>
> When constructing a `TestTrackingMessageHandler` directly (rather than through `TrackDependenciesForDiagrams`), you can also use the base `TestTrackingMessageHandlerOptions` class — but you'll need to set `CurrentTestInfoFetcher` yourself.
>
> See [[Framework Integration Guides]] for the full list.

`TrackDependenciesForDiagrams()` replaces the entire `IHttpClientFactory` with `TestTrackingHttpClientFactory`, which returns `HttpClient` instances that use `TestTrackingMessageHandler` as their handler — so every outgoing call is automatically tracked.

For a full description of all the options (`PortsToServiceNames`, `FixedNameForReceivingService`, `CallingServiceName`, `HeadersToForward`, etc.), see the [[HTTP Tracking Setup]] reference.

> **This is the approach used in the [Example.Api](Example-Project) project.** It's the recommended starting point.

### What `PortsToServiceNames` Does

When the handler intercepts a call to `http://localhost:5001/api/data`, it uses the port number (5001) to look up a human-readable name for the diagram. If port 5001 is mapped to `"Auth Service"`, the diagram will show `My API -> Auth Service: GET: /api/data`. Unmapped ports appear as `localhost:5001`.

---

## Pattern 2: Named `HttpClient` Instances

**When your SUT does this:**

```csharp
// In Program.cs / Startup.cs
services.AddHttpClient("PaymentService", client =>
{
    client.BaseAddress = new Uri("https://payments.example.com");
    client.Timeout = TimeSpan.FromSeconds(30);
});

services.AddHttpClient("AuthService", client =>
{
    client.BaseAddress = new Uri("https://auth.example.com");
});
```

```csharp
// In a controller or service
public class PaymentController(IHttpClientFactory factory)
{
    public async Task<PaymentResult> ProcessPayment(PaymentRequest request)
    {
        var client = factory.CreateClient("PaymentService");
        return await client.PostAsJsonAsync("/process", request);
    }
}
```

Named clients are configured once at startup— `AddHttpClient("name", ...)` — and retrieved by name via `IHttpClientFactory.CreateClient("name")`. They commonly have pre-configured base addresses, timeouts, and default headers.

### How to Track

**Option A: Replace the entire factory (simple, but loses named client configuration)**

```csharp
services.TrackDependenciesForDiagrams(
    new XUnitTestTrackingMessageHandlerOptions
    {
        CallingServiceName = "My API",
        PortsToServiceNames =
        {
            { 80, "My API" },
            { 443, "Payment Service" },
            { 8080, "Auth Service" }
        }
    });
```

This works, but the `TestTrackingHttpClientFactory` returns plain `HttpClient` instances — it does **not** apply the named client configurations (base address, default headers, timeouts). If your SUT relies on those being pre-configured (e.g. it calls `client.GetAsync("/process")` without setting a base address because it expects the named registration to provide one), the calls will fail.

> **Use this approach if** your SUT always specifies full absolute URLs when making HTTP calls, or if you're overriding all the configuration via test settings anyway.

**Option B: Use `ConfigureHttpClientDefaults` to inject the tracking handler (recommended)**

```csharp
builder.ConfigureTestServices(services =>
{
    var trackingOptions = new XUnitTestTrackingMessageHandlerOptions
    {
        CallingServiceName = "My API",
        PortsToServiceNames =
        {
            { 80, "My API" },
            { 443, "Payment Service" },
            { 8080, "Auth Service" }
        }
    };

    services.AddHttpContextAccessor();
    services.AddSingleton<TestTrackingMessageHandlerOptions>(trackingOptions);

    // Inject tracking handler as the primary handler for ALL named clients
    services.ConfigureHttpClientDefaults(httpClientBuilder =>
        httpClientBuilder.ConfigurePrimaryHttpMessageHandler(sp =>
            new TestTrackingMessageHandler(
                sp.GetRequiredService<TestTrackingMessageHandlerOptions>(),
                sp.GetRequiredService<IHttpContextAccessor>())));
});
```

`ConfigureHttpClientDefaults` applies to **every** `HttpClient` created by the factory, regardless of name. By setting `TestTrackingMessageHandler` as the primary handler, all outgoing calls are tracked while the named client configuration (base address, headers, timeouts) is preserved.

**Option C: Inject the tracking handler per named client**

If you need to track only specific named clients, or need different tracking options per client:

```csharp
services.AddHttpContextAccessor();

services.ConfigureHttpClientDefaults(httpClientBuilder =>
    httpClientBuilder.AddHttpMessageHandler(sp =>
        new TestTrackingMessageHandler(
            new XUnitTestTrackingMessageHandlerOptions
            {
                CallingServiceName = "My API",
                PortsToServiceNames =
                {
                    { 80, "My API" },
                    { 443, "Payment Service" }
                }
            },
            sp.GetRequiredService<IHttpContextAccessor>())));
```

Or target a specific named client:

```csharp
services.AddHttpClient("PaymentService")
    .AddHttpMessageHandler(sp =>
        new TestTrackingMessageHandler(
            new XUnitTestTrackingMessageHandlerOptions
            {
                CallingServiceName = "My API",
                FixedNameForReceivingService = "Payment Service"
            },
            sp.GetRequiredService<IHttpContextAccessor>()));
```

> **`FixedNameForReceivingService`** gives the target a fixed name regardless of what port or URL it's on. This is useful when you know exactly which service a particular named client talks to.

---

## Pattern 3: Typed `HttpClient` Instances

**When your SUT does this:**

```csharp
// In Program.cs / Startup.cs
services.AddHttpClient<IPaymentClient, PaymentClient>();
services.AddHttpClient<IAuthClient, AuthClient>();
```

```csharp
// The typed client
public class PaymentClient(HttpClient client)
{
    public Task<PaymentResult> ProcessAsync(PaymentRequest request)
        => client.PostAsJsonAsync<PaymentResult>("/process", request);
}
```

Typed clients receive an `HttpClient` via constructor injection. The DI container creates the `HttpClient` from `IHttpClientFactory` and injects it directly.

### How to Track

The approaches are the same as for named clients because, under the hood, a typed client registration is just a named client (named after the type) with a transient service registration.

**Option A: Replace the entire factory** — same as Pattern 2, Option A. Same caveats about losing configuration.

**Option B: `ConfigureHttpClientDefaults` (recommended)** — same as Pattern 2, Option B. This is the cleanest approach:

```csharp
builder.ConfigureTestServices(services =>
{
    var trackingOptions = new XUnitTestTrackingMessageHandlerOptions
    {
        CallingServiceName = "My API",
        PortsToServiceNames =
        {
            { 80, "My API" },
            { 5001, "Payment Service" },
            { 5002, "Auth Service" }
        }
    };

    services.AddHttpContextAccessor();
    services.AddSingleton<TestTrackingMessageHandlerOptions>(trackingOptions);

    services.ConfigureHttpClientDefaults(httpClientBuilder =>
        httpClientBuilder.ConfigurePrimaryHttpMessageHandler(sp =>
            new TestTrackingMessageHandler(
                sp.GetRequiredService<TestTrackingMessageHandlerOptions>(),
                sp.GetRequiredService<IHttpContextAccessor>())));
});
```

---

## Pattern 4: Manually Constructed `HttpClient` (Direct `new HttpClient()`)

**When your SUT does this:**

```csharp
public class LegacyService
{
    public async Task<string> GetDataAsync()
    {
        using var client = new HttpClient();
        return await client.GetStringAsync("https://external-service.com/data");
    }
}
```

Direct `HttpClient` construction bypasses `IHttpClientFactory` entirely, so there is no DI hook to inject a tracking handler.

### How to Track

You need to refactor the SUT code so instead of creating its own `HttpClient`, it receives one from `IHttpClientFactory` (or receives it via DI). Then use one of the patterns above.

If refactoring is not possible, the only remaining option is to replace the entire service in tests:

```csharp
builder.ConfigureTestServices(services =>
{
    services.RemoveAll<LegacyService>();
    services.AddSingleton(sp =>
    {
        var handler = new TestTrackingMessageHandler(
            new XUnitTestTrackingMessageHandlerOptions
            {
                CallingServiceName = "My API",
                FixedNameForReceivingService = "External Service"
            },
            sp.GetRequiredService<IHttpContextAccessor>());

        return new LegacyService(new HttpClient(handler));
    });
});
```

This only works if the service can accept an `HttpClient` through a constructor or property.

> **Bottom line:** If your code uses `new HttpClient()` directly, you'll need to modify it to accept an injected `HttpClient` or use `IHttpClientFactory`. This is also [recommended practice by Microsoft](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory) for unrelated reasons (socket exhaustion, DNS changes).

---

## Pattern 5: Named Clients with Existing `DelegatingHandler` Chains

**When your SUT does this:**

```csharp
services.AddTransient<CorrelationIdDelegatingHandler>();

services.AddHttpClient("CowService", (sp, client) =>
{
    var config = sp.GetRequiredService<IOptions<CowServiceConfig>>().Value;
    client.BaseAddress = new Uri(config.BaseAddress);
}).AddHttpMessageHandler<CorrelationIdDelegatingHandler>();
```

The SUT has its own `DelegatingHandler` pipeline (e.g. for correlation IDs, auth tokens, retry policies). You need the tracking handler to participate in this chain.

### How to Track

**Option A: Custom `IHttpClientFactory` that preserves the handler chain**

Build a custom factory that keeps the existing handlers but inserts `TestTrackingMessageHandler` at the bottom of the chain:

```csharp
public class TestHttpClientFactory(
    IHttpContextAccessor httpContextAccessor,
    ComponentTestSettings settings) : IHttpClientFactory
{
    public HttpClient CreateClient(string name)
    {
        var (baseUrl, label) = name switch
        {
            "CowService" => (settings.CowServiceBaseUrl!, "Cow Service"),
            "GoatService" => (settings.GoatServiceBaseUrl!, "Goat Service"),
            _ => ("http://localhost", name)
        };

        var handler = new CorrelationIdDelegatingHandler(httpContextAccessor)
        {
            InnerHandler = new TestTrackingMessageHandler(
                new TestTrackingMessageHandlerOptions
                {
                    FixedNameForReceivingService = label,
                    CallingServiceName = "My API"
                },
                httpContextAccessor)
            {
                InnerHandler = new HttpClientHandler()
            }
        };

        return new HttpClient(handler) { BaseAddress = new Uri(baseUrl) };
    }
}
```

Then register it:

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddHttpContextAccessor();
    services.AddSingleton<IHttpClientFactory>(sp =>
        new TestHttpClientFactory(
            sp.GetRequiredService<IHttpContextAccessor>(),
            settings));
});
```

This is the most flexible approach: you control exactly which handlers are in the chain, what order they run in, and what names appear on the diagrams. It's particularly useful when:
- Different named clients talk to different services
- You want to add **additional** test handlers (request capturing, fake header propagation) alongside tracking
- you need to replicate production handler behaviour (e.g. correlation ID propagation) in tests

**Option B: `ConfigureHttpClientDefaults` with `AddHttpMessageHandler`**

If you just want tracking injected into all existing chains without rewriting the factory:

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddHttpContextAccessor();

    services.ConfigureHttpClientDefaults(httpClientBuilder =>
        httpClientBuilder.AddHttpMessageHandler(sp =>
            new TestTrackingMessageHandler(
                new XUnitTestTrackingMessageHandlerOptions
                {
                    CallingServiceName = "My API",
                    PortsToServiceNames =
                    {
                        { 80, "My API" },
                        { 5031, "Cow Service" },
                        { 5032, "Goat Service" }
                    }
                },
                sp.GetRequiredService<IHttpContextAccessor>())));
});
```

With `AddHttpMessageHandler`, the tracking handler is added **on top** of the existing chain. The SUT's existing handlers (correlation ID, auth, etc.) still run.

---

## Pattern 6: `ConfigurePrimaryHttpMessageHandler` Replacement

**When your SUT does this:**

```csharp
services.AddHttpClient("MerchantService")
    .ConfigurePrimaryHttpMessageHandler(() => new MtlsHandler(certificate));
```

The SUT replaces the default `HttpClientHandler` with a custom primary handler (e.g. for mutual TLS).

### How to Track

You can't use `ConfigurePrimaryHttpMessageHandler` for tracking in this case because the SUT already claims that slot. Instead, add the tracking handler as a delegating handler:

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddHttpContextAccessor();

    services.ConfigureHttpClientDefaults(httpClientBuilder =>
        httpClientBuilder.AddHttpMessageHandler(sp =>
            new TestTrackingMessageHandler(
                new XUnitTestTrackingMessageHandlerOptions
                {
                    CallingServiceName = "My API",
                    PortsToServiceNames =
                    {
                        { 80, "My API" },
                        { 443, "Merchant Service" }
                    }
                },
                sp.GetRequiredService<IHttpContextAccessor>())));
});
```

Or, if the MTLS handler isn't needed in tests (because you're hitting a fake/local service), replace both:

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddHttpContextAccessor();

    services.AddHttpClient("MerchantService")
        .ConfigurePrimaryHttpMessageHandler(sp =>
            new TestTrackingMessageHandler(
                new XUnitTestTrackingMessageHandlerOptions
                {
                    CallingServiceName = "My API",
                    FixedNameForReceivingService = "Merchant Service"
                },
                sp.GetRequiredService<IHttpContextAccessor>()));
});
```

---

## Pattern 7: Non-`IHttpClientFactory` Clients (e.g. `OpenIdConnectOptions.Backchannel`)

Some .NET libraries expose an `HttpClient` property that bypasses the DI container entirely. A common example is OpenID Connect authentication, where `OpenIdConnectOptions.Backchannel` is a plain `HttpClient`.

**When your SUT does this:**

```csharp
services.AddAuthentication()
    .AddOpenIdConnect("ExternalProvider", options =>
    {
        options.Authority = "https://external-idp.com";
        // Backchannel is a plain HttpClient, not from IHttpClientFactory
    });
```

### How to Track

Use `PostConfigure` to replace the `Backchannel` with a tracked client:

```csharp
builder.ConfigureServices(services =>
{
    services.PostConfigure<OpenIdConnectOptions>("ExternalProvider", options =>
    {
        options.Backchannel = new HttpClient(
            new TestTrackingMessageHandler(
                new TestTrackingMessageHandlerOptions
                {
                    FixedNameForReceivingService = "External Auth Provider",
                    CallingServiceName = "My API"
                },
                services.BuildServiceProvider()
                    .GetRequiredService<IHttpContextAccessor>()));
    });
});
```

Similarly, `JwtBearerOptions.BackchannelHttpHandler` can be replaced:

```csharp
services.PostConfigure<JwtBearerOptions>(
    JwtBearerDefaults.AuthenticationScheme, 
    options =>
    {
        options.BackchannelHttpHandler = new TestTrackingMessageHandler(
            new TestTrackingMessageHandlerOptions
            {
                FixedNameForReceivingService = "Token Validation Service",
                CallingServiceName = "My API"
            });
    });
```

> This pattern applies to any library that exposes an `HttpClient` or `HttpMessageHandler` property. Look for `Backchannel`, `BackchannelHttpHandler`, `HttpClient`, or `HttpMessageHandler` properties in the options classes of the libraries your SUT uses.

---

## Combining Tracking with Other Test Handlers

In a real project, you often want more than just tracking. You might need:

- **Request capturing** — record outgoing requests for test assertions
- **Header propagation** — forward test-specific headers (e.g. `X-Fake-*` headers to control fakes)
- **Handler recording** — log all requests for debugging

You can stack multiple `DelegatingHandler` instances. The order matters — handlers run from outer to inner on requests, and inner to outer on responses:

```csharp
var handler = new FakeHeaderPropagationHandler(httpContextAccessor)
{
    InnerHandler = new CorrelationIdDelegatingHandler(httpContextAccessor)
    {
        InnerHandler = new RequestCapturingHandler(store, httpContextAccessor, clientName)
        {
            InnerHandler = new TestTrackingMessageHandler(trackingOptions, httpContextAccessor)
            {
                InnerHandler = new HttpClientHandler()
            }
        }
    }
};

return new HttpClient(handler) { BaseAddress = new Uri(baseUrl) };
```

In this chain:
1. `FakeHeaderPropagationHandler` forwards test control headers
2. `CorrelationIdDelegatingHandler` adds correlation IDs (production behaviour preserved in tests)
3. `RequestCapturingHandler` captures the request for assertions
4. `TestTrackingMessageHandler` logs the request/response for diagram generation
5. `HttpClientHandler` makes the actual HTTP call

> **Tip:** Place `TestTrackingMessageHandler` as close to the bottom of the chain as possible. This way the tracking handler sees the request in its final form (with all headers added by upstream handlers) and the response before other handlers modify it.

---

## Quick Reference: Choosing the Right Approach

| Your SUT's HttpClient Pattern | Recommended Approach |
|---|---|
| `services.AddHttpClient()` (basic) | `services.TrackDependenciesForDiagrams(...)` — replaces entire `IHttpClientFactory` |
| Named clients (`AddHttpClient("name", ...)`) | `ConfigureHttpClientDefaults` with `ConfigurePrimaryHttpMessageHandler` |
| Typed clients (`AddHttpClient<I, T>()`) | Same as named clients |
| Named clients + existing DelegatingHandlers | Custom `IHttpClientFactory` or `ConfigureHttpClientDefaults` with `AddHttpMessageHandler` |
| `ConfigurePrimaryHttpMessageHandler` in SUT | `AddHttpMessageHandler` (not primary) or replace both |
| `new HttpClient()` (manual construction) | Refactor to use `IHttpClientFactory`, or replace the service in DI |
| Library-owned clients (Backchannel, etc.) | `PostConfigure<TOptions>` to replace the `HttpClient`/`HttpMessageHandler` |
| Mixed patterns | Custom `IHttpClientFactory` for full control |

## Further Reading

- [Microsoft: IHttpClientFactory patterns](https://learn.microsoft.com/en-us/dotnet/core/extensions/httpclient-factory) — all the `HttpClient` DI patterns
- [[HTTP Tracking Setup]] — core tracking configuration reference
- [[Event & Message Tracking|Event-Annotations]] — tracking non-HTTP interactions (Kafka, EventGrid, etc.)
- [[Example Project]] — working example using Pattern 1
