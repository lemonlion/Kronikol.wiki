# Integration: Google Cloud Storage Extension

Track **Google Cloud Storage** operations in your test diagrams using the `Kronikol.Extensions.CloudStorage` NuGet package. This extension intercepts GCS HTTP traffic via the Google APIs `HttpClientFactory` pipeline and logs operations for diagram generation.

> **Using a shared library or abstraction layer?** If your code doesn't use the GCS SDK directly — e.g. it goes through a shared storage library, wrapper, or custom abstraction — this extension won't be able to intercept the underlying calls. See [[Tracking Custom Dependencies]] for alternative approaches including `RequestResponseLogger.LogPair()`, `TrackingProxy<T>`, and `MessageTracker`.

## Installation

```
dotnet add package Kronikol.Extensions.CloudStorage
```

## Client versions

The package asks for `Google.Cloud.Storage.V1` 4.0.0 or later, so a suite can pin whichever 4.x its application ships
with. The package's own suite runs on the newest 4.x, and in CI on 4.0.0 as well. A project that takes the client only
through this package resolves 4.0.0; reference the client yourself for a newer one. Version 5 of the client is not
yet tested with this package.

### Emulators

The handler reads the API's path wherever the client's base URI puts it: Google's endpoint, an emulator's
`/storage/v1/` path (fake-gcs-server's .NET example sets `BaseUri = "http://localhost:4443/storage/v1/"`), or the
emulator's root, which is the base the SDK's own `STORAGE_EMULATOR_HOST` support sets
(`StorageClientBuilder.EmulatorDetection`, which the 4.0.0 floor lacks). Before 5.27.6 a root base drew every call as
`Other`, and `Summarised` recorded only an upload's start.

## Quick Start

```csharp
using Google.Cloud.Storage.V1;
using Kronikol.Extensions.CloudStorage;

var client = new StorageClientBuilder()
    .WithTestTracking(new CloudStorageTrackingMessageHandlerOptions
    {
        ServiceName = "CloudStorage",
        CallerName = "OrdersApi",
        Verbosity = CloudStorageTrackingVerbosity.Detailed,
        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
    })
    .Build();
```

## How It Works

The extension uses the same Google APIs `HttpClientFactory` pattern as the BigQuery extension. `WithTestTracking()` sets a `TrackingCloudStorageHttpClientFactory` on the `StorageClientBuilder`, which inserts a `CloudStorageTrackingMessageHandler` into the HTTP pipeline.

The handler:
1. Classifies each request by URL path pattern using `CloudStorageOperationClassifier`
2. Logs request/response pairs via `RequestResponseLogger`
3. No body reading needed for classification — operations are determined entirely from URL path and HTTP method

### GCS REST API Pattern

GCS uses a JSON-based REST API with predictable URL patterns:

| HTTP Method | Path Pattern | Operation |
|-------------|-------------|-----------|
| POST | `/upload/storage/v1/b/{bucket}/o` | Upload |
| PUT | `/upload/storage/v1/b/{bucket}/o?upload_id=...` | Upload (a resumable upload's data) |
| PUT | `/storage/v1/b/{bucket}/o/{object}` | UpdateMetadata |
| GET | `/storage/v1/b/{bucket}/o/{object}?alt=media` | Download |
| GET | `/storage/v1/b/{bucket}/o/{object}` | GetMetadata |
| DELETE | `/storage/v1/b/{bucket}/o/{object}` | Delete |
| GET | `/storage/v1/b/{bucket}/o` | ListObjects |
| PATCH | `/storage/v1/b/{bucket}/o/{object}` | UpdateMetadata |
| POST | `.../o/{object}/copyTo/...`, or `.../o/{object}/rewriteTo/...`, which `CopyObject` sends | Copy |
| POST | `.../o/{object}/compose` | Compose |
| GET/POST/DELETE | `/storage/v1/b[/{bucket}]` | Bucket operations |

## Supported Operations

| Operation | Enum Value |
|-----------|-----------|
| Upload | `CloudStorageOperation.Upload` |
| Download | `CloudStorageOperation.Download` |
| Delete | `CloudStorageOperation.Delete` |
| ListObjects | `CloudStorageOperation.ListObjects` |
| GetMetadata | `CloudStorageOperation.GetMetadata` |
| UpdateMetadata | `CloudStorageOperation.UpdateMetadata` |
| Copy | `CloudStorageOperation.Copy` |
| Compose | `CloudStorageOperation.Compose` |
| CreateBucket | `CloudStorageOperation.CreateBucket` |
| DeleteBucket | `CloudStorageOperation.DeleteBucket` |
| GetBucket | `CloudStorageOperation.GetBucket` |
| ListBuckets | `CloudStorageOperation.ListBuckets` |

The path is read from the API's own first segment (`b`, or `projects` for HMAC keys and the service account), wherever
the base puts it, and to its end. A request none of the patterns names is `CloudStorageOperation.Other`: a bucket's or
an object's sub-resources (ACLs, IAM, folders, managed folders, notification configs, caches, operations), HMAC keys
and bucket updates among them. It is drawn with its API path (`gcs:///b/orders/acl/user-a%40example.com`), never as the
bucket or the object it is on, and `GetBucket` and `DeleteBucket` hold for any bucket name. Before 5.27.6 most
sub-resources were drawn as `GetBucket`, `DeleteBucket`, `Delete` or `Upload`, and a bucket whose name starts with `o`
was misread.

### Download vs GetMetadata

The classifier distinguishes between Download and GetMetadata by checking for the `alt=media` query parameter:
- `GET .../o/file.txt?alt=media` → **Download** (returns object content)
- `GET .../o/file.txt` → **GetMetadata** (returns JSON metadata)

## Verbosity Levels

### `CloudStorageTrackingVerbosity.Summarised`

Minimal output for clean diagrams:
- **Method label**: Operation name (e.g. `Upload`)
- **URI**: `gcs:///my-bucket`
- **Content**: Omitted
- **Headers**: Omitted
- **Other operations**: Drawn as `Other` with their API path (5.27.6; earlier releases skipped them)

### `CloudStorageTrackingVerbosity.Detailed`

Balanced output for debugging:
- **Method label**: Operation with context (e.g. `Upload → my-bucket/file.txt`)
- **URI**: `gcs:///my-bucket/file.txt`
- **Content**: Included
- **Headers**: Included (with default exclusions)

### `CloudStorageTrackingVerbosity.Raw`

Full HTTP-level output:
- **Method**: HTTP method (e.g. `POST`)
- **URI**: Original Google API URL
- **Content**: Full request/response bodies
- **Headers**: All headers (with default exclusions)
- **Other operations**: Included

## Configuration Options

```csharp
new CloudStorageTrackingMessageHandlerOptions
{
    // Display name in diagrams
    ServiceName = "CloudStorage",

    // Calling service name in diagrams
    CallerName = "OrdersApi",

    // Verbosity level (default: Detailed)
    Verbosity = CloudStorageTrackingVerbosity.Detailed,

    // Required: provides test context for log correlation
    CurrentTestInfoFetcher = () => (testName, testId),

    // Headers excluded from logging (defaults below)
    ExcludedHeaders = new HashSet<string>
    {
        "Authorization", "x-goog-api-client", "User-Agent"
    }
}
```

### `CloudStorageTrackingMessageHandlerOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"CloudStorage"` | Display name in diagrams for the Cloud Storage service |
| `CallerName` | `string` | `"Caller"` | Calling service name in diagrams |
| `Verbosity` | `CloudStorageTrackingVerbosity` | `Detailed` | Verbosity level (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Required: provides test context for log correlation |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the Cloud Storage package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] |
| `ExcludedHeaders` | `HashSet<string>` | See above | Headers excluded from logging |
| `SetupVerbosity` | `CloudStorageTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `CloudStorageTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |

> **v2.23.0+ Dual-Resolution:** `CloudStorageTrackingMessageHandler` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter for resolving test identity from HTTP request headers when running inside the SUT's request pipeline. **v2.26.3+:** Set `HttpContextAccessor` on `CloudStorageTrackingMessageHandlerOptions` instead — the tracker reads it automatically. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

## ITrackingComponent

`CloudStorageTrackingMessageHandler` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry` on construction. This provides:

- `ComponentName`: `"CloudStorageTrackingMessageHandler ({ServiceName})"`
- `WasInvoked`: `true` after first request
- `InvocationCount`: Total requests processed

## URI Scheme

Classified requests use the `gcs:///` URI scheme:

```
gcs:///my-bucket/file.txt       (object operations)
gcs:///my-bucket                (bucket operations)
gcs:///                         (global operations like ListBuckets)
```

The path-based format (three slashes) preserves bucket and object name casing.

## See Also

- [[Integration: BigQuery Extension|Integration-BigQuery-Extension]]
- [[Integration: BlobStorage Extension|Integration-BlobStorage-Extension]]
- [[Integration: Amazon S3 Extension|Integration-S3-Extension]]
