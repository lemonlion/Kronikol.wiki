## Overview

Kronikol can read the **Cucumber Messages** protocol directly. Any runner that emits it — `playwright-bdd`
(`cucumberReporter('message')`), `cucumber-js --format message`, Cucumber-JVM
`--plugin message:target/messages.ndjson` — becomes a first-class Kronikol producer: the feature description,
rules, backgrounds, `Given`/`When`/`Then` keywords, data tables, doc strings, scenario outlines with their
example values, step outcomes, exceptions, retries and attachments all reach `TestRunReport.html` and
`Specifications.html` **without a Kronikol adapter in the test process**.

```bash
kronikol ingest ./captures \
  --tests ./captures/tests.ndjson \
  --cucumber-messages ./cucumber/messages.ndjson \
  -o ./Reports
```

The messages file is *not* an interaction capture. Keep it **outside** the directory you pass as an input —
`kronikol ingest` scans input directories recursively for `*.ndjson` / `*.jsonl` and would otherwise try to
replay it as traffic. (If it does end up inside one, naming it on `--cucumber-messages` removes it from the
capture set; the recommendation stands because the intent is clearer.)

---

## What it is for

[[Ingesting External Captures|Ingesting-External-Captures]] already gives an out-of-process runner a way to
supply scenario names, outcomes, steps and assertions: the *tests NDJSON*. That format is deliberately small.
A BDD runner knows much more than it can express there — which steps came from a `Background:`, which `Rule:`
a scenario belongs to, which row of an `Examples:` table produced it, what the data table under a step held.
Rather than grow the tests format until it becomes a second Gherkin, Kronikol reads the one the BDD world
already standardised on.

The result is a living document that reads like the feature file, with the captured traffic of each scenario
underneath it.

---

## What maps to what

