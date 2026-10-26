# Filter Syntax

The filter box's text field takes a query language for filtering scenarios: it hides the scenarios that do not match,
as the filter rows beside it do. You can combine text, tag filtering, status filtering, the `dep:`, `duration:` and
`is:happy` qualifiers (5.0.0, [below](#qualifiers-500)), and boolean operators.

This page was called Search Syntax up to 5.9.0, when the field and its help called its filtering a search. The field
works as it did; 5.9.1 calls it what it does. Its id is still `searchbar`, and its text is still `q=` in the page's link.

> **Tip:** Press <kbd>/</kbd> anywhere in the report to focus the filter field. Click the **?** button next to the field for a quick syntax reference.

## Basic Text Filtering

Type any word to filter scenarios by **feature name**, **feature description**, **scenario name**, **step text** (background steps included, 3.0.48+), **error messages**, **tags** (the scenario's and its feature's), and **diagram source**.

```
order
```

You can also filter by feature name to keep all the scenarios of a feature:

```
Pancakes Creation
```

Multiple words are treated as implicit AND — all words must appear:

```
order create
```

### Quoted Phrases

Wrap text in double quotes for exact phrase matching:

```
"delete order"
```

This matches "Delete order fails gracefully" but not "Order was deleted".

## Advanced Operators

When you use `&&`, `||`, or `!!`, the filter switches to **advanced mode** with full boolean expression support.

| Operator | Meaning | Example |
|----------|---------|---------|
| `&&` | AND — both sides must match | `order && !!delete` |
| `\|\|` | OR — either side must match | `payment \|\| order` |
| `!!` | NOT — excludes matches | `order && !!delete` |
| `( )` | Parentheses — group expressions | `(payment \|\| order) && !!delete` |

### Operator Precedence

From highest to lowest:

1. `!!` (NOT)
2. `&&` (AND)
3. `||` (OR)

Use parentheses to override precedence:

```
payment || order && create     → payment || (order && create)
(payment || order) && create   → matches both "payment" and "create", or "order" and "create"
```

### Implicit AND

In advanced mode, adjacent operands without an explicit operator are joined with implicit AND. This means:

```
@smoke $failed "order"
```

is equivalent to:

```
@smoke && $failed && "order"
```

You can mix implicit and explicit operators freely.

## Tag Filtering (`@tag`)

Filter by tags using the `@` prefix:

```
@smoke
@api && @smoke
@"Happy Path"
```

`@smoke` matches a scenario that carries the tag `smoke`, in any case. A scenario's tags are its feature's tags and its own, the same tags the report's Tags row shows, Happy Path included ([[Tags and Attributes › Tags|Tags-and-Attributes#tags]]). Quote a tag that has a space in it: `@"Happy Path"`, `@"two words"`. Quoting works in advanced queries and in the legacy expressions below.

Before 5.0.0 `@tag` read a scenario's own labels and categories only: not its feature's tags, and not Happy Path.

### Legacy Tag Expressions

When **not** using advanced operators (`&&`/`||`/`!!`), you can use Cucumber-style tag expressions with English keywords:

```
@smoke and @api
@smoke or @regression
not @slow
(@ui or @api) and not @slow
```

Each side of every `and` and `or` is read, and a bracket written against a tag is a word of its own, so the last line
works as written; a tag keeps the brackets it closes (`@issue(12)`). Before 5.2.7, a side the expression could answer
without was left unread and the expression stopped there (`@a and @b or @c` missed a scenario tagged only `c`), and the
brackets were read into the words beside them.

> **Note:** Legacy tag expressions are only available when no advanced operators are present in the filter text. If you use `&&`, `||`, or `!!` anywhere in the query, use `@tag` with those operators instead.

## Status Filtering (`$status`)

Filter by test execution status using the `$` prefix:

```
$failed
$passed
$skipped
```

`$skipped` keeps the scenarios skipped after a failure too, as the summary and the ring count them (5.9.1; before, it
missed them, and the Status row's Failed button showed them). `$skippedafterfailure` keeps those alone.

Combine with other operators:

```
$failed && order
$passed || $skipped
@api && $failed
```

> **Note:** `$status` is an advanced-mode feature. It switches advanced mode on automatically, even without explicit `&&`/`||`/`!!` operators.

### History verdicts

The verdict operators below apply in a report drawn with `ShowScenarioHistory = true` (4.6.0). In such a
report, when the run read a [cross-run history ledger](Cross-Run-History) (3.11.0), each scenario also
carries its verdicts, and they take the same `$` sigil:

```
$flaky
$broke
$failed && !!$flaky        # the regressions: failing now, and not the ones that flip
$passed && $flaky          # flaky scenarios that happened to pass this time
$stable
```

The vocabulary is `stable`, `new`, `broke`, `failing`, `always-failing`, `fixed`, `flaky`, `slower`,
`behaviour-changed`, `reordered`, `unstable-shape`, `quarantined` and `unknown` — see
[the verdicts](Cross-Run-History#the-verdicts) for what each is measured from. A scenario carries every
verdict that applies, so `$flaky` finds one whose status is `Passed` and `$failed && $flaky` finds one
that is both. **An execution-result name always means the status**: `$failed` is the scenarios that
failed in this run and is never looked up as a verdict, so nothing that worked before 3.11.0 reads
differently. A default report carries no verdicts (since 4.6.0 they are on the
[labs page](Cross-Run-History#in-the-html-460) beside it), and neither does a report generated with no
ledger: in either, a verdict query matches nothing, without an error.

## Qualifiers (5.0.0)

Three qualifiers narrow the filter as the filter rows do: a key, a colon and a value, with no space after the colon.

| Qualifier | Keeps | Example |
|-----------|-------|---------|
| `dep:name` | Scenarios that call a dependency whose name holds `name` (`dependency:` is the same key) | `dep:payment` |
| `duration:` | Scenarios by their own time, compared with a time, a percentile or a range | `duration:>2s` |
| `is:happy` | Happy paths | `is:happy` |

### Dependencies (`dep:`)

`dep:payment` keeps the scenarios that call a dependency whose name holds `payment`: one of the participants the
Dependencies row lists for the scenario. Case, spaces and punctuation are ignored on both sides, so
`dep:orderservice` finds `Order Service` and `order-service`. Quote a name with a space in it
(`dep:"order service"`), and separate names with commas to keep a scenario that calls any of them
(`dep:payment,order`).

### Own time (`duration:`)

`duration:` compares a scenario's own time, its recorded duration less the first-call warm-up it paid, as the
Duration row does ([[Why is my first scenario slow?|Why-Is-My-First-Scenario-Slow]]):

- **An operator and a time**: `>`, `>=`, `<`, `<=` or `=`, as in `duration:<500ms`. With no operator the time is a
  minimum, so `duration:2s` is `duration:>=2s`. `=` matches a time within half a millisecond.
- **A range**, both ends included: `duration:1s..5s`.
- **A time** is a number with `ms`, `s`, `m` or `min` after it, a decimal point allowed (`duration:>1.5s`); a number
  alone is seconds. `p50`, `p90`, `p95` and `p99` are this report's percentiles, the times the Duration row's buttons
  show: `duration:>=p90`.

A scenario with no recorded duration is never kept by `duration:`, and always kept by `!!duration:`.

### Happy paths (`is:happy`)

`is:happy` keeps the scenarios marked as happy paths, the ones the Happy paths filter shows on Only
([[Tags and Attributes|Tags-and-Attributes]]). `is:happy-path`, `is:happypath` and their plurals are the same.

### How qualifiers combine

- A qualifier stands on its own: at the start of the filter text, or after a space or `(`, and never inside quotes
  (`"order dep:payment"` is a phrase; before 5.2.7 the qualifier inside it was read).
- `!!` or `not` before a qualifier keeps the scenarios it would leave out: `!!dep:payment`, `not is:happy` (`not`
  since 5.2.7; before, `not dep:payment` kept the scenarios that call payment).
- Qualifiers always narrow. They combine with the rest of the filter text, and with each other, by AND, whatever operator
  stands beside them: `order || dep:payment` keeps the scenarios that match `order` and call a payment dependency, and
  so does `@smoke and dep:payment` in a legacy tag expression (before 5.2.7 the `and` it left behind matched nothing).
  Put the alternatives inside one qualifier instead (`dep:payment,order`).
- A qualifier inside a group that `!!` or `not` negates, such as `!!(dep:payment)`, cannot narrow the filter: it stays
  in the filter text as text, and the field's border turns amber (5.2.7; before, it was read as `dep:payment` and kept
  the scenarios the filter meant to leave out). Write `!!dep:payment` instead.
- `dep:` compares names in every alphabet, `dep:ödeme` and `dep:支付` among them (5.2.7; before, only a to z and 0 to 9
  were compared, so `dep:ödeme` matched `Deme Service`).
- Only `dep:`, `dependency:`, `duration:` and `is:` are keys, in any case: `status:400` and `milk:` are text.
- A qualifier the filter cannot read, such as `duration:fast`, `duration:""`, `is:sad` or a percentile in a report
  with no durations, stays in the filter text as text, and the field's border turns amber (`duration:""` stopped
  the filter altogether before 5.2.7).
- They are part of the filter text, so the page's link carries them in `q=`, and Clear All clears them.

## Combining Everything

You can freely mix text, tags, status, and operators:

```
@api && $failed && !!timeout
(order || payment) && $passed
@smoke && "expected result" && !!@slow
$failed dep:payment duration:>1s
```

## Examples

| Query | What it matches |
|-------|-----------------|
| `order` | Any scenario with "order" in its name, steps, or diagram |
| `"create order"` | Exact phrase "create order" |
| `payment \|\| order` | Scenarios containing "payment" or "order" |
| `order && !!delete` | Scenarios with "order" but not "delete" |
| `$failed` | Only failed scenarios |
| `$failed && order` | Failed scenarios containing "order" |
| `$flaky` | Scenarios the cross-run ledger calls flaky, whatever their status this run (a report drawn with `ShowScenarioHistory`) |
| `$failed && !!$flaky` | Failing scenarios that are not flaky — the regressions worth reading first (a report drawn with `ShowScenarioHistory`) |
| `$passed && @smoke` | Passed scenarios tagged "smoke" |
| `@"Happy Path"` | Happy path scenarios, as the Tags row's Happy Path chip picks them |
| `@api && @smoke` | Scenarios with both "api" and "smoke" tags |
| `(a \|\| b) && c` | Scenarios matching ("a" or "b") and "c" |
| `@smoke and not @slow` | Legacy tag expression — "smoke" tag without "slow" tag |
| `dep:payment` | Scenarios that call a dependency with "payment" in its name (5.0.0) |
| `$failed duration:>2s` | Failed scenarios whose own time is over 2 seconds (5.0.0) |
| `!!is:happy` | Scenarios that are not happy paths (5.0.0) |

## What Gets Matched

### Instant (shallow) filtering

Every keystroke instantly matches against:

- **Scenario display name** (test method name, humanized)
- **Feature and scenario descriptions, feature endpoint** (3.0.72+)
- **Step text** (Given/When/Then steps, background steps and nested sub-steps)
- **Error messages** (for failed scenarios)
- **Parameterized example values** (3.0.70+)
- **Diagram participant names and request URLs**
- **Tags**, the scenario's and its feature's (as text, and by name with `@tag`)
- **Status** (via `$status` syntax only)
- **Own time** (via the `duration:` qualifier only, 5.0.0)
- **Dependencies and happy paths** as the filter rows pick them, with `dep:` and `is:happy` (5.0.0); a dependency's
  name also matches as text, as a participant name, and a happy path by its `Happy Path` tag

### Deep filtering, in everything the report holds (3.0.70+)

Reports embed a compact full-text index over **everything the report contains**, so the same
filter field also matches text that only exists inside (up to 5.9.0 this was called deep search):

- **Note payloads** — request/response bodies, headers, assertion notes
- **Full diagram message text and SQL statements**
- **Flame chart / whole-test-flow text** — span names, activity sources, boundary marker URLs
- **Failure stack traces** (3.0.72+), deep only on purpose: frame tokens like namespaces and
  file paths are too common for the instant filter, but filtering by a method or class name still
  reveals the failed scenario

Deep filtering runs automatically for any query with a text term of 3+ characters: shallow results
apply instantly exactly as before, and a small status chip next to the filter field says *"matching payloads &
diagrams…"* while it runs (5.9.1; *"searching payloads & diagrams…"* before) and then what it added:
**"+N more found in payloads & diagrams"** (or *"no additional matches"*).
Positive queries only ever *add* results: a scenario the instant filter already shows is never
taken away. Only for negated queries (`!!`) is deep filtering authoritative and able to *remove*
results (the full corpus can newly match the negated term), and the chip then reads
*"results refined (+N/−M)"*. Matching is against the text **as captured**: the line breaks Kronikol
writes into a note body to keep the diagram inside its width budget are normalized away, so a long
token or URL the diagram displays across several lines is still found as one string.

Since **3.0.86** that undo is exact rather than a guess. It keys on the marker the generator writes at
each break it inserts; before then it rejoined any note line that did not start with whitespace,
which was right for indented JSON and wrong for a plain-text or SQL payload whose real lines start at
column 0 — those lost their line breaks in the index and could match across them. A payload's own
newlines are now always preserved, and only Kronikol's own breaks are undone.

Since **3.30.1** the same goes for the characters Kronikol writes as code points to keep them from
PlantUML (see [[Content Formatting|Content-Formatting]]): a payload's `'`, `!` or `~` is indexed as
captured. A query's own `~` is matched as typed.

Deep matches reveal the **scenario** (or parameterized group) that contains the text; pinpointing
*which* note, row or diagram matched is not highlighted — open the scenario and use the browser's
in-page find, or `kronikol query grep` for addressed results. Since **5.4.0** a payload longer than
40 body lines is drawn 40 lines tall with a scroll box that holds all of it (see
[[A long payload scrolls in its box|Large-Response-and-Diagram-Handling#a-long-payload-scrolls-in-its-box-540]]); the in-page find reads
the box once it is filled, which happens as its note comes within a window height of the window.

Deep filtering is on by default and adds roughly 0.25–1 MB to the report; set
`ReportConfigurationOptions.FullSearchIndex = false` to opt out (see [[Report Configuration]]).

Before **5.5.4** deep filtering added nothing in WebKit, Safari's engine, for a report opened from disk: inside a worker
WebKit refuses every read of a `Blob` on a `file://` page, which is how the index worker read its index, so the index
never loaded and the chip never came. Since 5.5.4 the worker reads its index another way, and deep filtering works in
every engine.

### What deep filtering can never find

Text that was truncated **at capture time** never reaches the report, so no filter can find it:

- SQL results are captured to **10 rows / 500 characters per value** by default
  (`MaxResponseRows` / `MaxValueDisplayLength` on the SQL tracking options) — raise them for
  more text to filter by.
- `RequestResponseLogger.MaxContentLength` (off by default) cuts HTTP bodies when set.
- Assertion/closure values are captured to 100/50 characters.
- JSON properties whose value is `null` are stripped by the diagram formatter, except in a database
  call's note (since 4.19.6); elsewhere, filtering by `"someField": null` matches nothing even though the
  wire payload contained it.

To search the **wire-exact captured data** (nulls intact, original formatting, plus
headers-as-data and numeric-aware matching), use `kronikol query grep` against the data file —
see [[Querying Reports]]. Deep filtering answers "find it in the report you're looking at";
`query grep` answers "find it in what was captured".

## Fallback Behaviour

If advanced mode meets a parse error (e.g. unmatched parentheses), it silently falls back to the legacy filter, which uses simple text matching with implicit AND.
