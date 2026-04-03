## Mermaid Output

TestTrackingDiagrams can generate **Mermaid sequence diagrams** as an alternative to PlantUML. Mermaid diagrams are rendered natively by GitHub, Azure DevOps, GitLab, and many other platforms — no external server or Java installation required.

When Mermaid output is enabled, the generated HTML reports embed diagrams as `<pre class="mermaid">` blocks rendered client-side by [mermaid.js](https://mermaid.js.org/). The raw Mermaid syntax is also available alongside each diagram for copying into Markdown files, PR descriptions, or wiki pages where it will render natively.

---

## Enabling Mermaid Output

Set `DiagramFormat = DiagramFormat.Mermaid` on your `ReportConfigurationOptions` or `DiagramsFetcherOptions`:

### Via ReportConfigurationOptions

```csharp
new ReportConfigurationOptions
{
    DiagramFormat = DiagramFormat.Mermaid,
    // ... other options
}
```

### Via DiagramsFetcherOptions

```csharp
var fetcher = DefaultDiagramsFetcher.GetDiagramsFetcher(new DiagramsFetcherOptions
{
    DiagramFormat = DiagramFormat.Mermaid
});
```

The default value is `DiagramFormat.PlantUml`, so existing configurations continue to work without changes.

---

## What Changes

| Aspect | PlantUML (default) | Mermaid |
|---|---|---|
| **Diagram syntax** | `@startuml` / `@enduml`, `entity`, `actor`, `->`, `-->` | `sequenceDiagram`, `participant`, `actor`, `->>`, `-->>` |
| **Rendering** | Server-side via PlantUML server or IKVM | Client-side via mermaid.js CDN |
| **HTML embedding** | `<img src="...">` | `<pre class="mermaid">` |
| **External dependencies** | PlantUML server or IKVM package | None (mermaid.js loaded from CDN) |
| **Native Markdown rendering** | Requires image URL or IKVM | GitHub, Azure DevOps, GitLab render natively |
| **Setup separation** | `box` / `end box` partitions | `rect rgb(...)` / `end` blocks |
| **Event highlighting** | `<<eventNote>>` CSS class | `rect rgb(207, 236, 247)` blocks |
| **Note placement** | `note left` / `note right` multi-line blocks | `Note left of alias:` / `Note right of alias:` single-line with `<br/>` |
| **Line breaks in notes** | Literal newlines | `<br/>` tags |
| **Special character escaping** | PlantUML encoding | `#35;` for `#`, `#59;` for `;`, `#colon;` for `:` in notes |

---

## Mermaid Syntax Overview

A generated Mermaid diagram looks like this:

```mermaid
sequenceDiagram
autonumber
actor webApp as WebApp
participant orderService as OrderService
participant paymentGateway as PaymentGateway
webApp->>orderService: POST: /api/orders
Note left of webApp: [Content-Type=application/json]<br/><br/>{<br/>  "item": "Widget",<br/>  "quantity": 5<br/>}
orderService->>paymentGateway: POST: /charge
paymentGateway-->>orderService: OK
orderService-->>webApp: Created
Note right of orderService: {<br/>  "orderId": "abc-123"<br/>}
```

Key features:
- **`autonumber`** — Arrows are numbered sequentially
- **`actor`** — The first caller (test client) is rendered as a stick figure
- **`participant`** — All other services are rendered as boxes
- **Aliases** — Service names with special characters are sanitized into safe aliases (e.g. `localhost:5001` → `localhost_5001`)
- **Notes** — Request/response headers and bodies appear as notes beside the relevant participant
- **Rects** — Setup phases and event interactions are visually grouped in coloured rectangles

---

## Setup Separation

When `SeparateSetup = true`, HTTP calls made before `StartAction()` are wrapped in a `rect` block:

```mermaid
sequenceDiagram
autonumber
actor client as Client
participant setupService as SetupService
participant api as Api
rect rgb(226, 226, 240)
client->>setupService: POST: /seed
setupService-->>client: OK
end
client->>api: GET: /api/data
api-->>client: OK
```

Set `HighlightSetup = false` to use a lighter background (`rgb(245, 245, 245)` instead of `rgb(226, 226, 240)`).

---

## Event Styling

Events and messages tracked via `MessageTracker` are wrapped in a blue `rect`:

```mermaid
sequenceDiagram
autonumber
actor api as Api
participant eventBroker as EventBroker
rect rgb(207, 236, 247)
api->>eventBroker: POST: /events/order-created
eventBroker-->>api: Accepted
end
```

---

## Diagram Splitting

Like PlantUML output, Mermaid diagrams are automatically split when they become too large:

- **Plain text length** — When the diagram text exceeds 10,000 characters, it is split into multiple diagrams
- **Large response bodies** — Response note content exceeding 5,000 characters is chunked across continuation diagrams with `...Continued On Next Diagram...` / `...Continued From Previous Diagram...` markers

Each split diagram starts with a fresh `sequenceDiagram` header and includes all participant declarations.

---

## Special Character Escaping

Mermaid uses `#` and `;` in its entity code syntax. To prevent conflicts, these characters are escaped in arrow labels and note content:

| Character | Escaped As |
|---|---|
| `#` | `#35;` |
| `;` | `#59;` |
| `:` (in notes only) | `#colon;` |

---

## Processors and Customisation

All formatting processors (`RequestPreFormattingProcessor`, `RequestPostFormattingProcessor`, `ResponsePreFormattingProcessor`, `ResponsePostFormattingProcessor`, `RequestMidFormattingProcessor`, `ResponseMidFormattingProcessor`) work identically with Mermaid output. The same `ExcludedHeaders`, `FocusEmphasis`, `FocusDeEmphasis`, `SeparateSetup`, and `HighlightSetup` options apply.

Options that only apply when `DiagramFormat` is `PlantUml` and have no effect with Mermaid:
- `PlantUmlRendering` — silently ignored when `DiagramFormat` is `Mermaid`
- `PlantUmlServerBaseUrl`
- `PlantUmlTheme`
- `PlantUmlImageFormat`
- `LocalDiagramRenderer`
- `LocalDiagramImageDirectory`
- `LazyLoadDiagramImages`

---

## Using Mermaid Diagrams in GitHub PRs

Copy the raw Mermaid code from the report (shown under "Raw Mermaid" in the HTML report) and paste it into a Markdown code block in your PR description or comment:

````markdown
```mermaid
sequenceDiagram
autonumber
actor client as Client
participant api as Api
client->>api: GET: /api/orders
api-->>client: OK
```
````

GitHub, Azure DevOps, and GitLab will render this as an interactive sequence diagram directly in the PR.
