The `Kronikol.Extensions.ClickHouse` package adds **ClickHouse** operation tracking to your test diagrams using a `DbConnection` wrapping decorator pattern.

> **Works with all three clients.** ClickHouse on .NET is accessed through one of three ADO.NET providers — [`ClickHouse.Driver`](https://www.nuget.org/packages/ClickHouse.Driver) (the official ClickHouse client, `ClickHouse.Driver.ADO.ClickHouseConnection`), [`ClickHouse.Client`](https://www.nuget.org/packages/ClickHouse.Client) (`ClickHouse.Client.ADO.ClickHouseConnection`) or [`Octonica.ClickHouseClient`](https://www.nuget.org/packages/Octonica.ClickHouseClient) (`Octonica.ClickHouseClient.ClickHouseConnection`). All derive from `DbConnection`, so this extension supports any of them and takes **no hard dependency** on a specific client package.
>
> **Pair the matching driver package.** Three companion packages give the tracker compile-time access to what the `DbConnection` abstraction hides: **`Kronikol.Extensions.ClickHouse.Client`** (for ClickHouse.Client, HTTP), **`Kronikol.Extensions.ClickHouse.Driver`** (for ClickHouse.Driver — the *official* ClickHouse .NET client, HTTP, same lineage as ClickHouse.Client) and **`Kronikol.Extensions.ClickHouse.Octonica`** (for Octonica.ClickHouseClient, native TCP). Pairing matters most for the two HTTP drivers: their `ExecuteNonQuery` return value is parsed from the (empty) HTTP response body, so INSERTs report `0 rows affected` unless the pairing adapter reads the real count from the driver's `QueryStats` (populated from the `X-ClickHouse-Summary` response header).

> **Why wrapping?** Neither ClickHouse client emits `DiagnosticSource` events. This extension wraps the connection with `TrackingClickHouseConnection`, which intercepts all command executions (and transactions, where supported).

---

## How It Works

`TrackingClickHouseConnection` wraps a real ClickHouse `DbConnection` and returns `TrackingClickHouseCommand` instances that intercept all 6 execution methods (ExecuteReader/NonQuery/Scalar × sync/async). All intercepted operations are classified by `UnifiedSqlClassifier` and logged to `RequestResponseLogger`.

The classifier understands ClickHouse-specific SQL in addition to standard DML/DDL:

| ClickHouse statement | Classified as | Detailed label |
|---|---|---|
| `ALTER TABLE t UPDATE col = … WHERE …` | `Update` | `UPDATE t` |
| `ALTER TABLE t DELETE WHERE …` | `Delete` | `DELETE FROM t` |
| `ALTER TABLE t ADD COLUMN …` | `AlterTable` | `ALTER TABLE t` |
| `OPTIMIZE TABLE t FINAL` | `Optimize` | `OPTIMIZE t` |
| `RENAME TABLE a TO b` | `Rename` | `RENAME a` |
| `ATTACH TABLE t` / `DETACH TABLE t` | `Attach` / `Detach` | `ATTACH t` / `DETACH t` |
| `INSERT INTO t FORMAT …` | `Insert` | `INSERT INTO t` |
| `CREATE TABLE t (…) ENGINE = MergeTree()` | `CreateTable` | `CREATE TABLE t` |

`ON CLUSTER` clauses are handled transparently when detecting mutations.

---

## Install

```bash
# using ClickHouse.Driver (the official ClickHouse .NET client, HTTP):
dotnet add package Kronikol.Extensions.ClickHouse.Driver
# — or — using ClickHouse.Client (HTTP):
dotnet add package Kronikol.Extensions.ClickHouse.Client
# — or — using Octonica.ClickHouseClient (native TCP):
dotnet add package Kronikol.Extensions.ClickHouse.Octonica
```

Each pairing package brings in `Kronikol.Extensions.ClickHouse` (the driver-agnostic core) and its driver. The core package alone still works with either driver, but without a pairing adapter, rows-affected logging uses the driver's `ExecuteNonQuery` return value as-is — which for ClickHouse.Client is always `0` on INSERT.

---

## Setup

### Option A — Dependency Injection

```csharp
using Kronikol.Extensions.ClickHouse.Driver;      // ClickHouse.Driver pairing (official client)
// using Kronikol.Extensions.ClickHouse.Client;   // ClickHouse.Client pairing
// using Kronikol.Extensions.ClickHouse.Octonica; // Octonica pairing

services.AddClickHouseDriverTestTracking(options =>       // or AddClickHouseClientTestTracking /
{                                                         //    AddOctonicaClickHouseTestTracking
    options.Verbosity = SqlTrackingVerbosityLevel.Detailed;
});
```

This decorates all `DbConnection` registrations with a type-check guard — only ClickHouse connections (from either supported client) are wrapped; others pass through unchanged — and wires in the matching driver adapter. The driver-agnostic `AddClickHouseTestTracking` (from the core package) does the same wrapping without an adapter.

### Option B — Manual Wrapping (No DI)

```csharp
using Kronikol.Extensions.ClickHouse;
using Kronikol.Extensions.ClickHouse.Client;

// ClickHouse.Client
var inner = new ClickHouse.Client.ADO.ClickHouseConnection("Host=localhost;Port=8123;Database=analytics");
var tracked = inner.WithClickHouseClientTestTracking(new ClickHouseTrackingOptions
{
    Verbosity = SqlTrackingVerbosityLevel.Detailed
});

// — or — Octonica.ClickHouseClient (with Kronikol.Extensions.ClickHouse.Octonica):
// var inner = new Octonica.ClickHouseClient.ClickHouseConnection("Host=localhost;Port=9000;Database=analytics");
// var tracked = inner.WithOctonicaClickHouseTestTracking(...);

await tracked.OpenAsync();
// Use `tracked` as your DbConnection (also works as the connection for Dapper)...
```

The driver-agnostic `WithClickHouseTestTracking(DbConnection, options)` remains for wrapping without a pairing package; a custom `IClickHouseDriverAdapter` can also be supplied via `ClickHouseTrackingOptions.DriverAdapter` (an adapter already set on the options is never overwritten by the pairing helpers).

> **Note:** `WithClickHouseTestTracking` returns a `TrackingClickHouseConnection` (a `DbConnection`), not the concrete client type. Client-specific APIs that require the concrete connection — e.g. `ClickHouseBulkCopy` — should be given the inner connection (`tracked.InnerConnection`); such bulk paths bypass tracking.

---

## Configuration

| Property | Default | Description |
|---|---|---|
| `ServiceName` | `"ClickHouse"` | Participant name in diagrams |
| `CallerName` | `"Caller"` | The caller participant name |
| `Verbosity` | `Detailed` | `Raw`, `Detailed`, or `Summarised` |
| `CurrentTestInfoFetcher` | `null` | Returns the current test's name and ID. **Required** for the wrapping approach |
| `HttpContextAccessor` | `null` | Optional — enables dual-resolution of test identity from HTTP headers |
| `LogSqlText` | `true` | Include full SQL text in Detailed mode |
| `LogParameters` | `false` | Include parameter values |
| `DependencyCategory` | `"ClickHouse"` | Controls participant shape/colour |
| `UriScheme` | `"clickhouse"` | URI scheme in diagram URIs |
| `ExcludedOperations` | `[]` | Operations to exclude from tracking |
| `SetupVerbosity` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `true` | When `false`, tracking is suppressed during Setup |
| `TrackDuringAction` | `true` | When `false`, tracking is suppressed during Action |
| `LogResponseContent` | `true` | Include response data in diagram arrows at all verbosity levels |
| `MaxResponseRows` | `10` | Maximum rows to capture in response content |
| `MaxValueDisplayLength` | `500` | Truncate individual cell values beyond this length |
| `ResponseDetail` | *(follows verbosity)* | `RowCountOnly`, `RowCountAndColumns`, or `FullRows`; unset = `FullRows` at Raw/Detailed, `RowCountAndColumns` at Summarised |
| `DriverAdapter` | `null` | `IClickHouseDriverAdapter` driver hooks; set automatically by the pairing packages' registration helpers |

All options inherit from `SqlTrackingOptionsBase`.

---

## Verbosity Levels

| Level | Arrow label | URI |
|---|---|---|
| **Raw** | Full SQL text | `clickhouse://host/database` |
| **Detailed** | `SELECT FROM events` | `clickhouse://host/database/events` |
| **Summarised** | `SELECT` | `clickhouse:///database/events` |

> **Comments and string literals are ignored when picking the table (3.0.83+).** The table name is extracted by regular expression, and the `FROM`/`INTO` extractors match anywhere in the statement, so a comment or a literal that mentions those words used to win: a query carrying `-- rolled up from the weekly aggregate` was reported as reading a table called `the`. A statement that *opened* with a comment was worse: it classified as `Other` with no table at all, and at **Summarised** verbosity such a call was dropped from the report. `--` comments, `/* */` comments and `'…'` literals are now removed before classification. Quoted identifiers (double-quoted, bracketed and backticked) are left alone, and the SQL the report displays is unchanged — this affects classification only.


---

## Response Payload Capture

`TrackingClickHouseCommand` captures response data from `ExecuteReader` and `ExecuteScalar` calls. The `ResponseDetail` option controls the level of detail:

| `ResponseDetail` | Example output |
|---|---|
| `RowCountOnly` | `3 rows` |
| `RowCountAndColumns` *(default at Summarised verbosity)* | `3 rows [name, ts, value]` |
| `FullRows` *(default at Raw/Detailed verbosity)* | JSON row preview (up to `MaxResponseRows`) |

Set `LogResponseContent = false` to restore empty-arrow behaviour.

**A statement that fails is drawn with its error** (since 4.4.1): a response arrow with status `Error`, with the exception's message as its note, and the exception reaches your code unchanged. A `COMMIT` or `ROLLBACK` that fails is drawn the same way. Before 4.4.1 a failed statement left a request with no response, and a failed commit or rollback drew nothing.

**INSERT / non-query row counts.** `ExecuteNonQuery` responses are logged as `N rows affected`. With the HTTP drivers (`ClickHouse.Client`, and `ClickHouse.Driver` — the official client, same lineage), the driver's return value is parsed from the HTTP response *body* — which is empty for an INSERT — so it always reports `0`. Pairing the matching package (`.Client` since 3.0.74, `.Driver` since 3.0.75) fixes this: the adapter reads the real count from the driver's `QueryStats.WrittenRows` (populated from the `X-ClickHouse-Summary` response header) whenever it is positive, falling back to the driver's return value otherwise. The adapter runs after the command has executed and is fail-safe — an adapter failure degrades the label, never the query. Octonica's native-TCP driver already returns real counts from `ExecuteNonQuery`, so its pairing adapter passes them through. Note that ClickHouse mutations (`ALTER TABLE … UPDATE/DELETE`) are asynchronous server-side, so their reported count reflects what the driver returns at submit time, not the eventual mutation size.

---

## Using ClickHouse via EF Core or Dapper

If you access ClickHouse through **EF Core** (e.g. a community ClickHouse provider), use [[Integration EF Core Relational Extension]] — it intercepts commands from any relational provider. If you use **Dapper** over a ClickHouse connection, you can also use [[Integration Dapper Extension]] by wrapping the connection. The dedicated `Kronikol.Extensions.ClickHouse` package is the best choice for raw ADO.NET usage and gives a first-class `ClickHouse` participant in diagrams.
