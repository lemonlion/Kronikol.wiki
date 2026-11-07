**Added in v2.28.30**

Assertion tracking renders your test assertions as styled inline notes in sequence diagrams. Passing assertions appear as green notes (✓), and failing assertions appear as red notes (✗) with the failure message.

This makes it immediately visible *what was verified* at each point in a test flow — directly inside the diagram, without navigating to test code.

---

## Automatic Assertion Tracking (Beta, but recommended)

**Added in v2.30.7**

The recommended approach is the `Kronikol.AssertionTracking` package — an MSBuild task that automatically instruments your `.Should()` and `Assert.That()` assertions at compile time via IL weaving. **No changes to your test code required.**

> **Requirements**: Works with **FluentAssertions**, **AwesomeAssertions**, **Shouldly** and **TUnit** assertion libraries: assertions written with `.Should()`, Shouldly's `ShouldBe()` and the rest of its assertions (from 4.14.1, Shouldly 4.x, with facts on 5.0's preview), and `Assert.That()`. If you use a different assertion library, see [Manual Tracking](#manual-tracking-trackthat) below.

> **Compatibility**: The weaver operates as an MSBuild task that instruments compiled IL after compilation (`AfterTargets="CoreCompile"`). It works with **any .NET SDK version** (the task targets netstandard2.0). It does not participate in the Roslyn source generator pipeline, so it coexists cleanly with all source generators (ReqNRoll, Blazor Razor, `RegexGenerator`, etc.) and other MSBuild-based code generation tools.

### Quick Start

1. Install the package:

```xml
<PackageReference Include="Kronikol.AssertionTracking" Version="5.*" />
```

2. Add the assembly-level opt-in attribute anywhere in your test project (commonly in a `GlobalUsings.cs` or `AssertionTracking.cs` file):

```csharp
using Kronikol.Tracking;

[assembly: TrackAssertions]
```

> The `TrackAssertionsAttribute` and `SuppressAssertionTrackingAttribute` types are auto-generated into your project at build time — no manual type definitions needed.

That's it. Your existing assertions now appear in diagrams automatically:

```csharp
[Fact]
public async Task Creates_order_and_returns_201()
{
    var response = await _client.PostAsJsonAsync("/orders", new { Item = "Widget", Qty = 3 });

    response.StatusCode.Should().Be(HttpStatusCode.Created);  // ✓ appears in diagram

    var order = await response.Content.ReadFromJsonAsync<Order>();

    order!.Item.Should().Be("Widget");  // ✓ appears in diagram
    order!.Qty.Should().Be(3);          // ✓ appears in diagram
}
```

### How It Works

The MSBuild integration runs in two phases:

1. **Before compilation** (`BeforeTargets="CoreCompile"`): Auto-generates the `TrackAssertionsAttribute` and `SuppressAssertionTrackingAttribute` types into your project's intermediate output directory.

2. **After compilation** (`AfterTargets="CoreCompile"`): The `WeaveAssertionsTask` opens the compiled assembly with [Mono.Cecil](https://github.com/jbevain/cecil), finds all methods containing assertion call chains, and wraps each assertion statement in:

```
try {
    [original assertion IL]
    Track.AssertionPassedWithValues(expression, varNames, varValues, filePath, lineNumber)
} catch (Exception ex) {
    Track.AssertionFailedWithValues(expression, ex.Message, varNames, varValues, filePath, lineNumber)
    rethrow
}
```

The `expression` parameter is read from the original source file using PDB sequence point information — so your assertion notes display the actual source text, not decompiled IL.

An assertion whose task the statement does not await, such as a helper's `=> Should.ThrowAsync<T>(…)`, is handed to
`Track.AssertionTask` (or `AssertionTaskWithValues`) where its call returns the task, and the `try` draws no pass of
its own: the helper draws the note when the task ends (from 5.27.0, #212, see
[Async and Awaited Assertions](#async-and-awaited-assertions)).

The weave reads each statement where the compiler read it. A PDB names each source file as the compiler was told to:
with deterministic source paths, which `ContinuousIntegrationBuild=true` turns on, every file is `/_/…`, a name no
machine has, and a project's own `PathMap` can write any prefix. So the weave maps the name back through the build's
own `PathMap` and source roots, and takes the file only when its bytes hash to the checksum the PDB records; else it
reads the source the PDB embeds (`<EmbedAllSources>true</EmbedAllSources>`, or a source generator's output); else the
name as written. It decodes the file and counts its lines as the compiler does (a byte order mark, else the build's
`CodePage`, else UTF-8, else Windows-1252; a line ends at CR, LF, U+0085, U+2028 or U+2029), so each label is its
statement's text. For a file that is neither UTF-8 nor marked, the compiler uses the machine's fallback: on Linux
and macOS UTF-8 with U+FFFD for each byte it cannot read, which the weave follows from 4.22.3 (4.20.4 to
4.22.1 read Windows-1252 there); on Windows the machine's ANSI code page, which the weave reads as Windows-1252, so
on a Windows machine whose code page is not 1252 such a file is labelled differently (a build that depends on that
code page already reads differently on each machine). The woven calls keep the PDB's name, so a deterministic build
weaves the same bytes from any clone. This is from 4.20.4: before it, a build with deterministic source paths labelled every assertion
`Assertion at line N`, with no values, and wove the statements its pragma comments disable (#165).

**Your source code stays unchanged** — the instrumentation is only applied to the compiled output.

### Where a failed assertion's detail ends up

The failure message and the source location reach three places:

| Where | Form |
|---|---|
| The sequence diagram | a red assertion note carrying `✗ <expression>` and the message |
| The step list in `TestRunReport.html` | the assertion as a sub-step of its step |
| `TestRunReport.json` (3.0.47+) | `failureMessage`, `sourceFile` and `sourceLine` on the assertion sub-step |

Before 3.0.47 the message and the file/line reached the diagram *and nothing else* — the sub-step stored
only the expression text and a pass/fail flag. Anything reading the data file could learn that an
assertion failed but not why, which is the one thing worth knowing. They are now fields on the sub-step,
so:

```bash
kronikol query failures ./Reports
kronikol query assertions ./Reports --failed
```

both answer "why did it fail" without a diagram. See [Querying-Reports](Querying-Reports). When the
failure is about an aggregate — "the total is wrong", "one of the responses was missing the field" —
`kronikol query values ./Reports --path '$.total' --stats` is the follow-up: every value the field held,
counted, with the address of each extreme.

Note that assertions reach `steps` at all only when `IncludeTrackedAssertionsInStepList` is on. With it
off, the diagram remains their only home — `kronikol query note` finds them there.

### Suppressing Instrumentation

You can selectively opt out of assertion tracking using either attributes or pragma comments.

#### Attribute Suppression

Apply `[SuppressAssertionTracking]` to a method or class to skip all assertions within:

```csharp
using Kronikol.Tracking;

[SuppressAssertionTracking]
public void HelperMethod()
{
    // Assertions in here won't be instrumented
    result.Should().NotBeNull();
}

[SuppressAssertionTracking]
public class InfrastructureTests
{
    // No assertions in this class are instrumented
}
```

The attribute covers the code the compiler moves out of a method or class: lambdas (a lambda in a lambda too), local
functions, async and iterator methods, and the types nested in a suppressed class. A method that the suppressed code
calls is not covered. *Changed in 4.14.8:* before it, a lambda or a local function in a suppressed method and an async
method in a suppressed class were still instrumented, and `Track.That` in a suppressed method drew two notes.

#### Pragma Comment Suppression

Use `// pragma:TrackAssertions:disable` and `// pragma:TrackAssertions:enable` comments for finer-grained control — either inline (single statement) or as a range (multiple statements).

**Single statement** — add the pragma as a trailing comment:

```csharp
x.Should().Be(1); // pragma:TrackAssertions:disable
```

**Range** — wrap a block of statements between disable/enable comments:

```csharp
// pragma:TrackAssertions:disable
x.Should().Be(1);   // ← not instrumented
y.Should().Be(2);   // ← not instrumented
// pragma:TrackAssertions:enable

z.Should().Be(3);   // ← this one gets instrumented normally
```

> **Note**: If you use `// pragma:TrackAssertions:disable` without a matching `// pragma:TrackAssertions:enable`, all subsequent assertions in that file will be skipped.

The pragma comments are read from the same source as the labels, so a CI build follows them from 4.20.4. Before
4.20.4, a build with deterministic source paths (`ContinuousIntegrationBuild=true`) could not read them and wove the
statements they disable.

### Null Propagation

The IL weaver handles null-conditional operators transparently:

```csharp
// This works correctly — no warnings, no workarounds needed
order?.Status.Should().Be("Shipped");
```

When `order` is null, the `?.` operator's IL branch is retargeted to exit the try block cleanly via `leave`. No assertion is tracked (correct — `.Should()` was never called), and no `InvalidProgramException` or `NullReferenceException` is thrown.

### Variable Value Resolution

**Added in v2.30.12**

The IL weaver captures the runtime values of variables used as assertion arguments and substitutes them into the diagram note text. For example:

```csharp
var expected = HttpStatusCode.OK;
response.StatusCode.Should().Be(expected);
```

Instead of showing `response status code should be expected` in the diagram, the note displays:

> ✓ response status code should be **'OK'**

The weaver detects variable loads (both regular locals and async state machine fields) that occur after the `.Should()` call — these are the arguments to assertion methods like `.Be()`, `.BeInRange()`, etc. At runtime, the captured values are formatted using these rules:

- `null` → `'null'`
- Strings → displayed as-is (truncated at 100 characters)
- Small scalar collections (≤10 items) → inline values, e.g. `'[ 1, 2, 3 ]'`, `'[ "Milk", "Sugar" ]'`, `'[ Monday, Friday ]'`
- Large collections (>10 items) or collections with complex objects → `'[N items]'`
- Empty collections → `'[0 items]'`
- Other objects → `ToString()` result (if meaningful; type-name-only results are suppressed)

Scalar types that qualify for inline display: primitives (`int`, `bool`, `double`, etc.), `string`, `enum`, `decimal`, `Guid`, `DateTime`, `DateTimeOffset`, `TimeSpan`, `DateOnly`, `TimeOnly`. Strings are quoted in inline format; other scalars are unquoted. Null items within collections display as `null`.

**Access chains**: When an argument reads a member of a captured variable, like `config.MaxRetries`, the weaver
captures the root object (`config`) and reads the chain via reflection at runtime, member by member, however long it
is. From 4.16.0 these rules read the assertion's subject, `Track.That`'s values, and only the arguments the weaver does
not store (see **Argument values** below). A quoted value is always the value of exactly the code it replaces:

- Members are read up to the first method call or index. A member that a call follows is a method's name and is never
  read as a property, so `expected.Lines.Count(l => l == "x")` is not shown as the list's `Count`.
- A value read before a call is shown before it when it is a single value (a number, an enum, a string, a bool, a
  `Guid`, a date or a time): `expected.Colour.ToString()` reads `'Blue'.ToString()`, and `id.Trim()` reads
  `'A1'.Trim()`. A list or an object in that place is not the value compared, so `expected.Lines.First()` and
  `expected.Lines[0]` are shown as written.
- `?.` over a null gives the whole rest of the chain the value null, as in C#: `expected.Inner?.Value` reads `'null'`
  when `Inner` is null.
- A chain that cannot be read is shown as written, never as `'null'`: a member that is not there, a getter that
  throws, or a null before a plain `.` (where the code itself would have thrown).
- A value that does not print (its `ToString()` is its type name) leaves its code as written, and a variable's value
  never stands in for a longer chain: `expected.Plain` stays `expected.Plain` rather than showing the whole `expected`.
- Code with no value (a static member, or a chain whose root was not captured) is shown as written.
- A value the weave cannot hold is shown as written, and the assertion runs as the compiler wrote it: a `ref` local, a
  pointer, a `Span<T>` or another `ref struct`. *Changed in 5.29.2:* these, a tuple's item in an `async` method and
  another object's field could throw, or end the test process.
- A sequence with no count of its own, a query or an iterator, is shown as written and is not run for its items, as
  running it again could change what the program sees, or never end. An array, a list and any other collection read as
  they did. *Changed in 5.29.2.*

*Changed in 4.14.8* (#163): chains were read only up to three members, a method's name was read as a member, so
`expected.Colour.ToString()` read `'null'()` whatever the value, a failure to read showed `'null'`, and a path with no
value showed its last member's name in quotes (`_eggsSteps.EggsResponse.Eggs` read `'Eggs'`). Reports written before
4.14.8 keep their labels.

**Argument values** (*added in 4.16.0*): for a Shouldly or FluentAssertions assertion that is not awaited, the weaver
also stores each argument of the assertion call as the call receives it, and the label shows that value in place of
the whole argument, however it was computed:

| Statement | Label |
|---|---|
| `actual.Colour.ToString().ShouldBe(expected.Colour.ToString())` | Actual colour should be 'Blue' |
| `actual.Lines.First().ShouldBe(expected.Lines.First())` | First value of actual lines should be 'x' |
| `actual.Id.ShouldBe(flag ? expected.Id : "none")` | Actual id should be 'A1' (the branch taken) |
| `actual.Lines.Count.ShouldBe(expected.Lines.Count + 0)` | Actual lines count should be '2' |
| `actual.Colour.ToString().ShouldBe(Defaults.Expected.Colour.ToString())` | Actual colour should be 'Blue' (a static member) |
| `result.Count.ShouldBe(Limits.MaxRetries)` | Result count should be '3' (a `const` field, 5.16.4) |
| `result.Code.ShouldBe(Defaults.Code)` | Result code should be 'GBP' (an enum-typed `const`, 5.16.4) |
| `result.Status.ShouldBe(HttpStatusCode.OK)` | Result status should be OK (an enum's own member, as written) |

Nothing is read after the statement for these, so a getter with a side effect or an object changed later does not
reach the label. Not stored: a literal (`"A1"`, `2`), a constant written as an enum's own members (`Colour.Blue`,
`Perm.Read | Perm.Write`), code with nothing to evaluate (`new[] { 1, 2 }`, a lambda), a variable passed alone (shown by its value as above), Shouldly's custom message and FluentAssertions'
`because`. An argument passed by name, an awaited assertion (TUnit's, and FluentAssertions' `…Async` ones) and
`Track.That` are read by the access-chain rules above, and so is an argument the statement threw before evaluating.
Reports written before 4.16.0 keep their labels.

Any other constant is stored as its value (5.16.4, #210), since its text names something else: a `const` field or
local, constant arithmetic, a `nameof(…)` inside an expression and an enum-typed `const` read as their values
(`Limits.MaxRetries` reads `'3'`, where it read `MaxRetries`, and `Currencies.Gbp` reads `'GBP'`, where it read
`Gbp`). The weave copies a statement's values from the lowest argument it stores up; when a constant would take
that copy across an argument no local can hold (a `ref` or `in` argument's address), the statement keeps its other
values and the constant reads as written.

When every argument is a literal or an enum's own members (e.g. `.Be(42)`), no value capture is emitted, and the
zero-overhead `Track.AssertionPassed` path is used instead; a `const` field or any other constant is captured (5.16.4).

#### Lambda Closure Captures

**Added in v2.30.13**

Variables captured inside lambda predicates are also resolved. This is common with FluentAssertions collection assertions:

```csharp
var expectedId = "abc";
var list = new List<Item> { new Item { Id = "abc" } };
list.Should().Contain(x => x.Id == expectedId);
```

Instead of showing `expectedId` in the diagram note, the note displays the resolved value `'abc'`.

This works for:
- Single captured variables: `x => x.Id == expectedId`
- Multiple captured variables: `x => x.Id == id && x.Name == name`
- OR conditions: `x => x.Id == id1 || x.Id == id2`
- Async method closures (variables captured across `await` boundaries; in a Release build from 5.27.4, #211)
- **Instance fields in lambda predicates** *(v2.31.1)*: `l => l.EntityId == _orderId && l.Action == "Created"` — the weaver resolves `_orderId` to its runtime value for assertions that use `Expression<Func<T, bool>>` predicates (e.g., `.Contain()`, `.ContainSingle()`, `.OnlyContain()`).
- **A primary constructor's parameter** *(5.32.1, #213)*: in `class Steps(Harness third)`, `Should.ThrowAsync<T>(() => third.Run(...))` and `items.Should().Contain(x => x == third)` read `third` off the instance, in an `async` method and in a lambda that also captures a local, in Debug and in Release. In an expression tree a member read through it draws its value too: `first.Name == "first"` reads `'first' == "first"`. Before 5.32.1 the weave read such a parameter off the async state machine or the closure, so the note held null or another object, or the test process ended with an access violation.

The weaver detects compiler-generated display class fields (`<>c__DisplayClass`), expression tree field references (`ldtoken` + `Expression.Field()`), and lambda body field access for captured variable resolution. A field is read off the object the code reads it from: in `x => x == other._id`, `_id` is `other`'s, never the test class's own (from 5.32.1; before, the values also held the test class's `_id`).

### Shouldly

**Added in 4.14.1**

A Shouldly assertion is a method on a type Shouldly marks `[ShouldlyMethods]`, which is how Shouldly tells its
assertions from the rest of its API: `ShouldBe`, `ShouldNotBeNull`, `ShouldContain`, `ShouldHaveFlag`,
`Should.Throw` and the rest, `await Should.ThrowAsync(...)` included. A method that only starts with `Should` is
not one.

- **Labels** read as sentences, by rule: the words after `Should`, split on case. `result.ShouldBe(expected)`
  reads `Result should be '5'`, `name.ShouldNotBeNull()` reads `Name should not be null`,
  `order.ShouldBeOfType<Order>()` reads `Order should be of type Order`, and `Should.Throw<T>(() => ...)` reads
  `Should throw T`, as does `var e = await Should.ThrowAsync<T>(...)` from 5.26.1 (a statement's head is not read,
  see [Expression Formatting](#expression-formatting)). A custom message is not shown in the label (it is Shouldly's
  to show, in its failure), and neither is an action Shouldly runs.
- **Values** are the call's arguments after the subject, as FluentAssertions' are its assertion method's: from 4.16.0
  each one as the call received it (see [Variable Value Resolution](#variable-value-resolution)), an argument after
  the custom message included.
- **`ShouldSatisfyAllConditions`** draws a row per condition and one for the call, as FluentAssertions'
  `SatisfyRespectively` does.
- **A suite's own `[ShouldlyMethods]` helper**, Shouldly's way to write a custom assertion, is one row:
  `order.ShouldBeValid()` is drawn as a note of its own, and the checks inside it are not.
- **Shouldly's message stays Shouldly's.** Shouldly reads the failing line's code for its message. In a Release
  build the compiler can keep a value on the stack from the line above, and an unwoven Release build then quotes
  that line; the weave starts each statement on its own line, so the message names the subject.

### Async and Awaited Assertions

**Added in v2.30.32.** From 5.26.1 a Debug build and a Release build draw the same notes for the same code (#212).
From 5.27.4 they draw the same values too, in both kinds of Release build a project makes (#211): xUnit v2's,
whose props turn on the compiler's debug-plus mode, and every other framework's. Before, a Release build read an
awaited assertion's values after the await from locals of the compiled method that the suspension had cleared: a
closure there threw a `NullReferenceException` of the weave's own, which failed the test in place of the assertion
(`await Should.ThrowAsync<T>(() => client.CallAsync(request))` with `request` a local, in xUnit v2), and a plain
local drew `'null'` or zero. If reading a value ever fails, the note is drawn without values and the assertion keeps
its own outcome. A delegate's captured values, such as `request` above, are not drawn in any build.

- **Synchronous assertions in async methods**: `response.StatusCode.Should().Be(HttpStatusCode.OK);` is instrumented
  normally.
- **Awaited assertions**: `await act.Should().ThrowAsync<InvalidOperationException>();`. The note's `try` starts where
  the await's two paths meet, the one that found the task complete and the one that resumed after the method was
  suspended, and ends with the statement. So the note has the assertion's outcome whatever happens to its result:
  assigned (`var e = await …`, `InvalidOperationException e = await …`, `e = await …`, a field, the discard `_`),
  returned (`return await …`), awaited with `ConfigureAwait(false)`, passed to another call, or fed to another
  assertion in the same statement. That compound statement,
  `(await act.Should().ThrowAsync<T>()).Which.Message.Should().Be("not found")`, is one note, drawn ✗ when either
  part fails. Before 5.26.1, a Debug build drew none of these whose result was used, and a compound one was drawn ✓
  before its second assertion had run.
- **An assertion on an awaited value**: `(await client.GetNameAsync()).ShouldBe("order")`,
  `(await client.GetNameAsync()).Should().Be("order")`, `actual.ShouldBe(await client.GetNameAsync())` and TUnit's
  `await Assert.That(await client.GetNameAsync()).IsEqualTo("order")` are drawn from 5.26.1, in Debug and in
  Release. Before, they ran as written, untracked, and the build did not say so. Such a statement's note shows the
  values it reads, the same in every build; before 5.27.4 it showed only the method's parameters and what the
  statement reads after its await. From 5.32.1 that takes in a primary constructor's parameter the statement
  names: `(await GetParameter()).ShouldBe(expected)` in `class Steps(Harness expected)` reads `... should be
  'Harness(expected)'`, where it drew `expected` as written.
- **A suite's own async `[ShouldlyMethods]` assertion**, `await client.ShouldBeKnownAsync(id)`, is drawn from
  5.26.1; before, only a synchronous one was.
- **An assertion task a statement does not await**: returned by a helper that is not `async`
  (`Task<InvalidOperationException> Fails(OrderRequest r) => Should.ThrowAsync<InvalidOperationException>(…)`),
  stored for a later `await` (`var t = Should.ThrowAsync<T>(…); await t;`), or returned by an expression-bodied test.
  From 5.27.0 the weave hands the task to `Track.AssertionTask`, which draws the note when the task ends, ✓, or ✗
  with the failure, and hands back a task that ends the same way, with the same result or exception object, so the
  code that awaits it runs as written. The note is drawn before that code resumes, in the step running when the task
  ends, with the values the statement read when it made the task. A statement that waits for the task itself
  (`.GetAwaiter().GetResult()`, `.Wait()`) is drawn as a synchronous assertion is. Before 5.27.0 such a task was
  drawn ✓ when it was made, before the assertion had run, and a project whose Kronikol core is older than 5.27.0
  is still woven that way.

Three shapes are left as written, and the build names each with its reason (see [When Nothing Is Drawn](#when-nothing-is-drawn)):

- **An await after the assertion's, in the same statement**:
  `(await Should.ThrowAsync<T>(…)).Message.ShouldBe(await GetExpectedMessageAsync())`. A method resumed after the
  second await jumps into the statement past the assertion, and a `try` is entered only at its start. Await the
  second value in a statement of its own. Before 5.26.1, a Release build drew it ✓ even when its trailing
  assertion failed.
- **A TUnit assertion a statement does not await**, such as a helper that returns `Assert.That(x).IsEqualTo(y)`.
  TUnit runs an assertion only when it is awaited, so none has run where it is made. Make the helper `async` and
  await the assertion in it. Before 5.26.1 it was drawn ✓ before it ran.
- **An awaited assertion whose result a condition or a `switch` uses**, such as
  `if ((await Should.ThrowAsync<T>(…)).Message == "x")`, in every build. Await it in a statement of its own and test the
  result in the next. Before 5.28.3 such a statement took the wrong way, with no word.

### Assertion Scopes

Inside a FluentAssertions or AwesomeAssertions `AssertionScope`, or TUnit's `Assert.Multiple()`, a failing assertion does not throw: the scope
keeps the failure and throws everything it kept when it closes. Each assertion in a scope is still drawn with
its own outcome. One that added a failure to the scope is drawn ✗ with the scope's message for it, and the
others ✓. The same goes for the inspectors FluentAssertions runs in a scope of its own, such as the conditions of
`SatisfyRespectively`. Before 4.12.3 every assertion in a scope was drawn ✓, failed or not.

A failure that code the weaver did not instrument adds to a scope, such as an assertion in a helper from another
assembly, is drawn on the next instrumented assertion in that scope.

### Disabling the Weaver

To disable IL weaving entirely (e.g. for debugging), set the MSBuild property in your `.csproj`:

```xml
<PropertyGroup>
  <TrackAssertionsEnabled>false</TrackAssertionsEnabled>
</PropertyGroup>
```

A project that declares `[assembly: TrackAssertions]` builds with the switch off from 4.20.4, unwoven. Before
4.20.4 it failed with `CS0234`, since the attribute was generated only with the switch on. So from 4.20.4 every C#
project that imports the package's targets has the two attribute types, `internal`, whatever the switch says: one
that gives `InternalsVisibleTo` to a project that weaves shows that project the same two types twice, and the
weaving project warns `CS0436`, an error where it treats warnings as errors. Two weaving projects linked so have
always done this. Add `<NoWarn>$(NoWarn);CS0436</NoWarn>`, or `<WarningsNotAsErrors>CS0436</WarningsNotAsErrors>`,
to the weaving project. From 4.22.3 the types are generated for C# projects only (on 4.20.4 to 4.22.1 a Visual
Basic or F# project that imports the targets with the switch off did not build), and written only when they change,
so a build with nothing changed compiles nothing (before, every build compiled the project again).

### Integration with Project Templates

The [project templates](Project-Templates) do not set up assertion tracking: they stopped adding it in 2.37.1.
Add the package and the attribute as the [Quick Start](#quick-start) shows.

### When Nothing Is Drawn

- **Read the build log.** Built with `-v:n`, the weave prints `Kronikol.AssertionTracking: Instrumented N
  assertion(s) in M method(s)`. From 4.14.1, a build that declares `[assembly: TrackAssertions]` and
  instruments nothing warns `KRONIKOL001` and says why: no library the weaver reads is referenced, the build writes
  no symbols, or no statement calls an assertion. `<NoWarn>KRONIKOL001</NoWarn>` silences it, and
  `dotnet build -warnaserror` makes it an error. A statement the weave cannot account for is left as the
  compiler wrote it. From 5.29.0 that takes in a statement that ends by throwing, or has no way on from its assertion
  but a throw, such as `throw new E(s.ShouldNotBeNull());` as a method's last line, which threw
  `InvalidProgramException` before. From 5.27.0 the build warns `KRONIKOL003` once: how many statements, and the first one's file,
  line, method and reason. Every logger shows a warning, the terminal logger too (`dotnet build` and `dotnet test`
  in an interactive terminal since .NET 9), which hides a message below `-v:d`. `<NoWarn>KRONIKOL003</NoWarn>`
  silences it, and it fails a build only under `-warnaserror` or a `<WarningsAsErrors>` that names it. At `-v:n` the
  build lists each statement with its reason. 5.26.1 logged that list at high importance, which a CI build shows and
  the terminal logger hides; before 5.26.1 only `-v:n` showed it.
  At `-v:d` the weave's own line says it too, as in `Completed in 45ms
  (no assertions found - No assertion library referenced)`.
- **A source the weave cannot read.** From 4.21.0, a build that instruments a statement whose source the weave
  cannot read warns `KRONIKOL002`: how many statements in how many files, the first file and every path tried. At
  `-v:n` the build lists each file. Such a statement is still instrumented, labelled `Assertion at line N`, with no
  values, and its pragma comments are not read. The weave reads the file the compiler read, or the source the PDB
  embeds, so the warning means a file moved or was deleted between the compiler and the weave, or changed there
  under a name the build mapped, or a `#line` directive names a file that is not there. A file under its own name
  that changed is read as it is now, as before 4.20.4. From 4.22.3 the paths tried name a file that is there
  but changed as `(changed since the compile)`, and the count is of the statements the weave instruments (4.21.0 to
  4.22.1 counted one it left unwoven too). `dotnet build -warnaserror` or `<WarningsAsErrors>KRONIKOL002</WarningsAsErrors>`
  makes it an error; `TreatWarningsAsErrors` does not, since it is the compiler's. `<EmbedAllSources>true</EmbedAllSources>` puts the source in the
  symbols, where the weave finds it without the file; `<NoWarn>KRONIKOL002</NoWarn>` silences the warning.
- **Symbols.** The weaver finds each statement through the build's symbols: a portable PDB beside the assembly,
  or one embedded in it (`<DebugType>embedded</DebugType>`, read since 4.12.3). A build with
  `<DebugType>none</DebugType>` has no statements to find and is left as it is. A step needs no symbols, so from 5.29.0
  such a project's `[Step]` methods are woven all the same.
- **The library.** Only the libraries listed under Requirements are instrumented. For any other, use
  [`Track.That()`](#manual-tracking-trackthat).
- **A test identity.** A note is drawn only for an assertion that runs inside a test Kronikol can name: see
  [Prerequisites](#prerequisites).
- **Every note reads `Assertion at line N` in a CI build.** On a version before 4.20.4, a build with deterministic
  source paths (`ContinuousIntegrationBuild=true`, which DotNet.ReproducibleBuilds sets on the common CI services)
  names its source files `/_/…`, and the weave could not read them: every label was its line number, with no values,
  and pragma comments were not read. Upgrade, or set `<DeterministicSourcePaths>false</DeterministicSourcePaths>` for
  that build, which puts the build machine's paths back into the PDB.

### Limitations

- **Non-supported assertion libraries**: Only `.Should()` on FluentAssertions/AwesomeAssertions types, Shouldly's `[ShouldlyMethods]` and `Assert.That()` on TUnit types are detected. For other assertion libraries, use `Track.That()` manually.
- **Statements left as written**: from 4.14.1 the weave follows the evaluation stack through each method, so a Release build that keeps a value on the stack across statements is instrumented (on earlier versions `int result = 3; int expected = 5; result.Should().Be(expected);` threw `InvalidProgramException` in Release). A statement it still cannot account for, such as one a branch enters part-way, or one with an await after its assertion's (see [Async and Awaited Assertions](#async-and-awaited-assertions)), is left unwoven and listed in the build log. From 5.28.3 so is one whose assertion's result a condition or a `switch` uses, as `if (s.ShouldNotBeNull().Length > 5)` is in Release, and one in an exception filter: on earlier versions the first took the wrong way with no word, a `while` over it ran the wrong number of times or never ended, and the other two threw `InvalidProgramException`. To keep the note, put the assertion on a line of its own: `var checkedValue = s.ShouldNotBeNull(); if (checkedValue.Length > 5)`. A synchronous one keeps its note in Debug, where the condition's branch sits outside the statement.
- **The source a statement is read from**: the file the compiler read, found through the build's own map, or the
  source the PDB embeds. A file under a name the build mapped (`/_/…`) is taken only with the bytes the compiler read;
  one under its own name is read as it is, so in a build that does not map its paths a file rewritten between the
  compile and the weave labels its statements with the new text. Where nothing answers when the weave runs (a file
  deleted or moved, or rewritten under a mapped name, with no embedded source), the statement is still instrumented,
  labelled by its line, with no values, and its pragma comments are not read. From 4.21.0 the build warns
  `KRONIKOL002` when that happens. A Windows PDB (`<DebugType>full</DebugType>` or `pdbonly` on Windows) records no
  checksum the weave can read and holds no embedded source, so a name the build mapped is read from the first file
  found under it, unchecked; a portable or embedded PDB, the SDK's default, has both.
- **IntelliSense**: Since the weaver runs post-compilation, IntelliSense and IDE analysis see your unmodified code — this is a feature (no noise), but means assertion tracking won't show in design-time analysis.

---

## Manual Tracking (`Track.That()`)

If you use an assertion library that isn't automatically detected (e.g. xUnit `Assert`, NUnit `Assert`, Shouldly), you can manually wrap assertions with `Track.That()`:

```csharp
using Kronikol.Tracking;

[Fact]
public async Task Creates_order_and_returns_201()
{
    var response = await _client.PostAsJsonAsync("/orders", new { Item = "Widget", Qty = 3 });

    Track.That(() => response.StatusCode.Should().Be(HttpStatusCode.Created));

    var order = await response.Content.ReadFromJsonAsync<Order>();

    Track.That(() => order!.Item.Should().Be("Widget"));
    Track.That(() => order!.Qty.Should().Be(3));
}
```

This produces three green assertion notes in the sequence diagram:
- ✓ Response status code should be Created
- ✓ Order item should be Widget
- ✓ Order qty should be 3

A variable the lambda captures is shown by its value, read by the same rules as an automatically tracked assertion's
(see [Variable Value Resolution](#variable-value-resolution)), and a member that cannot be read costs only its own
value. An operand of an arithmetic operator (`expected.Count + 1`) is left as code. *Changed in 4.14.8:* a getter that
threw lost every value in the assertion, and a null before a plain `.` read `'null'`.

### API

All methods live in the `Kronikol.Tracking` namespace on the static `Track` class.

#### `Track.That(Action)`

```csharp
public static void That(
    Action assertion,
    [CallerArgumentExpression(nameof(assertion))] string? expression = null)
```

Executes the assertion and logs an inline note. On failure, logs a red note and **re-throws** the exception.

#### `Track.That<T>(Func<T>)`

```csharp
public static T That<T>(
    Func<T> assertion,
    [CallerArgumentExpression(nameof(assertion))] string? expression = null)
```

Same as above but returns the value produced by the expression. Useful when you want to capture a result and assert on it in one step:

```csharp
var count = Track.That(() => items.Should().HaveCount(5).And.Subject.Count);
```

#### `Track.ThatAsync(Func<Task>)`

```csharp
public static async Task ThatAsync(
    Func<Task> assertion,
    [CallerArgumentExpression(nameof(assertion))] string? expression = null)
```

Async variant for assertions that involve `await`:

```csharp
await Track.ThatAsync(async () =>
{
    var content = await response.Content.ReadAsStringAsync();
    content.Should().Contain("success");
});
```

### Works With Any Assertion Library

`Track.That()` captures the expression text regardless of which assertion library you use:

```csharp
// FluentAssertions/AwesomeAssertions
Track.That(() => result.Should().Be(42));

// xUnit Assert
Track.That(() => Assert.Equal(42, result));

// NUnit Assert
Track.That(() => Assert.That(result, Is.EqualTo(42)));

// Shouldly
Track.That(() => result.ShouldBe(42));
```

The `AssertionExpressionFormatter` produces the best output for FluentAssertions/AwesomeAssertions `.Should().` patterns. For other libraries, it falls back to displaying the raw expression text (which is still readable and useful).

### Nullable Warnings with `Track.That()`

Wrapping assertions in lambdas with `Track.That()` can introduce **nullable analysis warnings** when your assertion uses the null-conditional operator (`?.`) or involves nullable reference types. This is because C#'s nullable flow analysis doesn't propagate null-state information into lambdas.

**Options:**

1. **Use `!` instead of `?.`** (recommended):
   ```csharp
   Track.That(() => order!.Status.Should().Be("Shipped"));
   ```

2. **Suppress inline**:
   ```csharp
   #pragma warning disable CS8602
   Track.That(() => order?.Status.Should().Be("Shipped"));
   #pragma warning restore CS8602
   ```

3. **Use automatic tracking instead** — the IL weaver handles `?.` natively without nullable warnings.

> **Tip**: If you're using the automatic `[assembly: TrackAssertions]` approach, nullable warnings from assertion wrapping don't apply — the IL weaver preserves the original null-propagation semantics.

---

## How It Works

1. **Expression capture**: C# 10's `[CallerArgumentExpression]` captures the source text of the lambda passed to `Track.That()` at compile time. For IL-weaved assertions, the expression is read from the source file via PDB sequence points (the file the compiler read, or the source the PDB embeds; see [How It Works](#how-it-works)).

2. **Formatting**: `AssertionExpressionFormatter` transforms the raw expression (e.g. `response.StatusCode.Should().Be(HttpStatusCode.Created)`) into readable English (`response status code should be Created`).

3. **PlantUML injection**: The formatted text is injected into the sequence diagram as a styled `hnote across <<assertionNote>>` via `DefaultTrackingDiagramOverride.InsertPlantUml()`.

4. **Conditional styling**: A `<<assertionNote>>` PlantUML style (smaller font, rounded corners) is only emitted when assertion notes are present in the diagram.

5. **From external captures** (v3.0.44+): `kronikol ingest` / `IngestPipeline` renders the identical note for every `assertion` event in the tests NDJSON (text, passed/failed, message) — e.g. every Playwright `expect(...)` via the Playwright reporter — and lists it as a sub-step of the enclosing step. See [[Ingesting External Captures|Ingesting-External-Captures]].

---

## Expression Formatting

The formatter handles common FluentAssertions/AwesomeAssertions patterns:

| Raw Expression | Formatted Output |
|---|---|
| `result.Count.Should().Be(3)` | Result count should be 3 |
| `order.Status.Should().Be(OrderStatus.Shipped)` | Order status should be Shipped |
| `items.Should().HaveCount(5)` | Items should have count 5 |
| `response.Should().BeOfType<OrderResponse>()` | Response should be of type <OrderResponse> |
| `list.Should().ContainSingle(x => x.IsAdmin)` | List should contain single [ x => x.IsAdmin ] |
| `result.Should().NotBeNull()` | Result should not be null |
| `result.ShouldBe(5)` | Result should be 5 |
| `name.ShouldNotBeNull()` | Name should not be null |
| `order.ShouldBeOfType<Order>()` | Order should be of type Order |
| `Should.Throw<InvalidOperationException>(() => Run())` | Should throw InvalidOperationException |
| `var e = await Should.ThrowAsync<InvalidOperationException>(() => RunAsync())` | Should throw InvalidOperationException |
| `Assert.That(result).IsEqualTo(5)` | Result is equal to 5 |
| `actual.Colour.ToString().ShouldBe(expected.Colour.ToString())` | Actual colour should be 'Blue' |
| `actual.Lines[0].ShouldBe(expected.Lines[0])` | Actual lines[0] should be 'x' |
| `result.Rate.ToString(CultureInfo.InvariantCulture).ShouldBe("12.5")` | Result rate to string(CultureInfo.InvariantCulture) should be "12.5" |
| `result.Get<Item>().Name.ShouldBe("a")` | Result get<Item>() name should be "a" |
| `result.Currency.ShouldBe(nameof(CurrencyCode.GBP))` | Result currency should be 'GBP' |
| `dict.Should().ContainKey("a").WhoseValue.Should().Be(1)` | Dict should contain key "a", whose value should be 1 |
| `await Assert.That(price).IsEqualTo(10.0).Within(0.5)` | Price is equal to 10.0 within 0.5 |

**Rules applied:**
- A statement's head is not read: `return`, `await`, a declaration or an assignment (`var e = `, `T e = `,
  `using var e = `, `e = `, `this.e = `, `items[0] = `, `_ = `), in any order, and an awaited expression's trailing
  `.ConfigureAwait(…)` (5.26.1, #212: only `await` and then `var x = `, in that order, were taken off, so
  `var e = await Should.ThrowAsync<T>(…)` read `Await Should.ThrowAsync<T>(…)` and `return await …` its source).
  A plain `=` outside brackets and literals ends a head; `==`, `=>`, `<=`, `>=`, `!=` and a compound assignment are code
- A statement that waits for its assertion's task itself reads as the assertion: a trailing `.GetAwaiter().GetResult()`,
  `.Wait(…)` or `.Result` is not read (5.27.0, #212). An awaited expression keeps such a tail, which is part of
  what it awaits
- The expression is the statement's own source text, so an assertion in a lambda reads by its body: a
  `SatisfyRespectively` condition written `first => first.Should().Be(1)` is labelled `First should be 1`
- Only the null-forgiving `!` is removed (`order!.Name` reads `Order name`); a `!` in a literal (`"Hi!"`), in
  `!=` or in a negation stays, and so does the rest of a literal's text
- Splits on the first `.Should().` outside brackets and literals: the left side becomes the subject, the right side
  the predicate (5.16.3; the first anywhere was taken, so `(await act.Should().ThrowAsync<T>()).Which.Message.Should()…`
  was cut inside its own bracket)
- Words are used for the subject's member names and for each call of the assertion's chain: PascalCase is split into
  space-separated words (`HaveCount` → `have count`). Everything else is code, kept exactly as written: a link's
  brackets and type arguments (`result.Get<Item>().Name` reads `Result get<Item>() name`,
  `x.ToString(CultureInfo.InvariantCulture)` reads `X to string(CultureInfo.InvariantCulture)`), a first link that is
  not a name (`new Uri(link)`, `(await GetAsync())`), and a subject that is not a member path, such as
  `(result.Total + result.Tax)` (5.16.3, #210: the
  subject was cut at every dot and each piece split on case, so `get< item>()` and `to string( culture info invariant
  culture)`). A lambda subject, TUnit's `Assert.That(() => client.GetAsync(r))`, reads as its body
- An argument list that is one `Type.Member` with no value is cut to the member (`HttpStatusCode.OK` → `OK`)
- Generic type arguments are preserved, nested ones too (`BeOfType<List<int>>()` → `be of type <List<int>>`)
- A chain reads link by link, each call with its own arguments: `IsEqualTo(10.0).Within(0.5)` reads `is equal to 10.0
  within 0.5`, `.Throw<X>().Which.Code.Should().Be(456)` reads `should throw <X>, which code should be 456`, and
  `.And.` (TUnit's `.Or.` too) reads `and …` (`or …`) with the next assertion (5.16.3, #210: a chain read as its first
  call with its last call's arguments, and only the first assertion of an `.And.`)
- Lambdas in arguments are preserved as-is
- Shouldly (4.14.1): the words after `Should` are the predicate; an `Async` suffix is not read, a type argument is named without its brackets, and an action written `() => ...` and a custom message are not shown
- TUnit (4.14.1): the subject is what `Assert.That(...)` holds, and the assertion's chain after it is the predicate (`IsEqualTo` reads `is equal to`); it was drawn as the raw code
- A `.ToString()` in the subject is left out in every library (4.14.8; before, only FluentAssertions' labels left it
  out, and from the whole sentence, so a value holding the words `to string()` lost them)
- A string or character literal in the subject is kept as written (4.14.8; `"Colour".ShouldBe(…)` read `" colour" should be`)
- The arguments keep their code, with a value in quotes only in place of exactly the code it was read for (see
  [Variable Value Resolution](#variable-value-resolution)); code with no value is shown as written, and a
  `nameof(…)` as the string it makes, `nameof(CurrencyCode.GBP)` reading `'GBP'` (5.16.3, #210)
- Code kept as written reads on one line: a statement's line breaks (`Track.That` passes them) and its comments are
  not read. `Track.ThatAsync`'s `async () =>` and a block body read as the assertions the body holds, joined by `; `,
  and an assertion inside another call (`Console.WriteLine((await Should.ThrowAsync<T>(…)).Message)`) reads as that
  assertion (5.16.3, #210)
- In the diagram, a label's creole is escaped as a captured payload's is, so code holding `<b>`, two `""` or two
  URLs' `//` draws as written (5.16.3, #210); the step list shows the label as it is

---

## Report Toggle

When any test in the report uses assertion tracking, a **"Show Assertions" / "Hide Assertions"** toggle button appears in the report toolbar (alongside the existing Headers and Steps toggles).

- **Default**: Hidden — assertion notes are stripped from the diagram source before rendering
- **Show Assertions**: Re-renders all diagrams with assertion notes visible
- The toggle works at both report level (affects all diagrams) and scenario level (affects a single test)

> **No toggle when unused**: If no tests in the report use assertion tracking, the Assertions toggle is not shown.

---

## Capitalisation

**Added in v3.0.45**

An assertion label is a sentence the reader has to scan quickly, and producers rarely agree on how to write one: `could not arm the mock`, `expect to be`, `"dialog" to be hidden`. The report normalises them — the first **letter** after the ✓/✗ marker is upper-cased, so a note reads `✓ The mock answers 200` and the step-list row reads the same.

The exceptions are deliberate:

- a label starting with a **quote or bracket** (`✓ "Overview" is visible`) is left exactly as it is — the quoted literal is the producer's content, and re-casing a locator would corrupt it;
- Gherkin steps are never touched (the keyword already supplies the capital);
- the change is culture-invariant, Unicode-aware and idempotent.

One helper, `Kronikol.Reports.StepText`, does it for both views: `ReportConfigurationOptions.CapitaliseStepText` (default `true`) gates the step list and the static `StepText.CapitaliseEnabled` (default `true`) gates the diagram notes, including the ones `Track.That()` emits. `kronikol ingest --no-capitalise` turns both off. What is left lower-cased — the quoted literals, and anything a producer slipped past — is reported as a `StepsNotStartingWithCapital` diagnostic with examples, so the gap is visible rather than merely present.

### Assertions from external runs

An [[ingested run|Ingesting-External-Captures]] emits `{"event":"assertion","text":"…","status":"passed|failed","error":"…"}` in the tests NDJSON and gets exactly the same ✓/✗ note, the same sub-step row and the same capitalisation rule — including artefacts attached to the enclosing step (see [[Step Tracking|Step-Tracking#attachments-from-external-runs]]).

---

## Prerequisites

`Track.That()` and the IL weaver both resolve the current test identity using the following priority order:
1. `Track.TestIdResolver` (static delegate, set automatically by every framework integration; outside a test it answers no test)
2. `TestIdentityScope.Current` (AsyncLocal — set via `TestIdentityScope.Begin()`)
3. `TestIdentityScope.GlobalFallback` (static — useful in single-threaded test runners)

If none of these resolve a test ID, the assertion executes normally but **no diagram note is logged**. This means assertion tracking is safe to use in shared helper methods that may run outside a test context.

### Framework Integration (Automatic)

When using one of the framework adapter packages (`Kronikol.xUnit2`, `Kronikol.xUnit3`, `Kronikol.NUnit4`, `Kronikol.MSTest`, `Kronikol.TUnit`, `Kronikol.LightBDD.*`, `Kronikol.BDDfy.*`, `Kronikol.ReqNRoll.*`), `Track.TestIdResolver` is set up automatically, so no manual wiring is needed. Outside a test it answers no test, and `Track.That()` goes on to the scope and the global fallback; on xUnit v2 and NUnit it answered with an id no scenario owns until 4.13.1, so such a note was lost.

### Custom Resolver

If you're using a framework that doesn't have a built-in adapter, set `Track.TestIdResolver` during test setup:

```csharp
// Example: wire up xUnit v3 TestContext directly
Track.TestIdResolver = () => Xunit.TestContext.Current.Test?.UniqueID;
```

---

## See Also

- [[Step Tracking]] — BDD-style step attributes with automatic assertion sub-step integration
- [[Phase-Aware Tracking]] — How Setup/Action phases affect tracking verbosity
