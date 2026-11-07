The `Kronikol.Extensions.EfCore.Relational` package adds EF Core SQL operation tracking to your test diagrams. Instead of seeing nothing (EF Core bypasses `HttpMessageHandler` entirely), your sequence diagrams show classified operations like `Select: /OrdersDb/Users`, `Insert: /OrdersDb/Orders`, or `StoredProc: /OrdersDb/GetCustomerReport`.

> **Using a shared library or abstraction layer?** If your code doesn't use EF Core directly — e.g. it goes through a shared repository library, wrapper, or custom abstraction that hides the `DbContext` — this extension still works as long as EF Core is the underlying provider. The interceptor hooks into the EF Core pipeline itself, not your code's API surface.

---

## Supported Providers

The extension works with **any** EF Core relational provider. SQL classification is provider-agnostic — it handles dialect-specific syntax from all of these:

| Provider | Package | Tested Syntax |
|---|---|---|
| **SQL Server** | `Microsoft.EntityFrameworkCore.SqlServer` | `[dbo].[Table]`, `MERGE`, `EXEC` |
| **PostgreSQL** | `Npgsql.EntityFrameworkCore.PostgreSQL` | `"schema"."table"`, `ON CONFLICT DO UPDATE`, `CALL` |
| **MySQL** | `Pomelo.EntityFrameworkCore.MySql` | `` `table` ``, `ON DUPLICATE KEY UPDATE`, `CALL` |
| **SQLite** | `Microsoft.EntityFrameworkCore.Sqlite` | `INSERT OR REPLACE`, `INSERT OR IGNORE` |
| **Oracle** | `Oracle.EntityFrameworkCore` | `"SCHEMA"."TABLE"`, `BEGIN ... END` |
| **Google Cloud Spanner** | `Google.Cloud.EntityFrameworkCore.Spanner` | `@{hint}` prefixes, both GoogleSQL and PostgreSQL dialect |

---

## How It Works

EF Core translates all LINQ queries and `SaveChanges` calls into `DbCommand` objects that execute SQL against the database. `SqlTrackingInterceptor` is a `DbCommandInterceptor` that hooks into EF Core's command pipeline. It intercepts every command before and after execution, classifies the SQL text into an operation type (Select, Insert, Update, Delete, etc.) using `SqlOperationClassifier`, and logs it to `RequestResponseLogger` with a human-readable label.

Because it logs to the same `RequestResponseLogger` as the standard `TestTrackingMessageHandler` and `CosmosTrackingMessageHandler`, SQL operations appear alongside your HTTP API calls and Cosmos operations in the same sequence diagram — showing the complete flow from test → API → database.

> **Note:** This interceptor works at the ADO.NET `DbCommand` level. It captures all SQL that EF Core executes, including raw SQL queries (`FromSqlRaw`, `ExecuteSqlRaw`), stored procedure calls, and migration commands — not just LINQ-generated queries.

---

## Install

```bash
dotnet add package Kronikol.Extensions.EfCore.Relational
```

---

## Client versions

The package asks for `Microsoft.EntityFrameworkCore.Relational` 10.0.0 or later, so a suite can pin whichever 10.x from 10.0.0 its application ships with. The package's own suite runs on the newest 10.x, and in CI on 10.0.0 as well. A project that takes the client only through this package resolves 10.0.0; reference the client yourself for a newer one. The floor is 10.0.0, the first release of the major, where the suite passes with the EF Core providers of the same release.

## Verbosity Levels

The extension supports three verbosity levels that control how much detail appears in the diagrams:

| Level | Method shown | URI shown | Command text | Response content |
|---|---|---|---|---|
| **Raw** | SQL keyword (`SELECT`, `INSERT`, etc.) | `sql://server/database` | Full SQL text | Row counts, column names, row previews |
| **Detailed** | Classified operation (`Select`) | `sql://server/database/TableName` | Full SQL text | Row counts, column names, row previews |
| **Summarised** | Classified operation (`Select`) | `sql:///database/TableName` | None | Row counts, column names, row previews |

