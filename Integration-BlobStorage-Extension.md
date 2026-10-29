The `Kronikol.Extensions.BlobStorage` package adds Azure Blob Storage operation tracking to your test diagrams. Instead of showing raw HTTP requests like `PUT /mycontainer/myblob.txt?comp=blocklist`, your sequence diagrams show classified operations like `Upload: /mycontainer/myblob.txt` or `ListBlobs: /mycontainer`.

> **Using a shared library or abstraction layer?** If your code doesn't use the Blob Storage SDK directly — e.g. it goes through a shared storage library, wrapper, or custom abstraction — this extension won't be able to intercept the underlying calls. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

---

## How It Works

The Azure Blob Storage SDK translates all operations into HTTP requests to the Azure Storage REST API. `BlobTrackingMessageHandler` is a `DelegatingHandler` that intercepts these HTTP requests, classifies each one into a Blob operation (Upload, Download, Delete, ListBlobs, etc.) using the HTTP method, URL path, and query parameters, then logs it to `RequestResponseLogger` with a human-readable label.

Because it logs to the same `RequestResponseLogger` as the standard `TestTrackingMessageHandler`, Blob Storage operations appear alongside your HTTP API calls in the same sequence diagram — showing the complete flow from test → API → Blob Storage.

---

## Install

```bash
dotnet add package Kronikol.Extensions.BlobStorage
```

---

## Client versions

The package asks for `Azure.Storage.Blobs` 12.13.0 or later, so a suite can pin whichever 12.x from 12.13.0 its application
ships with. The package's own suite runs on the newest 12.x, and in CI on 12.13.0 as well. A project that takes the
client only through this package resolves 12.13.0; reference the client yourself for a newer one. The floor is 12.13.0
because it is the first release past GHSA-64x4-9hc6-r2h6, a moderate advisory against client-side encryption; the
suite passes from 12.0.0.

## Azurite

The handler reads the container and the blob after the account, wherever the URL puts it: in the host on Azure, and
first in the path on Azurite, `/devstoreaccount1/{container}/{blob}`, so a call reads on Azurite as it does on Azure.
Where the account is comes from the Azure SDK's own parser, which reads it from the path on an IP address (`127.0.0.1`
on any port) and on the emulator's ports (`azurite:10000` in docker compose). Azurite's built-in account,
`devstoreaccount1`, which `UseDevelopmentStorage=true` and Testcontainers' Azurite module use, is read on any host.
Before 5.27.9 every call on Azurite was drawn with the account as its container, a container's own calls as `Upload`,
`Delete` or `Other`, and `Summarised` dropped what it drew as `Other`.

