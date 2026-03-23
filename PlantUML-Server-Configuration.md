# PlantUML Server Configuration

By default, diagrams are rendered via the public PlantUML server at `https://plantuml.com/plantuml`. To use a private/self-hosted server, set `PlantUmlServerBaseUrl` in either `ReportConfigurationOptions` or `DiagramsFetcherOptions`:

```csharp
new ReportConfigurationOptions
{
    PlantUmlServerBaseUrl = "https://plantuml.mycompany.com/plantuml"
}
```

The library appends `/png/{encoded}` to this base URL to generate image source URLs.
