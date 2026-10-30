**[Home](Home)** · **[🔍 Search this wiki](https://github.com/lemonlion/Kronikol/search?type=wikis)**
<sub>Full-text search across every page. The “Pages” list above matches page and heading names, not page content.</sub>

---

**[[Demo]]**

---

**Getting Started**
* [[Quick Start (xUnit)]]
* [[Project Templates]]
* [[AI Integration Prompt]]
* [[Framework Integration Guides]]
* [[Migrating to v5]]
  * [[Migrating to v5: the report|Migrating-to-v5-Report]]
  * [[Migrating to v5: tags|Migrating-to-v5-Tags]]
* [[Migrating to v4]]

**Common Tasks**
* [[How-To Guides]]
* [[FAQ]]
  * [[Why is my first scenario slow?|Why-Is-My-First-Scenario-Slow]]
* [[Filtering and Redacting Diagram Content]]
  * [Tokens & Wide Diagrams](Filtering-and-Redacting-Diagram-Content#my-diagrams-are-too-wide)
  * [Sensitive Data Redaction](Filtering-and-Redacting-Diagram-Content#i-want-to-hide-sensitive-data)
  * [Setup Noise Reduction](Filtering-and-Redacting-Diagram-Content#i-want-less-noise-in-setup-steps)

**Integration Guides**
* [[Integration xUnit3]]
* [[Integration xUnit2]]
* [[Integration NUnit]]
* [[Integration MSTest]]
* [[Integration TUnit]]
* [[Integration BDDfy xUnit3]]
* [[Integration LightBDD xUnit2]]
* [[Integration LightBDD xUnit3]]
* [[Integration LightBDD TUnit]]
* [[Integration ReqNRoll xUnit2]]
* [[Integration ReqNRoll xUnit3]]
* [[Integration ReqNRoll TUnit]]
* [[Integration Playwright]]

**Uninstrumentable / polyglot backends**
* [[Integration ProxyTap Extension]]
* [[Integration TcpTap Extension]]
* [[Integration Otlp Extension]]
* [[Exporting to OpenTelemetry]]
* [[Ingesting External Captures]]
* [[Ingesting from Jest|Ingesting-From-Jest]]
* [[Integration Cucumber Messages]]
* [[Capture-Time Redaction]]

**Extensions**
* [[Integration AtlasDataApi Extension]]
* [[Integration BigQuery Extension]]
* [[Integration Bigtable Extension]]
* [[Integration BlobStorage Extension]]
* [[Integration ClickHouse Extension]]
* [[Integration CloudStorage Extension]]
* [[Integration CosmosDB Extension]]
* [[Integration Dapper Extension]]
* [[Integration DynamoDB Extension]]
* [[Integration EF Core Relational Extension]]
* [[Integration Elasticsearch Extension]]
* [[Integration EventBridge Extension]]
* [[Integration EventHubs Extension]]
* [[Integration Grpc Extension]]
* [[Integration Kafka Extension]]
* [[Integration MassTransit Extension]]
* [[Integration MongoDB Extension]]
* [[Integration MySqlConnector Extension]]
* [[Integration Npgsql Extension]]
* [[Integration Oracle Extension]]
* [[Integration PubSub Extension]]
* [[Integration Redis Extension]]
* [[Integration S3 Extension]]
* [[Integration ServiceBus Extension]]
* [[Integration SNS Extension]]
* [[Integration Spanner Extension]]
* [[Integration SqlClient Extension]]
* [[Integration Sqlite Extension]]
* [[Integration SQS Extension]]
* [[Integration StorageQueues Extension]]
* [[Integration OpenTelemetry Extension]]
* [[Integration DispatchProxy Extension]]
* [[Integration MediatR Extension]]
* [[Integration PlantUML IKVM]]

**Configuration**
* [[Tracking Dependencies]]
  * [Faking Dependencies (HTTP Tracking)](Tracking-Dependencies#faking-dependencies-getting-proper-http-tracking)
* [[Tracking Custom Dependencies]]
* [[HTTP Tracking Setup]]
* [[Report Configuration]]
* [[Diagram Customisation]]
  * [TrackingDiagramOverride API](Diagram-Customisation#trackingdiagramoverride-api)
  * [StartOverride / EndOverride](Diagram-Customisation#startoverride--endoverride)
  * [InsertPlantUml](Diagram-Customisation#insertplantuml)
  * [InsertTestDelimiter](Diagram-Customisation#inserttestdelimiter)
  * [Setup Separation](Diagram-Customisation#setup-separation)
* [[Phase-Aware Tracking]]
* [[Content Formatting]]
  * [DiagramFocus (Field Highlighting)](Content-Formatting#diagramfocus-field-highlighting)
* [[PlantUML Server Configuration]]

**Features**
* [[Generated Reports]]
* [[Report Themes]]
* [[Search and Filter Syntax|Search Syntax]]
* [[Component Diagrams]]
* [[PlantUML Browser Rendering]]
  * [How Rendering Runs](PlantUML-Browser-Rendering#how-rendering-runs-3045)
  * [Note JSON/YAML Toggle](PlantUML-Browser-Rendering#note-payload-json--yaml-toggle-3059)
  * [Note Width](PlantUML-Browser-Rendering#note-appearance-note-width)
* [[Inline SVG Rendering]]
* [[Internal Flow Tracking]]
* [[Tags and Attributes]]
  * [Tags](Tags-and-Attributes#tags)
  * [[Marking New and Changed Tests]]
* [[Excluding Requests]]
* [[Excluded Headers]]
* [[Multi-Host Test Architectures]]
* [[Event-Driven Architecture Testing]]
* [[Service Bus Tracking Patterns]]
* [[Background Thread Correlation]]
* [[Parallel-Safe Background Correlation]]
* [[Event & Message Tracking|Event-Annotations]]
  * [MessageTracker](Event-Annotations#messagetracker)
  * [TrackConsumeEvent](Event-Annotations#tracking-message-consumption-trackconsumeevent)
  * [DependencyCategory Reference](Event-Annotations#dependencycategory-reference)
  * [Cross-Host Duplicate Guard](Event-Annotations#cross-host-duplicate-consume-guard-iscurrentrequestfrommyhost)
  * [When to Use MessageTracker vs TestTrackingMessageHandler](Event-Annotations#when-to-use-messagetracker-vs-testtrackingmessagehandler)
* [[Assertion Tracking]]
* [[Step Tracking]]
  * [Sub-Steps in Reqnroll Steps](Step-Tracking#sub-steps-in-reqnroll-steps)
  * [Background Steps](Step-Tracking#background-steps)
  * [File Attachments](Step-Tracking#file-attachments)
* [[Tabular Attributes]]
* [[Large Response and Diagram Handling]]
* [[Querying Reports]]
  * [Aggregation (values)](Querying-Reports#aggregation)
  * [Using It from an AI Agent](Querying-Reports#using-it-from-an-ai-agent)
  * [Installing the skill (`init-agents`)](Querying-Reports#using-it-from-an-ai-agent)
  * [`kronikol ctrf` (CTRF export)](Querying-Reports#a-sibling-verb-kronikol-ctrf)
  * [`kronikol card` (service card)](Querying-Reports#another-sibling-verb-kronikol-card-5210)
* [[Service Card]]
* [[Cross-Run History]]
* [[Diagnostics and Debugging]]
* [[CI Summary Integration]]
* [[CI Artifact Upload]]
* [[Merging Parallel Reports]]

**Reference**
* [[Example Project]]
* [[API Reference]]
