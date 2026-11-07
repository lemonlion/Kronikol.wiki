The `Kronikol.Extensions.AtlasDataApi` package adds [MongoDB Atlas Data API](https://www.mongodb.com/docs/atlas/api/data-api/) operation tracking to your test diagrams. It intercepts HTTP requests to the Atlas Data API and classifies them into typed operations like `Find ← users` with clean `atlas:///myDb/users` URIs.

> **Using the MongoDB driver directly?** If your code uses the MongoDB .NET driver (MongoClient), use the [[Integration MongoDB Extension]] instead — it hooks into the driver's native event monitoring.

---

## How It Works

The Atlas Data API is a REST API that exposes MongoDB operations over HTTP. Requests are `POST` calls to action endpoints like:

```
POST https://data.mongodb-api.com/app/{appId}/endpoint/data/v1/action/findOne
```

The request body contains the `dataSource`, `database`, `collection`, and operation-specific parameters (`filter`, `document`, `pipeline`, etc.).

`AtlasDataApiTrackingMessageHandler` is a `DelegatingHandler` that:

1. Reads the request body to extract metadata (dataSource, database, collection, filter)
2. Parses the URL path to determine the action (findOne, insertMany, aggregate, etc.)
3. Logs a classified request entry to `RequestResponseLogger`
4. Forwards the request to the real Atlas Data API
5. Logs the response

Because it logs to the same logger as all other extensions, Atlas Data API operations appear alongside HTTP API calls, MongoDB driver calls, and other tracked dependencies in the same sequence diagram.

---

## Install

```bash
dotnet add package Kronikol.Extensions.AtlasDataApi
```

---

## Verbosity Levels

| Level | Label shown | URI shown | Request content | Response content |
|---|---|---|---|---|
| **Raw** | HTTP method (`POST`) | Original Atlas URL | Full JSON body | Full JSON response |
| **Detailed** | `Find ← users` | `atlas:///myDb/users` | Full JSON body | Full JSON response |
| **Summarised** | `Find` | `atlas:///myDb/users` | None | None |

The default is **Detailed**.

---

## Classified Operations

| Category | Operations |
|---|---|
| **Read** | `FindOne`, `Find`, `Aggregate` |
| **Write** | `InsertOne`, `InsertMany`, `DeleteOne`, `DeleteMany` |
| **Read-modify-write** | `UpdateOne`, `UpdateMany`, `ReplaceOne` |
| **Fallback** | `Other` (unrecognised actions) |

### Directional Arrows

In **Detailed** verbosity, labels include directional arrows indicating data flow:

| Direction | Arrow | Examples |
|---|---|---|
| Read | `←` | `Find ← users`, `Aggregate ← orders` |
| Write | `→` | `InsertOne → users`, `DeleteMany → temp` |
| Read-modify-write | `↔` | `UpdateOne ↔ orders`, `ReplaceOne ↔ users` |

---

## Setup

### Option A: Manual HttpClient Setup

```csharp
var options = new AtlasDataApiTrackingMessageHandlerOptions
{
    ServiceName = "Atlas Data API",
    CallerName = "My API",
    Verbosity = AtlasDataApiTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher,
    HttpContextAccessor = httpContextAccessor // optional: enables dual-resolution from HTTP headers
};

var handler = new AtlasDataApiTrackingMessageHandler(options, new HttpClientHandler());
var client = new HttpClient(handler)
{
    BaseAddress = new Uri("https://data.mongodb-api.com/app/myapp/endpoint/data/v1/")
};
```

### Option B: DI Registration

```csharp
builder.ConfigureTestServices(services =>
{
    services.AddAtlasDataApiTestTracking(options =>
    {
        options.ServiceName = "Atlas Data API";
        options.Verbosity = AtlasDataApiTrackingVerbosity.Detailed;
    });
});
```

### Option C: Named HttpClient in DI

```csharp
builder.ConfigureTestServices(services =>
{
    var trackingOptions = new AtlasDataApiTrackingMessageHandlerOptions
    {
        ServiceName = "Atlas Data API",
        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
    };

    services.AddHttpClient("AtlasDataApi")
        .ConfigurePrimaryHttpMessageHandler(() => new AtlasDataApiTrackingMessageHandler(trackingOptions));
});
```

The handler brings its own inner handler (an `HttpClientHandler`), so it goes in as the primary handler. `AddHttpMessageHandler` refuses a handler whose inner handler is already set: creating the client throws.

---

## Configuration Reference

### `AtlasDataApiTrackingMessageHandlerOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"AtlasDataApi"` | The participant name shown in the diagram |
| `CallerName` | `string` | `"Caller"` | The participant name for the calling service |
| `Verbosity` | `AtlasDataApiTrackingVerbosity` | `Detailed` | Controls detail level (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns current test name and ID |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Atlas Data API package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. `AddAtlasDataApiTestTracking` uses the container's when this is null (before 4.18.2 the container's came first), and an accessor passed to the constructor takes precedence |
| `ExcludedHeaders` | `HashSet<string>` | `Authorization`, `User-Agent`, `api-key`, `apiKey` | Headers to exclude from diagram notes |
| `ExcludedOperations` | `HashSet<AtlasDataApiOperation>` | `[]` | Operations to suppress from tracking |
| `SetupVerbosity` | `AtlasDataApiTrackingVerbosity?` | `null` | Verbosity override for Setup phase |
| `ActionVerbosity` | `AtlasDataApiTrackingVerbosity?` | `null` | Verbosity override for Action phase |
| `TrackDuringSetup` | `bool` | `true` | Whether to track during Setup phase |
| `TrackDuringAction` | `bool` | `true` | Whether to track during Action phase |

---

## ITrackingComponent

`AtlasDataApiTrackingMessageHandler` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry`:

```csharp
var handler = new AtlasDataApiTrackingMessageHandler(options);

// ... run test ...

Assert.True(handler.WasInvoked);
Assert.Equal(3, handler.InvocationCount);
```

---

## Body Metadata Extraction

The handler reads the JSON request body to extract:

| Field | Used for |
|---|---|
| `dataSource` | Stored in `AtlasDataApiOperationInfo.DataSource` |
| `database` | Used in clean URI: `atlas:///database/collection` |
| `collection` | Used in label: `Find ← collection` |
| `filter` | Stored in `AtlasDataApiOperationInfo.FilterText` |

Malformed or missing JSON is handled gracefully — the operation is still classified from the URL, metadata is simply `null`.

## A call that fails

A send that throws, or a response body that breaks off as it is read, is answered with the exception's type behind a bang (`!HttpRequestException`) and its message chain in `error`, and the exception reaches the caller as it was thrown (5.34.3, #232). The diagram draws the return with the type as its label and, from 5.35.0, the reason in the note on it, `Failures.md` prints the reason under the calls table, and the call reads as answered, as [[HTTP Tracking Setup › A call that threw|HTTP-Tracking-Setup#a-call-that-threw]] describes. Before 5.34.3 the request stood alone, with no answer and no reason. History's older rules still read the call as the release before recorded it, so a suite that upgrades reads no change there ([[Cross-Run History]]).
