# Excluded Headers

HTTP headers can be excluded from appearing in diagram notes. There are two levels:

1. **Default exclusions** — `PlantUmlCreator.DefaultExcludedHeaders` always excludes `Cache-Control` and `Pragma`.
2. **Custom exclusions** — Set `ExcludedHeaders` on `ReportConfigurationOptions` or `DiagramsFetcherOptions` to exclude additional headers:

```csharp
new ReportConfigurationOptions
{
    ExcludedHeaders = ["Authorization", "X-Request-Id", "X-Correlation-Id"]
}
```

Both sets are combined when generating diagrams.
