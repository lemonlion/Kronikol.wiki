# Integration: Amazon SNS Extension

Track **Amazon SNS** operations in your test diagrams using the `Kronikol.Extensions.SNS` NuGet package. This extension intercepts SNS HTTP traffic via the AWS SDK's `HttpClientFactory` pipeline and logs operations for diagram generation.

> **Using a shared library or abstraction layer?** If your code doesn't use the SNS SDK directly — e.g. it goes through MassTransit, a shared messaging library, or a custom abstraction — see the [[MassTransit Extension|Integration-MassTransit-Extension]] or [[Tracking Custom Dependencies]] for alternative approaches including `MessageTracker` and `TrackingProxy<T>`.

## Installation

```
dotnet add package Kronikol.Extensions.SNS
```

## Client versions

The package asks for `AWSSDK.SimpleNotificationService` 4.0.2.7 or later, so a suite can pin whichever 4.x from 4.0.2.7
its application ships with. The package's own suite runs on the newest 4.x, and in CI on 4.0.2.7 as well. A project that
takes the client only through this package resolves 4.0.2.7; reference the client yourself for a newer one. The floor is
4.0.2.7, the first release that asks for an `AWSSDK.Core` past GHSA-9cvc-h2w8-phrp (low); the suite passes from 4.0.0.
Before 5.27.12 the package asked for 4.0.2.30.

## Quick Start

```csharp
using Amazon.SimpleNotificationService;
using Kronikol.Extensions.SNS;

var config = new AmazonSimpleNotificationServiceConfig
{
    RegionEndpoint = Amazon.RegionEndpoint.EUWest1
}
.WithTestTracking(new SnsTrackingMessageHandlerOptions
{
    ServiceName = "SNS",
    CallerName = "OrdersApi",
    Verbosity = SnsTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = () => (TestContext.CurrentTestName, TestContext.CurrentTestId)
});

var client = new AmazonSimpleNotificationServiceClient(config);
```

## How It Works

The extension uses the same DelegatingHandler pattern as the S3, DynamoDB, and SQS extensions. `WithTestTracking()` injects a `SnsTrackingMessageHandler` via `AmazonSimpleNotificationServiceConfig.HttpClientFactory`, intercepting all HTTP requests made by the SNS SDK.

The handler:
1. Reads and classifies each request using `SnsOperationClassifier`
2. Reconstructs the request body so downstream processing is unaffected
3. Logs request/response pairs via `RequestResponseLogger`

### Protocol Support

SNS supports two protocols:

| Protocol | Detection | Example |
|----------|-----------|---------|
| **JSON** (modern) | `X-Amz-Target: AmazonSimpleNotificationService.{Operation}` header | `AmazonSimpleNotificationService.Publish` |
| **Query** (legacy) | `Action={Operation}` parameter in query string or form body | `Action=Subscribe` |

Both protocols are fully supported by the classifier.

## Supported Operations

| Operation | Enum Value |
|-----------|-----------|
| Publish | `SnsOperation.Publish` |
| PublishBatch | `SnsOperation.PublishBatch` |
| Subscribe | `SnsOperation.Subscribe` |
| Unsubscribe | `SnsOperation.Unsubscribe` |
| CreateTopic | `SnsOperation.CreateTopic` |
| DeleteTopic | `SnsOperation.DeleteTopic` |
| ListTopics | `SnsOperation.ListTopics` |
| ListSubscriptions | `SnsOperation.ListSubscriptions` |
| ListSubscriptionsByTopic | `SnsOperation.ListSubscriptionsByTopic` |
| GetTopicAttributes | `SnsOperation.GetTopicAttributes` |
| SetTopicAttributes | `SnsOperation.SetTopicAttributes` |
| ConfirmSubscription | `SnsOperation.ConfirmSubscription` |

Unrecognised operations are classified as `SnsOperation.Other`.

## Topic Name Extraction

The classifier extracts topic names from ARN fields in the request body:

1. **`TopicArn` field**: `"TopicArn": "arn:aws:sns:us-east-1:123456789012:my-topic"` → `my-topic`
2. **`TargetArn` field**: `"TargetArn": "arn:aws:sns:us-east-1:123456789012:endpoint-topic"` → `endpoint-topic` (used for direct publish to platform endpoints)

The topic name is extracted from the last segment of the ARN (after the final `:`). FIFO topic names (e.g. `orders.fifo`) are preserved with the `.fifo` suffix. The full ARN is also available via `SnsOperationInfo.TopicArn`.

## Verbosity Levels

### `SnsTrackingVerbosity.Summarised`

