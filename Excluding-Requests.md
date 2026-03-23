# Excluding Requests

To exclude a specific HTTP request from appearing in the diagram, add the `test-tracking-ignore` header:

```csharp
var request = new HttpRequestMessage(HttpMethod.Get, "/health");
request.Headers.Add("test-tracking-ignore", "true");
await client.SendAsync(request);
```

Any request carrying this header will still be sent normally but will be filtered out of the diagram generation pipeline.
