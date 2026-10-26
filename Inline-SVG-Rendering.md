## Inline SVG Rendering

Inline SVG Rendering embeds PlantUML sequence diagrams directly into the HTML report as `<svg>` elements instead of using `<img>` tags pointing to rendered image URLs. This is a prerequisite for [[Internal Flow Tracking]] (clickable arrows) and can also be used independently for better SVG integration.

---

## Enabling Inline SVG Rendering

Set `InlineSvgRendering = true` on your `ReportConfigurationOptions`:

```csharp
new ReportConfigurationOptions
{
    InlineSvgRendering = true,
    PlantUmlImageFormat = PlantUmlImageFormat.Svg,  // Required for Server/Local
    // ... other options
}
```

> **Note:** `InternalFlowTracking` defaults to `true`, which automatically forces `InlineSvgRendering` to `true` for Server/Local rendering — you don't need to set it explicitly.

---

## How It Works

The behaviour depends on your `PlantUmlRendering` mode:

### Server Rendering (`PlantUmlRendering.Server`)

1. During report generation, `DefaultDiagramsFetcher` fetches the SVG from the PlantUML server using `HttpClient` (instead of generating an `<img src="...">` URL).
2. The XML declaration is stripped from the SVG response.
3. The raw SVG markup is embedded directly in the HTML report inside a `<div class="plantuml-inline-svg" data-diagram-type="plantuml">` container.

### Local Rendering (`PlantUmlRendering.Local`)

1. During report generation, `DefaultDiagramsFetcher` renders SVG bytes in-process via IKVM using `LocalDiagramRenderer`.
2. The XML declaration is stripped and the SVG markup is embedded inline, same as the server path.

Under both, and under `PlantUmlRendering.NodeJs`, the run report's embedded component diagram is drawn the same way when the report is written (since 3.31.8; it was left blank; under `Server`, from 3.31.8 until 3.32.3 it was an `<img>` of the server's address, drawn only where the reader could reach the server). The diagrams only a page can draw, the Activity tab and the internal-flow popups, are drawn in the browser, which fetches the engine the first time one of them is opened (see [[Internal Flow Tracking|Internal-Flow-Tracking]]).

### Browser Rendering (`PlantUmlRendering.BrowserJs`)

Browser rendering already produces inline SVG. Since 3.0.45 the engine runs in Web Workers: a worker returns the rendered SVG as a string and the main-thread shim writes it into the diagram's `<div>` with `innerHTML`. `InlineSvgRendering` has no additional effect in this mode. See [[PlantUML Browser Rendering]] for how the workers, cache and fallback behave.

---

## When to Use

| Use case | Recommended |
|---|---|
| You want [[Internal Flow Tracking]] | Automatic — `InternalFlowTracking` defaults to `true` and forces it |
| You want SVGs responsive to CSS styling | Yes — inline SVGs inherit page styles |
| You want to manipulate diagram SVGs with JavaScript | Yes — inline SVGs are part of the DOM |
| You want pre-rendered `<img>` tags for simplicity | No — use default rendering |
| You want `loading="lazy"` on images | No — inline SVGs are part of the page content |

---

## Configuration

| Property | Type | Default | Description |
|---|---|---|---|
| `InlineSvgRendering` | `bool` | `false` | When `true`, embeds SVG diagrams inline in the HTML instead of using `<img>` tags. Requires `PlantUmlImageFormat.Svg` for Server/Local rendering. Automatically enabled when `InternalFlowTracking` is `true`. |

---

## HTML Output

With inline SVG rendering enabled, the report emits:

```html
<div class="plantuml-inline-svg" data-diagram-type="plantuml">
  <svg xmlns="http://www.w3.org/2000/svg" ...>
    <!-- Full SVG content -->
  </svg>
</div>
```

Instead of the default:

```html
<img src="https://plantuml.com/plantuml/svg/..." loading="lazy" />
```

The `data-diagram-type` attribute is used by `DiagramContextMenu` to locate diagram containers for right-click context menus and other interactive features.

