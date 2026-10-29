By default, Kronikol generates diagram image URLs that point to a remote PlantUML server — the browser fetches and renders images at report viewing time. The **PlantUML IKVM** extension renders diagrams **locally** during test execution, eliminating the dependency on a remote server.

This uses [IKVM](https://github.com/ikvmnet/ikvm) to run the PlantUML Java library directly on .NET — no Java installation or external server required.

## Installation

```
dotnet add package Kronikol.PlantUml.Ikvm
```

## IKVM versions

The package asks for IKVM 8.9.0 or later (`IKVM`, `IKVM.Image`, `IKVM.Image.JDK`, `IKVM.Image.JRE` and `IKVM.MSBuild`,
one release line), the oldest 8.x on which IKVM's Java runtime starts on .NET 10; before 5.27.13 it asked for 8.15.0. It
carries the PlantUML assembly IKVM compiles from PlantUML's jar, compiled by 8.9.0, and its suite runs it on 8.9.0 and
on the newest 8.x. A project that takes IKVM only through this package resolves 8.9.0; reference IKVM yourself for a
newer one.

Releases before 5.27.13 do not render from a package: they carried the renderer without the PlantUML assembly it is
compiled against, so the first render failed with "Could not load file or assembly 'net.sourceforge.plantuml'". Use
5.27.13 or later.

## Usage

Set `PlantUmlRendering = PlantUmlRendering.Local` and `LocalDiagramRenderer = IkvmPlantUmlRenderer.Render` on `DiagramsFetcherOptions` or `ReportConfigurationOptions`:

### Inline Base64 Images (self-contained HTML)

Diagrams are embedded directly in the HTML report as base64 data URIs. The report is fully self-contained — no external files or server needed.

```csharp
new ReportConfigurationOptions
{
    PlantUmlRendering = PlantUmlRendering.Local,
    PlantUmlImageFormat = PlantUmlImageFormat.Base64Png,
    LocalDiagramRenderer = IkvmPlantUmlRenderer.Render
}
```

Or for SVG:

```csharp
new ReportConfigurationOptions
{
    PlantUmlRendering = PlantUmlRendering.Local,
    PlantUmlImageFormat = PlantUmlImageFormat.Base64Svg,
    LocalDiagramRenderer = IkvmPlantUmlRenderer.Render
}
```

### File-Based Images (separate image files)

Diagrams are saved as individual image files in a subfolder next to the reports. The HTML `<img>` tags use relative paths to reference them.

```csharp
var reportsDir = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Reports");
new ReportConfigurationOptions
{
    PlantUmlRendering = PlantUmlRendering.Local,
    PlantUmlImageFormat = PlantUmlImageFormat.Png,
    LocalDiagramRenderer = IkvmPlantUmlRenderer.Render,
    LocalDiagramImageDirectory = Path.Combine(reportsDir, "images")
}
```

Or for SVG:

```csharp
var reportsDir = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "Reports");
new ReportConfigurationOptions
{
    PlantUmlRendering = PlantUmlRendering.Local,
    PlantUmlImageFormat = PlantUmlImageFormat.Svg,
    LocalDiagramRenderer = IkvmPlantUmlRenderer.Render,
    LocalDiagramImageDirectory = Path.Combine(reportsDir, "images")
}
```

## Image Format Options

| Format | `PlantUmlImageFormat` | Output | Description |
|---|---|---|---|
| **Inline PNG** | `Base64Png` | Embedded `data:image/png;base64,...` | Self-contained HTML. Larger file size but no external dependencies. |
| **Inline SVG** | `Base64Svg` | Embedded `data:image/svg+xml;base64,...` | Self-contained HTML with scalable vector images. |
| **File PNG** | `Png` | `images/diagram_1.png` | Separate image files in a subfolder. Requires `LocalDiagramImageDirectory`. |
| **File SVG** | `Svg` | `images/diagram_1.svg` | Separate SVG files in a subfolder. Requires `LocalDiagramImageDirectory`. |

## Configuration Properties

| Property | Type | Required | Description |
|---|---|---|---|
| `PlantUmlRendering` | `PlantUmlRendering` | Yes | Must be set to `PlantUmlRendering.Local` for local rendering. |
| `LocalDiagramRenderer` | `Func<string, PlantUmlImageFormat, byte[]>?` | Yes (for local rendering) | Function that renders PlantUML text to image bytes. Use `IkvmPlantUmlRenderer.Render`. |
| `LocalDiagramImageDirectory` | `string?` | Only for file-based (`Png`/`Svg`) | Directory where image files are saved. Typically `Reports/images` next to the HTML reports. |
| `PlantUmlImageFormat` | `PlantUmlImageFormat` | No (defaults to `Png`) | Controls the image format. For local rendering, use `Base64Png`/`Base64Svg` for inline images or `Png`/`Svg` with `LocalDiagramImageDirectory` for file-based images. |

## How It Works

1. During report generation, `DefaultDiagramsFetcher` checks that `PlantUmlRendering` is `Local` and invokes the `LocalDiagramRenderer` delegate.
2. Instead of generating PlantUML server URLs, it passes the raw PlantUML text to the renderer.
3. The renderer uses IKVM to run the PlantUML Java library in-process, producing PNG or SVG bytes.
4. For base64 formats, the bytes are encoded inline as `data:` URIs in the HTML `<img src="...">`.
5. For file formats, the bytes are written to the `LocalDiagramImageDirectory` and the `<img src="...">` uses relative paths.

## Graphviz, and what happens without it

Sequence and activity diagrams are laid out by PlantUML itself. **Component diagrams are laid out by
Graphviz** — which is what Kronikol's architecture overview is.

PlantUML does not fail when `dot` is missing. It returns a perfectly valid image of a small card reading
*"Cannot find Graphviz"*, so before 3.1.0 a machine without Graphviz produced a report whose architecture
overview was that card, with nothing anywhere saying why. It was silent enough that this repository's own
CI spent nine runs measuring component-diagram width bounds against a 400-pixel error image and reporting
them green.

Since 3.1.0 the renderer asks once whether `dot` is usable and, when it is not, names PlantUML's own
pure-Java port of Graphviz (`!pragma layout smetana`) in the diagram source. So:

- **With Graphviz installed** (`apt-get install graphviz`, `brew install graphviz`, or
  [graphviz.org/download](https://graphviz.org/download/)) — nothing changes. The pragma is never added
  and the bytes are exactly what they always were.
- **Without it** — component diagrams render through smetana instead of not rendering at all. Layout
  differs slightly from `dot`; every other diagram is byte-identical apart from PlantUML's trailing
  `SRC=[…]` comment, which echoes the source.

`IkvmPlantUmlRenderer.LayoutEngine` reports which of the two this process will use, if you want to assert
on it or log it.

## Validation

- Using `PlantUmlRendering.Local` without setting `LocalDiagramRenderer` throws an `InvalidOperationException`.
- Using `Base64Png` or `Base64Svg` with `PlantUmlRendering.Server` throws an `InvalidOperationException` — these formats require `PlantUmlRendering.Local`.
- Using `Png` or `Svg` with `LocalDiagramRenderer` but without `LocalDiagramImageDirectory` throws an `InvalidOperationException`.

## Notes

- The first IKVM build takes longer because the PlantUML JAR is compiled to a .NET assembly. Subsequent builds are fast.
- Inline base64 images increase the HTML file size but make the report fully portable — you can share a single file.
- File-based images keep the HTML file smaller and are better for large test suites with many diagrams.
- The IKVM package adds approximately 30 MB to the build output (PlantUML + IKVM runtime).
