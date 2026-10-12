# Filtering and Redacting Diagram Content

This page provides copy-paste recipes for the most common diagram content problems, organised by **what you're trying to fix**. For the full formatting pipeline reference (pre/mid/post processors, DiagramsFetcherOptions), see [[Content Formatting]].

---

## My Diagrams Are Too Wide

Large HTTP bodies — JWT tokens, base64 blobs, verbose JSON — make diagram notes stretch horizontally, pushing the sequence diagram well beyond the viewport.

### Quick Fix: Hard Truncation (1 line)

Set a maximum character limit on all captured content. Anything longer is trimmed with a marker:

```csharp
// In test setup (e.g. fixture constructor or GlobalSetup)
RequestResponseLogger.MaxContentLength = 2000;
```

Content exceeding 2,000 characters is trimmed to: `…truncated (N chars total)`. This applies globally to all extensions (HTTP, Cosmos, Redis, Kafka, etc.) since truncation happens in the core `Log()` method. A cut body is no longer JSON, so it gets no YAML view and `kronikol query values` reads nothing from it; that includes a Kafka message's value, the body of its note from 4.17.0.

### Split Long Words

Tokens and base64 strings are single unbroken words that prevent line wrapping. Kronikol already breaks any whitespace-free run longer than 120 characters across lines itself. For a tighter limit, a `SplitLongWords()` helper of your own does it as a post-processor; [[Content Formatting › Full Example|Content-Formatting#full-example-building-a-composable-redaction-pipeline]] has one:

```csharp
new ReportConfigurationOptions
{
    RequestResponsePostProcessor = content => content.SplitLongWords()
};
```

### Hide Non-Focused Fields (DiagramFocus Hidden Mode)

When you only care about specific JSON fields, hide everything else:

```csharp
new ReportConfigurationOptions
{
    FocusDeEmphasis = FocusDeEmphasis.Hidden
};
```

Then in your test, declare which fields to show:

```csharp
var response = await client.WithDiagramFocus()
    .OnResponse<OrderResponse>(x => x.Total, x => x.Status)
    .GetAsync("/api/orders/123");
```

Non-focused fields are completely removed from the diagram note, replaced with `...`. See [[Content Formatting › DiagramFocus (Field Highlighting)|Content-Formatting#diagramfocus-field-highlighting]] for full details.

### Exclude Noisy Headers

Authorization and correlation headers add width without value. Remove them from diagrams entirely:

```csharp
new ReportConfigurationOptions
{
    ExcludedHeaders = ["Authorization", "X-Request-Id", "X-Correlation-Id", "Cookie"]
};
```

See [[Excluded Headers]] for more details.

### Diagram Splitting (Too Many Interactions)

If the problem is **too many arrows** (not content width), the library automatically splits diagrams when they exceed height/URL thresholds. See [[Large Response and Diagram Handling]] for configuration.

---

## I Want to Hide Sensitive Data

Tokens, secrets, PII, and API keys should not appear in diagrams — especially if reports are shared or stored in CI artifacts.

### Bearer Token Redaction (3 lines)

The simplest and most common recipe for a token in a body. Use a **mid-processor**: it sees the body as captured, before Kronikol escapes it for PlantUML, so the regex matches the whole token. A token in the `Authorization` header never reaches a mid-processor; see [[Filtering and Redacting Diagram Content › A Token in a Header|Filtering-and-Redacting-Diagram-Content#a-token-in-a-header]].

```csharp
new ReportConfigurationOptions
{
    RequestResponseMidProcessor = content =>
        Regex.Replace(content, @"Bearer [A-Za-z0-9\-._~+/]+=*", "Bearer ***")
};
```

### JSON Token Fields (access_token, refresh_token, id_token)

Token endpoints return tokens in JSON bodies. Target them by property name:

```csharp
private static readonly Regex AccessTokenRegex = new("(?<=\"access_token\": \")[^\"]+(?=\")");
private static readonly Regex RefreshTokenRegex = new("(?<=\"refresh_token\": \")[^\"]+(?=\")");
private static readonly Regex IdTokenRegex = new("(?<=\"id_token\": \")[^\"]+(?=\")");

new ReportConfigurationOptions
{
    RequestResponseMidProcessor = content => content
        .RegexReplace(AccessTokenRegex, "***")
        .RegexReplace(RefreshTokenRegex, "***")
        .RegexReplace(IdTokenRegex, "***")
};
```

### Cookie / Session Redaction

```csharp
new ReportConfigurationOptions
{
    RequestResponsePostProcessor = content =>
        Regex.Replace(content, @"(?<=\[(?:Set-)?Cookie=)[^\]]{50,}(?=])", match =>
            match.Value[..20] + "…REDACTED")
};
```

### PII Redaction (Email, Phone)

```csharp
private static readonly Regex EmailRegex = new("(?<=\"email\": \")[^\"]+(?=\")");
private static readonly Regex PhoneRegex = new("(?<=\"phone\": \")[^\"]+(?=\")");

new ReportConfigurationOptions
{
    RequestResponseMidProcessor = content => content
        .RegexReplace(EmailRegex, "***@***.***")
        .RegexReplace(PhoneRegex, "***-***-****")
};
```

### A Token in a Header

A content processor does not reach a header the way it reaches a body. A mid-processor is never given the header lines, and a post-processor gets each header value cut onto lines of 80 characters, each but the last ending in the `<U+200B>` marker and each starting with the header tag, so the Bearer regex above stops at the first cut. Measured on a 700-character token, 642 characters stayed in the diagram with the regex as a post-processor, and all 700 as a mid-processor. Three ways work.

Exclude the header from diagrams, if you don't need to see it at all:

```csharp
new ReportConfigurationOptions
{
    ExcludedHeaders = ["Authorization"]
};
```

Redact it when it is captured, so the token reaches no file the run writes (the diagram, `TestRunReport.json`, the mergeable JSON). The header stays in the diagram as `[Authorization=[REDACTED]]`, and `DefaultSecretHeaders` covers the other credential headers too:

```csharp
RequestResponseLogger.Redaction = CaptureRedaction.Secrets();
```

Or follow the value across its lines and through the code points in a post-processor:

```csharp
private static readonly Regex BearerTokenRegex = new(
    @"(?<=Bearer )(?:[A-Za-z0-9._~+/=-]|<U\+[0-9A-F]{4,6}>(?:\r?\n<color:[^>]+>)?)+",
    RegexOptions.Compiled);

new ReportConfigurationOptions
{
    RequestResponsePostProcessor = content => BearerTokenRegex.Replace(content, "***")
};
```

The diagram-only options (`ExcludedHeaders` and the processors) change what the diagram shows; the token is still in the report's data file. Only capture-time redaction keeps it out.

### Exposing JWT Claims While Hiding the Token

If you want to show **what** the token contains (for debugging) without the 500-character noise, decode the JWT payload and replace the raw token:

```csharp
RequestResponseMidProcessor = content =>
    Regex.Replace(content, @"Bearer ([A-Za-z0-9\-._~+/]+=*)", match =>
    {
        try
        {
            var parts = match.Groups[1].Value.Split('.');
            if (parts.Length != 3) return "Bearer ***";
            var payload = Encoding.UTF8.GetString(Convert.FromBase64String(
                parts[1].PadRight(parts[1].Length + (4 - parts[1].Length % 4) % 4, '=')));
            var json = JsonSerializer.Deserialize<JsonElement>(payload);
            var sub = json.TryGetProperty("sub", out var s) ? s.GetString() : "?";
            var role = json.TryGetProperty("role", out var r) ? r.GetString() : null;
            return role != null ? $"Bearer [sub={sub}, role={role}]" : $"Bearer [sub={sub}]";
        }
        catch { return "Bearer ***"; }
    })
```

---

## Beyond Basic Redaction — Hash-Based Token Shortening

Sometimes you need to correlate which requests share the same token across a sequence diagram, but the full token is too long to display. **Hash-based shortening** replaces each token with a short deterministic hash — the same token always produces the same short string, so you can visually trace token reuse across diagram arrows.

### The Pattern

```
Bearer eyJhbGciOiJSUzI1NiIs...  →  Bearer #a3f29c01
Bearer eyJhbGciOiJSUzI1NiIs...  →  Bearer #a3f29c01  (same token = same hash)
Bearer eyJhbGciOiJIUzI1NiIs...  →  Bearer #7b1e4d92  (different token = different hash)
```

### Recipe: XxHash64 (fastest, 8-char output)

```csharp
using System.IO.Hashing;

RequestResponseMidProcessor = content =>
    Regex.Replace(content, @"Bearer [A-Za-z0-9\-._~+/]+=*", match =>
    {
        var bytes = Encoding.UTF8.GetBytes(match.Value);
        var hash = XxHash64.HashToUInt64(bytes);
        return $"Bearer #{hash:x8}";  // 8 hex chars, deterministic
    })
```

### Recipe: SHA256 (cryptographically strong, 8-char output)

```csharp
using System.Security.Cryptography;

RequestResponseMidProcessor = content =>
    Regex.Replace(content, @"Bearer [A-Za-z0-9\-._~+/]+=*", match =>
    {
        var hash = SHA256.HashData(Encoding.UTF8.GetBytes(match.Value));
        return $"Bearer #{Convert.ToHexString(hash)[..8].ToLower()}";
    })
```

### When to Use Which Approach

| Approach | Use when | Example output |
|---|---|---|
| **Full redaction** (`***`) | You never need to distinguish tokens | `Bearer ***` |
| **Hash shortening** (`#a3f29c01`) | You need to see which requests share a token | `Bearer #a3f29c01` |
| **RedactMiddle** (keep start+end) | You need to identify the token type/issuer | `Bearer eyJhbGc…KxwRJSM` |
| **JWT claims extraction** | You need to see the subject/role | `Bearer [sub=user1, role=admin]` |

### Applying to JSON Token Fields Too

The same pattern works for `access_token` / `refresh_token` in JSON bodies:

```csharp
RequestResponseMidProcessor = content =>
{
    // Hash bearer tokens in headers
    content = Regex.Replace(content, @"Bearer [A-Za-z0-9\-._~+/]+=*", match =>
    {
        var hash = XxHash64.HashToUInt64(Encoding.UTF8.GetBytes(match.Value));
        return $"Bearer #{hash:x8}";
    });

    // Hash JSON token fields
    content = Regex.Replace(content, "(?<=\"(?:access|refresh|id)_token\": \")[^\"]+(?=\")", match =>
    {
        var hash = XxHash64.HashToUInt64(Encoding.UTF8.GetBytes(match.Value));
        return $"#{hash:x8}";
    });

    return content;
}
```

---

## I Want Less Noise in Setup Steps

Test setup (Given/Arrange) often involves seeding data, creating users, or configuring state — operations that clutter diagrams without adding value to the scenario under test.

### Suppress Setup Tracking Entirely

```csharp
new TestTrackingMessageHandlerOptions
{
    TrackDuringSetup = false
};
```

All HTTP calls made during the Setup phase are silently dropped.

### Reduce Setup Detail (Keep Arrows, Remove Bodies)

```csharp
new TestTrackingMessageHandlerOptions
{
    SetupVerbosity = Verbosity.Summarised
};
```

Setup interactions appear as arrows with method + URL, but request/response bodies are omitted. Action interactions retain full detail.

### Explicit Phase Boundaries (Non-BDD Frameworks)

BDD frameworks (BDDfy, LightBDD, ReqNRoll) set the phase automatically from step keywords. For xUnit/NUnit/MSTest, mark the boundary explicitly:

```csharp
// Setup
await SeedTestData();
await CreateUser("test-user");

// Mark the start of the action phase
trackingDiagramOverride.StartAction();

// Action — this is what we're testing
var response = await client.PostAsJsonAsync("/api/orders", order);
```

See [[Phase-Aware Tracking]] for full details on phase configuration, per-extension options, and BDD auto-detection.

---

## I Have Custom Large Content (Blobs, HTML, XML)

### Strip HTML Tags

If a response contains rendered HTML that's meaningless in a diagram, strip it in a mid-processor, which sees the body as captured:

```csharp
RequestResponseMidProcessor = content =>
    Regex.Replace(content, "<[^>]+>", "").Trim()
```

Not as a post-processor: there the regex also deletes the header tags that Hide Headers, the YAML view and Copy box text look for, and the `<U+hhhh>` code points captured characters are written as, and it leaves the `~` that escapes each `<` of the body. Before 3.30.2, when a mid-processor saw the body already escaped, use `DiagramsFetcherOptions.ResponsePreFormattingProcessor`, which gets the raw body.

### Pretty-Print XML

The library only auto-formats JSON. For XML/SOAP responses, use a pre-processor:

```csharp
new DiagramsFetcherOptions
{
    ResponsePreFormattingProcessor = body =>
    {
        try { return XDocument.Parse(body).ToString(); }
        catch { return body; }
    }
}
```

### Replace Large Binary/Blob Content

If you're tracking blob storage operations, the binary content is useless in diagrams:

```csharp
RequestResponseMidProcessor = content =>
    content.Length > 5000 ? $"[Binary content: {content.Length:N0} chars]" : content
```

### Combine Multiple Processors

```csharp
new ReportConfigurationOptions
{
    // The body as captured: redact tokens, PII (helpers of your own)
    RequestResponseMidProcessor = content => content
        .RedactBearerTokens()
        .RedactAccessTokens()
        .RedactPii(),

    // Final layout: split long words that survived redaction
    RequestResponsePostProcessor = content => content
        .SplitLongWords()
};
```

---

## See Also

- [[Content Formatting]] — Full formatting pipeline reference (pre/mid/post processors, DiagramsFetcherOptions, DiagramFocus)
- [[Excluded Headers]] — Remove specific HTTP headers from diagram notes
- [[Large Response and Diagram Handling]] — Automatic diagram splitting when content exceeds thresholds
- [[Phase-Aware Tracking]] — Setup vs Action phase configuration
- [[Report Configuration]] — All `ReportConfigurationOptions` properties
- [[Diagram Customisation]] — Visual customisation (colours, participants, separators)
