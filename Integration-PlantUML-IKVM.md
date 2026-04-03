By default, TestTrackingDiagrams generates diagram image URLs that point to a remote PlantUML server — the browser fetches and renders images at report viewing time. The **PlantUML IKVM** extension renders diagrams **locally** during test execution, eliminating the dependency on a remote server.

This uses [IKVM](https://github.com/ikvmnet/ikvm) to run the PlantUML Java library directly on .NET — no Java installation or external server required.

## Installation

```
dotnet add package TestTrackingDiagrams.PlantUml.Ikvm
```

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

## Validation

- Using `PlantUmlRendering.Local` without setting `LocalDiagramRenderer` throws an `InvalidOperationException`.
- Using `Base64Png` or `Base64Svg` with `PlantUmlRendering.Server` throws an `InvalidOperationException` — these formats require `PlantUmlRendering.Local`.
- Using `Png` or `Svg` with `LocalDiagramRenderer` but without `LocalDiagramImageDirectory` throws an `InvalidOperationException`.

## Notes

- The first IKVM build takes longer because the PlantUML JAR is compiled to a .NET assembly. Subsequent builds are fast.
- Inline base64 images increase the HTML file size but make the report fully portable — you can share a single file.
- File-based images keep the HTML file smaller and are better for large test suites with many diagrams.
- The IKVM package adds approximately 30 MB to the build output (PlantUML + IKVM runtime).
