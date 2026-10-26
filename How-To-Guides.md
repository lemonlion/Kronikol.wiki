# How-To Guides

Task-oriented guides for common Kronikol scenarios. Each entry links to the relevant page with step-by-step instructions.

---

## Diagrams & Content

**How do I stop JWT tokens making my diagrams too wide?**
→ [Filtering and Redacting Diagram Content — My Diagrams Are Too Wide](Filtering-and-Redacting-Diagram-Content#my-diagrams-are-too-wide)

**How do I redact sensitive data from diagrams?**
→ [Filtering and Redacting Diagram Content — I Want to Hide Sensitive Data](Filtering-and-Redacting-Diagram-Content#i-want-to-hide-sensitive-data)

**How do I shorten tokens but keep them correlatable across requests?**
→ [Filtering and Redacting Diagram Content — Hash-Based Token Shortening](Filtering-and-Redacting-Diagram-Content#beyond-basic-redaction--hash-based-token-shortening)

**How do I hide specific HTTP headers from diagrams?**
→ [[Excluded Headers]]

**How do I highlight only the relevant JSON fields?**
→ [Content Formatting — DiagramFocus (Field Highlighting)](Content-Formatting#diagramfocus-field-highlighting)

**How do I split large diagrams across multiple pages?**
→ [[Large Response and Diagram Handling]]

**Why does a diagram fail with a Syntax Error?**
→ [[Large Response and Diagram Handling › Statement-Length Limits (3.0.48+)|Large-Response-and-Diagram-Handling#statement-length-limits-3048]]

**How do I reduce noise in setup/arrange steps?**
→ [Filtering and Redacting Diagram Content — Less Noise in Setup Steps](Filtering-and-Redacting-Diagram-Content#i-want-less-noise-in-setup-steps) and [[Phase-Aware Tracking]]

---

## Tracking & Extensions

**How do I track a database/service that has no extension?**
→ [[Tracking Custom Dependencies]]

**How do I make background threads/services appear in diagrams?**
→ [[Background Thread Correlation]]

**How do I track Change Feed / background processing in parallel tests?**
→ [[Parallel-Safe Background Correlation]]

**How do I track a decoupled consumer (channel/queue handoff)?**
→ [[Parallel-Safe Background Correlation › Setup Guide: Decoupled Kafka/ServiceBus Consumer|Parallel-Safe-Background-Correlation#setup-guide-decoupled-kafkaservicebus-consumer]]

**How do I track Service Bus messages (publish + consume)?**
→ [[Service Bus Tracking Patterns]]

**How do I set up tracking for multiple WebApplicationFactory hosts?**
→ [[Multi-Host Test Architectures]]

---

## Reports & CI

**How do I debug empty or missing diagram entries?**
→ [[Diagnostics and Debugging]]

**How do I filter reports by dependency or tag?**
→ [[Search and Filter Syntax|Search Syntax]]; where each framework's tags come from is in [[Tags and Attributes › Tags|Tags-and-Attributes#tags]]; captured data (bodies, URIs, headers) is searched with `kronikol query grep` instead, see [[Querying Reports]]

**How do I debug a failing test from its report data?**
→ [[Querying Reports]] (`kronikol query failures`, `steps` and `values` answer it from the command line, without opening the report file)

**How do I generate reports in CI and upload as artifacts?**
→ [[CI Summary Integration]] and [[CI Artifact Upload]]

**How do I customize diagram appearance (colours, shapes, separators)?**
→ [[Diagram Customisation]]

---

## Frameworks

**How do I add my test framework?**
→ [[Framework Integration Guides]]

**How do I use this with BDDfy / LightBDD / ReqNRoll?**
→ [[Integration BDDfy xUnit3]], [[Integration LightBDD xUnit3]], [[Integration ReqNRoll xUnit3]]

---

## See Also

- [[FAQ]] — Short answers to common questions
- [[Quick Start (xUnit)]] — Get started in 5 minutes
- [[Filtering and Redacting Diagram Content]] — All content filtering recipes in one place