On a host name with another port (`localhost:54321`, or a Docker host's name), the SDK itself reads the account as the
container, and a blob client it makes from a container client sends `/devstoreaccount1/{blob}`, without the
container. Such a call is drawn as sent, `Other` on a container named after the blob. Use `127.0.0.1` or the emulator's
ports. An account of your own (`AZURITE_ACCOUNTS`) on such a host is read as the SDK reads it, its name as the
container.

## Verbosity Levels

The extension supports three verbosity levels that control how much detail appears in the diagrams:

| Level | Method shown | URI shown | Headers | Request body | Response body |
|---|---|---|---|---|---|
| **Raw** | HTTP method (`PUT`, `GET`, etc.) | Full URI with query parameters | All except excluded set | Full content | Full content |
| **Detailed** | Classified operation (`Upload`) | Clean path without query params (`/mycontainer/myblob.txt`) | Filtered (noisy Storage headers excluded) | Full content | Full content |
| **Summarised** | Classified operation (`Upload`) | Clean path (`/mycontainer/myblob.txt`) | None | None | None |

The default is **Detailed**.

### Diagram Label Examples

| Operation | Raw | Detailed | Summarised |
|---|---|---|---|
| Upload blob | `PUT: /mycontainer/myblob.txt` | `Upload: /mycontainer/myblob.txt` | `Upload: /mycontainer/myblob.txt` |
| Download blob | `GET: /mycontainer/myblob.txt` | `Download: /mycontainer/myblob.txt` | `Download: /mycontainer/myblob.txt` |
| Delete blob | `DELETE: /mycontainer/myblob.txt` | `Delete: /mycontainer/myblob.txt` | `Delete: /mycontainer/myblob.txt` |
| Get blob properties | `HEAD: /mycontainer/myblob.txt` | `GetProperties: /mycontainer/myblob.txt` | `GetProperties: /mycontainer/myblob.txt` |
| List blobs | `GET: /mycontainer?restype=container&comp=list` | `ListBlobs: /mycontainer` | `ListBlobs: /mycontainer` |
| Create container | `PUT: /mycontainer?restype=container` | `CreateContainer: /mycontainer` | `CreateContainer: /mycontainer` |
| Set metadata | `PUT: /mycontainer/myblob.txt?comp=metadata` | `SetMetadata: /mycontainer/myblob.txt` | `SetMetadata: /mycontainer/myblob.txt` |
| Put block list | `PUT: /mycontainer/myblob.txt?comp=blocklist` | `PutBlockList: /mycontainer/myblob.txt` | `PutBlockList: /mycontainer/myblob.txt` |
| SDK metadata | `GET: /mycontainer?restype=container` | `Other: /mycontainer` | `Other: /mycontainer` |

---

## Classified Operations

The classifier recognises these Blob Storage operations from the SDK's HTTP traffic:

| Operation | HTTP Pattern |
|---|---|
| `Upload` | `PUT /{container}/{blob}` (no `comp` parameter) |
| `Download` | `GET /{container}/{blob}` (no `comp` parameter) |
| `Delete` | `DELETE /{container}/{blob}` |
| `GetProperties` | `HEAD /{container}/{blob}` |
| `SetMetadata` | `PUT /{container}/{blob}?comp=metadata` |
| `GetMetadata` | `GET /{container}/{blob}?comp=metadata` |
| `Copy` | `PUT /{container}/{blob}?comp=copy` |
| `PutBlock` | `PUT /{container}/{blob}?comp=block` |
| `PutBlockList` | `PUT /{container}/{blob}?comp=blocklist` |
| `Lease` | `PUT /{container}/{blob}?comp=lease` |
| `CreateContainer` | `PUT /{container}?restype=container` |
| `DeleteContainer` | `DELETE /{container}?restype=container` |
| `ListBlobs` | `GET /{container}?restype=container&comp=list` |
| `Other` | Unrecognised or SDK metadata requests |

In **Summarised** mode, `Other` operations are drawn as `Other` with their path (5.27.9; earlier releases skipped
them).

---

## Setup

### Option A: With BlobClientOptions Extension (Recommended)

```csharp
var trackingOptions = new BlobTrackingMessageHandlerOptions
{
    ServiceName = "BlobStorage",
    CallerName = "My API",
    Verbosity = BlobTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

var clientOptions = new BlobClientOptions();
clientOptions.WithTestTracking(trackingOptions);

var client = new BlobServiceClient(connectionString, clientOptions);
```

`WithTestTracking` sets the `Transport` property on `BlobClientOptions` to route all HTTP requests through the tracking handler.

### Option B: Manual HttpClient Construction

If you need more control over the HTTP pipeline:

```csharp
var trackingOptions = new BlobTrackingMessageHandlerOptions
{
    ServiceName = "BlobStorage",
    CallerName = "My API",
    Verbosity = BlobTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};

var trackingHandler = new BlobTrackingMessageHandler(trackingOptions);
var httpClient = new HttpClient(trackingHandler);
var transport = new Azure.Core.Pipeline.HttpClientTransport(httpClient);

var clientOptions = new BlobClientOptions
{
    Transport = transport
};

var client = new BlobServiceClient(connectionString, clientOptions);
```

### Option C: In DI-based Tests (WebApplicationFactory)

```csharp
builder.ConfigureTestServices(services =>
{
    // Replace BlobServiceClient with one that uses the tracking transport
    services.AddSingleton(sp =>
    {
        var trackingOptions = new BlobTrackingMessageHandlerOptions
        {
            ServiceName = "BlobStorage",
            CallerName = "My API",
            Verbosity = BlobTrackingVerbosity.Detailed,
            CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
        };

        var clientOptions = new BlobClientOptions();
        clientOptions.WithTestTracking(trackingOptions);

        return new BlobServiceClient("UseDevelopmentStorage=true", clientOptions);
    });
});
```

---

## Configuration Reference

### `BlobTrackingMessageHandlerOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"BlobStorage"` | The participant name shown in the diagram for the Blob Storage service |
| `CallerName` | `string` | `"Caller"` | The participant name shown for the service making Blob Storage calls |
| `Verbosity` | `BlobTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. **Required** — if `null`, requests are forwarded but not logged |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Blob Storage package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] |
| `ExcludedHeaders` | `HashSet<string>` | See below | Headers to exclude from diagrams in Raw/Detailed mode |
| `SetupVerbosity` | `BlobTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `BlobTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |

> **v2.23.0+ Dual-Resolution:** `BlobTrackingMessageHandler` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter for resolving test identity from HTTP request headers when running inside the SUT's request pipeline. **v2.26.3+:** Set `HttpContextAccessor` on `BlobTrackingMessageHandlerOptions` instead — the tracker reads it automatically. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

### Default Excluded Headers

The following Azure Storage headers are excluded by default (they add noise without diagnostic value):

- `Authorization`
- `x-ms-date`
- `x-ms-version`
- `x-ms-client-request-id`
- `x-ms-return-client-request-id`
- `User-Agent`
- `Cache-Control`

Override `ExcludedHeaders` to customise:

```csharp
new BlobTrackingMessageHandlerOptions
{
    ExcludedHeaders = ["Authorization", "x-ms-date"] // Only exclude these two
}
```

### `CurrentTestInfoFetcher` by Framework

Every framework package provides a `CurrentTestInfo` static class with a `Fetcher` property. The syntax is identical regardless of framework - just ensure you have the correct `using` directive:

```csharp
CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
```

| Framework | `using` directive |
|---|---|
| **xUnit v3** | `using Kronikol.xUnit3;` |
| **xUnit v2** | `using Kronikol.xUnit2;` |
| **NUnit 4** | `using Kronikol.NUnit4;` |
| **MSTest** | `using Kronikol.MSTest;` |
| **TUnit** | `using Kronikol.TUnit;` |
| **LightBDD** | `using Kronikol.LightBDD;` |
| **ReqNRoll** | `using Kronikol.ReqNRoll;` |
| **BDDfy** | `using Kronikol.BDDfy.xUnit3;` |
---

## Extension Methods

### `BlobClientOptions.WithTestTracking()`

```csharp
public static BlobClientOptions WithTestTracking(
    this BlobClientOptions options,
    BlobTrackingMessageHandlerOptions trackingOptions,
    HttpMessageHandler? innerHandler = null)
```

Configures `BlobClientOptions` to use `BlobTrackingMessageHandler`. Sets `options.Transport` to an `HttpClientTransport` backed by an `HttpClient` wrapping the tracking handler. The optional `innerHandler` parameter sets the inner handler (defaults to `HttpClientHandler`).

---

## Invocation Validation

`BlobTrackingMessageHandler` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry` on construction. At report generation time, unused components are automatically detected and surfaced as console warnings and in the diagnostic report (when `DiagnosticMode=true`). This never throws or fails tests.

See [[Diagnostics and Debugging]] for full details on the `TrackingComponentRegistry` API.
