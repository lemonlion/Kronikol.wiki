## Querying Reports

`kronikol query` answers questions about a `TestRunReport.json`, or from 4.30.0 a compressed `TestRunReport.krkl`,
without anyone — human or agent — having to open it.

A real report measured in August 2026 was **10.7 MB**, with a single embedded PlantUML diagram of
**663 KB**. For an AI agent those are roughly 2.7 million and 166,000 tokens: one diagram larger than most
context windows. Reading the file to debug a test run is not slow, it is impossible. `kronikol query`
exists so the file never has to be read.

```bash
dotnet tool install -g Kronikol.Tool

kronikol query summary .logs/kronikol/TestRunReport.json
kronikol query failures .logs/kronikol
kronikol query http .logs/kronikol s3/i47 --keys
```

**Without installing anything** (documented in 3.8.0), the .NET 10 SDK runs the published tool directly:

```bash
dnx Kronikol.Tool query failures .logs/kronikol
```

Measured before it was written down (LLM_FIRST_PLAN ledger C65), so the trade is stated rather than
implied: `dnx` fetches from the feed on **every** invocation with no offline fallback, so it needs a
network and costs 3-5x per command; it runs the last *published* version, never a local build; and it
answers `--help` and `--version` itself, so the tool's own help is `dnx Kronikol.Tool query --help`. It is
the right shape for a one-off question on a machine you do not own, and the wrong one for a debugging
session - install for those.

### With nothing installed and no network: `query.cs` (3.32.0)

Every run writes `query.cs` beside its report ([`WriteQueryScript`](Report-Configuration), on by default).
From the reports directory:

```bash
dotnet run --file query.cs -- summary .
dotnet run --file query.cs -- failures .
dotnet run --file query.cs -- http . s3/i47 --keys
```

It is `kronikol query` for a machine where the tool is not installed and cannot be: an AI agent's session
that may not install tools, a sandbox without a network. It takes every verb, address and flag and prints
the same bytes, because it runs the same engine, the `Kronikol` that wrote the report, loaded from where the
test run left it. It restores nothing and downloads nothing.

- **Where the engine comes from.** The test run's own `Kronikol.dll` when the test project targets .NET 10
  (that build carries the engine), found by a path relative to `query.cs`, never an absolute one; else
  `lib/net10.0` of the `Kronikol` package in the NuGet cache (`$NUGET_PACKAGES`, else `~/.nuget/packages`),
  which every consumer holds whatever it targets, because NuGet caches whole packages. A `NuGet.config` can
  move the cache (`globalPackagesFolder`), so where both miss, the file asks NuGet
  (`dotnet nuget locals global-packages --list`, from its own folder) and looks there. Each is used only at
  exactly the version that wrote the report. When none is there it says where it looked, exits 1, and prints
  the `dnx` line for that version.
- **What it needs.** The .NET 10 SDK. The first run compiles it, in a few seconds; later runs start at once.
- **Keep `--file`.** From a folder holding a project, a bare `dotnet run query.cs` runs that project and
  hands it `query.cs` as an argument.
- **A `global.json` pinning an older SDK** stops any `dotnet run` under it. Run from outside with full
  paths: `cd / && dotnet run --file /path/to/Reports/query.cs -- summary /path/to/Reports`.
- **A repository's build settings do not reach it.** A file-based app takes the `Directory.Build.props`
  and `Directory.Packages.props` above it; `query.cs` overrides what would break it or print into its
  answer: native AOT (which fetches a package), a pinned `TargetFramework`, warnings as errors, analyzers,
  NuGet audit. A `Directory.Build.targets` would come after all of that, so `query.cs` imports none.