A picture the server or the local engine drew says its width and height in pixels on its `<svg>`, with `preserveAspectRatio="none"`. The page draws it with its height following its width, so it keeps its shape wherever it is drawn narrower than its own width: at the fit level of a picture wider than its box, and zoomed out (see [[PlantUML Browser Rendering › Zoom (5.7.0)|PlantUML-Browser-Rendering#zoom-570]]). Until 5.7.3 it kept its height there and was squashed across.

---

## Context Menu

Right-clicking on any diagram container with a `data-diagram-type` attribute opens a custom context menu. The menu adapts its items based on the content type of the container.

### Supported Content Types

| `data-diagram-type` | Content | Menu items |
|---|---|---|
| `plantuml` | SVG diagram (inline or browser-rendered) | Full menu — PNG, PNG (no transparency), SVG, source, open in tab |
| `flamechart` | HTML flame chart bars | PNG only — Copy as PNG, Save as PNG |
| `calltree` | HTML call tree list | PNG only — Copy as PNG, Save as PNG |

### SVG Menu Items

For SVG-based diagrams (`plantuml`):

- **Copy as PNG** — Renders SVG at twice its size and copies to clipboard (transparent background). A picture too large for a browser's canvas at twice its size is drawn at the largest scale the canvas holds (5.7.0).
- **Copy as PNG (no transparency)** — Renders SVG at twice its size, as Copy as PNG does, with the diagram's background colour filled first. Background is detected from the first `<rect>` element's `fill` attribute.
- **Copy as SVG** — Copies the serialised SVG markup to clipboard. The SVG carries the diagram's source as the engine wrote it, a `<?plantuml-src ...?>` instruction. Through 5.4.0 a source the engine encoded with `--` made the SVG invalid XML (the page holds the instruction as a comment, where `--` may not stand), so that diagram's PNG items did nothing and its SVG file opened in no viewer; from 5.4.1 every copy and save writes it back as the instruction
- **Copy PlantUML source** — Copies the raw diagram source code
- **Copy Highlighted Text** — Shown when text is selected. Copies the selection as the diagram draws it: the words of one line keep their spaces and each drawn line is a line of its own. The engine draws each word, and each space, as a separate `<text>`, and before 4.26.6 the browser's own reading of the selection put a line break at every one. A selection inside a note, right-clicked on that note, is copied as the note's text, so a line Kronikol's width budget broke comes back as one line. Inside a long payload's scroll box (since 5.4.0) a drag selects the box's text, and the copy keeps the line breaks of what is selected; a selection from the note's headers into the box copies the headers and the lines of the box it takes in, never the rows drawn under the box.
- **Save as PNG** / **Save as PNG (no transparency)** — Downloads the PNG
- **Save as SVG** — Downloads the SVG file
- **Open as image in new tab** — Opens the SVG in a new browser tab
- **Open source in new tab** — Opens the raw source in a new tab
- **Open in PlantUML editor** (5.9.0) — Opens the diagram's whole source in a tab that draws it as one picture. See [The PlantUML Editor](#the-plantuml-editor-590).
- **Show default browser menu** — Displays a toast instruction to right-click outside the diagram

Since 5.7.0 the picture items act on the whole diagram when the page draws it in parts (a diagram taller than `BrowserFragmentMaxHeight`): the PNG and SVG hold every part, placed as the page places them, and the SVG carries one `<?plantuml-src ...?>` with the diagram's own source, never the lines the page adds to draw the parts. A PNG is drawn at the largest scale up to 2 that a browser's canvas holds, and a diagram too long even at its own size gives the part under the click, its items saying so ("Copy part 3 of 15 as PNG"). The items are left out until every part is drawn. See [[PlantUML Browser Rendering › A Diagram Drawn in Parts|PlantUML-Browser-Rendering#a-diagram-drawn-in-parts-522-one-diagram-since-570]].

From 5.4.0 a long payload the page draws with its scroll box (see [[Large Response and Diagram Handling › A Long Payload Scrolls in Its Box (5.4.0+)|Large-Response-and-Diagram-Handling#a-long-payload-scrolls-in-its-box-540]]) is capped at 40 drawn lines, and a picture shows it as the engine drew it: Copy as PNG, Copy as SVG and the Save and Open image items draw the note's first 40 lines and its `...`, never the box. Copy PlantUML source copies the source as it was before the cap.

### The PlantUML Editor (5.9.0)

**Open in PlantUML editor** opens a tab with the diagram's source on one side and the picture on the other. It is there
for a diagram too large to draw anywhere else. The page draws a long diagram in parts (`BrowserFragmentMaxHeight`,
12,000 px of estimated height each), and the source the menu hands out is the whole diagram, which can be twenty parts
and about 158,000 px long.
Other renderers stop well short of that: Java PlantUML crops a PNG at 4,096 px unless `PLANTUML_LIMIT_SIZE` is raised,
and the browser build's own playground draws at its default limit of 8,192 px.

- The tab draws with the same pinned engine as the report, checked against the same hashes, in a worker of its own. It
  draws at 20 times the report's size limit (1,966,080 px), so a whole diagram comes out as one picture.
- The tab keeps drawing once the report is closed: it builds its worker from the report's own worker script when it
  opens, and needs nothing from the report after that.
- An edit draws the picture again after a pause in typing. A source over 200,000 characters is drawn only when asked
  (**Render** or Ctrl+Enter), since a whole diagram of that size takes the engine a while.
- **Parts** draws the source the way the report does, one part under another, for a diagram that is too slow or too
  large to draw whole. It needs the report open.
- **Save PNG** draws at the largest scale a browser's canvas holds (about 32,767 px a side) and says when that is below
  full size. **Save SVG** has no such limit. **Save .puml** and **Copy source** take the source as it stands in the editor.
- When the engine cannot be had (offline with nothing cached, a file whose hash does not match, no Web Workers), the tab
  still opens with the source, which can be copied and saved, and says why it cannot draw it.
- The tab takes the report's theme, light or dark, and its colours, a custom theme's included.
- A tab written by the report is empty after a reload, so leaving an edited source asks first.

When a note toggle has changed the diagram, the item is a submenu with the full source and the current one, as **Open
source in new tab** is. **Open source in new tab** stays as it was: it needs no engine and no network.

### HTML Content Menu Items

For HTML-based content (`flamechart`, `calltree`):

- **Copy as PNG** — Renders the HTML element to a canvas via foreignObject and copies to clipboard
- **Save as PNG** — Downloads the rendered PNG
- **Show default browser menu** — Displays a toast instruction

### A report served over plain http from another machine (3.32.2)

A browser gives its clipboard API only to a secure context: `https://`, `localhost` and `file://`. A report a team serves over plain `http://` from another machine, a LAN address or an internal host name, has none. There every text copy goes through the page's own selection instead, so Copy PlantUML source, Copy as SVG, Copy box text, Copy Highlighted Text, the payload copy and the scenario name's copy button all copy. An image reaches the clipboard only through that API, so the menu leaves Copy as PNG and Copy as PNG (no transparency) out there; Save as PNG and the Open items still work. Before 3.32.2 every copy on such a page did nothing, and the console showed a TypeError. Firefox before 127 has no `ClipboardItem` on any page, so the menu leaves the PNG copies out there too.

### Z-Index

The context menu renders at `z-index: 20001` to appear above internal flow popup overlays (`z-index: 20000`).
