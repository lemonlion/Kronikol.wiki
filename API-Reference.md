## Core Library (`TestTrackingDiagrams`)

| Class / Record | Description |
|---|---|
| `ReportConfigurationOptions` | Configuration for report file names, titles, PlantUML server, excluded headers, setup separation, focus styling, PlantUML theme, image format, and custom stylesheets. |
| `DiagramsFetcherOptions` | Configuration for diagram content formatting processors, header exclusions, setup separation, focus styling, PlantUML theme, and image format. |
| `DefaultDiagramsFetcher` | Static class; `GetDiagramsFetcher(options?)` returns a `Func<DiagramAsCode[]>` that fetches all generated diagrams. |
| `DefaultDiagramsFetcher.DiagramAsCode` | Record containing `TestRuntimeId`, `ImgSrc` (rendered PNG URL), and `CodeBehind` (raw PlantUML). |
| `DefaultTrackingDiagramOverride` | Static class for manual diagram control: `StartOverride`, `EndOverride`, `InsertPlantUml`, `InsertTestDelimiter`, `StartAction`. |
| `DiagramFocus` | Static class for declarative field highlighting. `Request<T>(...)` and `Response<T>(...)` set focus fields for the next HTTP call. Prefer the fluent `WithDiagramFocus()` API when the focus and HTTP call are in the same method. See [[Content Formatting#DiagramFocus (Field Highlighting)]]. |
| `HttpClientDiagramFocusExtensions` | Extension method `WithDiagramFocus()` on `HttpClient`. Returns a `FocusedHttpClient` for fluent focus configuration. |
| `FocusedHttpClient` | Fluent builder returned by `WithDiagramFocus()`. Chain `.OnRequest<T>(...)` / `.OnResponse<T>(...)` then a terminal HTTP method (`PostAsJsonAsync`, `GetAsync`, etc.) or `.ApplyFocus()` to get back the underlying `HttpClient` for use with custom extension methods. |
| `FocusEmphasis` | `[Flags]` enum: `None`, `Bold`, `Colored`. Controls styling of focused fields in diagram notes. |
| `FocusDeEmphasis` | `[Flags]` enum: `None`, `LightGray`, `SmallerText`, `Hidden`. Controls styling of non-focused fields in diagram notes. |
| `PlantUmlImageFormat` | Enum: `Png`, `Svg`, `Base64Png`, `Base64Svg`. Controls the image format used for rendered diagram URLs. `Base64Png`/`Base64Svg` embed images inline as data URIs (requires `LocalDiagramRenderer`). |
| `DiagramFormat` | Enum: `PlantUml`, `Mermaid`. Controls the output format for sequence diagrams. `PlantUml` renders diagrams using PlantUML syntax. `Mermaid` renders diagrams using Mermaid syntax client-side via mermaid.js. |
| `PlantUmlRendering` | Enum: `Server`, `BrowserJs`, `Local`, `NodeJs`. Controls how PlantUML diagrams are rendered. `Server` uses a remote PlantUML server. `BrowserJs` renders client-side via the official TeaVM JS engine with lazy `IntersectionObserver` rendering. `Local` renders in-process via IKVM (requires `LocalDiagramRenderer`). `NodeJs` renders locally via Node.js — downloads the PlantUML JS engine, shells out to `node`, and produces SVG (requires `node` on PATH). Ignored when `DiagramFormat` is `Mermaid`. |
| `JsonFocusFormatter` | Applies per-line PlantUML markup to pretty-printed JSON based on focus fields and emphasis/de-emphasis settings. Used internally by `PlantUmlCreator`. |
| `TestTrackingMessageHandlerOptions` | Base configuration for the HTTP tracking handler (service names, port mappings, headers to forward). |
| `TestTrackingMessageHandler` | `DelegatingHandler` that intercepts and logs HTTP requests/responses with tracking headers. |
| `TestTrackingHttpClientFactory` | `IHttpClientFactory` implementation that creates `HttpClient` instances with the tracking handler. |
| `RequestResponseLogger` | Static log collector; `Log(entry)` to add, `RequestAndResponseLogs` to retrieve all entries. |
| `RequestResponseLog` | Record capturing a single HTTP request or response with all metadata. Includes `Timestamp`, `ActivitySpanId`, `ActivityTraceId` for OTel correlation. See [[Tracking Custom Dependencies#RequestResponseLog Constructor Reference]] for full constructor parameter documentation. |
| `MessageTracker` | Logs non-HTTP interactions (events, messages, commands) so they appear in diagrams. See [Event & Message Tracking](Event-Annotations#messagetracker). |
| `ServiceCollectionHelper.TrackMessagesForDiagrams()` | Extension method that registers `MessageTracker` in DI for non-HTTP interaction tracking. |
| `PlantUmlCreator` | Converts `RequestResponseLog` entries into PlantUML sequence diagram code. |
| `PlantUmlTextEncoder` | Encodes PlantUML text to URL-safe format for server rendering. |
| `InternalFlowSegment` | Record: `RequestResponseId`, `BoundaryType`, `TestId`, `StartTime`, `EndTime`, `Spans`. Represents a segment of internal flow between two consecutive HTTP boundaries. |
| `InternalFlowSegmentBuilder` | Static class; `BuildSegments(logs, spans)` correlates OTel spans with HTTP boundary timestamps to produce a dictionary of segments keyed by `iflow-{id}`. |
| `InternalFlowRenderer` | Static class; `RenderActivityDiagram(segment)` produces PlantUML activity diagram with swimlanes. `RenderCallTree(segment)` produces HTML nested list. |
| `InternalFlowHtmlGenerator` | Static class; `GenerateSegmentDataScript(segments, style)` produces a `<script>` block populating `window.__iflowSegments`. |
| `InternalFlowSpanCollector` | Static class; `CollectSpans(granularity, sources)` loads spans from `InternalFlowSpanStore` and filters by granularity. |
| `InternalFlowSpanStore` | Static class; thread-safe `ConcurrentQueue<Activity>` store in core package. `Add(Activity)`, `GetSpans()`, `Clear()`. Deduplicates by reference identity. Both `InternalFlowActivityListener` and `TestTrackingSpanExporter` write here. |
| `InternalFlowActivityListener` | Sealed class implementing `IDisposable`; wraps `System.Diagnostics.ActivityListener` with `AllData` sampling. Auto-started by `TestTrackingMessageHandler` constructor (process-wide singleton). Captures well-known auto-instrumentation sources plus custom sources. |
| `InternalFlowServiceCollectionExtensions` | Extension methods; `AddActivityListenerForInternalFlowTracking(this IServiceCollection, params string[])` registers an `InternalFlowActivityListener` for DI. Optional — auto-start covers the default case. |
| `InternalFlowDiagramStyle` | Enum: `ActivityDiagram`, `CallTree`, `SequenceDiagram`. Controls the visual style of internal flow popup content. |
| `InternalFlowDisplay` | Enum: `Popup`, `Inline`. Controls how internal flow content is shown. |
| `InternalFlowTrigger` | Enum: `Click`, `Hover`. Controls the user interaction that opens the popup. |
| `InternalFlowSpanGranularity` | Enum: `AutoInstrumentation`, `Manual`, `Full`. Controls which spans are included. |
| `InternalFlowNoDataBehavior` | Enum: `ShowMessage`, `HideLink`, `VisualDistinction`. Controls behaviour when no spans exist for a segment. |
| `InternalFlowContentStrategy` | Enum: `Embedded`, `SeparateFragments`. Controls how segment data is stored in the report. |
| `InternalFlowFlameChartPosition` | Enum: `Underneath`, `BehindWithToggle`. Controls flame chart positioning. |
| `ReportGenerator` | Generates HTML and YAML report files from features, scenarios, and diagrams. |
| `ComponentDiagramGenerator` | Static class; aggregates `RequestResponseLog` entries across all tests to extract unique relationships and generate C4-style PlantUML component diagrams. `ExtractRelationships()` and `GeneratePlantUml()` methods. |
| `ComponentDiagramReportGenerator` | Static class; `GenerateComponentDiagramReport()` produces `.puml` and `.html` files from tracked logs. Returns `ComponentDiagramResult` with file paths and raw PlantUML. |
| `ComponentRelationship` | Record: `Caller`, `Service`, `Protocol`, `Methods` (HashSet), `CallCount`, `TestCount`. Represents a unique directional relationship between two participants. |
| `ComponentDiagramOptions` | Record: `FileName`, `EmbedInFeaturesReport`, `Title`, `PlantUmlTheme`, `ParticipantFilter`, `RelationshipLabelFormatter`. Configuration for component diagram generation. |
| `CiEnvironment` | Enum: `None`, `GitHubActions`, `AzureDevOps`. Identifies the CI platform. |
| `CiEnvironmentDetector` | Static class; `Detect()` returns the current `CiEnvironment` based on environment variables (`GITHUB_ACTIONS`, `TF_BUILD`). |
| `CiSummaryGenerator` | Static class; `GenerateMarkdown(features, diagrams, startTime, endTime, maxDiagrams)` produces a failure-focused Markdown summary with embedded PlantUML image URLs. See [[CI Summary Integration]]. |
| `CiSummaryWriter` | Static class; `Write(markdown, environment)` writes the summary to the CI platform (`$GITHUB_STEP_SUMMARY` for GitHub Actions, `##vso[task.uploadsummary]` for Azure DevOps). See [[CI Summary Integration]]. |
| `CiSummaryInteractiveHtmlGenerator` | Static class; `GenerateHtml(features, diagrams, startTime, endTime, maxDiagrams)` produces a self-contained HTML file with client-side PlantUML JS rendering. Diagrams are lazily rendered via `IntersectionObserver` as they scroll into view. See [[CI Summary Integration]]. |
| `CiArtifactPublisher` | Static class; `Publish(reportFilePaths, environment, artifactName, retentionDays)` publishes report files as CI artifacts (`##vso[artifact.upload]` for Azure DevOps, `$GITHUB_OUTPUT` for GitHub Actions). See [[CI Artifact Upload]]. |
| `Feature` | Record: `DisplayName`, `Endpoint?`, `Scenarios[]`. |
| `Scenario` | Record: `Id`, `DisplayName`, `IsHappyPath`, `Result`, `ErrorMessage?`, `ErrorStackTrace?`. |
| `ExecutionResult` | Enum: `Passed`, `Failed`, `Skipped`, `Bypassed`, `SkippedAfterFailure`. `Bypassed` is LightBDD-specific (step body ran, developer opted out). `SkippedAfterFailure` indicates cascading non-execution after a prior step failure. |
| `RequestResponseMetaType` | Enum: `Default`, `Event`. Logs with `Event` meta type receive special styling in diagrams (light-blue background, rounded corners). |
| `TestTrackingHttpHeaders` | Constants for tracking HTTP headers (`test-tracking-ignore`, `test-tracking-current-test-name`, etc.). |

## Integration Libraries

Each integration package provides the same set of framework-specific types:

| Type | Purpose |
|---|---|
| `[Framework]TestTrackingMessageHandlerOptions` | Extends `TestTrackingMessageHandlerOptions` with auto-populated `CurrentTestInfoFetcher`. |
| `ServiceCollectionExtensions.TrackDependenciesForDiagrams()` | Registers tracking services in DI. |
| `WebApplicationFactoryExtensions.CreateTestTrackingClient()` | Creates an `HttpClient` with the tracking handler attached. |
| `TrackingDiagramOverride` | Framework-specific wrapper that auto-resolves the test ID from the current test context. |
| `[Framework]ReportGenerator` | Generates reports using framework-specific test metadata (xUnit `ITestContext`, NUnit `TestContext`, TUnit `TestContext`, BDDfy scenarios, ReqNRoll scenarios). |

**BDDfy-specific:**

| Type | Purpose |
|---|---|
| `BDDfyDiagramsConfigurator` | `Configure()` registers BDDfy processors and the step-tracking executor for diagram capture and implicit setup detection. |
| `BDDfyStepTrackingExecutor` | Custom `IStepExecutor` that tracks the current BDD step type (GIVEN/WHEN/THEN) via `AsyncLocal` for implicit setup separation. |
| `BDDfyScenarioCollector` | Thread-safe collector for BDDfy scenario metadata. |
| `BDDfyScenarioInfo` / `BDDfyStepInfo` | Records for BDD scenario and step metadata. |

**ReqNRoll-specific:**

| Type | Purpose |
|---|---|
| `ReqNRollTrackingHooks` | Auto-registered `[Binding]` class with `[BeforeScenario]`/`[AfterStep]`/`[AfterScenario]` hooks. |
| `ReqNRollScenarioCollector` | Thread-safe collector for ReqNRoll scenario metadata. |
| `ReqNRollScenarioInfo` / `ReqNRollStepInfo` | Records for Gherkin scenario and step metadata. |
| `ReqNRollConstants` | Constants for context keys and tag conventions. |
| `ReqNRollReportEnhancer` | Post-processes ReqNRoll's native HTML report to inject sequence diagram attachments linked to each scenario's last step. Registered automatically by `ReqNRollReportGenerator`. |

## CosmosDB Extension (`TestTrackingDiagrams.Extensions.CosmosDB`)

| Class / Record / Enum | Description |
|---|---|
| `CosmosTrackingMessageHandler` | `DelegatingHandler` that intercepts Cosmos SDK HTTP traffic, classifies each request into a Cosmos operation, and logs it to `RequestResponseLogger`. |
| `CosmosTrackingMessageHandlerOptions` | Configuration for the Cosmos tracking handler: service names, verbosity level, test info fetcher, excluded headers. |
| `CosmosTrackingVerbosity` | Enum: `Raw`, `Detailed`, `Summarised`. Controls how much detail appears in diagram labels and notes. |
| `CosmosOperation` | Enum: `Create`, `Read`, `Replace`, `Patch`, `Delete`, `Upsert`, `Query`, `List`, `ExecStoredProc`, `Batch`, `Other`. |
| `CosmosOperationInfo` | Record: `Operation`, `DatabaseName`, `CollectionName`, `DocumentId`, `QueryText`. Returned by the classifier. |
| `CosmosOperationClassifier` | Static class that classifies an `HttpRequestMessage` into a `CosmosOperationInfo` using HTTP method, URL path, and headers. Also provides `GetDiagramLabel()` for verbosity-aware label generation. |
| `CosmosClientOptionsExtensions` | Extension methods `WithTestTracking()` and `WithTestTrackingAndCustomSslValidation()` on `CosmosClientOptions`. |

See [[Integration CosmosDB Extension]] for setup and configuration.

## EF Core Relational Extension (`TestTrackingDiagrams.Extensions.EfCore.Relational`)

| Class / Record / Enum | Description |
|---|---|
| `SqlTrackingInterceptor` | `DbCommandInterceptor` that intercepts EF Core SQL commands, classifies each into a SQL operation, and logs it to `RequestResponseLogger`. |
| `SqlTrackingInterceptorOptions` | Configuration for the SQL tracking interceptor: service names, verbosity level, test info fetcher, step type fetcher. |
| `SqlTrackingVerbosity` | Enum: `Raw`, `Detailed`, `Summarised`. Controls how much detail appears in diagram labels and notes. |
| `SqlOperation` | Enum: `Select`, `Insert`, `Update`, `Delete`, `Merge`, `Upsert`, `StoredProc`, `Other`. |
| `SqlOperationInfo` | Record: `Operation`, `TableName`, `CommandText`. Returned by the classifier. |
| `SqlOperationClassifier` | Static class that classifies SQL command text into a `SqlOperationInfo`. Handles all SQL dialects including SQL Server, PostgreSQL, MySQL, SQLite, Oracle, and Spanner. Also provides `GetDiagramLabel()` for verbosity-aware label generation and `GetRawKeyword()` for raw SQL keyword extraction. |
| `DbContextOptionsBuilderExtensions` | Extension method `WithSqlTestTracking()` on `DbContextOptionsBuilder`. |

See [[Integration EF Core Relational Extension]] for setup and configuration.

## Redis Extension (`TestTrackingDiagrams.Extensions.Redis`)

| Class / Record / Enum | Description |
|---|---|
| `RedisTrackingDatabase` | `DispatchProxy`-based `IDatabase` decorator that intercepts StackExchange.Redis operations, classifies each into a Redis operation with cache hit/miss detection, and logs it to `RequestResponseLogger`. |
| `RedisTracker` | Core logging engine used by `RedisTrackingDatabase`. Logs Redis request/response pairs with classified labels and URIs. Can be used directly for custom integration scenarios. |
| `RedisTrackingDatabaseOptions` | Configuration for the Redis tracking proxy: service names, verbosity level, test info fetcher, step type fetcher. |
| `RedisTrackingVerbosity` | Enum: `Raw`, `Detailed`, `Summarised`. Controls how much detail appears in diagram labels and notes. |
| `RedisOperation` | Enum: `Get`, `Set`, `Delete`, `KeyExists`, `Expire`, `HashGet`, `HashSet`, `HashDelete`, `HashGetAll`, `ListPush`, `ListRange`, `SetAdd`, `SetMembers`, `Increment`, `Decrement`, `Publish`, `Other`. |
| `RedisCacheResult` | Enum: `Hit`, `Miss`, `None`. Classifies whether a read operation returned data (hit) or not (miss). Write operations use `None`. |
| `RedisOperationInfo` | Record: `Operation`, `CacheResult`, `Key`, `DatabaseNumber`. Returned by the classifier. |
| `RedisOperationClassifier` | Static class that classifies a Redis command name into a `RedisOperationInfo` with hit/miss detection. Also provides `GetDiagramLabel()` for verbosity-aware label generation (e.g. `Get (Hit)`, `Set`, `HashGet (Miss)`). |
| `DatabaseExtensions` | Extension methods `WithRedisTestTracking()` on `IDatabase` and `GetTrackedDatabase()` on `IConnectionMultiplexer`. |

See [[Integration Redis Extension]] for setup and configuration.

## PlantUML IKVM Extension (`TestTrackingDiagrams.PlantUml.Ikvm`)

| Class | Description |
|---|---|
| `IkvmPlantUmlRenderer` | Static class; `Render(string plantUml, PlantUmlImageFormat format)` renders PlantUML text to PNG or SVG bytes locally via IKVM. No remote server or Java installation required. Use as the `LocalDiagramRenderer` delegate on `DiagramsFetcherOptions` or `ReportConfigurationOptions`. |

See [[Integration PlantUML IKVM]] for setup and configuration.

## OpenTelemetry Extension (`TestTrackingDiagrams.Extensions.OpenTelemetry`)

| Class | Description |
|---|---|
| `OpenTelemetryTrackingExtensions` | Static class; `AddTestTrackingExporter(this TracerProviderBuilder)` registers a `SimpleActivityExportProcessor` with `TestTrackingSpanExporter` to capture spans into `InternalFlowSpanStore`. |
| `TestTrackingSpanStore` | Backward-compatible static facade that delegates `Add()`, `GetSpans()`, and `Clear()` to `InternalFlowSpanStore` in the core package. |
| `TestTrackingSpanExporter` | Internal `BaseExporter<Activity>` implementation that forwards completed spans to `InternalFlowSpanStore`. |

See [[Integration OpenTelemetry Extension]] for setup and configuration.

**LightBDD-specific:**

| Type | Purpose |
|---|---|
| `ReportWritersConfigurationExtensions` | `CreateStandardReportsWithDiagrams()` extension for LightBDD's report writer pipeline. |
| `LightBddDiagramsFetcher` | Wraps diagrams for LightBDD's `DiagramAsCode` type. |