| Cucumber Messages | Kronikol |
|---|---|
| `GherkinDocument.feature.name` / `.description` | `Feature.DisplayName` / `Feature.Description` |
| feature tags | `Feature.Tags` (minus the conventions below) |
| `Rule` | `Scenario.Rule` |
| `Background` steps | `Scenario.BackgroundSteps` — **explicit**, never guessed |
| `Pickle.name`, scenario `description` | `Scenario.DisplayName`, `Scenario.Description` (an outline row's name is the pickle's, its placeholders filled by Gherkin, as the Reqnroll lane names it since 5.4.3) |
| `Pickle.astNodeIds` → outline + example row | `Scenario.OutlineId`, `ExampleValues`, `ExampleRawValues` (a column the `Examples:` table names twice keeps its leftmost value since 5.4.4, the one Gherkin fills the row's name and steps with; through 5.4.3 it kept the rightmost) |
| `Pickle.tags` | `Scenario.Tags` (the pickle's tags less its feature's: the scenario's own, its rule's and its `Examples:` block's) / `Feature.Endpoint` |
| Gherkin step `keyword` (`Given `, `And `, `But `…) | `ScenarioStep.Keyword` (as authored) |
| `PickleStep.type` (`Context`/`Action`/`Outcome`) | the step's phase, in any Gherkin language (an `And` carries the type it continues) — used for phase attribution and `--separate-setup`'s boundary (4.1.0+; before, only an English keyword got a phase) |
| `PickleStep.text` (placeholders expanded) | `ScenarioStep.Text` (+ `TextSegments` highlighting the substituted values) |
| step `dataTable` | a tabular `StepParameter` named `table`, and (v3.0.78+) a table drawn inside the step's delimiter bar. The pickle step's `argument.dataTable` — an outline row's placeholders already substituted — is preferred over the authored Gherkin table; older streams without it fall back to the authored one. |
| step `docString` | `ScenarioStep.DocString` / `DocStringMediaType`, and (v3.0.78+) lines inside the delimiter bar. `argument.docString` (substituted) preferred, authored fallback. |
| `TestStepFinished.testStepResult.status` | `ScenarioStep.Status` — see the table below |
| `…​.duration` | `ScenarioStep.Duration` |
| `…​.exception.message` / `.stackTrace` | step `Comments` + `Scenario.ErrorMessage` / `ErrorStackTrace`, and a failed step's `FailureMessage`, which `Failures.md` prints under it (4.2.0+) |
| Gherkin step `location` | `ScenarioStep.SourceFile` (the feature file's name) and `SourceLine` (4.2.0+; parsed and dropped before) |
| `TestStepStarted.timestamp` | the `<<stepDelimiter>>` bar in the sequence diagram |
| hook test steps | dropped, or steps named by the hook with `--include-hooks`, in the order they ran |
| `Attachment` | `Scenario.Attachments` / `ScenarioStep.Attachments` |
| `TestCaseStarted.attempt` | retries — last attempt wins (`Scenario.Attempt`), which the report shows as one retry badge, `retry 2` for a third attempt (5.0.0; before, each earlier attempt left a `retry N` label). From 4.2.0 an earlier attempt's calls are left out of the scenario and counted in a diagnostic: the `kronikol-test-id` stays the same across a test's retries, so before 4.2.0 they joined the scenario the last attempt built. An earlier attempt that minted an id of its own is left out by that id, where before its reporter records and calls made a scenario of their own |
| `TestRunStarted` / `TestRunFinished` | the run window in the report header |

Statuses map as `PASSED → Passed`, `SKIPPED`/`PENDING → Skipped`, `FAILED`/`UNDEFINED`/`AMBIGUOUS → Failed`,
with one exception (4.6.2+): a step reported `SKIPPED` while a later Gherkin step of the same attempt finished `PASSED`
or `FAILED` was skipped over, not skipped with the rest, and is `Bypassed`. Its message is the step's bypass reason,
drawn under the step and written as `bypassReason`, not a comment. Hooks and steps that never ran (`UNDEFINED`,
`AMBIGUOUS`, `PENDING`) do not count as a later step that ran; no Cucumber runner measured (playwright-bdd 9.2,
cucumber-js 12.9) runs a step after skipping one for any other reason. A skipped **last** step stays `Skipped`:
nothing in the messages tells it from a step that skipped the rest of the scenario. A tests file that says
`bypassed` for the step covers it, since with `--tests` a `bypassed` step record carries its status and reason onto
the Gherkin step with its text (see [[Ingesting External Captures|Ingesting-External-Captures]]).
A scenario's result is its worst step result: `Failed`, then `Skipped`, then `Bypassed`, then `Passed` (4.6.2+; a
bypassed step made the scenario `Skipped` before).

### Tag conventions

The same conventions the [[ReqNRoll integration|Integration-ReqNRoll-xUnit3]] uses, with the leading `@` stripped:

| Tag | Effect |
|---|---|
| `@happy-path` (`@happy_path`, `@happypath`) | `Scenario.IsHappyPath` — the scenario sorts first and is highlighted |
| `@category:<name>` | the tag `<name>`: the prefix is read and dropped (a category before 5.0.0) |
| `@endpoint:<path>` | `Feature.Endpoint` |
| anything else | a tag: `Scenario.Tags` for the scenario's own, its `Rule:`'s and its `Examples:` block's, `Feature.Tags` for the `Feature:`'s |

A scenario's tags are its pickle's tags less its feature's, so a `Rule:`'s tags reach its scenarios and no others.
The feature's tags count for every scenario of the feature in the report, and are drawn once, on the feature. The
happy path is read from the scenario's **own** tags and its `Examples:` block's only. Before 5.0.0 a plain tag on a
`Rule:` reached no scenario, and a `@category:` tag was read from the pickle's tags as a category. See
[[Tags and Attributes › Tags|Tags-and-Attributes#tags]].

To mark the scenarios a pull request added or edited, as your own detector found them, see
[[Marking New and Changed Tests]].

---

## Joining the captured traffic — `kronikol-test-id`

Cucumber ids are not Kronikol test ids, so on their own the messages give you the Gherkin structure but no
traffic under it. The join is one attachment: have a hook attach the 32-hex Kronikol test id (the same value
the fixture stamps on the outgoing requests, and the W3C trace id) under the name **`kronikol-test-id`**.

```ts
// playwright-bdd — steps/hooks.ts
import { createBdd } from 'playwright-bdd';
const { Before } = createBdd(test);

Before(async ({ $testInfo }) => {
  await $testInfo.attach('kronikol-test-id', { body: kronikolTestId, contentType: 'text/plain' });
});
```

The importer uses that value as `Scenario.Id`, so the captured interactions (`testId` on the wire), the
reporter's `ui`/`assertion` events and the Gherkin structure all converge on one scenario.

Without it the importer mints `<pickleId>#<attempt>` and records a warning that interactions cannot be joined
— the scenario still renders, it just has no traffic.

---

## Bypassing a step: `kronikol-bypass`

A step that skips over part of its own logic and lets the steps after it run is **bypassed**: the report draws
it with the ↷ status and its reason under it, and its scenario reads `Bypassed` unless another step failed or
skipped the rest. From 4.7.0 a step says so with one attachment, named **`kronikol-bypass`**, its body the
reason:

```ts
// playwright-bdd: a step that cannot run where the tests run
Then('mock Gemini served the summary', async ({ $testInfo }) => {
  if (process.env.DEPLOYED) {
    await $testInfo.attach('kronikol-bypass', {
      body: 'mock Gemini is not in the deployed path',
      contentType: 'text/plain',
    });
    return;
  }
  // ... the check itself
});
```

- The step is `Bypassed` whatever status its runner gave it. playwright-bdd reports a step that returns early as
  `PASSED`, so without the attachment the report would say it passed.
- The name is matched ignoring case. The first body with text is the reason; an empty body bypasses with no
  reason; a `BASE64` body is decoded.
- The attachment is never written out as a file, as `kronikol-test-id` is not.
- A step that failed stays failed, and the body joins its comments. One made in a hook, or on no step, bypasses
  nothing, and a warning names the scenario.

Without the attachment a bypass is read from the step's status where it can be: a step reported `SKIPPED` while
a later step of the same attempt ran was skipped over (see the status mapping above). That rule cannot see a
bypassed **last** step, which reads like one that skipped the rest of the scenario: the attachment can, and so can
a tests file's `bypassed` step record. playwright-bdd's `$test.skip(condition, reason)` is not a bypass: it skips the
rest of the test, and the messages carry no reason for it.

---

## `kronikol ingest` options

| Option | Default | |
|---|---|---|
| `--cucumber-messages <file>` | — | A Cucumber Messages NDJSON. **Repeatable** — pass one per shard/worker. |
| `--include-hooks` | off | Keep hook steps (`BeforeEach hook`, …) as steps in the report, in the order they ran: a hook before the first step comes before the steps, the others after them. Before 4.26.4 every kept hook came after the steps, so the step markers no longer matched the steps one for one and the calls made in a step lost their step. |

Programmatically:

```csharp
IngestPipeline.Run(new IngestRequest
{
    InteractionFiles = Directory.GetFiles(".logs/taps", "*.ndjson"),
    TestsFile        = ".logs/taps/tests.jsonl",
    CucumberMessagesFiles = [".logs/cucumber/messages.ndjson"],
    IncludeHooks     = false,
    Options          = options,
});
```

Reading and synthesising can also be driven directly:

```csharp
var messages = CucumberMessagesReader.ReadFile("messages.ndjson");
var result   = CucumberFeatureSynthesizer.Build(messages);   // Feature[], markers, warnings
```

---

## Two sources, one report

When both `--tests` and `--cucumber-messages` are given, **the messages win for structure**:

- for every scenario the messages own, the Gherkin model replaces whatever the tests file produced — feature,
  description, rule, background, keywords, tables, doc strings, example values and outcomes. The reporter's own
  `step` events for those scenarios are dropped, so the diagram never grows a second set of delimiter bars, all
  but what a `bypassed` one says (4.6.2+): a level-0 `bypassed` step record carries its status and `bypassReason`
  onto the Gherkin step with its text, the k-th record with a text onto the k-th step with it (from the test's
  last attempt), unless that step failed; records that match no step are counted in one diagnostic;
- the tests file still contributes what only it knows: `assertion` events (nested under the Gherkin step whose
  time window contains them — the ✓/✗ rows and the notes in the diagram), UI actions, the attachments the
  reporter recorded (each joined with the messages' copy of the same artefact, so it is listed once: see
  [Attachments](#attachments)), the identity, and a failure message when no Gherkin step failed (a runner-level
  timeout);
- scenarios the messages do **not** own — plain unit tests, the `--fold-unknown` bucket — are kept untouched
  and rendered after the Gherkin features. The stack's start-up `--setup-window` keeps is the exception: its
  feature is drawn first (5.3.0).

Step delimiter bars, assertion notes and interactions all go through the ordinary ingest machinery: the
importer synthesises the same `start`/`step`/`end` records the tests format uses, so nothing about the diagram
is special-cased for Cucumber.

---

## Attachments

An `Attachment` envelope carries either a `url` (the producer kept the file) or an inline `body`. Inline
base64 bodies are written to a staging folder and then copied into `<reports>/attachments/` by the report
generator, exactly like any other [[attachment|Generated-Reports]]; a `url` is resolved to a local path and
copied the same way: a `file:` URI to its path, and a relative `url` against `--attachments-base` (4.27.2; it was read
against the tool's own folder), the working directory when none is given. A body that cannot be written (not
base64, or a folder that refuses it) is in the run's `AttachmentFailure` entry (4.27.2; it was an `Other`). `kronikol ingest` deletes its staging folder once the report is written (4.24.0), unless the
report still links into it because a file could not be copied; a library caller that sets
`CucumberSynthesisOptions.AttachmentsDirectory` keeps its folder and its files, but for a decoded copy that `CucumberFeatureMerger.Merge` replaced with the reporter's own file, which it deletes once no entry links it. The display name gains an
extension derived from the media type when it has none (`end-screenshot` → `end-screenshot.png`). It is a label
only: the media type decides whether the report draws an attachment inline. Plain-text bodies are not written
out by default (`CucumberSynthesisOptions.WriteTextAttachments`); the `kronikol-test-id` and `kronikol-bypass`
attachments never appear in the report, whatever that option says, and from 4.24.0 neither does a tests file's
record of either for a scenario the messages own.

**With `--tests` as well** (4.24.0, #175), every artefact is described twice: playwright-bdd embeds each
attachment in the messages, and the reporter recipe records the file Playwright or the test wrote. Each attachment
of the tests file, the scenario's and, by its `step` index, a step's, is paired, one to one and in order, with a copy of the same name anywhere the messages put one:
the scenario, a Gherkin step, a background step, a hook step kept by `--include-hooks`. The name may be the
producer's own (`trace`) or the one shown with an extension (`trace.zip`), compared ignoring case, and when the
reporter's file can be read the two must also have the same bytes, since two artefacts may share a name. The pair
is one entry under the reporter's name, where the messages put it, so a screenshot taken inside a step is on that
step's row. The reporter's files that can be read pair first; one that cannot (Playwright empties `test-results/` on
its next run, or another process holds the file) then pairs by its name with a copy that can be read. The pair links
the reporter's file when that can be read and the messages' copy when it cannot, with the media type of the file it
links, and a copy the messages name by a `url` whose file is gone pairs with the reporter's file by its name. Two files with one name and
different bytes are both kept, and a diagnostic counts them. Before 4.24.0 only the scenario's own list was
compared, by the displayed name, so Playwright's `trace`, `video`, `screenshot` and `error-context` and everything
attached inside a step were listed and stored twice. Before 4.26.4 a tests record with a `step` index was dropped for a scenario the messages own, a reporter's file that was gone could take the copy another file's bytes matched, and one held by another process was listed beside the copy.

---

## Tolerance and diagnostics

The reader never fails an ingest because of the messages file:

- an envelope type this version does not consume is counted and ignored. Those every producer writes and no
  report shows (`source`, `stepDefinition`, `parameterType`, `undefinedParameterType`, `suggestion`, the
  run-level hook envelopes) go unremarked; any other (a `parseError`, an `externalAttachment`, a type a future
  schema adds) is named in a warning (4.6.2+; before, every unconsumed envelope was counted in one warning);
- unknown properties inside an envelope it does consume are ignored;
- a line that is not valid JSON is counted and skipped;
- an empty file yields an empty model.

The counts and the human-readable reasons come back as `CucumberSynthesisResult.Warnings` (malformed lines,
unread envelope types, scenarios with no `kronikol-test-id`, named in one warning, duplicate ids, attachments
that could not be written) and, from 4.6.2, reach the run's diagnostics: `kronikol ingest` prints them, and
`kronikol query summary` and the labs page list them. Before 4.6.2 nothing read them.

Producers are not all equally careful with timestamps. playwright-bdd 9.2 stamps a step it never reached
(`SKIPPED` after a failure) with the *test case's* start time, and stamps `testCaseFinished` before the last
step reports back. The importer therefore keeps step starts monotonic within a scenario and takes the scenario
end as the later of `testCaseFinished` and the last `testStepFinished` — otherwise a `Then` bar would sort
before the `When` that failed.

---

## Producer notes

| Producer | Command |
|---|---|
| playwright-bdd 9.x | `cucumberReporter('message', { outputFile: '../.logs/cucumber/messages.ndjson' })` — see [[Integration Playwright]] |
| cucumber-js | `npx cucumber-js --format message:messages.ndjson` |
| Cucumber-JVM | `--plugin message:target/messages.ndjson` |

Kronikol targets the **protocol**, not a runner: the golden fixture in the test suite comes from
playwright-bdd 9.2.0 (Cucumber Messages 32.2.0), and any other producer of the same schema works unchanged.

---

## See also

- [[Ingesting External Captures]] — the interaction and tests NDJSON formats, `kronikol ingest`
- [[Integration Playwright]] — the header-stamping fixture and the playwright-bdd recipe
- [[Step Tracking]], [[Assertion Tracking]] — what the bars and ✓/✗ notes mean