- **Never where a project would compile it.** A C# project compiles every `.cs` file below it except under
  `bin`, `obj` and a folder whose name starts with a dot (the SDK's default items leave `**/.*/**` out), and
  the file's `#:` directives are an error there, so `query.cs` is not written into such a folder unless that
  project already leaves it out (default compile items off, or a `Compile Remove` of that folder, with no `**`
  glob of its own reaching below its folder). The run records an `OptionNotApplied` diagnostic instead. The
  default reports folder, under `bin/`, is always fine, and so is a dot-folder such as `.logs/kronikol/`.
- **A `query.cs` Kronikol did not write, or cannot read, is left alone.** Like `CLAUDE.md`, the file belongs to the directory
  rather than the run: it is not in `Run.json` and is never moved into `runs/`. Retained runs are queried
  through the top-level one: `dotnet run --file query.cs -- failures . --run last-failed`.

On a machine without the .NET 10 SDK neither the tool nor `query.cs` can run, and the skill's
`scripts/query.py` answers a smaller set of commands under Python.

`<report>` may be the file or a directory holding one. Given a directory with several reports, the tool
lists them and stops rather than guessing which you meant. Each line names a report with its size and, from the
`Run.json` its run wrote beside it, its suite and how many of its scenarios failed (4.19.7), so the legs
of a matrix's download can be told apart; a merged report has no `Run.json`, and its line is the path and size.
Past twenty reports it lists the first twenty and says how many more there are (4.20.6; before, the
list stopped at twenty without a word).

From 4.30.0 a directory lookup takes a `TestRunReport.krkl` as it takes a `TestRunReport.json`: every `*.krkl` and
every `*TestRunReport.json` under it, `runs/`, `baseline/` and (since 5.28.2) `attachments/` left out. A folder holding a report written
both ways is one report: the one its `Run.json` lists (5.2.7; a copy or a download of the artifacts scrambles the
files' times), else the newer of the two, and a line on stderr says which
(`Reports holds TestRunReport.krkl and TestRunReport.json: reading TestRunReport.krkl, the one its Run.json lists.`).

### Compressed reports: `TestRunReport.krkl` (4.30.0)

From 4.30.0 every reader of a report data file, `kronikol query` (its `diff` included), `kronikol ctrf`,
`kronikol card` (5.21.0), `kronikol decode`, `kronikol history gate` and `history import`, and `kronikol merge`,
tells the file's form from its first bytes, whatever its name:

- Kronikol's compressed report, `TestRunReport.krkl`: a 24-byte marker that names the file as Kronikol's and gives
  the length of its JSON, then one zstd frame;
- a bare zstd frame, as the `zstd` tool writes one;
- gzip, the form Kronikol4J will write;
- JSON, with or without a UTF-8 byte order mark, as every report written so far.

Anything else is refused, and the message names the forms; from 5.6.0 `kronikol decode` also takes a report page
([below](#a-report-page-560)). A run writes `TestRunReport.krkl` from 4.32.0 with `CompressTestRunReport = true`,
the default from 5.0.0; the readers came first, so that every tool that may meet the file could read it.

A compressed report is decoded once per command, as it is scanned, and every payload is read from that copy: held in
memory up to 256 MiB of JSON, and above that in a temporary file that is deleted when the command ends. A file
replaced after the scan therefore changes no answer. A file that would decode to more than 4 GiB is refused, before
anything is decoded when its marker says so, and a damaged or truncated file is one error, exit 1, from every command:

```
Could not read Reports/TestRunReport.krkl: it is damaged or truncated: its zstd frame does not decode (…)
```

A container written by a newer Kronikol is refused with its version named and `Upgrade Kronikol.Tool.`, and a
`formatVersion` the tool does not know is sent to an upgrade as before. `formatVersion` 3, the JSON a compressed
file holds, whose keys that hold nothing may be left out, is read everywhere. The skill's `scripts/query.py` reads
gzip on any Python and zstd from Python 3.14, whose standard library has it; an older Python is told to use the tool
or `query.cs`. `kronikol decode` (below) writes the JSON out for a script that needs the JSON itself.

> **Using it from an AI agent?** See [Using it from an AI agent](#using-it-from-an-ai-agent) at the
> bottom — there is a skill that teaches the whole workflow, and updating
> [AI-Integration-Prompt](AI-Integration-Prompt) matters too.

---

## The idea

A report is four layers, and only one of them is large:

| Layer | Share of the file |
|---|---|
| Narrative — features, scenarios, steps, assertions | **0.4%** |
| Topology — who called whom, in what order, with what status | ~1% |
| Artifacts — attachments, diagnostics | ~0.2% |
| **Payloads — bodies and headers** | **~90%** |

Every command prints the first three freely and, where a payload would go, prints a pointer instead:

```
i12-i39  redis GET myDotnetService:v1:location*  ×28  b:4bdea521 2.7 KB
```

That says something exists, how big it is, that it occurred 28 times, and exactly what to ask for to see
it. Nothing is silently omitted — silent omission is what sends a reader back to `cat`.

Payloads are not hidden. A body is very often *the* answer, because it is where a wrong number actually
comes from. The discipline is to reach one deliberately, by address, rather than sweeping all of them
into view on the way past.

### Aggregate before you fetch

When the question is about a field across many calls — "what did `$.status` ever hold?", "did any item
have a negative price?" — the `values` command answers it in one shot, reading every body internally and
printing only distinct values with counts and addresses. Reach for `http`/`body` only when one specific
payload matters; reach for `values` when the answer is spread across many.

---

## Addressing

| Thing | Address | Notes |
|---|---|---|
| scenario | `s3` | ordinal in file order |
| interaction | `s3/i47` | ordinal within the scenario, in capture order |
| step | `s3/2`, `s3/b0` | the `stepPath` the report carries; `b` prefixes a background step |
| assertion / sub-step | `s3/2.1` | dotted path beneath its step |
| body | `b:4bdea521` | first 8 hex of SHA-1 of the content |
| diagram | `s3/d0` | |
| note within a diagram | `s3/d0/n12` | |
| scenario across runs | `sid:1a2b3c4d5e6f7a8b` | its `stableId`, as `steps` prints it. Since 3.5.0 |
| scenario by its test id | `id:0-1287` | the id its test framework or host gave it, matched exactly; unique within one run. Since 5.23.0 |

Since **3.5.0** every address the tool prints is an address the tool takes, and means the same thing
coming back as it did going out. Three things used to break that.

A **step path was parsed and discarded**, so `steps s0/99` returned the whole of `s0` — a path that
exists nowhere in the scenario and a real one produced the same confident answer. A step path now scopes
`steps`, `assertions`, `flow`, `interactions` and `values` (and `attachments`, from 4.28.0), and it covers
**that step and everything under it**: the addresses `failures` prints are frequently the parent of the assertion that actually
failed, so exact-match would be wrong in the common case rather than in the corner. `--step` follows the
same rule, so `flow s3/2` and `flow s3 --step 2` are one question.

A **`stableId` was an address no verb would take**, although it is the identity this page tells you to
use across runs and the one `diff`'s own refusal message hands back. `sid:` in front of it is required
rather than optional: `diff` decides whether its second positional is an address or a report *file* by
asking this grammar, and a bare sixteen-hex form would capture hash-named artifact paths. Several
scenarios can share one id — a repeated `[Theory]` row, the same `Examples:` row in two blocks, a retry —
so an ambiguous one is reported with the ordinals that resolve it rather than resolved to the first.

Since **5.23.0** a scenario is also addressed by **the id its test framework or host gave it**, `id:<test id>`:
the key a host that wrote its own tests already holds, where an ordinal is known only after a listing and two
tests with one name share a `stableId`. Everything after `id:` is the id, matched exactly, case and all, because
ids are free text: NUnit's `0-1287`, a GUID, MSTest's `Class.Method`, or a Kronikol4J run's JUnit id such as
`[engine:junit-jupiter]/[class:shop.OrdersTest]/[method:listsOrders()]`, which holds `/` and `:`. So `id:` has no
child forms: a call or a diagram is reached through the `sN` every answer prints, or by giving `id:` to the verb
that lists them (`interactions id:0-1287`). An id is unique within one run and means nothing in another (`sid:` is
the cross-run key). A merged report is the exception: `kronikol merge` renames the later of two colliding ids to
`<id>#N`, and the refusal for the id as the framework wrote it names the renamed ones; a scenario that ran in two
shards keeps its id twice, and is refused with both listed. A host checks its own run's report, whose ids are as
its framework minted them. `--json` carries the `id` on every scenario row, on `summary`'s `failed` items, on
`failures` and `repro` items and on `Failures.jsonl`'s failure lines; it is `null` only where the report holds an
empty one.

Also since 5.23.0, **every verb that takes a scenario takes all three forms**. `services`, `parties` and `values`
refused `sid:`, and `compare` read both of its addresses as ordinals, so a `sid:` scenario in the report was "not in
this report" and `compare s0/i0 s1` compared `s0` with nothing said. A call, diagram or note address given to a
verb that answers for a scenario is refused, naming the verb that reads it, where it used to be read as its
scenario: `steps s0/i3` answered for all of `s0`.

**Three listings took an address and ignored it**, so an agent that had narrowed to one scenario got the
whole run back with nothing saying otherwise. `failures` and `scenarios` now scope to it (with a `!` line
when the address named a step, because those two answer per scenario); `summary` has no per-scenario form
and refuses, naming the verbs that do; `annotations` are recorded per scenario and refuse a step path.
`grep`'s positional is a search term, not an address, so one pasted there is still searched for literally
— and the miss says so, instead of reading as proof the scenario is absent.

`trace` takes the ellipsised header it prints (`trace c90a1912…`) and, since 3.5.0, a **span id** — the
16-hex value `http` prints beside the trace id, which nothing accepted before. There is no per-span view,
so it resolves to the trace that span belongs to and says so.

Ordinals are deterministic for a given file but mean nothing in another run. Across runs use
`sid:<stableId>` (printed by `steps`) and `b:` hashes — both survive a re-run, and since Kronikol 3.0.47
`stableId` distinguishes one row of a scenario outline from another, and a Reqnroll row named from its values
(5.4.3) keeps the id its title gave it. Since 3.1.0 it is also scoped to the
test suite, so two suites that name a feature and a scenario the same way no longer mint the same id when
their reports are combined — which also means an id recorded before 3.1.0 does not match the same
scenario's id after it. See [Generated-Reports](Generated-Reports#key-fields).

Two identical bodies share one `b:` address. Having read it once, you have read every occurrence.

Since 3.1.0 `http` and `body` each take **either** kind — `body s3/i47` is the payload that call carried,
`http b:4bdea521` names the calls carrying that payload — because both are addresses a listing hands you
and neither announces which verb it belongs to.

A listing folds a request and the response that answered it into one row, under the **request's**
address. A response therefore has an address of its own that appears in no listing, and that is the
address a content lookup resolves to. Both ends say so now: `http s3/i47` prints a `response s3/i50`
line (and a response prints `answers s3/i47`), and an occurrence list marks it —
`s3/i50  (the response to s3/i47)`. Before 3.1.0 the two address spaces never met, so a body the listing
showed beside `s3/i47` reported itself as living at `s3/i50`, which no command had ever printed.

---

## Budget and truncation

Every command writes under a byte budget, default 6000, and **every truncation announces itself** with
the exact flags that resume:

```
calls: 1-24 of 127 · next: --service redis --offset 24
```

If you did not see a footer like that, you saw everything.

| Flag | Effect |
|---|---|
| `--max-bytes N` | the budget; `0` removes it |
| `--offset N` | resume a truncated listing |
| `--limit N` | cap rows |
| `--count` | print how many matched and nothing else, on every verb that counts something (not `http`, `body`, `note`, `diagram`, `steps` or `compare`) |
| `--out FILE` | write the answer to a file and print one line, instead of printing it |
| `--json` | one JSON envelope instead of text, on the listing verbs |

Prefer **filtering harder** to paging. `--service`, `--status 5xx`, `--step`, `--grep` and `--group` all
cut more than `--offset` does — on the verbs that read them.

**Every verb caps its page**, and since **3.5.0** it says when the cap was lower than the `--limit` you
asked for:

```
! --limit 50 is above this verb's ceiling of 25 failures a page — showing 25; follow `next:` for the rest
```

Advance by what was shown, not by what you asked for. Before 3.5.0 the cap was silent, so a walk that
stepped by its own `--limit` skipped every row between the ceiling and that number — the same silent skip
the footer exists to prevent, arriving through the flag instead. The `next:` offset has always been the
page that was actually shown, and it now carries **`--max-bytes`** as well: the budget decides how many
rows fit, so a pointer that dropped it resumed a walk other than the one it came from.

**`--out` with a path that is not a path is an error, not a crash (3.5.0).** `--out ""` reached
`File.WriteAllText` and threw, which came back as a stack trace and a CLR exit code outside the 0-255
range a shell can read — from the flag whose whole purpose is to keep a large answer out of your context.
Six writes of a caller-supplied path existed across `query`, `merge` and `export`, and only two were
guarded at all. All six now report the same sentence and exit 1.

**Flags are per-verb (3.1.0).** Only `--max-bytes` and `--out` are read by every verb. A flag a verb does
not read is refused, naming the flag, the verbs that do read it, and what this one accepts. Until 3.1.0
every flag was accepted by every verb and silently discarded, so `kronikol query failures <report>
--service payments` printed every failure in the report under a filter that had never run — which reads
exactly like "nothing payments did broke a test". The distinction to hold on to is that some flags filter
**scenarios** (`--result`, `--feature`, `--tag`, `--slower-than`) and others filter **calls**
(`--service`, `--status`, `--method`, `--step`); `--grep` exists on both and matches a scenario name on
one and a URI on the other.

**`--out` works on every verb**, not only the four that hand back a payload, and it **lifts the byte
budget**: a file is not a context window, so `--out` means "all of it, saved". `http`, `body`, `note` and
`diagram` write the payload itself; every other verb writes what it would have printed. Either way stdout
gets one line — `wrote 64 KB -> C:\reports\answer.json` — which is what makes it cheap.

**`--sort` is refused where it would do nothing.** Only `services` and `interactions --group-by` order
their rows; everywhere else the order is the report's own. Passing `--sort` to any other verb is an error
rather than a flag quietly discarded, because a listing that looks sorted and is not is worse than one
that refuses.

### When a page has nothing on it

Three endings, told apart:

```
scenarios: 21-40 of 127 · next: --offset 40        more to come
127 scenarios                                       that was all of it
scenarios: 41-127 of 127                            that was all of it, reached by paging
scenarios: nothing at --offset 900 · 127 scenarios in total
calls: nothing fits — row 1 is larger than 200 bytes · raise with --max-bytes
```

A `next:` appears only when there is a next page. Before 3.1.0 the last two cases printed
`next: --offset {the offset you just used}`, which a human shrugs at and a script follows forever.

**Row ceilings.** `--limit` is honoured only up to a per-verb ceiling; a larger value is silently capped.
`failures` prints at most 25 scenarios per page; `interactions` rows and `values` rows stop at 120;
everything else that pages stops at 200 (`scenarios`, `assertions`, `grep` with and without `--number`,
`diff` rows, `--group-by` buckets, `interactions --group` groups, and the fan-out of a `--path` with
`[*]`). Nothing is lost: the footer still reports the true total and the `--offset` that resumes, but a
`--limit 500` will not print 500 rows in one call.

---

## `--json`

Text is the default and is what to read in a terminal: the same answer as JSON costs roughly twice the
tokens, in keys and punctuation nobody reads. `--json` is for scripts, and for the MCP wrapper that hands
structure to a caller who never sees the terminal.

It is accepted on **`summary`, `scenarios`, `services`, `parties`, `sizes`, `failures`, `repro`, `attachments`, `assertions`,
`interactions`, `diff` and `history`**. Every other verb refuses it with exit 2: a step tree, a payload and a chronology are shaped for
a reader, and an object form of them would be either an array of rendered strings or a second data model
to keep in step with the first.

One object, one line:

```jsonc
{
  "formatVersion": 1,                    // check this before anything else
  "command": "scenarios",
  "report": "C:\\build\\Reports\\TestRunReport.json",   // the file that was resolved and read
  "kronikolVersion": "3.1.0",            // null on an older or hand-written report, never absent
  "notes": ["! mergeable-format report"],
  "items": [ /* one object per row */ ],
  "total": 127,                          // the whole listing, not this page; null when the verb does not page
  "truncated": null,                     // or {"limitBytes": 6000, "droppedItems": 14}
  "next": ["query","scenarios","C:\\build\\Reports\\TestRunReport.json","--result","Failed","--json","--limit","20","--offset","20"]
}
```

- **`notes`** carries every `!` caveat and every sentence that stands in for an empty result. `services`
  answering "no services were called" is a note beside an empty `items`, not an empty array on its own —
  absence is the answer that verb exists to give, and an array cannot say it.
- **`next`** is the **whole next command as an argument vector** — verb, report, every address and
  filter, the page size and the new offset — or `null` when there is no next page. Pass its elements
  straight to the tool: no splitting, no unquoting, and nothing to remember about the call being
  resumed. It is an array rather than a string because a filter value can contain a space (a service
  genuinely called `Dessert Provider`), and no quoting convention survives a consumer that splits on
  whitespace. It always carries `--json`, and it is never the offset you just used.

  The text footer's `next:` is the other half of the same tokens, rendered for a human to paste — quoted
  where a value needs it, and still only the flags to append to the command you already ran.
- **`total`** is the size of the whole listing rather than of this page, and is **always present** —
  `null` on the verbs that do not page (`summary`, and `diff` between two runs). `kronikolVersion` is
  present-and-null for the same reason: a consumer that has to branch on whether a key *exists* cannot
  tell "this verb has no total" from "an older tool that never wrote one".
- **`truncated`** is `null` when nothing was dropped and an object when the budget cut the listing short:
  `{"limitBytes": 6000, "droppedItems": 14}`. A bare `true` tells a consumer that rows went missing and
  never how many, which is the silent-skip problem re-encoded as a boolean rather than fixed. The
  envelope is one well-formed object either way: items are costed and appended whole, because half a
  serialized row is not JSON.
- **`--count`** replaces `items` and `total` with `count`.
- **`--json --out FILE`** writes the envelope to the file, unbudgeted, and prints one line.
- **A failure is an envelope too.** The prose still goes to stderr, unchanged, and stdout gets one object
  with the same keys — `items` empty, `total`, `truncated` and `next` null — plus an `error` member:

  ```jsonc
  {
    "formatVersion": 1,
    "command": "scenarios",
    "report": "C:\\build\\Reports\\TestRunReport.json",
    "kronikolVersion": "3.1.0",
    "notes": [], "items": [], "total": null, "truncated": null, "next": null,
    "error": {
      "exitCode": 2,
      "message": "scenarios lists rows in the report's own order and cannot sort them.",
      "hint": "Only `services --sort calls|duration|bytes|errors` and `interactions --group-by … --sort calls|duration|bytes|errors` order their rows.",
      "kind": "usage"
    }
  }
  ```

  `message` is the refusal's first line and `hint` is everything else stderr said — the remediation
  half, which is the part a caller can act on. Since **5.25.0** `kind` says what the refusal was, so a program
  branches on it rather than on the prose: `usage` (the command was used wrongly), `notFound` (a well-formed name the report does not hold), `ambiguous` (a name several things answer to), `noReport` (no report where one was named, or a file that is not one), `unsupported` (the report or environment cannot answer: history off, a report written before what the verb reads), `unreadable` and `writeFailed`. Every refusal names its kind; one that names none takes its
  exit code's, `usage` for 2 and `unreadable` for 1, and `--describe` lists them as `errorKinds`. Before 5.25.0 the
  message was the first line stderr said, which could be a line said on the way, such as which of two reports in a
  folder was read. The `error` key is present only on a failure, so its
  presence is the check; `report` and `kronikolVersion` are filled in when the tool got far enough to
  resolve and read the file and null when it did not. A wrapper asking for `--json` therefore parses JSON
  on both paths, which is precisely the case a machine channel exists to handle — including when the
  failure is the argument parse itself, since `--json` is looked for before anything is parsed.

Row ceilings still apply, so `total` can exceed what one page returns whatever `--limit` says.

### Verb-specific members

`summary` and `diff` are not lists, so they carry named members beside `items`:

| Verb | `items` | Also |
|---|---|---|
| `summary` | one row per feature (`feature`, `total`, `passed`, `failed`, and from 4.7.0 `skipped` and `bypassed`; `passed` counts the scenarios that passed, 4.6.2+, where it counted every one that did not fail; from 5.2.6 the counts are of tests, and a feature with a scenario that is not a test adds `notATest`) | `run` (file, size, from 4.30.0 `jsonBytes`, the JSON the file holds, times, counts, `ci`), `failed` (up to ten), `failedTotal`, `slowest` (from 4.8.0 an item carries `warmUpSeconds` when it has one, and the list is ordered by `durationSeconds - warmUpSeconds`), `warmUp` (4.8.0, when the run marked any: `seconds`, `scenarios`, `calls`, and `largest` with its `address`, `warmUpSeconds` and `durationSeconds`), `diagnostics` |
| `scenarios` | address, `id` (5.23.0: the scenario's own, which `id:` takes), stableId, feature, scenario, result, failed, durationSeconds, interactions (the records, two for an answered call), errorMessage, attempt, tags (the scenario's tags, its feature's first; `labels` and `categories` before 5.0.0), exampleValues, from 5.2.6 `notATest` on a scenario that is not a test, and from 5.23.0 `calls` (requests, as the text row counts them), `diagrams` (how many the data file holds), `sourceFile`, `sourceLine`, `rule`, `isHappyPath` and `featureSourceFile`: every fact the engine holds about a scenario except its step tree, calls, notes and attachments, which their verbs list, and its stack trace, which `failures` and `repro` read as `thrownAt` | — |
| `failures` | the `Failures.jsonl` shape: address, `id` (5.23.0), stableId, feature, scenario, exampleValues, durationSeconds, errorMessage, deepLink, sourceFile, sourceLine, `thrownAt` (`{ method, file, line }` or null), `testName`, `rerun`, `failingSteps[]` (each with its `calls[]` and, from 4.24.0, the `attachments[]` that step made; from 4.28.0 `callsTotal` and `attachmentsTotal`; from 5.29.4 `stillRunning`), attachments, and from 4.28.0 `attachmentsTotal` and `stepAttachmentsTotal` | — |
| `attachments` (4.28.0) | name, path, step (the step's address, null for the scenario's own) | — |
| `repro` | address, `id` (5.23.0), stableId, feature, scenario, result, `thrownAt`, `testName`, `rerun` (null when no frame names a test) | — |
| `services` | service, calls, errors, bytes, medianMs, maxMs, totalMs, `statuses` as a map; `id` and `kind` on a report that declares its parties (5.14.0), where `id` is the party's declared id and not a scenario's | — |
| `parties` (5.14.0) | party, id (the party's declared id, not a scenario's), kind, kindSource, callsMade, callsReceived, `doubleCalls` (5.15.0), note | — |
| `sizes` (4.27.0) | one row per part: `part`, `storedBytes`, `decodedBytes`; `emptyKeyBytes` on `steps`; `count`, `distinct` and `distinctDecodedBytes` on `bodies` | `totals` (`file`, `bytesOnDisk`, from 4.30.0 `jsonBytes`, `decodedBytes`, `formatVersion`, `compressedPayloads`; 4.27.0 to 4.29.0 wrote it as a second `report` member, beside the envelope's own, so a parser kept one or the other), `largestScenarios` (`address`, `feature`, `scenario`, `storedBytes`, `decodedBytes`), `largestScenariosTotal` (4.31.0: how many scenarios the ten are taken from) |
| `interactions` | address, scenario, service, `caller` (5.19.0: who made the call, null when the record names nobody), `origin` and `cause` (5.20.0: who made it as a role, and why), method, uri, summary, status, durationMs, stepPath, `request`/`response` body hash and length, and `warmUp` on a marked call (4.8.0) | — |
| `interactions --group` | address, service, summary, count, bodyHash, bodyLength | — |
| `interactions --group-by` | `key` as an object of the dimensions asked for, calls, errors, medianMs, maxMs, bodies, and from 4.27.0 bytes | — |
| `assertions` | address, scenario, path, text, passed, message, sourceFile, sourceLine | — |
| `diff` (two runs) | one row per change: `kind` (`broke`, `new`, `fixed`, `slower`, `gone`), address, stableId, scenario, result, errorMessage, beforeSeconds, afterSeconds | `left`, `right` (each report with its counts), `tracking` |
| `diff` (two bodies) | `kind` (`changed`, `added`, `removed`, `retyped`, `length`, `reordered`, `line`, `elided`), path, before, after | `byteIdentical` when the two hashes match |

`failures` deliberately reuses the field names the run already wrote into `Failures.jsonl`: one concept
should not reach a consumer under two vocabularies depending on where it read it. The two are not the
same document — `Failures.jsonl` opens with a header line carrying the run's `kronikolVersion`, `suite`
and the scenario denominator, and the envelope says those in `report`, `kronikolVersion` and `total` —
but a row means the same thing in both.

**No listing verb ever puts a payload in its envelope.** That is the same invariant the text output has,
and it is asserted separately for JSON because a projector is exactly how it would be broken by accident.

---

## Commands

### Overview

#### `summary <report>`

The run header, per-feature results, the failures, the slowest scenarios, and a diagnostics roll-up.
Always the first command.

```
TestRunReport.json  10.4 MB  Kronikol 3.0.47
2026-08-23T09:14:02Z → 2026-08-23T09:19:41Z
19 scenarios · 1 failed · 1202 interactions · 90 distinct bodies

Orders     11 passed, 1 FAILED
Catalogue   7 passed

Failed:
  s12  Checkout fails on a wrong total  — Assert.Equal() Failure
  → failures
```

For a compressed report (4.30.0) the first line gives the size on disk and the size of the JSON the file holds,
`TestRunReport.krkl  476.9 KB on disk, 6006.2 KB as JSON`, and `--json` carries the second as `run.jsonBytes`, which for a JSON file is the file's own size.

A feature's line counts its scenarios by result: `passed`, then `skipped` (skipped after a failure included)
and `bypassed` when there are any, then `FAILED`, as in `Orders  9 passed, 1 skipped, 1 bypassed, 1 FAILED`
(4.6.2+; before, every scenario that did not fail was counted as passed).

The Slowest list ranks each scenario by its own time. When the run marked a first-call warm-up (4.8.0, see
[Why is my first scenario slow?](Why-Is-My-First-Scenario-Slow)) its heading says the warm-up is left out, and a line under it says
where the warm-up went. On BreakfastProvider's xUnit lane of 2026-10-05:

```
Slowest, first-call warm-up left out:
  s100  1.23s  Valid order should be created and an event published
  s109  1.13s  Outbox message should transition to failed after exhausting retries
  s101  0.94s  Creating an order should produce an audit log entry and events
First-call warm-up: 2.65s in 7 scenarios; the most in s49, 1.19s of its 1.27s (flow s49)
```

By wall time the list opened with s49 at 1.27 s, three first calls and almost nothing else. A run with no mark
prints `Slowest:` and ranks by wall time, as before.

On CI a `run:` line appears above the counts, and it is what tells two downloaded artifacts apart:

```
run: main @abc1234  acme/shop  GitHubActions #412  attempt 2
```

`attempt` is printed only past the first, because that is the case worth seeing: **a provider's run id
does not change when a run is re-run** (GitHub's own reference is explicit that `GITHUB_RUN_ID` "does
not change if you re-run"), so without the attempt a retry and the run it retried are the same run.
Re-running a failed job until it passes is precisely how a flake would otherwise vanish from the record.
Under `--json` the whole identity is in `run.ci`: `provider`, `branch`, `commit`, `repository`, `build`,
`runId` and `runAttempt`. `runAttempt` is null off GitHub Actions — Azure DevOps exposes no equivalent
variable, and a null is honest where a guess would not be.

#### `scenarios <report> [flags]`

| Flag | Effect |
|---|---|
| `--result Failed` | filter on execution result |
| `--feature X` | substring match on feature name |
| `--tag T` | keeps the scenarios that carry a tag containing `T`, ignoring case, their feature's tags included (5.0.0), and Happy Path for a happy path, as the report's Tags row shows it (5.2.7; before, `--tag "Happy Path"` listed nothing on a file written by 5.0.0). A 4.x file's Happy Path label reads as the happy path, not as a tag. `--label` is the same flag under its name before 5.0.0, when it matched labels, categories and feature labels |
| `--grep T` | substring match on scenario name |
| `--slower-than 5` | seconds of the scenario's own time: from 4.8.0 a marked first-call warm-up is left out. From 4.16.3 a note counts the scenarios that took as long only with their warm-up, a marked scenario's row ends `  0.6s warm-up` (its time is wall time), and its `--json` item carries `warmUpSeconds` |

#### `services <report> [s3] [--sort duration\|bytes\|errors]`

Per service: calls, errors, bytes, median and max duration, status mix. Scoped to one scenario when given
an address. Each call is timed once, from whichever of its two records carries its time; before 4.7.3
the table read the response's alone, so a call recorded as one record (which the
[NDJSON ingest feed](Ingesting-External-Captures) allows) took no time here. `--sort duration` orders by
each service's total time, where `interactions --group-by … --sort duration` orders by the median.

The status mix names a service's four commonest statuses. From 4.31.0 a service with more ends it with `+N more`,
and a line under the table says that `services --json`, whose `statuses` is the whole map, lists every status.

**The only command that answers a negative question.** A service that is not in the table was never
called, and establishing that costs no payload at all:

```
service                  calls errors     bytes      p50      max  statuses
redis                      412      0    1.2 MB     2 ms    31 ms  OK×412
payments                     6      1   14.2 KB   240 ms   2.1 s   OK×5 InternalServerError×1
```

On a report that declares its parties (5.14.0, [[Report Configuration › Parties|Report-Configuration#parties]]),
`services` gains each service's `id` and `kind` before its statuses, and a report that declares nothing prints the
table as before, byte for byte:

```
service                  calls errors     bytes      p50      max  id                   kind       statuses
Breakfast Provider           2      0       0 B    42 ms    42 ms  breakfast-provider   underTest  OK×2
Cow Service                  2      0       0 B    40 ms    40 ms  -                    double     OK×2
Pantry DB                    1      0       0 B    40 ms    40 ms  -                    real       OK×1
```

`summary` says which service the run was about, under its header: `service: breakfast-provider  under test: Breakfast
Provider`, and `summary --json` carries it as `run.serviceId`.

#### `parties <report> [s3] [--kind double]` (5.14.0)

Who each party is: the test, the service under test, the real thing or a test double. One row per name the calls carry,
with its kind, how the kind is known (`declared`, `observed` or `inferred`, see
[[Report Configuration › Parties|Report-Configuration#parties]]), the calls it made and received, and its id and note.
Scoped to one scenario's calls when given an address; `--kind` keeps the parties of one kind, ignoring case. At run
scope it reads the calls made outside every scenario too, the report's `background` block, as the run did when it
resolved the table (5.16.0; until then a party only the background called was left out).

```
party                    kind       how        made received  id · note
Breakfast Provider       underTest  inferred      3        2  breakfast-provider
Caller                   test       inferred      2        0
Cow Service              double     declared      0        2  WireMock stub
Pantry DB                real       declared      0        1  Testcontainers
4 parties
```

Ask it before reading a call as the real service's answer: a `double` answered in its place.

From 5.15.0 a capturer can mark each call a test double answered (`testDouble`,
[[Ingesting External Captures|Ingesting-External-Captures#the-interaction-format]]). The tracking handler marks the
calls a stub at the end of its chain answered (5.16.0), or every call it tracks when its `TestDouble` option names a
double (5.32.0). A party every call to which is
marked is a `double`, `observed`. One only some of whose calls are marked keeps its kind, and `--json` counts the
marked calls as `doubleCalls`. Marked calls to a party declared `real` are a `PartyDeclarationConflict`.

A report that declares nothing, any report written before 5.14.0 among them, gets the table inferred from its calls,
and the footer says so. What the inference cannot tell stays `unknown`:

```
party                    kind       how        made received  id · note
Breakfast Provider       underTest  inferred      3        2
Caller                   test       inferred      2        0
Cow Service              unknown    -             0        2
Pantry DB                unknown    -             0        1
2 parties of unknown kind: declare them in Parties or .kronikol/parties.json · the report declares nothing, so this table is inferred from the calls
```

The checks a declaring run records as diagnostics are printed here as notes instead, so a run that declares nothing
still hears that its service's calls carry the test's name.

#### `sizes <report>` (4.27.0)

What fills the report file, for a report that has outgrown a limit: GitHub's 100 MiB per file, which stops a Pages
publish, an artifact quota, or a browser. It prints the file's bytes on disk and decoded, one row per part, stored
and decoded, with its share of the decoded total, and the ten largest scenarios with their addresses.

```
TestRunReport.json: 6,150,370 bytes on disk, 7,607,997 decoded · formatVersion 2 · 49 payloads stored compressed
part                          stored       decoded  share
steps                        780,053       780,053  10.3%  435,961 of them keys holding null or nothing
calls                      1,878,651     1,878,651  24.7%  everything in a call but its body
bodies                       483,026     1,013,243  13.3%  1,660 bodies, 942 distinct: 860,516 decoded
diagrams                     684,972     1,615,443  21.2%
annotations                    3,179         3,179   0.0%
internal-flow segments             0             0   0.0%
whole-test flow                    0             0   0.0%
whitespace                 2,168,568     2,165,507  28.5%  outside strings
other                        151,921       151,921   2.0%

The 10 largest of 187 scenarios, decoded:
s101         428,368   5.6%  Orders Breakfast Order Feature / Creating An Order Should Write An Outbox Message That Get…
s14          347,462   4.6%  Audit Logs Retrieval Feature / Creating An Order Should Produce A Retrievable Audit Log En…
```

That is a report of BreakfastProvider's LightBDD lane, written by Kronikol 4.9.1. Every byte of the file is in exactly
one part, so the stored column adds up to the file:

- **`steps`**: the step trees, `steps` and `backgroundSteps` at every depth, with how many of their bytes are keys
  whose value is null, an empty array or an empty object.
- **`calls`**: everything in a call but its body (the method, URI, headers, status, timings, ids), and the rest of
  the `background` section.
- **`bodies`**: each call's `content`, with how many bodies there are and how many distinct ones, counted once each.
- **`diagrams`**: each scenario's diagram sources.
- **`annotations`**, and a mergeable file's **`internal-flow segments`** and **`whole-test flow`**.
- **`whitespace`**: the indentation and line breaks outside strings.
- **`other`**: everything else, the run's header and each scenario's own fields among it.

A payload stored compressed (`{"$h","$n","$z"}`, on by default since 4.0.0) is charged what it stores, and decodes to
what it would take written as a string, so the decoded column adds up to the file the same run writes with
`CompressTestRunReportPayloads` off. A scenario is ranked by its decoded bytes. To find the calls that carry the most,
follow it with `interactions --group-by service,path --sort bytes`.

For a compressed report (4.30.0) the parts divide the JSON the file holds, decoded once as it was scanned, so the
stored column adds up to that JSON, which the first line gives beside the size on disk:

```
TestRunReport.krkl: 488,340 bytes on disk, 6,150,370 as JSON, 7,607,997 decoded · formatVersion 2 · 49 payloads stored compressed
part                          stored       decoded  share
steps                        780,053       780,053  10.3%  435,961 of them keys holding null or nothing
calls                      1,878,651     1,878,651  24.7%  everything in a call but its body
bodies                       483,026     1,013,243  13.3%  1,660 bodies, 942 distinct: 860,516 decoded
diagrams                     684,972     1,615,443  21.2%
annotations                    3,179         3,179   0.0%
internal-flow segments             0             0   0.0%
whole-test flow                    0             0   0.0%
whitespace                 2,168,568     2,165,507  28.5%  outside strings
other                        151,921       151,921   2.0%
```

Two kinds of decoding meet in that line: *as JSON* is the container undone, and *decoded* is that JSON with every `$z`
payload inflated as well. `--json` carries the first as `totals.jsonBytes`.

### Narrative

#### `failures <report>`

For each failing scenario: the error, the failing step in context, its assertions with their messages and
`file:line`, the calls that happened inside that step, what that step attached (under it; from 4.26.4 a link is
printed as it is), and the scenario's own attachments. A screenshot a hook took (Playwright's own on failure, a
fixture's) is one of the scenario's, or with `--include-hooks` on its hook step, where `Failures.md`, `steps` and
`attachments` list it. Usually the entire answer.

From 4.28.0 a list of more than six attachments, the scenario's own or a failing step's, keeps its first entry and
its last five, and prints one line in place of the rest: how many, their names (in the order each first appears, a
repeated name once with ×N, whole names while they fit in a hundred characters), and the view that lists every one,
`attachments s12` or, for a step's list, `attachments s12/2`. Both ends, because Playwright attaches its failure
screenshot, video, error context and trace when the test ends, after everything the test attached itself, and an
after-hook's screenshot comes last the same way. Attachments on the steps that did not fail are not listed but
counted, `… 9 more attachment(s) on other steps (…): attachments s12`, and a step's calls past the sixth end with
`… N more call(s): flow s12/2`. Before 4.28.0 the scenario's list kept its first four and said nothing of the rest,
and from 4.26.4 a failing step's kept its first six with a line naming `steps`. `--json` carries the entries the text
prints, with a total beside each capped list (`attachmentsTotal`, `stepAttachmentsTotal`, and on a failing step
`attachmentsTotal` and `callsTotal`).

From 5.29.4, where a scenario failed and no step is marked failed, `failures` and `Failures.md` list a step with no
result in place of a failing step, `? s3/1  name  (no result: still running when the report was written)`, and
`**Still running when the report was written**` in the digest. In `--json` and `Failures.jsonl` each entry of
`failingSteps` says which it is, in `stillRunning`. Where none of a failed scenario's steps has a result, as a capture
need not say, it reads `no step is marked failed: none of its steps carries a result`.

```
s12  Orders › Checkout fails on a wrong total
  thrown at Orders.Tests.CheckoutTests.Fails_on_a_wrong_total() — C:\src\Orders.Tests\CheckoutTests.cs:142
  rerun: dotnet test --filter "FullyQualifiedName~Orders.Tests.CheckoutTests.Fails_on_a_wrong_total"
  open: TestRunReport.html#sid-6b1f0c2d3a4b5c6d
  Assert.Equal() Failure
  ✗ s12/2  Then the total is right
      Expected 4173 but found 3902
      at OverviewTests.cs:142
      2 calls in this step:
        s12/i8   payments  POST /charge  → 500 card declined
        s12/i10  api       GET /order/9
  attachment: basket.png → C:\src\Orders.Tests\Reports\attachments\basket.png
  … 3 more attachment(s) (after-step.png ×3): attachments s12
  attachment: checkout.png → C:\src\Orders.Tests\Reports\attachments\checkout.png
  attachment: total.png → C:\src\Orders.Tests\Reports\attachments\total.png
  attachment: failure.png → C:\src\Orders.Tests\Reports\attachments\failure.png
  attachment: console.log → C:\src\Orders.Tests\Reports\attachments\console.log
  attachment: trace.zip → C:\src\Orders.Tests\Reports\attachments\trace.zip
```

An attachment the report does not hold is printed with the path it was given and why, `attachment: lost.png → C:\shots\lost.png (not found when the report was drawn)` (4.29.0): there is no file to read, and the path is not resolved against the report's folder. `--json` gives it a `problem` member (`NotFound`, `NotCopied` or `NotUsable`), as `Failures.jsonl` does.

A call that failed ends with its status and, when its capturer read one, the service's own reason (since 4.20.5),
as `Failures.md` prints them; `--json` gives each call's `status` and `error`.

Assertion messages and source locations require a report from Kronikol 3.0.47 or later — see
[Assertion-Tracking](Assertion-Tracking). On an older file the tool says so in a header line.

The `open:` line (3.1.0) is the link to hand a person: it opens that scenario in the HTML report, with
its diagram and payloads, rather than sending them into a file that may be tens of megabytes. It is
printed only when the HTML is sitting next to the data file — a link into a report that was never
generated is worse than no link — and `steps` prints the same line under the `stableId` it already shows.

Prints `nothing failed` on a green run rather than an empty response.

The `thrown at` and `rerun:` lines (3.7.0) are read out of `errorStackTrace`, the field every other
surface carried and this one had dropped: the frame that raised - not the line the scenario was declared
on - and the `dotnet test --filter` that re-runs the test it belongs to. Under `--json` they are
`thrownAt`, `testName` and `rerun`, the same names `Failures.jsonl` uses.

#### `repro <report> [s3]`

The one line that re-runs each failing test, and where its failure was thrown:

```
s12  Orders › Checkout fails on a wrong total  [Failed]
  thrown at Orders.Tests.CheckoutTests.Fails_on_a_wrong_total() — C:\src\Orders.Tests\CheckoutTests.cs:142
  dotnet test --filter "FullyQualifiedName~Orders.Tests.CheckoutTests.Fails_on_a_wrong_total"
```

The fully qualified name was in every failing scenario's stack trace in exactly the shape `--filter`
takes, and no agent-facing surface printed it, so the reader had to find the test by hand. Reading it
tool-side retro-fits every report ever written, where a `testId` field would have needed every adapter to
write it first. The compiler's scaffolding is removed - async state machines (`<Method>d__3.MoveNext`),
lambdas (`<Method>b__0`), local functions, display classes (`<>c__DisplayClass3_0`), generic arity and type
arguments - and `~` is a contains match, so a parameterised test re-runs with every row.

With `s3` it answers for one scenario; a passing one has no trace and says `no stack trace recorded`
rather than guessing a name. `--json` rows carry `address`, `stableId`, `feature`, `scenario`, `result`,
`thrownAt`, `testName` and `rerun`.

Two limits are stated rather than papered over. A test in a **nested class** is printed by the runtime
with `.` where the runner's own name has `+`, and the frame does not say which segments were classes, so
a filter for one may select nothing - shorten it to `Class.Method`. And the line is the VSTest filter
grammar: a runner on Microsoft.Testing.Platform's own `dotnet test` takes the same name through its own
flag (`--filter-method` for xUnit v3, `--treenode-filter` for TUnit).

#### `steps <report> s3`

The step and assertion tree with marks, statuses, durations, parameters, doc strings, bypass reasons and
attachments, plus an `[i12-i39]` range on each step saying which calls happened inside it. Also prints the
scenario's `stableId` and example values, and from 4.28.0, when the scenario holds attachments, one line such as
`attachments: 6 of its own, 4 on its steps · attachments s3`. The tree prints what each step attached; the
scenario's own were never in it, and `attachments` lists them with the rest. A scoped tree (`steps s3/2`) prints no
such line.

From 4.31.0 the tree cuts two lists, each with a line that says what it left out and names the view that prints
it: a step's parameters past eight (`… 4 more parameter(s): steps s3/2`; a step's own tree prints them all), and a
step's attachments, which it printed whole before, cut as `failures` cuts them: the first and the last five around
`… N more attachment(s) (names): attachments s3/2`.

From 5.29.4 a step with no result, one still running when the report was written, is marked `?` beside a step of the
scenario that has a result. A capture need not say how its steps ended, so where none has a result, none is marked.

#### `attachments <report> s3`

From 4.28.0, every attachment of one scenario, one line each: the address of what holds it, its name, and its
absolute path (a link is printed as it is). The scenario's own come first, then each step's in the order
`Failures.jsonl` lists them: background steps, then steps, each followed by its sub-steps. A step address
(`attachments s3/2`) lists that step's and its sub-steps'.

```
$ kronikol query attachments Reports s0
s0     screenshot-start.png → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/6-screenshot-start.png
s0     screenshot → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/test-failed-1.png
s0     screenshot-end.png → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/11-screenshot-end.png
s0     video → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/video.webm
s0     error-context → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/error-context.md
s0     trace → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/trace.zip
s0/0   after-step.png → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/7-after-step.png
s0/1   step-shot.png → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/8-step-shot.png
s0/1   after-step.png → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/9-after-step.png
s0/2   after-step.png → /home/runner/work/shop/shop/tests/e2e/Reports/attachments/10-after-step.png
10 attachments
```

It pages like any listing, so a list of any length comes whole: past the byte budget the page ends with
`next: --offset N`, and `--offset`, `--limit` and `--count` work as on `failures`. `--json` gives one item per
attachment, `{name, path, step}`, the field names `Failures.jsonl` uses, with `step` null for the scenario's own.
Every list of attachments that `failures` cuts names this view. `scripts/query.py` does not implement it.

#### `assertions <report> [s3] [--failed]`

Every tracked assertion, flat: expression with resolved values, result, failure message, source location.

From 4.14.1 the data file marks each tracked assertion with `"assertion": true` (`<Assertion>true</Assertion>`
in the XML, `Assertion: true` in the YAML), written only on one, and the verb lists the marked steps. A report
from an earlier version is read as before: every step without a keyword, which also took in the keyword-less
steps a framework records (a `[Step]`, an ingested step).

Assertions reach the data file only when `IncludeTrackedAssertionsInStepList` is on. With it off they
exist only in the diagram, where `note` finds them.

Since **3.5.0** an empty result says which of two situations you are in, because the fix differs. *This
report tracks no assertions* is the option above. *No assertion failed — N tracked, all passed* on a run
that has failures means the failure did not happen at a tracked assertion: the test threw before reaching
one, which is a per-failure fact and not a per-project setting. Either way, when the report says
scenarios failed, the answer says so and names `failures`. Before 3.5.0 both printed `no assertions
failed` over a fifteen-failure run, and both blamed an option the project had often already set.

A step address scopes it: `assertions s3/1.1` answers for that assertion and its sub-steps, where it used
to return every assertion in `s3` — byte-identical to `assertions s3`, from the verb that had printed the
address in the first place, under a `--json` field named `address`.

#### `flow <report> s3 [--step 2] [--service X] [--errors-only]`

The scenario as an interleaved sequence — step bars, annotations, and one line per call with status,
duration and body pointer. **This replaces reading the diagram**, at one or two kilobytes against 663.

A filter or a step address keeps the calls it matches, and a step header or an annotation is printed
only above a call that is shown. `flow s3 --errors-only` on a passing scenario prints only
`(nothing matched the filters)`, and `flow s3/4` starts at step 4; before 3.30.3 both printed the
header of every step that made a call, with nothing under it, which read as steps that made no calls.
An annotation whose call is filtered out stands above the next call shown, and one recorded after the
scenario's last call closes the view (before 3.30.3 it was never printed; `annotations` listed it).
`--count` prints how many calls the view shows; before 3.30.3 it printed the whole flow.

A call the run's first-call warm-up slowed down (4.8.0) gains one field after its duration, before its body pointer,
so neither the start of the line nor its `inside s3/i4` ending moves:
`661 ms  first POST /orders of the run: later calls 7.6 ms median (39)`, or for a call that waited for it,
`406 ms  waited for s88/i1, the run's first POST /graphql: later calls 43 ms median (5)`.

A call is indented two spaces under the call it ran inside: made while that call was waiting for its
answer, by the service handling it or on its trace, which is how a message delivered on the trace of the
call that published it sits inside that call (3.31.0). Indented means "ran during", not "caused by": work a
service does in the background while a call is open nests too. From a real report, with some of the step's
calls left out:

```text
── 0  Given a pancake batch has been created
  s26/i0    Caller → Breakfast Provider  GET /milk  OK  15 ms
    s26/i1    Breakfast Provider → Cow Service  GET /milk  OK  14 ms
  s26/i8    Caller → Breakfast Provider  POST /pancakes  Created  1.1 s  b:2195078e 80 B
    s26/i9    Breakfast Provider → CosmosDB  CREATE /orders  Created
    s26/i11   Kafka Broker → Breakfast Provider  CONSUME (KAFKA) /breakfast_recipe_logs  Ack  0 ms  b:1cc793f0 189 B
```

Where the indentation cannot show a line's parent (a filter dropped it, it is in an earlier step or above an
annotation, or two branches' calls interleave), the line names it, `inside s26/i8`, an address `http` takes. So
`flow s26 --service CosmosDB` says which request each write belonged to:

```text
── 0  Given a pancake batch has been created
  s26/i9    Breakfast Provider → CosmosDB  CREATE /orders  Created  inside s26/i8
```

and `flow s59 --errors-only` shows a failing call with the failure inside it:

```text
── 1  When goat milk is requested
  s59/i0    Caller → Breakfast Provider  GET /goat-milk  BadGateway  48 ms
    s59/i1    Breakfast Provider → Goat Service  GET /goat-milk  ServiceUnavailable  22 ms
```

From 5.29.4 `── no step` stands above a call that reads no step, where that call was printed under the step above it.

The footer adds `indented calls ran inside the call above them` when a line is indented. A request that
never got an answer says `no response` where the status goes; a call answered without a status still shows
nothing there, and so do a user action and a call with no pairing id. A line is built from the fields it
has, so none ends in spaces. An annotation is printed two spaces in, so a call below one whose parent stands
above it names that parent; before 3.31.5 it named nothing and read as the annotation's.
Two calls from one party are never shown one inside the other, and a request
never answered, or with no pairing id, holds no calls, since nobody knows when it ended: a report whose
records carry no pairing id prints flat. An ingested report nests what its order shows, and ingest places a
record without a timestamp first in its test, so such a call prints at the top level there.

#### `annotations <report> s3`

Example-row markers (`Row 3`) and fragments injected with
`DefaultTrackingDiagramOverride.InsertPlantUml`, each with the interaction index it preceded. Step and
assertion markers are excluded, being already structured in `steps`. See
[Tabular-Attributes](Tabular-Attributes).

### Aggregation

#### `values <report> [s3] --path '$.status' [flags]`

`SELECT value, COUNT(*) … GROUP BY value` where the column is a JSON path evaluated across every matched
body:

```
$.status across 44 response bodies (7 distinct bodies)
  "APPROVED"   ×41   e.g. s3/i12
  "DECLINED"   ×2    s3/i40, s7/i2
  (absent)     ×1    s3/i50
12 calls carried no body
```

| Flag | Effect |
|---|---|
| `--path '$.x'` | required; the full path grammar applies — `--path '$.items[*].price'` counts every element of every body |
| `--service X`, `--phase setup`, `--status 5xx`, `--method M`, `--step 2`, `--grep URI` | the same filters `interactions` takes |
| `--where '$.status = APPROVED'` | body-content predicate, same grammar as `interactions --where` |
| `--stats` | numeric summary — count/absent/non-numeric/distinct, min/median/max/sum/mean, with the address of each extreme |
| `--request` / `--both` | target request bodies, or both (rows tagged `req`/`resp`); the default is the response body, because that is where debugging answers live |

Scope is the whole run, or one scenario with an address. **Counting is per occurrence, not per distinct
body** — the question is "what did the system see", and it saw the same body every time it arrived (each
distinct body is still parsed only once). A body the path misses is counted as `(absent)`: silence would
hide exactly the bug — "one response was missing the field" — this command exists to find. Bodiless
calls, calls with no response to evaluate, and non-JSON bodies are footnoted, never silently dropped.

```
$.total across 44 response bodies
  count 43 · absent 1 · non-numeric 0 · distinct 7
  min 12.5 (s3/i4) · median 380 · max 4173 (s3/i47) · sum 18240.5 · mean 424.2
```

### Payloads

None of these prints a payload that was not named.

#### `interactions <report> [s3] [flags]`

One row per request: address, service, method and path, status, duration, and body pointers for the
request and the response. Without an address it covers the whole run — rows print full `s3/i47`
addresses either way.

A call the run's first-call warm-up slowed down reads ` warm-up` after its duration (4.8.0), and its `--json` item
carries `warmUp`. On a call that waited, its `first` is the address of the call it waited for, as `flow` prints it (from
4.16.3; before, the call's `requestResponseId`, which no verb takes).

| Flag | Effect |
|---|---|
| `--service X` | substring match |
| `--phase setup` | only calls made in that phase of their test: `setup`, `action`, or `unknown` for a call recorded without a phase, in any case; any other value exits 2 (5.19.0). `values` takes it too, and the `next:` line carries it |
| `--status 5xx` | a class (`4xx`, `5xx`), an exact code (`404`), or the label (`NotFound`, `Ack`) |
| `--method GET` | |
| `--step 2` | only calls inside that step |
| `--grep T` | substring match on the URI |
| `--group` | fold runs of identical calls into one row with `×N` |
| `--where '$.success = false'` | body-content predicate — see below |

> **The range and numeric forms only started answering in 3.1.0.** The data file used to hold the .NET
> status *name* for every HTTP call while the filter parsed an integer, so the whole `Nxx` branch was dead
> code: measured against a report containing a `BadRequest`, `--status 4xx` and `--status 400` each
> matched nothing and only `--status BadRequest` matched. The file now carries `statusCode` as a number
> beside a `statusText` label, and the filter runs both halves against both — so `5xx`, `500` and
> `InternalServerError` all work, including against reports written before 3.1.0, whose single field the
> tool still reads.

##### `--group-by`

```bash
kronikol query interactions report.json --group-by service,status --sort errors
```

```
service      status               calls  errors   median      max  bodies     bytes
payments     OK                      38       0    12 ms    80 ms       4    96.2 KB
payments     InternalServerError      2       2   230 ms   410 ms       1     1.1 KB
```

Generic bucketing over the index: dimensions (comma list, any order) are `service`, `caller`, `origin`, `cause`,
`method`, `status`, `path` (URI path, query stripped), `route`, `step`, `phase`, `category`, `kind` (metaType) and
`capturedBy`.
`bodies` counts distinct response bodies in the bucket — 120 calls with 1 body is one fact. `bytes` (4.27.0) is
the length of every request and response body in the bucket, decoded, as `services` counts it per service, so a
`--group-by service` bucket carries the same figure as that service's row; since 5.17.0 it also folds service names
that differ only in case into one bucket, as `services` does, where it split them. Status,
duration and error classification come from the exactly-paired response and the shared error classifier,
so a `Created` here is a success exactly as it is in `services`. Index-only unless combined with
`--where`, or grouped by `route` (below); composes with every filter; default sort is calls descending with
`--sort errors|duration|bytes` (`bytes` from 4.27.0, which until then exited 2 here).

`caller` (5.19.0) is who made the call, as its record names it. The test's own calls, its seeding of a database among
them, carry the test client's caller name, so `--group-by caller,service` tells them apart from the calls the subject
makes to the same dependency. Like `service`, it folds names that differ only in case into one bucket.

`origin` (5.20.0) is who made the call as a role: `test` when its caller is a test party, `subject` when the caller is
a party under test, and `other` for anyone else, a broker delivering a message among them. The roles are the ones
[`parties`](#parties-report-s3---kind-double-5140) prints: the report's `parties` block as written
when the run declared its parties, else the table the run would have inferred from its calls. Caller names are
configuration (every tracker takes its caller from an option), which sets two limits:

- **Seeding through the subject's own client reads `subject`.** A client the subject registers carries the subject's
  name whoever uses it, so a test that seeds a database through `factory.Services` writes its calls under the
  subject's name. Seed through a client tracked under the test's caller name to keep the seeding apart.
- **A subject in the test's own process reads `test` until it is declared.** A test that calls handler code or a
  service class directly makes the handler's calls itself, and nothing recorded tells the two apart. Declare the
  handler `underTest` ([[Report Configuration › Parties|Report-Configuration#parties]]) and its calls read `subject`.

`cause` (5.20.0) is why the call was made, the first of these that applies: `test` when the test made it (its caller
is a test party), or when a subject made it on the test's context and no party is the test, the subject running in the
test's own process; then by the record's `attributionSource`, `request` for a call that got its scenario from the
request it served (`RequestHeader`) and `background` for one that got it any other way (a scope, a message's identity,
the test's context reaching a hosted service or a delivery, a document's owner); and on a record with none, as the
ingest, the taps and Kronikol4J write them, `request` when `flow` nests the call inside another (one its caller was
serving, or the publish a delivered message came from), else `unknown`. So `--group-by origin,cause`
parts the subject's work for the test's requests from its background work, which is real dependency work (metadata
reads, an outbox poller), not scaffolding; a test's seeding through the subject's client reads `subject` and
`background`. On a report whose records carry no attribution and nest nothing, as Kronikol4J's, every call the test
did not make reads `unknown`.

`route` (5.19.0) is the call's operation, the key history fingerprints a call by: its path without the scheme, the host
and the query, ids templated (`/orders/{n}`, `/colls/orders/docs/{id}`), an entity a tracker writes where a host would go
kept as the first segment, then a statement's head (`/orders/Orders SELECT * FROM Orders WHERE Id = {n}`) or a GraphQL
request's operation (`/graphql query GetUser`, an anonymous one by its root fields: `/graphql query { orderSummaries }`).
So `--group-by caller,route` is an edge list in which one endpoint's operations are apart and one operation's ids are
together. `path` keeps its meaning: the URI's path as recorded, ids and all. A dimension is named once: a repeat exits 2.

- **The run's own rules.** `route` applies the HistoryShapeTemplates the run recorded in the report's `shapeTemplates`
  block before the built-in rules, as the run applied them to its history. A pattern that does not compile is named; one
  that runs past 250 ms on some path is dropped for the rest of the command and named once, where a run skips it only for
  that path. A report written before 5.19.0 cannot say whether its run had rules, so `route` templates it by the
  built-in rules and says so, once: `route: built-in templating only; this report cannot say whether its run had
  HistoryShapeTemplates`, as it does for a Kronikol4J report, whose writer records none. From 5.19.0 a report holds
  the block exactly when its run had rules, and nothing is said; a report that holds it has its rules applied,
  whichever version wrote it. Under `--count` the notes go to stderr, and the answer stays one token.
- **What it reads.** A GET's route is read from its URI, a GraphQL query string included, and every other call stays
  index-only except a statement-shaped call and a POST, which may be GraphQL whatever its endpoint is called: their
  request bodies are read, each distinct body once, and only when `route` is a dimension.
- **Width.** Text output cuts a route at 80 characters, as the listing cuts a call's summary; the `--json` key holds all
  of it.
It is distinct from `--group`, which folds *adjacent identical* calls in sequence order — the two don't
compose. `step` groups by the raw `stepPath`, so a parent and its sub-step are two buckets (since 5.30.0). At run scope,
`step` buckets collide across scenarios (the same `stepPath` is a different step in each test) and the header says so; scope with
`s3` for one scenario's steps. `services` remains the
curated view and the only answerer of negative questions; `--group-by` is the general form.

##### `--where`

```bash
kronikol query interactions report.json s3 --where '$.success = false'
kronikol query interactions report.json --where '$.items[*].price < 0' --where 'req:$.currency = GBP'
```

Grammar: `[req:]PATH OP LITERAL`, with ops `= != < > <= >= ~ !~ exists !exists` (`exists` takes no
literal) and literals `null`/`true`/`false`, numbers, quoted or bare strings. Both sides numeric means a
numeric comparison; otherwise case-insensitive string comparison; `~` is substring.
From 4.20.1, `<`, `>`, `<=` and `>=` against a bare number compare numbers only: a value that
is not a number (an object such as `{ "$numberDecimal": "1000.50" }`, an array, a string) does not satisfy it,
and a note after the answer counts it (`1 value was not a number for --where "$.total > 500", and failed it`;
on stderr under `--count`, and after the table under `--group-by`, since 4.20.5); before, it was ordered as text,
so an object passed `> 5`. A quoted literal is a string (`$.code > "500"` orders string codes as text; from
4.20.1 to 4.20.2 it was read as a number too). Wildcard paths use
*any*-semantics — `$.items[*].price < 0` passes when any element satisfies. Repeated `--where` is AND
(OR is deliberately absent: run the command twice). The default target is the response body; a `req:`
prefix targets the request per-expression, and `--request` shifts the default. A call whose targeted
body is missing or not JSON fails the predicate, and the footer reports how many were excluded that way.
From 4.20.1 a body a capture capped (a complete document, then `... (N more documents not shown)`, `... (N more
rows not shown)` or `... (N more)` on its own line) is read as that document, as the page reads it, and counted as
capped (`interactions --where` says how many capped bodies it could read only in part, since 4.20.5); so are
`--path`, `--keys`, `--body`, `grep --values`, `grep --number` and `diff --body`, where each read such a body as
text.
`--where` works on `interactions` and `values`. Single-quote the expression — `>` and `[*]` are
shell-active.

Statuses, durations and response body pointers come from exact request/response pairing on
`requestResponseId`, so interleaved parallel calls to the same service each show their own status.

#### `http <report> s3/i47 | b:4bdea521 [flags]`

The interaction in full: direction, participants, method, URI, status, duration, owning step, the address
of the call's other half (`response s3/i50` on a request, `answers s3/i47` on a response), W3C trace
and span ids, phase, dependency category, capture path.

Given a `b:` address instead of a call address, it names every call carrying that payload and describes
the first.

With no payload flag it *describes* the body and lists the cheap ways to look at it:

```
body: 2.7 KB · b:4bdea521 (×28 in this report)
--keys to see its shape · --path $.x to pull one value · --body for all of it · --out F to save it
```

| Flag | Effect |
|---|---|
| `--headers` | the header block |
| `--keys` | the body's shape: a line per path, with type and a sample |
| `--path '$.a.b[2].c'` | one value — grammar below |
| `--lines 20-60` | a window of the pretty-printed body |
| `--body` | all of it, subject to the budget |
| `--out FILE` | write it out and print one line |

`http` describes one call, and the flags may come before or after its address: since 4.6.1
`http report.json --body s3/i47` prints the body, where `--body` took the address as `diff`'s value and
the answer was `Which interaction?`, and a second address is refused, where it was dropped.

The path grammar (shared by every command that takes a path):

| Segment | Meaning |
|---|---|
| `.name` | object property |
| `[2]` | array index |
| `[*]` | every element — one row per match, each with its concrete path (`$.items[2].price = 4173`), paged |
| `['a.b']` | bracket-quoted property, for keys containing dots |
| `.length()` | terminal only: array → element count, object → property count, string → char count |

`..` (recursive descent) is refused from 4.20.1, and the error names the `[*]` path to use (`$..price` →
`$[*].price`, `$.a..b..c` → `$.a[*].b[*].c`, `$.items[*]..price` → `$.items[*].price`; from 4.20.5 every run of
dots is rewritten, and no path is named when none would parse); before, each dot was skipped, so `$..price` was read as `$.price` and matched nothing in an array
body.

**Single-quote paths** — `--path '$.items[*].price'` — because `[*]` is shell-active in both bash and
PowerShell. A miss suggests the nearest key that does exist (`$.data.custmers is not in this body —
nearest: $.data.customers`), and a result too big for the budget describes itself — kind, element count,
size, the flags that window it — instead of refusing.

#### `body <report> b:4bdea521 | s3/i47 [same payload flags]`

The same views addressed by content **or** by location, plus every address the body occurs at. A response
occurrence is marked with the call it answers, so the address leads back to a row a listing printed. When
a call address carried no body, the refusal says which half of the pair did.

The list of addresses carrying a body, here and under `http b:…`, stops at twelve. From 4.31.0 a longer one ends
`… N more: interactions --json gives every call's request and response bodyHash`; before, it gave the count and
no view.

#### `note <report> s3/d0 [/n12] [--out FILE]`

`s3/d0` lists a diagram's notes with sizes; `s3/d0/n12` prints one.

A note is what the **HTML report displayed**, which is a *rendering* of the captured content rather than a
copy of it. `FocusFields`, phase variants, GraphQL query-only mode, note truncation and user-supplied
formatting processors all change it — and a processor can *add* information that exists nowhere in
`httpInteractions`. This is where to look when someone quotes something the payloads do not contain.

Since 3.30.2 a note prints as it is drawn: the header tag and the wrap markers are dropped and escapes are
decoded, so a captured `~` or `'` reads as captured. `grep --in notes` and a number grep read the same
text. Earlier versions read the note's PlantUML source, so from 3.30.1, which writes such characters as
code points, a grep missed them and a number grep matched the digits inside an escape (`<U+0027>` as 27).
A captured line reading `end notes follow` no longer ends the note it is in.

Step-delimiter bars are not payload notes and are skipped (before v3.0.78 a bar's unspaced colon flipped
the reader into note mode and it swallowed every note up to the next `end note`; the same release also
fixed event notes — `note<<eventNote>> right` — never being listed at all).

#### `diagram <report> s3/d0 --out FILE`, `diagram <report> s3 [--out DIR]`, `diagram <report> --out DIR`

The raw PlantUML. **Refuses to print to stdout** — a real one is 663 KB — and points at `flow` instead.

Since **5.24.0** it also takes a scenario (`s3`, `sid:` or `id:`), so a script that checks a run's diagrams needs
no probing (#184):

- `diagram <report> s3` lists the scenario's diagrams, one row each with its address, size and note count, as
  `note s3/d0` lists notes. A scenario that made no calls draws none and says so.
- `diagram <report> s3 --out DIR` writes every diagram of the scenario as `DIR/s3-d0.puml`, `DIR/s3-d1.puml` and
  so on, making `DIR`; with `s3/d0`, `--out` names a file as before, and with a scenario it names a directory, so
  a file there is refused.
- `diagram <report> --out DIR`, with no address, writes every diagram in the run: one process where probing
  took one a diagram.
- `--json` gives one item per diagram listed or written: `address`, `bytes`, `notes`, and `path` when written.
  A large run's list of written files can pass the byte budget; `--max-bytes 0` lifts it, and the files are
  written either way.

Files are named by address, not by id: an id is free text (a JUnit id holds `/` and `:`), and `scenarios --json`
maps each address to its id. How many diagrams a scenario holds follows the rendering: at the default,
`BrowserJs`, the browser splits a long diagram, so the data file holds one per scenario that made calls; a
server-side rendering (`NodeJs`, `Local` or a server) splits it before writing, so a long scenario holds several.

### Search and comparison

#### `grep <report> "4173" [--in ...] [--values] [--count]`

Returns **addresses**, not content.

`--in` defaults to `bodies,uris,steps,assertions,names,errors`; add `headers` and `notes`. Bodies are
searched once per distinct content rather than once per occurrence. Since **5.26.0**, `--count` over the default
targets says on stderr what it did not search (`! not searched: headers, notes (--in ... widens it)`), and stdout
stays one number (#182): a bare `0` read as proof that a credential in a header was absent. Putting headers in the
default would change existing counts, so it waits for a major.

`names` and `errors` are new in **3.5.0** and are in the default set. Until then `grep` could not see a
scenario's name, its `errorMessage` or its `errorStackTrace` — so a value present in the report in three
places came back as `"…" is not in bodies, uris, steps, assertions`, which is the shape of a proof of
absence, from the one verb whose job is to give one honestly. Both are already in the index and neither
opens a payload, so the default costs nothing; a stack-trace hit prints the frame the needle is in rather
than the whole trace.

`grep`'s positional is a **search term**, so an address pasted into it is searched for literally. That
used to come back as a confident `not found` at exit 0 about a scenario that is in the report; since
3.5.0 the miss says what happened and names the verb that takes the address.

`--values` names the JSON path a match came from:

```
s3/i47  $.data.customers[2].total = 4173
```

This is the command for "the number on screen is wrong" — it finds where the number entered the system,
which is a question a fully passing test suite still leaves open.

`--values` and `--number` print at most four paths for one body. From 4.31.0 a body that holds more ends its last
row with ` · N more path(s) in this body: body b:4bdea521 --keys`, the view of its shape; the rows, `--count` and
the footer still count the rows printed.

> **`grep` vs the report's deep filtering (3.0.70+):** the HTML report's own search also matches
> payloads and diagram text now (see [[Search and Filter Syntax|Search Syntax]]), but the two see *different text*.
> `grep` matches the **wire** payload — nulls intact, original formatting, headers as data, numeric-aware
> matching. Deep filtering matches the text **as rendered** in the report — the diagram formatter strips
> `null` properties and re-indents JSON, so `"someField": null` is `grep`-findable but invisible to
> the report. Deep filtering answers "find it in the report you're looking at"; `grep` answers
> "find it in what was captured, and where".

For numbers, add `--number`: the needle and every candidate token are compared *numerically*, across
formatting — `grep "4,173.00" --number` finds the raw `4173`, and a body's `"4.173,00"` (European
decimal comma) is read under both separator conventions so it matches `4173` too. On JSON bodies a
numeric match is always a value match, so `--number` always emits paths, and when the matched text
differed from the needle it says so (`$.display = "4,173.00" (≈ 4173)`). `--tolerance 0.5` (absolute)
or `--tolerance 1%` (relative) widens the match; the default is exact with a tiny relative epsilon so
`4173.0` matches `4173`. A non-numeric needle with `--number` exits 2; drop the flag for text search.

#### `trace <report> <id | prefix | s3/i47>`

Follows a W3C trace id (the `activityTraceId` recorded since 3.0.47 on HTTP and gRPC calls, messages through
`MessageTracker`, Kafka produces and consumes (4.17.0+), OTLP imports, ProxyTap and TcpTap captures, and a tracking proxy logging deferred with an
`ActivitySourceName`; the same id as in your OTel traces and application logs) across the whole run. Takes the full id, an unambiguous prefix
of at least 8 hex characters, or an interaction address (that call's trace):

```
trace 4bf92f35… — 7 calls across 2 scenarios
  +0 ms     s3/i12   api        POST /orders            202      span 00f067aa
  +12 ms    s3/i14   payments   POST /charge            200      span a1b2c3d4
  +80 ms    s7/i2    payments   POST /charge            500      span e5f60718
! spans 2 scenarios (s3, s7) — shared state or fixture leakage
```

Rows are chronological with offsets from the first call (file order, flagged, when a timestamp is
missing). The cross-scenario warning is the command's second job: a trace id that leaks across scenarios
is the classic flaky-test smell, and nothing else in the tool can see it. A Kafka consume carries ids only under the test its message names, so it never spreads a trace; Kafka produces made under one long-lived span (a hosted service's loop started inside an `Activity`), or messages every test gives the same `traceparent`, put every scenario's produces on one trace, and there the warning means that span or header is shared. Parent span ids are not
captured, so this is the chronology of the trace, not its tree. An ambiguous prefix exits 2 listing the
candidates; an unenriched report is told to re-run on a current Kronikol. `--count` prints how many
calls carry the trace, with the span-id and cross-scenario lines on stderr; before 3.30.3 it printed
the whole trace.

#### `compare <report> s3 s7`

Two scenarios side by side: example values, the first differing steps, the first differing calls, and how
many bodies are byte-identical — plus the address of the first differing body, ready to paste into `diff`
(`first differing body: diff s3/i12 s7/i14`). A passing neighbour is the best available oracle for a
failing scenario. It takes no `--count`, since it selects nothing to count: the flag was accepted and
ignored before 3.30.3, and is refused now.

Steps and calls are compared position by position. From 4.31.0 the heading counts the positions that differ
(`steps: 25 vs 25, 25 differ`; it counted the steps before), and past twenty a line names the two trees that hold
the rest: `… 5 more difference(s): steps s3 · steps s7`, or `flow s3 · flow s7` for calls.

The first differing body is the first call whose body differs from **the same call** in the other
scenario, paired by service, method and URI as [`diff --body`](#diff---body-one-call-across-two-runs-461)
pairs one across runs. Before 4.6.1 it paired the two scenarios' calls by position, so where they ran in
another order it could suggest diffing two different calls.

#### `diff` — bodies and runs

```bash
kronikol query diff report.json s3/i47 s7/i47       # two interactions' bodies, one report
kronikol query diff report.json b:4bdea521 b:9f31c02a
kronikol query diff old.json new.json               # two runs, matched on stableId
kronikol query diff old.json new.json --body s3/i47 # one call across two runs, paired by service, method and URI
kronikol query diff report.json --baseline          # the same, against last-green
kronikol query diff ./Reports --baseline-run last-failed   # the same, against the failing run a re-run replaced (3.28.0)
```

`diff` decides its form from its first positional, and since 4.6.1 each form refuses, with exit 2 and
before a line is printed, what it does not read. Before, they were dropped at exit 0.

| Form | Reads | Refuses |
|---|---|---|
| `<report> A B`, two bodies in one report | `--count`, `--offset`, `--limit`, `--json` | `--baseline`, `--baseline-run`, `--body` in either form, a third address |
| `<old> <new>`, the run diff | `--count`, `--json` | `--offset` and `--limit` (the text cuts its sections for the terminal, `--json` lists every row), a bare `--body`, a third positional; a call address there is refused with the `--body` form it meant: `diff old.json new.json s3/i47` names `diff old.json new.json --body s3/i47` |
| `<old> <new> --body ADDR`, and `--baseline` or `--baseline-run` with `--body` | `--count`, `--offset`, `--limit`, `--json` | a third positional |
| `<report> --baseline`, `<report> --baseline-run ID` | as the run diff | as the run diff, and a second report beside the flag, which names the old side itself |

The body diff answers the most common debugging move — "this call succeeded in the passing scenario,
what was different in mine?" — by printing only the paths that differ, never a payload:

```
- s3/i47  b:4bdea521  2.1 KB
+ s7/i47  b:9f31c02a  2.2 KB

$.customer.region: "EU" → null
$.items: 9 → 10 elements
$.items[4].price: 12.50 → 1250
$.items[9]: (absent) → {sku, price, qty}
$.total: 4173 → 3902

5 paths differ
```

Identical hashes answer `byte-identical` straight from the index. An added or removed subtree is one row
with a shape summary, never a dump. An array where a single insert shifted every later index collapses
to one honest row (`$.items: elements shifted/reordered — 9 vs 10, 8 identical`) rather than a page of
misleading per-index rows. Non-JSON bodies fall back to a line diff of at most twenty lines; past them a line
says how many more differ and to `--out` both bodies and diff the files. The footer, `--count` and `--json`'s
`total` count every line that differs; before 4.31.0 they counted the twenty and a marker row, 21 whatever the
number was. Two scenario addresses are refused
with a pointer at `compare`. Capture-time truncation markers inside a body surface here the same way
`body` surfaces them. From 4.20.1 two integers are compared by their digits, so Int64 values past 2^53 that differ
(`$.id: 9007199254740993 → 9007199254740992`) are reported, where both were read as one double; from 4.20.5 every
number is compared by its exact value, so `9007199254740992.0` and `1e400` against `2e400` are told apart too, while
`1`, `1.0` and `1E0` are one value. A capped batch is diffed as its document, and a footnote that changed is a
difference of its own (`(capture footnote): ... (3 more documents not shown) → ... (4 more documents not shown)`,
counted by `--count` since 4.20.5).

The run diff (two files) reports what broke, was fixed, is new, got materially slower, disappeared —
matched on `stableId`. A `stableId` is not always unique — a `[Theory]` with repeated data, the same row
in two `Examples:` blocks, or a retried scenario give several scenarios one id — so scenarios sharing an
id are matched in file order and the diff says so: `! N scenarios share a stableId (repeated rows or
retries) — matched in order`. Each section is cut for the terminal, at 15 rows and `Gone` at 10, with
`… N more (--json lists every row)` (4.6.1; `Gone` said nothing); `--json` is the uncut list, and
`--count` prints how many rows it holds (4.6.1; it printed the whole diff). From 4.8.0, when
both runs carry warm-up marks, Slower compares each scenario's own time, so a scenario that went first in one run
and not in the other is not reported slower for it. From 4.16.3 a run written by 4.8.0 or later that paid no warm-up
counts as paying none, where it was read by wall time beside a marked run; a run written before 4.8.0 is still read by
wall time on both sides. `--body s3/i47` diffs one
call across the two files, [below](#diff---body-one-call-across-two-runs-461).

**Two pairs of runs cannot be matched, and since 3.6.0 the diff says so instead of guessing.** When only
one side carries `stableId`s (the other was written before 3.0.47, or by hand), and when both carry them
but not one agrees while the scenario *names* do — the ids were computed under different suites: a
renamed `SuiteName`, a merge across suites, a Kronikol4J run beside a .NET run of the same tests — the
diff exits 2 before printing a line, naming the side that lacks ids or the two suites. Before 3.6.0 both
cases printed `! this report has no stableIds … matched by position` and then reported every scenario
as both new and gone, at exit 0. Two runs of genuinely different suites share no names and are still
compared, because for them "everything gone, everything new" is the truth; two runs that both predate
3.0.47 are still matched by position, with the note.

**Tracking** is the section no test failure produces: an upgrade or a config change stops a client being
tracked, every test still passes, and the diagrams quietly lose a service. Since 3.6.0 it is computed
over the scenarios **both runs hold**, so a test added or removed since the baseline neither hides a loss
nor invents one — what the unmatched scenarios carried is stated as `not compared: …`, never counted.
It lists the total when it fell, every service that captured fewer calls (`PricingApi  252 → 0 calls —
no longer tracked`), a service one scenario stopped seeing while the total held (`PricingApi  5 → 0
calls in s3 Cart is priced — still 5 elsewhere`; a broken correlation looks like this, and so does a
refactor that moved the calls), and a new run that captured nothing at all as the total loss it is
(`total 3,908 → 0 calls — nothing tracked`). Before 3.6.0 that last run was skipped as "absent", and the
diff then closed with `no change in results, timings or tracked calls`. The one absence that is not a
loss is a side that cannot carry traffic — a mergeable file written before 3.1.0 — which is noted
(`! old: a mergeable file written before 3.1.0 carries no interactions — tracked calls not compared`)
and left out, after which the closing line claims nothing about calls.

#### `diff --body`: one call across two runs (4.6.1)

`diff old.json new.json --body s3/i47` resolves the address in the *old* report, matches the scenario
into the new run by `stableId` as the run diff does, and pairs the **call by what it is**:

1. The same service, the same method (ignoring case) and the same path and query, and since 5.19.0 the same
   GraphQL operation or, for a statement-shaped call, the same statement head with its literals as placeholders,
   so two operations of one GraphQL endpoint, or two statements on one table, pair by what they asked rather
   than by their order. The host and port are left out: a dependency in a container is reached on a port the
   runtime picks per run, and the service name already says which dependency it is.
2. When several calls share that, the n-th of the old scenario's for the n-th of the new one's, and a note
   says so: `! Redis Set /app:x is made 3× in old.json s4 and 3× in new.json s9; this is the 2nd, matched
   in order`. Calls made concurrently need not keep their order, so if the diff reads like two different
   payloads, look at the others.
3. When no call has that URI, the one whose URI differs only in what looks like an id, a timestamp or a
   number, keyed as the [history fingerprint](Cross-Run-History) keys it (`/orders/{id}`), among
   the calls step 1 left unpaired on both sides: `! no call in new.json s9 has that URI; matched on its
   shape /orders/{id} (the URIs differ in what looks like an id)`. Since 5.19.0 the shape applies the
   `HistoryShapeTemplates` both reports recorded, so a key the consumer's rule names pairs across runs, and
   the built-in rules alone when the two reports recorded different ones, since a shape under one run's rules
   is not comparable with one under another's; a recorded rule the pairing could not apply is named
   (`pairing: the HistoryShapeTemplates pattern ...`).
4. A response is paired through the request it answers, so a request and its response always pair with
   the two halves of one call, whichever order the responses came back in.

The `+` label is the partner's own address, so a call that moved shows as moved, and a `call:` line
names what was compared:

```
- old.json s106/i35  b:1a2b3c4d  369.5 KB
+ new.json s109/i41  b:7c8d9e0f  369.1 KB
call: Redis Set /app:charts-agg-2026-10-01  (request)

$.Items[3].Total: 412 → 415
```

`--json` names both calls (`left` and `right`: `report`, `address`, `half`, `service`, `method`,
`uri`, `bodyHash`, `bodyLength`) and how they were paired (`pairing`: `on` is `uri` or `shape`,
`position`, `old` and `new` the counts that shared the key, and `shape` on the second tier).

**When nothing pairs, the diff exits 2** and prints nothing on stdout. The new scenario makes no call of
that service and method to that URI or to one shaped like it, or makes it fewer times than the old one
did, or the call it pairs with has no response recorded. The message lists the calls the new scenario
does make to that service and how to see both bodies:

```
No call in new.json s109 matches old.json s106/i35, Redis Set /app:charts-agg-1: s109 makes no Redis Set call to that URI or to one shaped like it.
s109's Redis Set calls: s109/i35 /app:competitor-charts-agg-1, s109/i37 /app:metrics-agg-1
`kronikol query interactions new.json s109 --service Redis` lists them; `http <report> <address> --body --out FILE` saves either body
```

Before 4.6.1 the call was the interaction with the same ordinal. Where a service makes its calls
concurrently their order changes from run to run, so that diffed two different calls and exited 0 (#115):
measured on two runs of one commit, 13 of 1,518 addresses, among them two services' health checks
reported `byte-identical` while one had changed.

The rest of this form, since 4.6.1: the provenance notes of each side are printed (`! old: …`,
`! new: …`; under `--count` on stderr); a scenario the new run holds fewer times than the old one (a
retry that did not recur) is compared with its first holder there, with
`! s4 is the 2nd of 2 scenarios with sid:… in old.json; new.json has 1, compared with its first`; a pair
of reports the run diff refuses is refused with its reason; two reports without `stableId`s are matched
by position, as the run diff matches them; and a side without a body is named by its file. `--body`'s
value is a call address: a `b:` hash names bytes, not a call, and two bodies are compared in one report
with `diff <report> b:… b:…`.

#### `--baseline` — comparing against last-green (3.1.0)

An agent knows where the current report is; it should not have to be told where last-green lives too.
`--baseline` names only the **current** report and resolves the other side, in this order:

1. `<reports>/baseline/TestRunReport.json`, or from 4.30.0 `TestRunReport.krkl` (the newer, when both are there) —
   the folder beside the report, where `<reports>` is the directory the current report actually resolved to. A
   `baseline` folder holding exactly one report works too, whatever it is called: one `*.json` or `*.krkl`, not
   counting a schema or the files a run writes beside its report (`Run.json`, `History.run.json`,
   `ctrf-report.json`, from 5.21.0 `service.json` and the copy a failed write of one leaves, `History.run2.json`). Before 4.30.0 those counted, so a folder holding a copied run's `Run.json` alone was
   compared against as a report, and one holding a renamed report beside them found no baseline.
2. `$KRONIKOL_BASELINE` — a report, or a directory holding one, resolved exactly as any report path is.
3. Otherwise exit 2, naming both the path it looked for and the variable.

Convention wins over the variable, so a stale exported `$KRONIKOL_BASELINE` cannot quietly override what
is on disk.

**The argument order inverts, deliberately.** `diff old.json new.json` names the *old* report first;
`diff report.json --baseline` names the *current* one, and the baseline becomes the old side. The output
is oriented the same way either way — `-` is always the older run, `+` always the newer, `BROKE` always
means it passed then and fails now. Because both files are usually called `TestRunReport.json`, the two
header lines fall back to paths relative to the deepest directory they share, so they never read as the
same file twice.

`--baseline` composes with `--body`: the address resolves in the baseline and matches forward into the
current run. Since 4.6.1 the two sides of the body are labelled by the paths that tell them apart
(`- baseline/TestRunReport.json s3/i47`, `+ TestRunReport.json s4/i50`), as the run diff's header is; both
read `TestRunReport.json` before.

A `baseline` folder is invisible to everything that scans a directory for reports: `kronikol query
<dir>` will not offer it as a candidate, and `kronikol merge <dir>` will not sweep it in as a shard.
[Merging Parallel Reports](Merging-Parallel-Reports#keeping-the-combined-run-as-a-baseline) has the
GitHub Actions and Azure DevOps recipes for putting last-green there.

#### `--baseline-run` — comparing against a kept run (3.28.0)

The flaky-debugging question is "what differs between the failing run and the green re-run", and since
3.27.0 both are on disk: the re-run on top, the failing run under [`runs/`](#--run-a-run-kept-under-runs).
`--baseline-run ID` names the old side the way `--run` names a run: a run id, any part of one that only
one kept run has, the folder name, `last-failed` or `previous`, resolved against the directory the
command line named. So the two flags compose: `diff ./Reports --run previous --baseline-run last-failed`
diffs two kept runs. The report named is the new side, as under `--baseline`, and the header labels the
two files by the paths that tell them apart (`runs/<name>/TestRunReport.json` against
`TestRunReport.json`). Pass one of `--baseline` and `--baseline-run`. A run that is not kept is exit 2
naming the ones that are, with `history --run <id>` as the way on, and the run the report already is
cannot be its own old side. The same comparison by path, with no flag: `diff ./Reports/runs/<name>
./Reports`, the kept run first.

---

### `history`

```
kronikol query history --run last-failed         # NO report: the failing run a re-run overwrote, read from the ledger (3.26.0)
kronikol query history --run T101611Z --sid 3fa9c0d1e2b47a65   # one scenario of one run, by a unique part of its id
kronikol query history <report>                  # every scenario with a verdict, regressions first
kronikol query history <report> --flaky          # only the ones the ledger calls flaky (also --new --failing --regressed --changed)
kronikol query history <report> s3               # one scenario: its verdicts, the numbers, its last runs
kronikol query history <report> --branch main --compare-branch feature/x
```

What the runs before this one say about it, from the [cross-run ledger](Cross-Run-History). The ledger
is read as it stands *now*, so a report downloaded from CI answers "has this been flaky?" without the
run that wrote it, and the report is read against the runs recorded **before** it: one that is no
longer the newest run reads exactly as it did when it ran, not against what has happened since (3.25.1,
[which runs a run is read against](Cross-Run-History#which-runs-a-run-is-read-against)). The first line
is the run's summary, then one entry per scenario with a verdict,
regressions first:

```
history: 1 broke, 1 flaky (against 12 earlier runs on main)
ledger: /repo/.kronikol/history.jsonl · stream main · run gh:18273645:1

s3  Checkout › Pay with an expired card
  broke              PPPPPPPPPPPF passed in gh:18273644:1 (abc1234), failing now
s7  Refunds › Refund twice
  flaky              PFPPFPPPFPPP failed 3 of the last 12 runs with a verdict, 6 flips, last failed 3 runs ago
  also: fixed
1 scenario(s) with a verdict · history s3 for one in full
```

#### `--run`: a run kept under `runs/`

Since 3.27.0 `--run` is a flag of **every** verb. A reports directory holds the newest run, and keeps
the ones before it under [`runs/`](Generated-Reports#earlier-runs-runjson-and-runs); `--run` opens one
of them in the newest run's place:

```
kronikol query failures ./Reports --run last-failed     # the run a green re-run replaced
kronikol query interactions ./Reports --run last-failed s3 --service BigQuery
kronikol query http ./Reports --run last-failed s3/i47 --keys
kronikol query diff ./Reports --baseline-run last-failed   # what differs between the failing run and the re-run (3.28.0)
kronikol query diff ./Reports/runs/<name> ./Reports     # the same, by path
```

It takes a run id, any part of one that only one kept run has, the **folder name**, `last-failed` (the
newest run with a failure, the one on top included) or `previous`. Only each run's `Run.json` is read
to resolve it. A report with its own name (a custom `HtmlTestRunReportFileName`) is opened in the kept run
by that name, given the report on top as a file: before 4.20.6 every `--run` there answered "No
TestRunReport.json under …runs/<name>". The kept run's `History.run.json`, attachments and HTML sit beside its report, so
`history`, attachment paths and the `#sid-` deep link all resolve against the kept run. Two steps of one
CI workflow run share an id: `--run gh:1:1` is then refused with both (time, scenarios, failed), and the
folder name (`gh_1_1`, `gh_1_1-2`) picks one. A run that is not kept is exit 2 naming the ones that
are, and the way on: `history --run <id>` still answers from the ledger. **The same `--run last-failed`
works whether the report survived or only the ledger did**: `history` tries the kept report first and
falls back to the ledger. A directory with no report on top yet - a run in progress has moved the
previous one to `runs/` and not written its own - still opens its kept runs with `--run` (3.27.2).

#### Without a report: `--run`, `--sid`, `--window` (3.26.0)

A re-run overwrites the report. The ledger still holds the run it replaced, and `history` is the one verb
that answers with **no report at all**:

```
kronikol query history --failing                          # the ledger found above the working directory, its newest run
kronikol query history --history .kronikol/history.jsonl --run last-failed
kronikol query history --run T101611Z --sid 3fa9c0d1e2b47a65
```

- **The run** is the newest of the suite, or the one `--run ID` names: a whole id
  (`local:20260918T101611Z:ab12cd34`), any part of one that only one id in the ledger has (`T101611Z`),
  `last-failed` (the newest run holding a failure) or `previous`. A name that fits no run, or more than
  one, is exit 2 **listing the last ten runs with their pass and fail counts**, so the refusal is
  itself the index. It is read against the runs recorded **before** it, however far back it sits,
  with behaviour verdicts on: the ledger's line carries the fingerprints.
- **Several suites** in the ledger and no `--suite` is exit 2 naming them.
- **Rows are addressed `sid:<id>`**, because `s3` is an ordinal in one report and means nothing without
  it; `--sid <id>` (or `--sid sid:<id>`, the form a listing prints) selects one scenario and prints the
  same block `history <report> s3` does. With a report, `--sid` is a synonym for the `sid:` positional.
- **The header says what it is:** `ledger only — no report read; steps, calls and payloads need one` - and,
  when a report was given and `--run` named another run, `… and run <id> is not kept under <dir>` (3.27.1):
  the run was looked for under `runs/` before the ledger was read.
  The stored text of each error is in the ledger; the whole message, the steps and the traffic
  are only ever in a report.
- **A report and `--run` together:** the report names the ledger and the suite, the flag names the
  run. Its own id is the ordinary reading; any other run is read from the ledger under a banner, `!
  TestRunReport.json describes <its run> — reading <the other> from the ledger instead`.
- **`--window N`** is how many runs back the run is read against, the report's `HistoryWindow`
  (default 50).
- A `next:` pointer and the `--json` `next` array carry the run an alias **resolved to**, never the
  alias: `last-failed` names a different run the moment another failure is recorded. Every pointer
  of a ledger reading names its run (`next: history --run gh:3:1 --sid <id>`), the newest included,
  so following one a run later stays in the run it was printed for.
- No ledger at all, or one with no run in it, is the usage error (exit 2). Every other verb still
  needs a report: `history` is the only one with somewhere else to look.

Under `--json` the envelope's `report` is `null`, rows carry `"address": "sid:…"`, and the `history`
member has `"source": "ledger"` (`"report"` otherwise).

#### An empty answer says what it is empty of (3.26.0)

`history --failing` on a green re-run used to print `no scenario with a verdict (failing)`, which reads
as "nothing failed" and is a statement about **the run the report describes**. It now says so, and
points at what the window still holds:

```
history: nothing changed (against 4 earlier runs on local)
ledger: …/history.jsonl · stream local · run local:20260918T102009Z:ab12cd34
this run is partial: 34 scenarios, the last full run had 396 — a filter answers for these 34 only

no scenario is failing in this run · 34 scenarios read against 4 earlier run(s)
1 scenario here failed earlier in the window: s8 (2 runs ago, local:20260918T101611Z:ab12cd34) · next: history s8
also: 3 scenarios outside this partial run were failing when they last ran (most recently in local:…T101611Z:ab12cd34) · next: history --run local:…T101611Z:ab12cd34
```

- The note is worded per filter: `…is failing in this run`, `…broke in this run`, `…is flaky as of this
  run`, `…is new in this run`, `…changed its calls or its duration in this run`.
- **`failing` is a verdict** - failing now **and** in the previous run - so a scenario that *broke* in
  this run fails in it and is not in the `--failing` answer. A run with a failure in it is never told
  nothing is failing: it reads `no scenario has been failing since an earlier run (what fails in this
  one broke in it)`, and a hint names them with the verdict they do have. `--regressed` is the mirror
  image.
- **Failures earlier in the window** are named when they are at most five runs back (newest first, at
  most five addresses, then `… and N more`); older ones are counted, and the count still comes with one
  address (`… · and 1 older, the newest 6 runs ago in gh:1:1`), because a scenario that failed eight
  runs ago and has passed since is `stable` and is in no listing the verb prints.
- **`--flaky` gives the analyzer's own reason** for a scenario that has flipped and is not flaky: `s8 —
  2 flips, one failing episode; flaky needs two`. One break and one fix is two flips and **one**
  episode. `--min-runs` is named only when the bar is the sole obstacle (`4 of the 5 verdicts flaky
  needs (--min-runs)`); when a scenario is under the bar *and* has one episode, lowering the bar makes
  nothing flaky, and the hint does not suggest it. The scenario view prints `failing episodes N` beside
  the flips for the same reason.
- **A partial run** has its own header line with both counts, and the `also:` line for scenarios
  outside its roster whose **latest** verdict in the window was a failure. The pointer names the run
  and carries no filter: what failed there may have *broken* there, and `--failing` would be empty a
  second time.
- Under `--count` the answer is still one bare number; the hints go to stderr. The exit code stays 0.
- `--json`: `history.nearMisses` (`address`, `stableId`, `kind` = `failed-earlier` | `failed-now` |
  `flips-not-flaky`, `reason`, `runId`, `runsAgo`), `history.previousFullCount`,
  `history.failingOutside`, and `failingEpisodes` on each row.

The vocabulary — `broke`, `failing` (since which run), `always-failing`, `fixed`, `flaky` (flip rate,
never fail rate), `new`, `slower`, `behaviour-changed`, `reordered`, `unstable-shape`, `quarantined`,
`unknown` — is defined on [Cross-Run History](Cross-Run-History#the-verdicts). The series is the last
results oldest first, this run last.

The ledger is `--history FILE`, else `$KRONIKOL_HISTORY`, else the `.kronikol/history.jsonl` above the
report's directory or the working directory; nothing found is exit 2 naming all three. `--branch NAME`
reads against another branch's stream and `--compare-branch NAME` adds a second reading of the same
run. `--suite NAME` names the suite when the report does not carry one. The `History.run.json` beside
the report is preferred as the run's own line — it carries the interaction fingerprints — and when it is
absent the tool reads the report itself and says that behaviour verdicts are off.

`s3` (or `sid:<id>`) answers for one scenario in full: every verdict, the flip and fail rates, since when
it has been failing, its duration against the p95, its calls against the previous run, its quarantine
entry, and its last fifteen runs one per line with commit and duration (from 4.31.0 a line above them counts
the earlier ones and names `history s3 --json`, which carries every run). **Nothing in this view is cut
(3.25.3):** a failed run's stored error is printed whole on its own line under the row (it used to be
cut at 80 characters at the end of the row, which for an assertion is "expected X" without "but found
Y"), the evidence is whole, and every new and gone call is listed one per line where the evidence names
three and says `and N more`, so no free-text field is complete only in `--json`. The one limit left is
the ledger's: it stores the first line of a message (a failure's cluster key: with a Shouldly message's check, or for
one written without its source, its check and expected value), up to 199 characters, and text ending in its `…`
is followed by `… first line only — the whole message is in that run's Failures.md: kronikol query
failures <reports-dir> --run <id>` when that run is kept under `runs/` (3.27.1; the report on top for
the run being read, `… and run <id> is not kept under <dir>` when it is not, and `… when the run is
retained` when no report was given and there is no directory to look in). The run view is a
list and does cut its evidence column, keeping both ends around ` … `; when it has cut anything its
footer says `… marks cut text — history s3 prints it whole`. `failures` cuts its `history:` line, the
scenario's message and the failing step's message the same way, and `assertions` its messages, each
footer naming the view that prints the text whole: `steps s3 prints the message whole`, `history s3
prints the evidence whole` (3.27.2, 3.27.3). `steps sN` is the detail view and cuts nothing of a
message (3.27.3); before that the three verbs cut messages head-only, at 240, 200 and 180, with no
address, since 3.0.47. The duration line reads `duration: 5760
ms · p95 of earlier full runs, at this run's speed 6012 ms` (3.23.0): the bar is scaled to the speed of
the run being read, so it can stand above every raw reading listed under it, and partial runs are in no
bar. When the run being read is itself partial nothing is scaled and the line says so. A row of a
partial run is marked `(partial)`; under `--json` each of `runs[]` carries `partial`, and the row
carries `durationP95IsRaw`.

Since 3.24.0 a run whose passing scenarios took `--degraded-by` (2.0) times their usual is **degraded**
([[Cross Run History|Cross-Run-History]] has the definition and the measurements). The run view says so
once, under the ledger line, `degraded: passing scenarios took 7.4× their usual, so no scenario is read
slower in this run`; one scenario's view says it per row:

```
runs seen: 8 · verdicts: 9 · failed 1 (1 in a degraded run) · flips 2 · flip rate 0.25 · fail rate 0.11 · last failed 2 run(s) ago
  F  gh:7:1  2026-09-01T07:00:00Z  c000007  82215 ms (6.4× usual)  [run degraded: passing scenarios took 2.3× their usual]  The service bigquery has thrown…
```

`[run degraded: …]` is a fact about the run. `(6.4× usual)` is a fact about the reading and not a
cause: a failing test is usually slow because it failed. `--json` gains `history.pace`,
`history.degraded`, per row `failuresInDegradedRuns`, and per run `timesUsual`, `overUsual` and
`runDegraded`.

`history <report> s3 --calls` (3.25.0) adds the scenario's distinct calls as the templater wrote them,
`Test>orders GET /assets/app.{id}.js 200`, one per line (`calls` under `--json`). A wrong `{id}` is
silent otherwise: two routes collapse into one line and a real change disappears. It needs the
`History.run.json` beside the report. `--json` carries the rows plus a
`history` member with the run-level summary, the counts per verdict, the absent scenarios and the new
`caller>service` pairs.

`failures` prints the same `history:` line under each failure whenever a ledger resolves on its own, and
says nothing about history when none does.

## Older reports

Reports written before Kronikol 3.0.47 carry no `stepPath`, no assertion failure messages and no
annotations. Every command still works against them; the tool prints one header line saying what is
missing, so an answer that came from thinner data is never mistaken for a complete one:

```
! report predates step attribution and assertion detail — stepPath, assertion messages and source
  locations are absent. Re-run the suite on a current Kronikol to get them.
```

Until 3.5.0 this fired on reports it had nothing to say about. It was detected from four keys that only
appear when a run *produced* something to attribute — a tracked call, a failure, an annotation — so a
green suite that makes no HTTP calls wrote none of them and read exactly like a file from before
attribution existed. The banner then asserted that source locations were absent while the steps beneath
it carried them. The report has always declared which Kronikol wrote it; from 3.0.47 that alone settles
it, whatever the run happened to do.

### The run's own diagnostics lead the answer

Since **3.5.0**, a diagnostic the run recorded is printed above the answer it affects, quoted as the
report wrote it, capped to one line, with `×N` when several of a kind were recorded:

```
! 4 interaction(s) carry no stepPath
! capture.ndjson line 88 could not be parsed (×3; summary --json lists all 3)
```

Since **5.26.0** a kind recorded more than once says where the rest are, and `summary --json` lists them: each
`diagnostics` group keeps `kind`, `count` and `message` (the first) and gains `entries`, every diagnostic of the
kind with its `message` and, when it names a scenario, the scenario's `id` and its address as `scenario` (#183). A
host checking its capture needs each degraded tap, and the first message stood for all of them.

Every kind that appears here means the same thing: **the report holds less than the run produced**, so a
count below it is a lower bound and an absence is not a negative. That matters most on `services`, which
is the one view whose whole purpose is to answer a negative question — a service absent from the table
was never called — and which a degraded capture makes false with nothing on screen to say so. Before
3.5.0 only `ResultDefaulted` reached the header; the other twelve kinds were recorded in the file,
carried through a merge, listed in `summary`'s inventory, and warned nobody reading any other answer.

`DroppedOutsideRunWindow` is the ingest's count of records outside the run window. From 5.3.0 it counts only what no
window the host declared explains (a stack's start-up the ingest kept, another run's traffic it left to that
run's report), and it gives its figures before the window, so the line keeps both and what they count, cut at 160
characters as every entry is:
`! 4 interaction record(s) outside the run window dropped that no other window explains: 0 before the run began, 4
after it ended (2 name a test in this run's test…`. `query summary --json` carries the whole entry, the window with
it. A report whose windows explain everything outside it has no such line.

The two capitalisation kinds are deliberately left out: they are about how the suite writes English, they
change no answer, and they are the two that fire in bulk on a healthy run. Both still appear in
`summary`'s Diagnostics section, which is the full inventory.

On `diff` these lines name **which side** they belong to — `! new: 1 scenario(s) recorded no result…` —
because that decides how to read the verdict: a defaulted scenario in the new run shows up under `Fixed`,
and the same diagnostic in the old run under `Broken`. `diff` printed no provenance at all before 3.5.0,
which made a crashed worker read as three fixed tests.

Under `--count` the notes go to **stderr**, so stdout stays the single token `--count` is documented to
be. Read stderr on a count you intend to act on.

**Reports written before 3.1.0 carry one `statusCode` field** holding the .NET status *name*
(`"BadRequest"`) rather than a number beside a `statusText` label. Every status question in the tool goes
through one reader that accepts both shapes, so `--status`, `services`, `--group-by status` and
`flow --errors-only` answer the same on an old report as on a new one.

**Reports written before 3.1.0 also carry no `formatVersion`**, which is fine and means exactly that. A
`formatVersion` the tool *does* understand is read normally; one it does not is a hard error, because the
field exists so a reader stops rather than producing a confident wrong answer out of keys whose meaning
has moved. A version that is present but is not a number is refused for the same reason — a file claiming
a contract it cannot state.

A report written in the mergeable format (`GenerateMergeableData = true`, the per-runner input to
`kronikol merge` — see [Merging-Parallel-Reports](Merging-Parallel-Reports)) is flagged
`! mergeable-format report`, and `mergeableFormatVersion` is gated exactly like `formatVersion`: a value
this tool does not understand, or one that is not a number, is a hard error rather than a best-effort
read.

**A mergeable file written before 3.1.0 carries no interactions at all.** The writer passed none, so
`services`, `interactions`, `http`, `body`, `values`, `flow`, `trace`, `annotations` and
`grep --in bodies|uris|headers` return nothing rather than erroring — the same silence as a run that
genuinely made no calls. `scenarios`, `steps`, `failures`, `assertions`, `compare`, `diff`, `diagram` and
`note` were always fine. From 3.1.0 every mergeable file carries its traffic, and so does the merged file
`kronikol merge` writes.

## A sibling verb: `kronikol ctrf`

`kronikol ctrf` is not a `query` verb, and deliberately so — every `query` verb answers a question under a
byte budget, and a document that gets truncated is not a document. It converts a whole report into
[Common Test Report Format](https://ctrf.io), for the CI tooling that already reads CTRF and will never
read Kronikol's own schema.

```bash
kronikol ctrf ./TestResults                        # to stdout
kronikol ctrf ./TestResults --out ctrf-report.json # to a file
```

| Argument / option | Meaning |
|---|---|
| `<report>` | A `TestRunReport.json` or, from 4.30.0, a `TestRunReport.krkl`, or the directory holding one — resolved exactly as `query` resolves it |
| `-o`, `--out <file>` | Write the document to a file instead of stdout |
| `-h`, `--help` | Show usage |

Exit codes are the same 0 / 1 / 2 as `query`. A run can also write the file itself, with
`GenerateCtrfReport = true`; both producers go through one writer, and a test asserts the two documents
are byte-for-byte identical. What is in the document — the status mapping, the millisecond unit, what is
deliberately omitted — is in
[Generated Reports](Generated-Reports#ctrf-reportjson-optional).

Each CTRF test carries `extra.kronikolAddress`, so a consumer that finds a failure can hand its `sN`
straight back to `kronikol query`.

## Another sibling verb: `kronikol decode` (4.30.0)

`kronikol decode` writes out the JSON a report file holds, for a script or a `jq` recipe that needs the JSON itself.
It takes every form the readers take, and writes each payload stored compressed (`{"$h","$n","$z"}`) out as the text
it holds, so a payload reads as it would in a report written with `CompressTestRunReportPayloads` off.

```bash
kronikol decode ./Reports > report.json                    # to stdout, compact
kronikol decode ./Reports/TestRunReport.krkl -o report.json --indent
```

| Argument / option | Meaning |
|---|---|
| `<report>` | A report file in any form, or the directory holding one, resolved as `query` resolves it; from 5.6.0 also a report page ([below](#a-report-page-560)) |
| `-o`, `--out <file>` | Write the JSON (or the plain page) to a file instead of stdout; never over the report being decoded |
| `--indent` | Indent the JSON, two spaces a level; refused for a page (exit 2) |
| `-h`, `--help` | Show usage |

It is one forward pass, and a report is never held whole. Exit 0 when the JSON is written, 1 when the file cannot be
read (a damaged file is the same one error `query` gives), and 2 for a command it cannot take. What it writes is a
report like any other, as large as ever, and the rule not to open one holds for it. A text search over it sees every
payload, which a search of a file whose payloads are stored compressed does not.

### A report page (5.6.0)

From 5.6.0 `TestRunReport.html` and `Specifications.html` are written compressed
([[Generated Reports › The compressed page|Generated-Reports#the-compressed-page-560]]), and `kronikol decode` given
one writes its plain page: the report as a page written before 5.6.0 holds it, every item in gzip and base64 as
before, which a browser opens as it is and which `grep` or an HTML parser reads.

```bash
kronikol decode ./Reports/TestRunReport.html -o plain.html
```

Name the page: given a directory, `kronikol decode` still reads the data file in it (`TestRunReport.krkl` or `.json`),
not the page. A plain page, one written before 5.6.0 or any other, is written as it is. The page is held whole, as a
browser holds it, and nothing is written unless it decodes: a damaged page is one error, exit 1. `--indent` is for the
JSON and is refused for a page, exit 2. Without `-o` the page goes to stdout. Code does the same with
`HtmlReportFile.ToPlain` ([[API Reference]]). The plain page still holds the diagram sources, and the bodies their
notes show, in gzip and base64, as before: to search what a run captured, [`grep`](#grep-report-4173---in----values---count)
reads the data file.


## Another sibling verb: `kronikol card` (5.21.0)

`kronikol card` writes `service.json`, the [service card](Service-Card): the run's parties, every operation between
them and why each call was made, in a small file a service catalogue or an indexer reads without the report. Like
`ctrf` it writes a whole document, so it is no `query` verb.

```bash
kronikol card ./Reports                   # to stdout
kronikol card ./Reports -o service.json   # to a file
```

| Argument / option | Meaning |
|---|---|
| `<report>` | A `TestRunReport.krkl` or `TestRunReport.json`, or the directory holding one, resolved as `query` resolves it |
| `-o`, `--out <file>` | Write the card to a file instead of stdout; its folder is created |
| `-h`, `--help` | Show usage |

The card reads the report alone, so it takes no declarations: its parties are the report's parties block when the run
declared something, else what the calls infer. Exit codes are `query`'s. What the card holds, and how an indexer
checks its `behaviourHash`, is on [Service Card](Service-Card). Each operation carries one example address, `sN/iM`,
that `kronikol query` opens.

---

## Exit codes

| Code | Meaning |
|---|---|
| 0 | answered |
| 1 | the report could not be read, is not valid JSON, or changed while it was being read (3.25.3): a run finished and replaced the report between the scan and a payload read, and the tool says `… changed while it was being read; run the command again` instead of answering from the old offsets |
| 2 | bad usage — unknown command, malformed address, out-of-range ordinal, ambiguous directory, a `--sort` the verb cannot apply, a `--json` the verb does not answer, a `--baseline` that resolved to nothing, or a `--baseline-run` naming a run that is not kept (3.28.0); a pair of runs `diff` cannot match (3.6.0), a call `diff --body` cannot pair, and a flag or a positional the chosen form of `diff` does not read (4.6.1) |

**`--json` does not change the codes**, and the prose on stderr is identical either way. What it changes
is stdout: every non-zero exit also writes a failure envelope there, carrying
`error: { exitCode, message, hint, kind }` beside empty `items` — see [`--json`](#--json). A wrapper can parse
stdout unconditionally instead of treating silence as the failure signal.

**`kind` tells apart what one exit code does not** (5.25.0): `usage`, `notFound`, `ambiguous`, `noReport` and
`unsupported` all exit 2, and `unreadable` and `writeFailed` exit 1, except a file that is not a Kronikol report and
`diff`'s second report, which exit 1 as they always did. The codes do not change with it.

---

## Using it from an AI agent

Agents reach for `Read` by default, and on a Kronikol report that ends the session with the question
unanswered. Two things prevent it.

**The skill.** `kronikol-test-debugging` carries the rule, the four-layer model, the command ladder,
recipes keyed to what a user actually says, a worked three-command investigation, and the traps.

Since 3.1.0 you do not install it by hand. **A new project gets it from the template:**

```bash
dotnet new kronikol-xunit3 -n MyService.Tests.Component
```

writes `.claude/skills/kronikol-test-debugging/` and a `CLAUDE.md`/`AGENTS.md` pair into the project,
along with everything else. **An existing repository gets it from the tool:**

```bash
dotnet tool install -g Kronikol.Tool     # once
kronikol init-agents .                   # or any directory
```

> **It also writes a `.ignore` file (3.3.0).** A report is written under the test project's build output, and `bin/` is gitignored in every .NET repository - so `rg`, and every tool built on the same ignore rules, walks straight past `Failures.md` and the `CLAUDE.md` beside it. An agent told to search the repository for why the tests failed finds nothing, and the absence is indistinguishable from there being nothing to find. `.ignore` is ripgrep's own file and outranks `.gitignore`; **git never reads it, so nothing becomes committable that was not before**. The block is marker-delimited like the others, so a repository's own `.ignore` rules survive. From 4.27.1 it re-includes four files only, `Failures.md`, `Failures.jsonl`, `CLAUDE.md` and `AGENTS.md`, under `bin/**/Reports/`, `TestResults/` and `.logs/kronikol/`. Before, it re-included the whole of `bin/`, so a search swept every build output and the report data file with it, and it could not reach `.logs/kronikol/` when `.gitignore` excluded `.logs/`. Re-run `init-agents` to replace an older block.

which installs the same three files and adds the instruction block to `CLAUDE.md` and `AGENTS.md`:

```
.claude/skills/kronikol-test-debugging/
  SKILL.md
  references/commands.md
  scripts/query.py      # a smaller fallback for a machine without the .NET 10 SDK
CLAUDE.md               # the block, appended - the rest of the file is left alone
AGENTS.md               # byte-identical: Claude Code reads one, Codex, Cursor and Copilot the other
```

`init-agents` is **safe to re-run**, and re-running it is how you upgrade: the block lives between
`<!-- kronikol:begin -->` and `<!-- kronikol:end -->` and is replaced in place, so a second run neither
duplicates it nor touches anything you wrote around it. Files that have not changed are reported as
`unchanged` and not rewritten. It refuses a directory that does not exist rather than creating one, so a
mistyped path costs you an error rather than a tree of files somewhere unexpected.

The three files are also still readable in the repository, if you would rather copy them:
[`templates/skills/kronikol-test-debugging/`](https://github.com/lemonlion/Kronikol/tree/main/templates/skills/kronikol-test-debugging).
That folder is the single canonical copy - the twelve templates pack it, `init-agents` embeds it, and the
Kronikol repository itself installs it, with a test pinning all four to the same bytes.

The fallback script is for a machine without the .NET 10 SDK, where neither the tool nor the report's own
`query.cs` can run. It supports only `summary`, `failures`, `steps`, `services`, `grep` and `http`; every
other verb needs the engine and will error under the script. Its counts and its addresses are pinned
against the real tool's, so an address it prints is one you can paste into `kronikol query`.

The skill's description tells the agent to load it whenever a Kronikol report exists and the question is
about test behaviour. The individual files:
[SKILL.md](https://github.com/lemonlion/Kronikol/tree/main/templates/skills/kronikol-test-debugging/SKILL.md) ·
[references/commands.md](https://github.com/lemonlion/Kronikol/tree/main/templates/skills/kronikol-test-debugging/references/commands.md) ·
[scripts/query.py](https://github.com/lemonlion/Kronikol/tree/main/templates/skills/kronikol-test-debugging/scripts/query.py).

**The ladder.** What the skill teaches, in one line:

```
Failures.md → summary → failures | scenarios → steps s3 → services s3 → interactions s3 → http s3/i47 --keys → --path $.x
```

Stop at the first rung that answers the question. Most stop at the third — and on a failing run, rung
zero is often the whole answer: `Failures.md` sits in the reports directory and is meant to be read
whole. It is written on every run, green ones included, so finding it missing means the run did not
finish rather than that nothing broke. See
[Generated Reports](Generated-Reports#failuresmd-and-failuresjsonl).

**Recipes worth knowing even without the skill:**

| The question | The command |
|---|---|
| why did these tests fail? | `failures` |
| how do I re-run just this test? | `repro` - the `dotnet test --filter` line per failure, from the frame it was thrown in |
| the number on screen is wrong | `grep "<value>" --values` then `http <addr> --path` |
| did it even call X? | `services` |
| was that the real service or a stub? | `parties` |
| did the test make these calls, or the service, and why? | `interactions --group-by origin,cause,service` (5.20.0) |
| which example row broke? | `steps s3` and `annotations s3` |
| what broke since yesterday? | `diff <report> --baseline`, or `diff old.json new.json` |
| what differs between the failing run and the re-run? | `diff <reports-dir> --baseline-run last-failed` (3.28.0) |
| show me the flow | `flow s3`, never the diagram |
| the report shows X but I can't find it | `note s3/d0` |

**Text, not `--json`.** If you are the one reading the output, read the text: `--json` costs roughly twice
the tokens for the same facts. Reach for it when you are writing a script around the tool, or building on
top of it — see [`--json`](#--json) above.

## See also

- [Generated-Reports](Generated-Reports) — what is actually in the data file
- [AI-Integration-Prompt](AI-Integration-Prompt) — the prompt for integrating Kronikol with an agent
- [Diagnostics-and-Debugging](Diagnostics-and-Debugging) — when the problem is the capture, not the test
- [Merging-Parallel-Reports](Merging-Parallel-Reports) — `kronikol merge`
- [Ingesting-External-Captures](Ingesting-External-Captures) — `kronikol ingest`
- [Exporting-to-OpenTelemetry](Exporting-to-OpenTelemetry) — `kronikol export`
- [Generated-Reports](Generated-Reports#ctrf-reportjson-optional) — `kronikol ctrf` and the CTRF document
- [Service-Card](Service-Card): `kronikol card` and the service card