Minimal output for clean diagrams:
- **Method label**: Operation name (e.g. `Publish`)
- **URI**: `sns:///my-topic`
- **Content**: Omitted (both request and response)
- **Headers**: Omitted
- **Other operations**: Skipped entirely

### `SnsTrackingVerbosity.Detailed`

Balanced output for debugging:
- **Method label**: Operation name (e.g. `Publish`)
- **URI**: `sns:///my-topic`
- **Content**: Included (request body and response body)
- **Headers**: Included (with default exclusions)

### `SnsTrackingVerbosity.Raw`

Full HTTP-level output:
- **Method**: `POST` (actual HTTP method)
- **URI**: Original AWS endpoint URL
- **Content**: Full request/response bodies
- **Headers**: All headers (with default exclusions)
- **Other operations**: Included

## Configuration Options

```csharp
new SnsTrackingMessageHandlerOptions
{
    // Display name for this SNS instance in diagrams
    ServiceName = "SNS",

    // Name of the calling service in diagrams
    CallerName = "OrdersApi",

    // Verbosity level (default: Detailed)
    Verbosity = SnsTrackingVerbosity.Detailed,

    // Required: provides test context for log correlation
    CurrentTestInfoFetcher = () => (testName, testId),

    // Headers excluded from logging (defaults below)
    ExcludedHeaders = new HashSet<string>
    {
        "Authorization", "x-amz-date", "x-amz-security-token",
        "x-amz-content-sha256", "User-Agent", "amz-sdk-invocation-id",
        "amz-sdk-request"
    }
}
```

### `SnsTrackingMessageHandlerOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"SNS"` | Display name in diagrams for the SNS service |
| `CallerName` | `string` | `"Caller"` | Calling service name in diagrams |
| `Verbosity` | `SnsTrackingVerbosity` | `Detailed` | Verbosity level (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Required: provides test context for log correlation |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing in the SNS package reads it (only the HTTP handler's option of the same name does). Its removal is a v6 question |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | Optional — enables dual-resolution of test identity from HTTP headers. Auto-resolved by DI extensions (v2.26.3+). See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] |
| `ExcludedHeaders` | `HashSet<string>` | See above | Headers excluded from logging |
| `SetupVerbosity` | `SnsTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `SnsTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |

> **v2.23.0+ Dual-Resolution:** `SnsTrackingMessageHandler` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter for resolving test identity from HTTP request headers when running inside the SUT's request pipeline. **v2.26.3+:** Set `HttpContextAccessor` on `SnsTrackingMessageHandlerOptions` instead — the tracker reads it automatically. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

## ITrackingComponent

`SnsTrackingMessageHandler` implements `ITrackingComponent` and auto-registers with `TrackingComponentRegistry` on construction. This provides:

- `ComponentName`: `"SnsTrackingMessageHandler ({ServiceName})"`
- `WasInvoked`: `true` after first request
- `InvocationCount`: Total requests processed

## URI Scheme

Classified requests use the `sns:///` URI scheme with the topic name in the path:

```
sns:///my-topic
sns:///orders.fifo
sns:///           (when topic name unavailable, e.g. ListTopics)
```

The path-based format (three slashes) preserves topic name casing, unlike host-based URIs which lowercase per RFC 3986.

## SNS → SQS Fan-out

The most common SNS pattern is fan-out to SQS queues. When using both extensions together:
- The **SNS extension** tracks the publish side (`Publish → my-topic`)
- The **SQS extension** tracks the receive side (`ReceiveMessage` from `my-queue`)

Together they show the complete message flow in your test diagrams.

## A call that fails

A send that throws, or a response body that breaks off as it is read, is answered with the exception's type behind a bang (`!HttpRequestException`) and its message chain in `error`, and the exception reaches the caller as it was thrown (5.34.3, #232). The diagram draws the return with the type as its label and, from 5.35.0, the reason in the note on it, `Failures.md` prints the reason under the calls table, and the call reads as answered, as [[HTTP Tracking Setup › A call that threw|HTTP-Tracking-Setup#a-call-that-threw]] describes. Before 5.34.3 the request stood alone, with no answer and no reason. History's older rules still read the call as the release before recorded it, so a suite that upgrades reads no change there ([[Cross-Run History]]).

## See Also

- [[Integration: Amazon SQS Extension|Integration-SQS-Extension]]
- [[Integration: Amazon S3 Extension|Integration-S3-Extension]]
- [[Integration: Amazon DynamoDB Extension|Integration-DynamoDB-Extension]]
- [[Integration: Azure Service Bus Extension|Integration-ServiceBus-Extension]]