The default is **Detailed**. Response content is controlled by `LogResponseContent` (default: `true`) and `ResponseDetail` independently of verbosity — see [Response Payload Capture](#response-payload-capture-v2370) below.

### Diagram Label Examples

| Operation | Raw | Detailed | Summarised |
|---|---|---|---|
| Select from Users | `SELECT: sql://localhost/OrdersDb` | `Select: sql://localhost/OrdersDb/Users` | `Select: sql:///OrdersDb/Users` |
| Insert into Orders | `INSERT: sql://localhost/OrdersDb` | `Insert: sql://localhost/OrdersDb/Orders` | `Insert: sql:///OrdersDb/Orders` |
| Update Products | `UPDATE: sql://localhost/OrdersDb` | `Update: sql://localhost/OrdersDb/Products` | `Update: sql:///OrdersDb/Products` |
| Delete from Logs | `DELETE: sql://localhost/OrdersDb` | `Delete: sql://localhost/OrdersDb/Logs` | `Delete: sql:///OrdersDb/Logs` |
| Upsert (ON CONFLICT) | `INSERT: sql://localhost/OrdersDb` | `Upsert: sql://localhost/OrdersDb/Inventory` | `Upsert: sql:///OrdersDb/Inventory` |
| MERGE statement | `MERGE: sql://localhost/OrdersDb` | `Merge: sql://localhost/OrdersDb/Customers` | `Merge: sql:///OrdersDb/Customers` |
| Stored procedure | `EXEC: sql://localhost/OrdersDb` | `StoredProc: sql://localhost/OrdersDb/GetReport` | `StoredProc: sql:///OrdersDb/GetReport` |

The database keeps its case, and at **Summarised** it is the first segment of the path, as every SQL tracker writes it
(since 5.17.0). On Oracle the server and the database are the host, port and service the data source names, an
EZConnect string or a connect descriptor, as ODP.NET reports no database; before 5.27.7 they were `localhost` and
`unknown`.
| SDK metadata / other | `TRUNCATE: sql://localhost/OrdersDb` | `Other: sql://localhost/ordersdb` | *(skipped)* |

> **Note:** The `Uri` class lowercases the host/authority portion per RFC 3986, so `OrdersDb` becomes `ordersdb` in the URI.

The server in the address is the connection's data source made into a host (since 5.11.1; before, a data source that is not a host failed every command with a `UriFormatException`, and every Npgsql arrow named a host called `tcp`):

| Data source | Host drawn |
|---|---|
| `localhost,1433` | `localhost:1433` |
| `(localdb)\MSSQLLocalDB` | `localdb-mssqllocaldb` |
| `.\SQLEXPRESS`, `myhost\inst,1433` | `localhost-sqlexpress`, `myhost-inst:1433` |
| `tcp:myserver,1433`, `np:\\.\pipe\sql\query` | `myserver:1433`, `localhost` |
| `tcp://localhost:5432` (Npgsql) | `localhost:5432` |
| `host1:5432,host2:5432` | `host1:5432` |
| `/var/run/postgresql`, `C:\data\app.db` | `localhost` |
| `[::1]:5432` | `[::1]:5432` |

At Summarised the database stands where the host goes, made into a host the same way (`My Db` is `my-db`).

---

## Classified Operations

The classifier recognises these SQL operations:

| Operation | SQL Pattern |
|---|---|
| `Select` | `SELECT ... FROM table` |
| `Insert` | `INSERT INTO table` (no upsert markers) |
| `Update` | `UPDATE table SET ...` |
| `Delete` | `DELETE [FROM] table` |
| `Merge` | `MERGE [INTO] table` (SQL Server) |
| `Upsert` | `INSERT ... ON CONFLICT DO UPDATE` (PostgreSQL/SQLite/Spanner), `INSERT ... ON DUPLICATE KEY UPDATE` (MySQL), `INSERT OR UPDATE` / `INSERT OR REPLACE` (SQLite) |
| `StoredProc` | `EXEC`/`EXECUTE` (SQL Server), `CALL` (PostgreSQL/MySQL/Spanner), or `CommandType.StoredProcedure` |
| `Other` | DDL, `TRUNCATE`, `COPY`, `LOAD`, `BEGIN`, or unrecognised commands |

In **Summarised** mode, `Other` operations are silently skipped (matching the CosmosDB extension pattern).

### Prefix Stripping

Before classifying, the parser strips these common prefixes:

- **Spanner hints** — `@{PDML_MAX_PARALLELISM=10} INSERT INTO ...` → `INSERT INTO ...`
- **SET statements** — `SET NOCOUNT ON; SELECT ...` → `SELECT ...`
- **CTEs** — `WITH cte AS (...) SELECT ...` → `SELECT ...`

### Table Name Extraction

Table names are extracted from the SQL text with support for all common quoting styles:

| Provider | Syntax | Extracted Table |
|---|---|---|
| SQL Server | `[dbo].[Users]` | `Users` |
| PostgreSQL | `"public"."users"` | `users` |
| MySQL | `` `mydb`.`users` `` | `users` |
| SQLite | `users` (unquoted) | `users` |
| Oracle | `"HR"."EMPLOYEES"` | `EMPLOYEES` |
| Spanner | `Singers` | `Singers` |

Schema/database prefixes (e.g. `dbo.`, `public.`, `mydb.`) are stripped — only the table name is used.

---

## Setup

> **⚠️ Important:** Registering the interceptor in DI with `services.AddSqlTestTracking(options)` is **not enough** on its own. You must also attach it to your `DbContext` by calling `.WithSqlTestTracking(sp)` (or `.WithSqlTestTracking(options)`) on the `DbContextOptionsBuilder` inside your `AddDbContext` callback. EF Core does not auto-discover interceptors from DI — they must be explicitly added to the DbContext's options pipeline.
>
> ```csharp
> // Step 1: Register the interceptor in DI
> services.AddSqlTestTracking(sqlOptions);
>
> // Step 2: Attach it to the DbContext (REQUIRED — without this, no SQL is tracked)
> services.AddDbContext<MyDbContext>((sp, builder) =>
> {
>     builder.UseSqlServer(connectionString)
>            .WithSqlTestTracking(sp);  // ← resolves interceptor from DI
> });
> ```

### Option A: EF Core DI with `DbContextOptions` (Recommended)

If your SUT registers a `DbContext` via DI (the standard EF Core pattern), use `ConfigureTestServices` to add the interceptor:

```csharp
var factory = new WebApplicationFactory<Program>()
    .WithWebHostBuilder(builder =>
    {
        builder.ConfigureTestServices(services =>
        {
            // Remove ALL existing DbContext registrations (context, options, and configuration callbacks)
            services.RemoveDbContext<MyDbContext>();

            // Re-register with the tracking interceptor
            services.AddDbContext<MyDbContext>((sp, options) =>
            {
                options
                    .UseSqlServer(connectionString)  // or .UseNpgsql(), .UseSqlite(), etc.
                    .WithSqlTestTracking(new SqlTrackingInterceptorOptions
                    {
                        ServiceName = "Database",
                        CallerName = "My API",
                        Verbosity = SqlTrackingVerbosity.Detailed,
                        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
                    });
            });
        });
    });
```

> **⚠️ Important:** Do **not** use `services.RemoveAll<DbContextOptions<MyDbContext>>()` — this only removes the options registration but leaves `IDbContextOptionsConfiguration<TContext>` in the container. When `AddDbContext` is called again, EF Core appends the new configuration alongside the surviving production one, which can cause the interceptor to not be applied. Always use `services.RemoveDbContext<TContext>()` which removes the context type, options, and all related configuration callbacks.

### Option B: Manual `DbContext` Configuration

If you construct your `DbContext` directly (e.g. in a test helper or factory):

```csharp
var optionsBuilder = new DbContextOptionsBuilder<MyDbContext>()
    .UseSqlite("Data Source=:memory:")
    .WithSqlTestTracking(new SqlTrackingInterceptorOptions
    {
        ServiceName = "SQLite DB",
        CallerName = "My API",
        Verbosity = SqlTrackingVerbosity.Detailed,
        CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
    });

using var context = new MyDbContext(optionsBuilder.Options);
```

### Option C: Raw Interceptor (Without Extension Method)

If you need more control, create the interceptor directly and add it to the options:

```csharp
var interceptor = new SqlTrackingInterceptor(new SqlTrackingInterceptorOptions
{
    ServiceName = "Database",
    CallerName = "My API",
    Verbosity = SqlTrackingVerbosity.Summarised,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
});

var optionsBuilder = new DbContextOptionsBuilder<MyDbContext>()
    .UseNpgsql(connectionString)
    .AddInterceptors(interceptor);
```

---

## Configuration Reference

### `SqlTrackingInterceptorOptions`

| Property | Type | Default | Description |
|---|---|---|---|
| `ServiceName` | `string` | `"Database"` | The participant name shown in the diagram for the database service |
| `CallerName` | `string` | `"Caller"` | The participant name shown for the service making database calls |
| `Verbosity` | `SqlTrackingVerbosity` | `Detailed` | Controls how much detail appears in the diagram (`Raw`, `Detailed`, `Summarised`) |
| `CurrentTestInfoFetcher` | `Func<(string Name, string Id)>?` | `null` | Returns the current test's name and ID. The request headers come first when `HttpContextAccessor` sees a request |
| `CurrentStepTypeFetcher` | `Func<string?>?` | `null` | Has no effect: nothing reads it (only the HTTP handler's option of the same name does; `WithTestInfoFrom` copies that one here, and nothing reads the copy). Its removal is a v6 question |
| `SetupVerbosity` | `SqlTrackingVerbosity?` | `null` | Verbosity override for the Setup phase. See [[Phase-Aware Tracking]] |
| `ActionVerbosity` | `SqlTrackingVerbosity?` | `null` | Verbosity override for the Action phase. See [[Phase-Aware Tracking]] |
| `TrackDuringSetup` | `bool` | `true` | When `false`, tracking is suppressed during Setup. See [[Phase-Aware Tracking]] |
| `TrackDuringAction` | `bool` | `true` | When `false`, tracking is suppressed during Action. See [[Phase-Aware Tracking]] |
| `LogResponseContent` | `bool` | `true` | Include the rows a query read and a scalar's value in the response's note, at all verbosity levels (v2.37.0+). With `false` those notes are left out; a command that changed rows still says how many, except at Summarised |
| `MaxResponseRows` | `int` | `10` | Maximum rows to capture in response content |
| `MaxValueDisplayLength` | `int` | `500` | Truncate individual cell values beyond this length |
| `ResponseDetail` | `SqlResponseDetail` | *(follows verbosity)* | Level of detail for response content: `RowCountOnly`, `RowCountAndColumns`, or `FullRows`; unset = `FullRows` at Raw/Detailed, `RowCountAndColumns` at Summarised |
| `HttpContextAccessor` | `IHttpContextAccessor?` | `null` | 4.11.0+. Resolves the scenario from the test-tracking request headers when a command runs inside a host's request pipeline. Pass the host's own (`sp.GetService<IHttpContextAccessor>()`): ASP.NET Core fills an accessor only in a host that registers one (`AddHttpContextAccessor()`, which `TrackDependenciesForDiagrams` calls). An accessor passed to the `SqlTrackingInterceptor` constructor takes precedence, `AddSqlTestTracking` uses the container's when this is null, and `WithTestInfoFrom` copies the HTTP options' when this is null. `WithSqlTestTracking(options)` reads it too |

> **v2.23.0+ Dual-Resolution:** `SqlTrackingInterceptor` accepts an optional `IHttpContextAccessor? httpContextAccessor` constructor parameter for resolving test identity from HTTP request headers when running inside the SUT's request pipeline. See [[HTTP Tracking Setup › Dual-Resolution Test Identity (v2.23.0+)|HTTP-Tracking-Setup#dual-resolution-test-identity-v2230]] for details.

### `CurrentTestInfoFetcher` by Framework

Every framework package provides a `CurrentTestInfo` static class with a `Fetcher` property. The syntax is identical regardless of framework — just ensure you have the correct `using` directive:

```csharp
CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
```

| Framework | `using` directive |
|---|---|
| **xUnit v3** | `using Kronikol.xUnit3;` |
| **xUnit v2** | `using Kronikol.xUnit2;` |
| **NUnit 4** | `using Kronikol.NUnit4;` |
| **MSTest** | `using Kronikol.MSTest;` |
| **TUnit** | `using Kronikol.TUnit;` |
| **LightBDD** | `using Kronikol.LightBDD;` |
| **ReqNRoll** | `using Kronikol.ReqNRoll;` |
| **BDDfy** | `using Kronikol.BDDfy.xUnit3;` |

> If the test context is unavailable (e.g. during startup, migration, or `DbContext` initialisation), the fetcher may throw — but `TestInfoResolver` catches this internally and simply skips logging for that command. No null guard is needed.

---

## Response Payload Capture (v2.37.0+)

Response arrows in diagrams now show actual data instead of being empty. The `ResponseDetail` option controls the level of detail:

| `ResponseDetail` | Example output |
|---|---|
| `RowCountOnly` | `3 rows` |
| `RowCountAndColumns` *(default at Summarised verbosity)* | `3 rows [Name, Preference, CreatedAt]` |
| `FullRows` *(default at Raw/Detailed verbosity)* | JSON row preview (up to `MaxResponseRows`) |

Response content is shown at **all** verbosity levels when `LogResponseContent = true` (the default). With `LogResponseContent = false` a query's or a scalar's response arrow has no note, and a command that changed rows still says how many, except at Summarised verbosity.

**A command that fails is drawn with its error** (since 4.4.1): EF Core reports it to the interceptor's `CommandFailed`, which records a response arrow with status `Error`, with the exception's message as its note. Before 4.4.1 a failed command left a request with no response.

### When EF Core keeps the provider's reader (5.11.1)

To record the rows a query reads, the interceptor hands EF Core a reader of its own that stands in for the provider's and passes every call through. Some EF Core code needs the provider's own reader type, so there the interceptor leaves the provider's reader alone and the note gives a count instead of the rows:

| Command | Note |
|---|---|
| SaveChanges on SQL Server, SQLite, Pomelo MySQL, MySql.EntityFrameworkCore, Firebird or Oracle | the rows the batch returned, as before (`[{"Id":3}]`) |
| SaveChanges on any other provider, Npgsql included | `N rows affected`, or no note when the provider reports no count. Npgsql's update pipeline casts the reader to `NpgsqlDataReader`, which failed every SaveChanges before 5.11.1 ([#193](https://github.com/lemonlion/Kronikol/issues/193)) |
| Any command on a context whose model reads some value through a method of the provider's own reader (SQL Server's spatial columns, `SqlDataReader.GetSqlBytes`; Oracle's `DateTimeOffset`) | a query: `N rows`. SaveChanges: `N rows affected`, or no note on SQL Server, whose batches run with `SET NOCOUNT ON` and report no count. The run's diagnostics say so once per context type, naming the property and the method |

Nothing the interceptor does while it records a command can fail the command: a failure is caught, and the run's diagnostics name the command it could not record.

### Tuning Response Output

```csharp
new SqlTrackingInterceptorOptions
{
    Verbosity = SqlTrackingVerbosity.Summarised,
    LogResponseContent = true,                          // default — show response data
    ResponseDetail = SqlResponseDetail.RowCountOnly,    // just "3 rows" instead of column names
    MaxResponseRows = 10,                               // capture up to 10 rows (default: 10)
    MaxValueDisplayLength = 200                          // truncate cell values at 200 chars (default: 500)
}
```

---

## Extension Method

### `DbContextOptionsBuilder.WithSqlTestTracking(options)`

```csharp
public static DbContextOptionsBuilder WithSqlTestTracking(
    this DbContextOptionsBuilder builder,
    SqlTrackingInterceptorOptions options)
```

Adds a `SqlTrackingInterceptor` to the `DbContextOptionsBuilder`. This is equivalent to calling `builder.AddInterceptors(new SqlTrackingInterceptor(options))`. In a host, set `options.HttpContextAccessor` (4.11.0+) to the host's accessor, so that a command run while the host serves a request lands in the scenario the request names.

### `DbContextOptionsBuilder.WithSqlTestTracking(serviceProvider)`

```csharp
public static DbContextOptionsBuilder WithSqlTestTracking(
    this DbContextOptionsBuilder builder,
    IServiceProvider serviceProvider)
```

Resolves a `SqlTrackingInterceptor` from DI (registered by `AddSqlTestTracking()`) and adds it to the DbContext pipeline. Throws `InvalidOperationException` if `AddSqlTestTracking()` was not called first.

---

## DI Extensions

### `services.AddSqlTestTracking(options)`

```csharp
public static IServiceCollection AddSqlTestTracking(
    this IServiceCollection services,
    SqlTrackingInterceptorOptions options)
```

Registers a `SqlTrackingInterceptor` singleton in the service collection. When `IHttpContextAccessor` is registered (which it is in `WebApplicationFactory` tests), the interceptor automatically reads test identity from Kronikol's HTTP request headers, enabling SQL tracking inside server-side HTTP request pipelines without a custom `CurrentTestInfoFetcher` wrapper.

Use with `builder.WithSqlTestTracking(serviceProvider)` inside `AddDbContext` callbacks to keep the options wiring in one place:

```csharp
// In ConfigureTestServices:
var sqlOptions = new SqlTrackingInterceptorOptions
{
    ServiceName = "Identity Database",
    Verbosity = SqlTrackingVerbosity.Detailed,
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};
services.AddSqlTestTracking(sqlOptions);

// In AddDbContext callback — no options needed, resolved from DI:
services.AddDbContext<MyDbContext>((sp, builder) =>
{
    builder.UseSqlite(connectionString);
    builder.WithSqlTestTracking(sp);
});
```

### `services.RemoveDbContext<TContext>()`

```csharp
public static IServiceCollection RemoveDbContext<TContext>(
    this IServiceCollection services) where TContext : DbContext
```

Removes **all** service registrations related to a `DbContext` type — the context itself, `DbContextOptions<TContext>`, `DbContextOptions`, and crucially `IDbContextOptionsConfiguration<TContext>` (an internal EF Core type that survives a simple `RemoveAll<DbContextOptions<T>>()`).

Call this in `ConfigureTestServices` before re-registering the DbContext with a tracking interceptor:

```csharp
builder.ConfigureTestServices(services =>
{
    services.RemoveDbContext<MyDbContext>();
    services.AddSqlTestTracking(sqlOptions);
    services.AddDbContext<MyDbContext>((sp, o) =>
    {
        o.UseSqlServer(connectionString)
         .WithSqlTestTracking(sp);
    });
});
```

> **Why not `RemoveAll<DbContextOptions<T>>()`?** EF Core's `AddDbContext<T>()` registers `IDbContextOptionsConfiguration<T>` to carry the configuration lambda. `RemoveAll<DbContextOptions<T>>()` only removes the options registration, leaving the production configuration callback in the container. When `AddDbContext` is called again, both callbacks execute, and the interceptor may not end up on the final resolved options. `RemoveDbContext<T>()` removes everything.

---

## Sharing Test Info with HTTP Tracking

### `sqlOptions.WithTestInfoFrom(httpOptions)`

```csharp
public static SqlTrackingInterceptorOptions WithTestInfoFrom(
    this SqlTrackingInterceptorOptions sqlOptions,
    TestTrackingMessageHandlerOptions httpOptions)
```

If you already have a `TestTrackingMessageHandlerOptions` (or a framework-specific subclass like `LightBddTestTrackingMessageHandlerOptions`, `XUnitTestTrackingMessageHandlerOptions`, etc.) configured for HTTP tracking, you can bridge the test info delegates instead of duplicating them:

```csharp
// HTTP tracking options (already configured with framework-specific fetchers)
var httpOptions = new LightBddTestTrackingMessageHandlerOptions
{
    CallerName = "My API",
    PortsToServiceNames = { { 5001, "External Service" } }
};

// SQL tracking options — bridge from HTTP options
var sqlOptions = new SqlTrackingInterceptorOptions
{
    ServiceName = "Identity Database",
    Verbosity = SqlTrackingVerbosity.Detailed
}.WithTestInfoFrom(httpOptions);
```

This copies three properties from the HTTP options:
- `CurrentTestInfoFetcher` — the test name/ID delegate
- `CurrentStepTypeFetcher` — the BDD step type delegate, which has no effect on SQL tracking: nothing reads the copy
- `CallerName` — the calling service display name

From 4.11.0 it also copies `HttpContextAccessor` when the SQL options carry none.

`ServiceName` and `Verbosity` are **not** copied — these are SQL-specific settings that should differ from HTTP tracking.

---

## Architecture

```
┌──────────────┐              ┌───────────────────────────────┐              ┌──────────────┐
│  EF Core     │ ── SQL ──►   │  SqlTrackingInterceptor       │ ── SQL ──►   │  Database     │
│  DbContext   │ ◄── Result ─ │   • Classifies SQL operation  │ ◄── Result ─ │  (any provider│
│              │              │   • Logs to RequestResponseLog│              │   SQL Server, │
└──────────────┘              └───────────────────────────────┘              │   PostgreSQL, │
                                       │                                     │   MySQL, etc.)│
                                       ▼                                     └──────────────┘
                             ┌──────────────────────┐
                             │ RequestResponseLogger │
                             │  (shared with other   │
                             │   tracking handlers)  │
                             └──────────────────────┘
```

The `SqlTrackingInterceptor` logs to the same `RequestResponseLogger` used by `TestTrackingMessageHandler` and `CosmosTrackingMessageHandler`. This means SQL operations appear alongside your HTTP API calls and Cosmos operations in the same sequence diagram.

---

## Differences from CosmosTrackingMessageHandler

| | `CosmosTrackingMessageHandler` | `SqlTrackingInterceptor` |
|---|---|---|
| **Target** | Cosmos DB SDK HTTP calls | EF Core / ADO.NET SQL commands |
| **Mechanism** | `DelegatingHandler` (HTTP pipeline) | `DbCommandInterceptor` (EF Core pipeline) |
| **Method label** | Classified Cosmos operation (`Read`, `Create`) | Classified SQL operation (`Select`, `Insert`) |
| **URI** | Clean Cosmos path (`/colls/orders/docs/order-1`) | `sql://` URI with server/database/table |
| **Provider support** | Azure Cosmos DB only | Any EF Core relational provider |
| **Requires Gateway mode** | Yes (Direct mode bypasses HTTP) | N/A (works at command level) |
| **Header filtering** | Cosmos SDK headers excluded | N/A (no HTTP headers) |
| **Metadata filtering** | `Other` ops skipped in Summarised | `Other` ops skipped in Summarised |

---

## Combining with Other Extensions

You can use `SqlTrackingInterceptor` alongside `CosmosTrackingMessageHandler` and `TestTrackingMessageHandler`. All three log to the same `RequestResponseLogger`, producing a unified sequence diagram:

```
Test → My API: POST /api/orders
My API → Database: Insert /ordersdb/Orders          ← SqlTrackingInterceptor
My API → CosmosDB: Create /colls/audit-log          ← CosmosTrackingMessageHandler
My API → Payment Service: POST /api/charge          ← TestTrackingMessageHandler
Payment Service → My API: 200 OK
CosmosDB → My API: 201 Created
Database → My API: OK
My API → Test: 201 Created
```

---

## Invocation Validation

`SqlTrackingInterceptor` implements the `ITrackingComponent` interface which auto-registers with `TrackingComponentRegistry` on construction. This allows automatic detection of misconfigurations where the interceptor was registered but never actually intercepted any database commands.

### Automatic Detection

At report generation time, `ReportDiagnostics.Analyse()` automatically checks for unused tracking components and produces console warnings:

```
Warning: 1 tracking component(s) were registered but never invoked: SqlTrackingInterceptor (Identity Database).
This usually means the component was added to the wrong pipeline or options. Enable DiagnosticMode for details.
```

No extra code is needed — this happens automatically. The warning is informational only and **never throws or fails tests**.

When `DiagnosticMode=true`, the HTML diagnostic report includes a detailed **Tracking Components** table showing all registered components with their invocation counts and active/unused status.

### Inspect Programmatically

```csharp
var unused = TrackingComponentRegistry.GetUnusedComponents();
var all = TrackingComponentRegistry.GetRegisteredComponents();
```

> **Tip:** Call `TrackingComponentRegistry.Clear()` alongside `RequestResponseLogger.Clear()` in test setup to reset tracking state between test runs.

---

## Troubleshooting

### SQL operations not appearing in diagrams

**1. Check `CurrentTestInfoFetcher` is set**

If `CurrentTestInfoFetcher` is `null` or returns `null`, commands execute normally but are not logged. Confirm your fetcher is returning valid values:

```csharp
var options = new SqlTrackingInterceptorOptions
{
    CurrentTestInfoFetcher = CurrentTestInfo.Fetcher
};
```

**2. Check for `DbContextOptions<T>` type mismatch (base class inheritance)**

This is the **most common pitfall** when your `DbContext` inherits from a framework-provided base class (e.g. Duende IdentityServer's `ConfigurationDbContext`, ASP.NET Identity's `IdentityDbContext`, or ABP's `AbpDbContext`).

**The Problem:** When your context inherits from a base class:

```csharp
public class ApplicationDbContext : ConfigurationDbContext
{
    // Constructor accepts DbContextOptions<ConfigurationDbContext>, NOT DbContextOptions<ApplicationDbContext>
    public ApplicationDbContext(DbContextOptions<ConfigurationDbContext> options) : base(options) { }
}
```

Calling `services.AddDbContext<ApplicationDbContext>((sp, builder) => builder.WithSqlTestTracking(sp))` builds `DbContextOptions<ApplicationDbContext>` — but the constructor expects `DbContextOptions<ConfigurationDbContext>`. The framework (e.g. Duende) registers its own `DbContextOptions<ConfigurationDbContext>` separately, and **that registration does not include your interceptor**.

The result: EF Core resolves the context using the framework's options (without the interceptor), silently ignoring your tracking setup.

**The Fix:** Add the interceptor inside the code path that **actually builds** `DbContextOptions<TBase>` at resolution time.

> **⚠ Important:** `PostConfigure<ConfigurationStoreOptions>` / `PostConfigure<OperationalStoreOptions>` does **not work** with Duende IdentityServer (v7.0.8+). Duende registers its store options as a direct singleton (not via `IOptions<T>`) and captures the `ResolveDbContextOptions` delegate **by value** at service-registration time. `PostConfigure<T>` modifies a separate `IOptions<T>` wrapper that Duende never reads, and even if it reached the same instance, the delegate has already been captured.

The interceptor must be added inside the implementation that runs during `DbContextOptions<ConfigurationDbContext>` construction — typically inside your `IDbContextOptionsResolver` (or equivalent class called by the captured `ResolveDbContextOptions` delegate):

```csharp
// Option A: Add the interceptor inside your DbContextOptions resolver
public class InMemoryDbContextOptionsResolver : IDbContextOptionsResolver
{
    private readonly IServiceProvider _serviceProvider;

    public InMemoryDbContextOptionsResolver(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public async Task ResolveDbContextOptionsAsync(DbContextOptionsBuilder builder)
    {
        builder.UseSqlite(_connectionString);

        // Add the SQL tracking interceptor here — this runs inside the
        // ResolveDbContextOptions callback at resolution time
        var interceptor = _serviceProvider.GetService<SqlTrackingInterceptor>();
        if (interceptor is not null)
            builder.AddInterceptors(interceptor);
    }
}
```

```csharp
// Option B: If you control the ResolveDbContextOptions delegate directly,
// add WithSqlTestTracking inside the delegate body
services.AddIdentityServer()
    .AddConfigurationStore(options =>
    {
        options.ResolveDbContextOptions = async (sp, builder) =>
        {
            builder.UseSqlite(connectionString);
            builder.WithSqlTestTracking(sp); // ✅ Added inside the delegate
        };
    });
```

```csharp
// Don't forget to register the interceptor singleton:
services.AddSqlTestTracking(sqlOptions);
```

> **Note:** For frameworks that **do** use the `IOptions<T>` pattern (e.g. some versions of OpenIddict, custom store-options classes), `PostConfigure<T>` can still work. Always check whether the framework registers its store options as a direct singleton or via `IOptions<T>`.

**How to identify this issue:**
- Your SQL tracking setup looks correct
- Diagrams show HTTP calls but zero database operations
- Console output shows "tracking component(s) were registered but never invoked" warning for the SQL interceptor
- Check if your `DbContext` constructor takes `DbContextOptions<SomeBaseClass>` instead of `DbContextOptions<YourDerivedClass>`

**Common base classes affected:**
| Framework | Base DbContext | Fix approach |
|---|---|---|
| Duende IdentityServer | `ConfigurationDbContext` | Add interceptor inside `ResolveDbContextOptions` implementation (PostConfigure **does not work**) |
| Duende IdentityServer | `PersistedGrantDbContext` | Add interceptor inside `ResolveDbContextOptions` implementation (PostConfigure **does not work**) |
| ASP.NET Identity | `IdentityDbContext<TUser>` | Usually safe (uses `DbContextOptions<TDerived>`) |
| ABP Framework | `AbpDbContext<TDbContext>` | Usually safe (passes through generic type) |

**3. `CurrentTestInfoFetcher` fails inside server-side HTTP pipeline (`WebApplicationFactory`)**

In `WebApplicationFactory`-based component tests, most database operations happen **inside the server's HTTP request pipeline** on a different async context from the test thread. If `CurrentTestInfoFetcher` relies on an `AsyncLocal<T>` scoped to the test thread (e.g. LightBDD's `ScenarioExecutionContext.CurrentScenario`), it will throw or return `null` for server-side SQL operations.

**Symptoms:**
- SQL entries appear for only a small fraction of scenarios (those that access the database from the test thread directly)
- Most scenarios show zero SQL despite clearly performing database operations
- `InvalidOperationException` from `ScenarioExecutionContext` if the fetcher is not wrapped in try-catch

**Automatic fix (v2.5.0+):** When using `AddSqlTestTracking(options)` with DI and `IHttpContextAccessor` is registered (which it is in `WebApplicationFactory` tests), the interceptor now **automatically** reads the test identity from Kronikol's HTTP request headers (`test-tracking-current-test-name`, `test-tracking-current-test-id`) before falling back to `CurrentTestInfoFetcher`. These headers are set by Kronikol's tracking client on every outgoing test request, so they are available on the server's `HttpContext` during request processing.

This means SQL tracking works out of the box for `WebApplicationFactory` tests — no custom fetcher wrapper needed.

**Manual fix (for non-DI usage or pre-v2.5.0):** If you're constructing the interceptor manually without DI, set `options.HttpContextAccessor` (4.11.0+), or pass an `IHttpContextAccessor` to the constructor:

```csharp
var accessor = new HttpContextAccessor();
var interceptor = new SqlTrackingInterceptor(options, accessor);
```

Or wrap the fetcher to read from `HttpContext` headers first. `TestInfoResolver.CreateHttpFallbackFetcher` decodes the values Kronikol sends in the `UTF-8''` form ([[HTTP Tracking Setup › Header values|HTTP-Tracking-Setup#header-values]]), which a fetcher reading the headers raw would record as written:

```csharp
var httpContextAccessor = new HttpContextAccessor();
sqlTrackingOptions.CurrentTestInfoFetcher = TestInfoResolver.CreateHttpFallbackFetcher(
    httpContextAccessor, sqlTrackingOptions.CurrentTestInfoFetcher!);
```

> **Note:** The interceptor now wraps `CurrentTestInfoFetcher?.Invoke()` in a try-catch internally (since v2.5.0). An exception from a diagnostic fetcher delegate will never propagate into the EF Core command pipeline. If the fetcher throws and no `HttpContext` headers are available, the SQL command is simply not logged (no entry in the report for that operation).

**4. Enable `DiagnosticMode` for detailed analysis**

```csharp
var reportOptions = new ReportConfigurationOptions { DiagnosticMode = true };
```

The diagnostic report shows counts per service, unpaired logs, and tests with zero interactions — making it easy to confirm whether SQL tracking is working.

**5. Check Verbosity level**

In `Summarised` mode, `Other` operations (DDL, metadata queries, `SET` commands) are silently skipped. If you're only seeing some operations, try switching to `Detailed` or `Raw` temporarily.

**6. Verify the interceptor is actually in the pipeline**

Check the console output for "tracking component(s) were registered but never invoked" warnings, or enable `DiagnosticMode` and check the **Tracking Components** section in the diagnostic report. If the interceptor shows as unused, the `DbContextOptions` it was added to are not the ones your `DbContext` is actually using.

## A call that fails

A command that fails is answered `Error`, with the reason in `error` from 5.34.3 (#232). A command that is cancelled is answered with the `OperationCanceledException` its caller catches (`!OperationCanceledException`): EF Core reports a cancel through `CommandCanceled`, which was not handled, so the call stood with no answer. A reader that fails partway is answered `Error` with the reason, where it was answered `OK` with the rows read so far. History's older rules still read the call as the release before recorded it, so a suite that upgrades reads no change there ([[Cross-Run History]]).
