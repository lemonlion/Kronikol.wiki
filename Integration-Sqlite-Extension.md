The `Kronikol.Extensions.Sqlite` package adds **SQLite** operation tracking to your test diagrams using a `DbConnection` wrapping decorator pattern.

> **Why wrapping?** Unlike PostgreSQL, SQL Server, and MySQL, `Microsoft.Data.Sqlite` does not emit `DiagnosticSource` events. This extension wraps `SqliteConnection` with `TrackingSqliteConnection`, which intercepts all command executions and transaction operations.

---

## How It Works

`TrackingSqliteConnection` wraps a real `SqliteConnection` and returns `TrackingSqliteCommand` instances that intercept all 6 execution methods (ExecuteReader/NonQuery/Scalar × sync/async). `TrackingSqliteTransaction` intercepts Begin/Commit/Rollback. All intercepted operations are classified by `UnifiedSqlClassifier` and logged to `RequestResponseLogger`.

---

## Install

```bash
dotnet add package Kronikol.Extensions.Sqlite
```

---

## Setup

### Option A — Dependency Injection

```csharp
services.AddSqliteTestTracking(options =>
{
    options.Verbosity = SqlTrackingVerbosityLevel.Detailed;
});
```

This decorates all `DbConnection` registrations with a type-check guard — only `SqliteConnection` instances are wrapped; others pass through unchanged.

### Option B — Manual Wrapping (No DI)

```csharp
var inner = new SqliteConnection("Data Source=:memory:");
var tracked = inner.WithTestTracking(new SqliteTrackingOptions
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
| `ServiceName` | `"SQLite"` | Participant name in diagrams |
| `Verbosity` | `Detailed` | `Raw`, `Detailed`, or `Summarised` |
| `LogSqlText` | `true` | Include full SQL text in Detailed mode |
| `LogParameters` | `false` | Include parameter values |
| `DependencyCategory` | `"SQLite"` | Controls participant shape/colour |
| `UriScheme` | `"sqlite"` | URI scheme in diagram URIs |
| `LogResponseContent` | `true` | Include response data in diagram arrows at all verbosity levels |
| `MaxResponseRows` | `10` | Maximum rows to capture in response content |
| `MaxValueDisplayLength` | `500` | Truncate individual cell values beyond this length |
| `ResponseDetail` | *(follows verbosity)* | `RowCountOnly`, `RowCountAndColumns`, or `FullRows`; unset = `FullRows` at Raw/Detailed, `RowCountAndColumns` at Summarised |

All options inherit from `SqlTrackingOptionsBase`.

---

## Response Payload Capture

Since 3.0.74, `TrackingSqliteCommand` captures response data from `ExecuteReader` and `ExecuteScalar` calls (earlier versions logged empty responses). The `ResponseDetail` option controls the level of detail:

| `ResponseDetail` | Example output |
|---|---|
| `RowCountOnly` | `3 rows` |
| `RowCountAndColumns` *(default at Summarised verbosity)* | `3 rows [Name, Preference, CreatedAt]` |
| `FullRows` *(default at Raw/Detailed verbosity)* | JSON row preview (up to `MaxResponseRows`) |

Set `LogResponseContent = false` to restore empty-arrow behaviour.

**A statement that fails is drawn with its error** (since 4.4.1): a response arrow with status `Error`, with the exception's message as its note, and the exception reaches your code unchanged. A `COMMIT` or `ROLLBACK` that fails is drawn the same way. Before 4.4.1 a failed statement left a request with no response, and a failed commit or rollback drew nothing.

---

## Verbosity Levels

| Level | Arrow label | URI |
|---|---|---|
| **Raw** | Full SQL text | `sqlite:///database` |
| **Detailed** | `SELECT FROM Users` | `sqlite:///database/Users` |
| **Summarised** | `SELECT` | `sqlite:///database/Users` |

> **Comments and string literals are ignored when picking the table (3.0.83+).** The table name is extracted by regular expression, and the `FROM`/`INTO` extractors match anywhere in the statement, so a comment or a literal that mentions those words used to win: a query carrying `-- rolled up from the weekly aggregate` was reported as reading a table called `the`. A statement that *opened* with a comment was worse: it classified as `Other` with no table at all, and at **Summarised** verbosity such a call was dropped from the report. `--` comments, `/* */` comments and `'…'` literals are now removed before classification. Quoted identifiers (double-quoted, bracketed and backticked) are left alone, and the SQL the report displays is unchanged — this affects classification only.


---

## Transaction Tracking

`TrackingSqliteTransaction` logs `BEGIN TRANSACTION`, `COMMIT`, and `ROLLBACK` operations automatically. These appear as separate arrows in the sequence diagram.
