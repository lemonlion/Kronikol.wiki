The `Kronikol.Extensions.Oracle` package adds **Oracle** operation tracking to your test diagrams using a `DbConnection` wrapping decorator pattern.

> **Why wrapping?** Like SQLite, `Oracle.ManagedDataAccess.Core` does not emit `DiagnosticSource` events. This extension wraps `OracleConnection` with `TrackingOracleConnection`, which intercepts all command executions and transaction operations.

---

## How It Works

`TrackingOracleConnection` wraps a real `OracleConnection` and returns `TrackingOracleCommand` instances that intercept all 6 execution methods (ExecuteReader/NonQuery/Scalar × sync/async). `TrackingOracleTransaction` intercepts Begin/Commit/Rollback. All intercepted operations are classified by `UnifiedSqlClassifier` and logged to `RequestResponseLogger`.

---

## Install

```bash
dotnet add package Kronikol.Extensions.Oracle
```

---

## Setup

### Option A — Dependency Injection

```csharp
services.AddOracleTestTracking(options =>
{
    options.Verbosity = SqlTrackingVerbosityLevel.Detailed;
});
```

This decorates all `DbConnection` registrations with a type-check guard — only `OracleConnection` instances are wrapped; others pass through unchanged.

### Option B — Manual Wrapping (No DI)

```csharp
var inner = new OracleConnection("...");
var tracked = inner.WithTestTracking(new OracleTrackingOptions
{
    Verbosity = SqlTrackingVerbosityLevel.Detailed
});

await tracked.OpenAsync();
// Use tracked as your DbConnection...
```

---

## Configuration

| Property | Default | Description |
|---|---|---|
| `ServiceName` | `"Oracle"` | Participant name in diagrams |
| `CallerName` | `"Caller"` | The caller participant name |
| `Verbosity` | `Detailed` | `Raw`, `Detailed`, or `Summarised` |
| `CurrentTestInfoFetcher` | `null` | Returns the current test's name and ID. **Required** for wrapping approach |
| `HttpContextAccessor` | `null` | Optional — enables dual-resolution of test identity from HTTP headers |
| `LogSqlText` | `true` | Include full SQL text in Detailed mode |
| `LogParameters` | `false` | Include parameter values |
| `DependencyCategory` | `"Oracle"` | Controls participant shape/colour |
| `UriScheme` | `"oracle"` | URI scheme in diagram URIs |
| `ExcludedOperations` | `[]` | Operations to exclude from tracking |
| `SetupVerbosity` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `true` | When `false`, tracking is suppressed during Setup |
| `TrackDuringAction` | `true` | When `false`, tracking is suppressed during Action |
| `LogResponseContent` | `true` | Include response data in diagram arrows at all verbosity levels (v2.37.0+) |
| `MaxResponseRows` | `10` | Maximum rows to capture in response content |
| `MaxValueDisplayLength` | `500` | Truncate individual cell values beyond this length |
| `ResponseDetail` | *(follows verbosity)* | `RowCountOnly`, `RowCountAndColumns`, or `FullRows`; unset = `FullRows` at Raw/Detailed, `RowCountAndColumns` at Summarised |

All options inherit from `SqlTrackingOptionsBase`.

---

## Verbosity Levels

| Level | Arrow label | URI |
|---|---|---|
| **Raw** | Full SQL text | `oracle://host/database` |
| **Detailed** | `SELECT FROM Users` | `oracle://host/database/Users` |
| **Summarised** | `SELECT` | `oracle:///database/Users` |

> **Comments and string literals are ignored when picking the table (3.0.83+).** The table name is extracted by regular expression, and the `FROM`/`INTO` extractors match anywhere in the statement, so a comment or a literal that mentions those words used to win: a query carrying `-- rolled up from the weekly aggregate` was reported as reading a table called `the`. A statement that *opened* with a comment was worse: it classified as `Other` with no table at all, and at **Summarised** verbosity such a call was dropped from the report. `--` comments, `/* */` comments and `'…'` literals are now removed before classification. Quoted identifiers (double-quoted, bracketed and backticked) are left alone, and the SQL the report displays is unchanged — this affects classification only.


---

## Transaction Tracking

`TrackingOracleTransaction` logs `BEGIN TRANSACTION`, `COMMIT`, and `ROLLBACK` operations automatically. These appear as separate arrows in the sequence diagram.

---

## Response Payload Capture (v2.37.0+)

`TrackingOracleCommand` now captures response data from `ExecuteReader` and `ExecuteScalar` calls. Response arrows in diagrams show actual data instead of being empty. The `ResponseDetail` option controls the level of detail:

| `ResponseDetail` | Example output |
|---|---|
| `RowCountOnly` | `3 rows` |
| `RowCountAndColumns` *(default at Summarised verbosity)* | `3 rows [Name, Preference, CreatedAt]` |
| `FullRows` *(default at Raw/Detailed verbosity)* | JSON row preview (up to `MaxResponseRows`) |

Set `LogResponseContent = false` to restore previous empty-arrow behaviour.

**A statement that fails is drawn with its error** (since 4.4.1): a response arrow with status `Error`, with the exception's message as its note, and the exception reaches your code unchanged. A `COMMIT` or `ROLLBACK` that fails is drawn the same way. Before 4.4.1 a failed statement left a request with no response, and a failed commit or rollback drew nothing.
