The `Kronikol.Extensions.ClickHouse` package adds **ClickHouse** operation tracking to your test diagrams using a `DbConnection` wrapping decorator pattern.

> **Works with all three clients.** ClickHouse on .NET is accessed through one of three ADO.NET providers — [`ClickHouse.Driver`](https://www.nuget.org/packages/ClickHouse.Driver) (the official ClickHouse client, `ClickHouse.Driver.ADO.ClickHouseConnection`), [`ClickHouse.Client`](https://www.nuget.org/packages/ClickHouse.Client) (`ClickHouse.Client.ADO.ClickHouseConnection`) or [`Octonica.ClickHouseClient`](https://www.nuget.org/packages/Octonica.ClickHouseClient) (`Octonica.ClickHouseClient.ClickHouseConnection`). All derive from `DbConnection`, so this extension supports any of them and takes **no hard dependency** on a specific client package.
>
> **Pair the matching driver package.** Three companion packages give the tracker compile-time access to what the `DbConnection` abstraction hides: **`Kronikol.Extensions.ClickHouse.Client`** (for ClickHouse.Client, HTTP), **`Kronikol.Extensions.ClickHouse.Driver`** (for ClickHouse.Driver — the *official* ClickHouse .NET client, HTTP, same lineage as ClickHouse.Client) and **`Kronikol.Extensions.ClickHouse.Octonica`** (for Octonica.ClickHouseClient, native TCP). Pairing matters most for the two HTTP drivers: their `ExecuteNonQuery` return value is parsed from the (empty) HTTP response body, so INSERTs report `0 rows affected` unless the pairing adapter reads the real count from the driver's `QueryStats` (populated from the `X-ClickHouse-Summary` response header).
>
> **ClickHouse.Driver has a second API, and it is tracked too (4.5.0+).** Besides its ADO.NET connection, the driver offers `IClickHouseClient` (`InsertBinaryAsync`, `ExecuteNonQueryAsync`, `QueryAsync<T>` and the rest), which its own docs recommend for new code. `Kronikol.Extensions.ClickHouse.Driver` tracks it as well: see [ClickHouseClient (ClickHouse.Driver)](#clickhouseclient-clickhousedriver), and [What is not tracked](#what-is-not-tracked) for the shapes no wrapper can reach.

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

## Client versions

The packages ask for `ClickHouse.Driver` 1.3.0, `ClickHouse.Client` 7.7.0 and `Octonica.ClickHouseClient` 3.1.1 or
later, so a suite can pin whichever release of its client's major from there its application ships with. Each package's
suite runs on the newest of the major, and in CI on the floor as well, the ClickHouse.Driver facts against a real
server. A project that takes a client only through its package resolves the floor; reference the client yourself for a
newer one. ClickHouse.Driver's floor is the oldest release the package builds on, as it wraps client members 1.3.0
added; ClickHouse.Client's is the oldest the suite builds on, so the package itself may run on an older 7.x; Octonica's
is the first of the major. Before 5.27.12 the packages asked for 1.4.0, 7.14.0 and 3.1.10.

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

> **Note:** `WithClickHouseTestTracking` returns a `TrackingClickHouseConnection` (a `DbConnection`), not the concrete client type. A client-specific API that needs the concrete connection, such as `ClickHouseBulkCopy`, takes the inner connection (`tracked.InnerConnection`) and is not tracked. `ClickHouseBulkCopy` is obsolete in ClickHouse.Driver; its replacement, `InsertBinaryAsync`, is tracked (see [What is not tracked](#what-is-not-tracked)).

---

## ClickHouseClient (ClickHouse.Driver)

ClickHouse.Driver also has an API that is not a connection: `IClickHouseClient`, which the driver's docs recommend for new
code, with `InsertBinaryAsync` as its bulk insert. Since 4.5.0, `Kronikol.Extensions.ClickHouse.Driver` tracks it with the
labels, URIs, verbosity, phases and options a tracked connection uses. Supported: ClickHouse.Driver 1.4.0 to 1.5.0.

**Through DI.** `AddClickHouseDriverTestTracking()` decorates every `IClickHouseClient` and `IClickHouseDataSource`
registration, keyed ones included, as well as the `DbConnection` ones, all with one options object. A service that takes
the data source the driver's `AddClickHouseDataSource` registers and calls `GetClient()` is tracked with no change to it:

```csharp
// In the test host, after the app's own registrations:
services.AddClickHouseDriverTestTracking();

// In the service:
public class OrderSeeder(IClickHouseDataSource dataSource)
{
    public Task<long> Seed(IEnumerable<object[]> rows)
        => dataSource.GetClient().InsertBinaryAsync("orders", ["id", "item"], rows);
}
```

A data source decorated this way returns one tracked client, around its own. Its connections are not tracked (see below).

**By hand.** Wrap a client the test owns:

```csharp
using ClickHouse.Driver;
using Kronikol.Extensions.ClickHouse.Driver;

using var client = new ClickHouseClient("Host=localhost;Port=8123").WithClickHouseDriverTestTracking();
await client.InsertBinaryAsync("orders", ["id", "item"], [[1u, "tea"], [2u, "toast"]]);
```

Disposing a tracked client disposes the client it wraps, as disposing that client would. So do not dispose the client a
data source's `GetClient()` returned: it is the data source's own, and every later caller would get it disposed.

| Member | Drawn as | Request note | Response |
|---|---|---|---|
| `InsertBinaryAsync` (both overloads) | `INSERT INTO orders` | the rows sent, as a tracked reader shows rows | `2 rows affected`, the count it returned |
| `ExecuteNonQueryAsync` | the statement, e.g. `DELETE FROM orders` | the SQL | status only: the client returns 0 for every write, so no count is shown |
| `ExecuteScalarAsync` | the statement | the SQL | the value |
| `ExecuteReaderAsync` | the statement | the SQL | status only: the rows the driver's reader returns cannot be captured, and as the reader cannot be wrapped, the call is answered when the reader is returned, so a read that fails after that is not recorded |
| `QueryAsync<T>` | the statement, when it is enumerated | the SQL | the rows read, as JSON of `T` |
| `ExecuteRawResultAsync` | the statement | the SQL | status only: the body is yours to read |
| `InsertRawStreamAsync`, `PostStreamAsync` | `INSERT INTO orders`, or the statement | the statement; the stream is never read | for an insert, the rows the server wrote (`written_rows`) |
| `PingAsync`, the `Register*` members, `CreateConnection`, `Settings` | not recorded | | |

A call that fails is drawn with a response of status `Error`, the exception's message as its note, and the exception
reaches your code unchanged.

**The rows of an insert.** An insert is one call however `BatchSize` and `MaxDegreeOfParallelism` split it, timed from
before the driver checks the table's columns to after its last batch. Its rows follow the rules for the rows a reader
returns: `ResponseDetail`, `MaxResponseRows` (the first 10, then `... (N more rows not shown)`) and `MaxValueDisplayLength`
(a `byte[]` shows as `[bytes: N]`), and they are shown only while `LogResponseContent` is on. Kronikol never enumerates
your rows itself: the driver pulls them once, as it would without Kronikol. The driver keeps each row and reads it when it
sends, so the rows are formatted after the call, from what the driver sent: an iterator that reuses one array for every
row is recorded as the driver wrote it, with the last values in every row.

**A database per call.** The database a call names in `QueryOptions.Database` is the one its URI shows.

---

## What is not tracked

| Shape | What to do |
|---|---|
| A concrete `ClickHouseClient` or `ClickHouseDataSource` in service code | Both are sealed, so no decorator can stand in for them. Depend on `IClickHouseClient` or `IClickHouseDataSource` instead, which the driver supports, and the decoration is automatic. Or register `new ClickHouseClient(connectionString).WithClickHouseDriverTestTracking()` as `IClickHouseClient` in the test host, which works when the service takes the interface |
| Connections from `IClickHouseDataSource` or `IClickHouseClient.CreateConnection()` | The driver's connection hands out its own concrete commands, so no wrapper can stand in for one. Wrap the connection with `WithClickHouseDriverTestTracking()` and use the result as a `DbConnection`, or take `DbConnection` from DI, where it is decorated |
| `ClickHouseBulkCopy` | Obsolete in ClickHouse.Driver: use `InsertBinaryAsync`, which is tracked |
| The rows of a client `ExecuteReaderAsync` | Use `QueryAsync<T>` or a tracked connection to see rows; the call and its status are drawn |
| Row counts of a client `ExecuteNonQueryAsync` | The client does not report them; a tracked connection does |
| ClickHouse.Driver's TCP client | Not tracked: it is experimental in the driver |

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
| **Raw** | The keyword, e.g. `SELECT`, with the full SQL text and its parameters in the note | `clickhouse://host/database` |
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

With `LogResponseContent = false` a query's or a scalar's response arrow has no note, and a command that changed rows still says how many, except at Summarised verbosity.

**A statement that fails is drawn with its error** (since 4.4.1): a response arrow with status `Error`, with the exception's message as its note, and the exception reaches your code unchanged. A `COMMIT` or `ROLLBACK` that fails is drawn the same way. Before 4.4.1 a failed statement left a request with no response, and a failed commit or rollback drew nothing.

**The reader your code gets behaves as the provider's own** (since 5.11.1): every member goes to the provider's reader, so `GetFieldValue<T>` returns the provider's conversion (a `DateTimeOffset` or a `List<int>` on Npgsql, a `DateOnly` on SQL Server), and a reader opened with `CommandBehavior.SequentialAccess`, as Dapper opens every query, is recorded as your code reads it, never ahead of it. Before 5.11.1 every Dapper query failed on SqlClient and Npgsql for that reason. A command with several result sets has one note per set, each on its own line, and a cell holding a provider's own type (a geography, a range) shows its text. Nothing the wrapper does while it records a command can fail the command: a failure is caught, and the run's diagnostics name the command it could not record. A data source that is not a host (`(localdb)\MSSQLLocalDB`, `host,1433`, a named instance, a pipe) is drawn against a host made from it (`localdb-mssqllocaldb`, `host:1433`), where before it failed every command with a `UriFormatException`.

**INSERT / non-query row counts.** `ExecuteNonQuery` responses are logged as `N rows affected`. With the HTTP drivers (`ClickHouse.Client`, and `ClickHouse.Driver` — the official client, same lineage), the driver's return value is parsed from the HTTP response *body* — which is empty for an INSERT — so it always reports `0`. Pairing the matching package (`.Client` since 3.0.74, `.Driver` since 3.0.75) fixes this: the adapter reads the real count from the driver's `QueryStats.WrittenRows` (populated from the `X-ClickHouse-Summary` response header) whenever it is positive, falling back to the driver's return value otherwise. The adapter runs after the command has executed and is fail-safe — an adapter failure degrades the label, never the query. Octonica's native-TCP driver already returns real counts from `ExecuteNonQuery`, so its pairing adapter passes them through. Note that ClickHouse mutations (`ALTER TABLE … UPDATE/DELETE`) are asynchronous server-side, so their reported count reflects what the driver returns at submit time, not the eventual mutation size.

---

## Using ClickHouse via EF Core or Dapper

If you access ClickHouse through **EF Core** (e.g. a community ClickHouse provider), use [[Integration EF Core Relational Extension]] — it intercepts commands from any relational provider. If you use **Dapper** over a ClickHouse connection, you can also use [[Integration Dapper Extension]] by wrapping the connection. The dedicated `Kronikol.Extensions.ClickHouse` package is the best choice for raw ADO.NET usage and gives a first-class `ClickHouse` participant in diagrams.
