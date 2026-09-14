## Cross-Run History

A report describes one run. The question a failing build actually raises is about the runs before it:
*is this failure new, or has main been red since Tuesday? Is this the one that flips? Did this scenario
get slower last week, or just now?* Since 3.9.0 Kronikol answers those from a **ledger** — an
append-only `.kronikol/history.jsonl` in the repository that every run reads and appends to — and says
what it found on every surface it already had: the failures digest, the CTRF document, the run-end
pointer, and `kronikol query`.

Nothing is hosted, nothing needs credentials, nothing runs a server. Fifty runs of a two-hundred-scenario
suite measured 228 KB. The design record is `plans/CROSS_RUN_HISTORY_PLAN.md` in the repository.

**Status by release.** 3.9.0 ships the ledger, the verdicts, the digest/CTRF/pointer surfaces,
`kronikol query history` and the `kronikol history` maintenance verbs. 3.10.0 adds the CI gate,
quarantine, rename aliases, the doctor and imports from CTRF and Allure. 3.11.0 renders history in the
HTML report (a sparkline and verdict beside each scenario, a History section beside the timeline,
`$flaky` in the search box) and adds `merge --history`.

## What you get

A second run of a suite whose `Pay with an expired card` passed last time and fails now writes this at
the top of `Failures.md`:

```
**History:** 1 broke (against 12 earlier runs on main). Failures are worked through regressions first, …
```

and under the failure:

```
History: **broke** — passed in gh:18273645:1 (abc1234), failing now · last runs `PPPPPPPPPPPF`
```

The run-end pointer and the CI job summary carry the same one line — `history: 1 broke, 2 flaky
(against 12 earlier runs on main)` — and `kronikol query failures` prints the same `history:` line under
each failure whenever a ledger is there to read. `ctrf-report.json` sets `flaky` from the ledger (so a
CTRF consumer's flaky table sees what the last runs saw, not only what this run's retries saw) and adds
`extra.kronikolHistory` per test.

Every surface says the same thing because the verdicts are computed once, before any output is written,
and handed to all of them.

## Setup

For a project inside a git repository there is nothing to do: the run finds the repository above its test
output and reads and writes `<root>/.kronikol/history.jsonl`. The first run creates it. Commit it, and add
the merge attribute so two branches that both appended merge without a conflict:

```
kronikol history init
```

writes the header line and adds `history.jsonl merge=union text eol=lf` to `.gitattributes` (idempotent —
run it twice and it says so).

Where the ledger is, in order:

1. `ReportConfigurationOptions.HistoryFilePath`.
2. The `KRONIKOL_HISTORY` environment variable. The value `off` switches history off for the run — no
   ledger read, no fragment written, no diagnostic — which is what a test suite that generates reports
   in-process wants (Kronikol's own test projects set it in `test.runsettings`).
3. The nearest `.kronikol` directory or `.git` entry above the test output directory, then above the
   reports directory. The closer marker wins, so a project that keeps its own `.kronikol` under a
   repository-level `.git` uses its own.

Nothing found still writes the run's `History.run.json` fragment and records a `HistoryUnavailable`
diagnostic naming the fix: `git init`, or `kronikol history init`, or `HistoryFilePath`, or
`KRONIKOL_HISTORY`.

### On CI

A CI checkout is discarded, so a run that merely *found* the repository's ledger does not append to it
(`WriteHistoryLedger = null`, the default: append when the ledger was named explicitly, or when the run
is not on CI). It writes `History.run.json` beside its report instead — one file per run, part of the
artifact by construction, race-free because one process wrote it into its own directory — and a step
after the test jobs folds them in:

```
kronikol history gate   <reports-dir>        # 3.10.0: exit 1 on a new failure, before the run is recorded
kronikol history record <reports-dir>...     # every History.run.json under the inputs, in path order
```

Eight shards of one workflow run share a run id (`gh:<run id>:<attempt>` on GitHub Actions,
`ado:<build id>:1` on Azure DevOps) and fold into **one** ledger line. A run already recorded is skipped
as a duplicate, so re-running the step is safe. A re-run of a failed job has a different attempt number
and is a different run, so it never erases the failure it re-ran. On a provider Kronikol does not
detect, set `HistoryRunId` from the pipeline's own variables — `gitlab:$CI_PIPELINE_ID:1`.

To read the ledger *during* the CI run — so `Failures.md` in the artifact already carries the verdicts —
fetch it from wherever it is kept and set `KRONIKOL_HISTORY` to the file. (Naming the ledger explicitly
also makes the run append to it; set `WriteHistoryLedger = false` if the fold step is the one writer.)

### Sharded and filtered runs

A run that lacks more than `HistoryPartialThreshold` (10%) of the previous run's scenarios — one test in
the debugger, a `--filter`, a crashed half — is recorded as **partial**: nothing is reported absent from
it, and it is not the run the next one is compared against. The heuristic runs when the line is
appended, against the ledger, so the shards of one run do not each declare themselves partial.
`HistoryPartialRun` overrides it either way.

## The verdicts

Per scenario, computed within the run's **branch stream** (its branch on CI; runs off CI form the
`local` stream), over the last `HistoryWindow` (50) runs:

| Verdict | Meaning |
|---|---|
| `broke` | failing now, passing in the previous run that had a verdict — a regression |
| `failing` | failing now and in the previous run; the evidence says since which run and for how many |
| `always-failing` | failing in every run of the window; never seen passing |
| `fixed` | passing now, failing in the previous run |
| `flaky` | it has failed, recovered and failed again, at or above `HistoryFlakyRate` (0.1) — or it passed on a retry the runner reported |
| `new` | not in any earlier run of the stream |
| `slower` | above the window's 95th-percentile duration by `HistorySlowerBy` (1.5×), in this run *and* the previous one |
| `behaviour-changed` | the same status with a different **set of calls** than the previous run — the evidence gives the call counts |
| `reordered` | the same calls in a different order; only with `HistoryReordered = true`, because parallel steps reorder calls run to run |
| `unstable-shape` | the set of calls changes in most runs, so behaviour verdicts are suppressed for it |
| `quarantined` | on `.kronikol/quarantine.json` (3.10.0); additive |
| `unknown` | no verdict: a defaulted result, or a failure with nothing earlier to compare against |

**Flip rate, not fail rate.** A scenario that failed five of ten in one block flipped once — it broke and
was fixed. One that failed five of ten alternating flipped nine times — it is flaky. The fail rate is
the same and cannot tell them apart. Only a pass or a fail counts as a verdict: skipping a test for a
week neither creates nor hides flakiness, and a defaulted result (a scenario whose process died mid-run
and took `ResultWhenUnknown`) is recorded as `?`, never as the default, so a crashed worker cannot poison
a trend.

**Behaviour, not only status.** With `HistoryShapes` on (the default) every scenario's calls are
fingerprinted: `caller>service method templated-uri status`, with GUIDs, hex ids, ULIDs, timestamps and
bare numbers in the path templated away and query keys kept but values dropped. Two fingerprints are
recorded — one order-insensitive (the primary signal) and one ordered — plus the call count. A scenario
that still passes but now makes five calls where it made three is `behaviour-changed`, which no status
verdict would show. There is deliberately no base64 rule: measured, it templated route words like
`customers`.

Flakiness and duration verdicts need `HistoryMinRuns` (5) verdicts; below that the status verdicts still
apply and every surface says how many runs are recorded.

At run level: the scenarios **absent** (in the previous full run of the stream, not in this one, and
this one not partial), the new `caller>service` dependency pairs, the pass-rate and duration series.

## Reading it back: `kronikol query history`

```
kronikol query history <report>                          # every scenario with a verdict, regressions first
kronikol query history <report> --flaky                  # only the flaky ones (also --new --failing --regressed --changed)
kronikol query history <report> s3                       # one scenario: verdicts, the numbers, its last runs
kronikol query history <report> --branch main --compare-branch feature/x
kronikol query history <report> --json
```

The ledger is `--history FILE`, else `$KRONIKOL_HISTORY`, else the `.kronikol/history.jsonl` above the
report's directory or the working directory. The `History.run.json` beside the report is preferred as
the run's own line (it carries the fingerprints); without it the report itself is read, and the tool says
that behaviour verdicts are off. See [Querying Reports](Querying-Reports#history) for the output.

## Maintenance: `kronikol history`

| Verb | What it does |
|---|---|
| `record <dir\|fragment>...` | fold every `History.run.json` under the inputs into the ledger |
| `init` | create the ledger above the working directory and add the `merge=union` attribute |
| `show [--suite NAME] [--window N]` | what the ledger holds: per suite, the runs, the streams, the last run |
| `verify` | check the file's structure; exit 1 with every finding when it is not sound |
| `prune [--window N]` | rewrite without the runs outside the window — a **read-cost** control, not a storage one: dropping the oldest line breaks git's delta chains and makes the repository larger |
| `compact [--window N]` | rewrite in the current format, every run kept, error text kept for the window |
| `gate <report\|dir> [--fail-on LIST] …` | the CI gate: exit 1 on what the ledger says is new — see below |
| `quarantine <sid> --reason TEXT [--by NAME] [--until DATE]`, `--release`, `--list` | `.kronikol/quarantine.json` beside the ledger |
| `rename <old-sid> <new-sid>` | `.kronikol/aliases.json`: history recorded under the old id reads as the new one |
| `record … --accept-renames` | write the renames `record` suggests |
| `doctor` | the ledger, its companions, the merge attribute, what is damaged or expired |
| `import <report\|dir>... [--from-ctrf\|--from-allure] [--suite NAME] [--branch NAME] [--run-id ID]` | runs from reports the run did not write |

All take `--history FILE`. Nothing rewrites the ledger during a test run; `prune` and `compact` are the
only rewrites and both are explicit.

## The gate: `kronikol history gate`

```
kronikol history gate ./Reports                                   # exit 1 on a new failure; everything else read out
kronikol history gate ./Reports --fail-on new-failures,flaky      # also trip on flakiness
kronikol history gate ./Reports --max-new-failures 2 --min-pass-rate 0.95
kronikol history gate ./Reports --fail-on duration-regression --slower-by 2
```

A gate that fails on any red cannot tell a regression from the test that has flipped for a month, and
a team that cannot tell them apart learns to ignore red. This one trips on what the ledger says is
**new** and reads the rest out loud without tripping.

| Category | Trips when | Default |
|---|---|---|
| `new-failures` | more than `--max-new-failures` (0) scenarios fail now with the `broke`, `new` or `unknown` verdict and are neither flaky nor quarantined | on |
| `flaky` | any scenario the ledger calls `flaky` (the flip rate is `--flaky-threshold`, default 0.1) | off |
| `duration-regression` | any scenario `slower` than the window's p95 by `--slower-by` (1.5), this run and the last | off |
| `behaviour-change` | any scenario with the same status and a different set of calls | off |
| pass rate | `--min-pass-rate X` and the run's passed ÷ (passed + failed) is below it | off |

Below `HistoryMinRuns` recorded runs (five) the flaky, duration and behaviour categories are
**advisory**: printed with the word `advisory`, never tripped on, because the ledger does not have
those verdicts yet. A regression and the pass rate are enforced from the first run. The output lists
every category with its scenarios, verdicts and evidence, the pass rate, and ends with `gate: passed`
or `gate: FAILED (new-failures 1 > 0)`. Exit 0 clean, 1 tripped, 2 usage — an unknown `--fail-on`
category, a report that cannot be read, or no ledger at all. `--branch NAME` reads against another
stream, as `query history` does.

The gate needs the ledger *before* the run's own line is recorded — it compares the report against
the runs that came before it — so on CI it goes between the test step and `kronikol history record`.
A quarantined failure trips nothing in any category.

## Quarantine, renames, the doctor, imports

```
kronikol history quarantine aaaabbbbccccdddd --reason "flaky since the DB upgrade, ticket 123" --by me --until 2026-12-31
kronikol history quarantine aaaabbbbccccdddd --release
kronikol history quarantine --list
kronikol history rename aaaabbbbccccdddd eeeeffff00001111
kronikol history record ./Reports --accept-renames
kronikol history doctor
kronikol history import ./old-reports/run-41 ./old-reports/run-42
kronikol history import ./ctrf --from-ctrf --suite Checkout
kronikol history import ./allure-results --from-allure --suite Checkout --branch main
```

**Quarantine** is `.kronikol/quarantine.json` beside the ledger, committed like the ledger. A
quarantined scenario still runs and still records; it carries the `quarantined` verdict on every
surface and never trips the gate. A `--reason` is required — the ticket, the sentence a reviewer reads
in the diff — and `--until` expires the entry on a date. The stable id is the `sid:` the query output
prints (`kronikol query history <report> s3` shows it); the prefix is accepted.

**Renames.** A scenario whose stable id changed — it moved feature, or was retitled — would otherwise
read as one deletion and one `new`. `rename <old> <new>` writes `.kronikol/aliases.json` and the history
recorded under the old id reads as the new one; the ledger is never rewritten. `record` notices the
likely renames on its own — an id present only in the previous full roster whose feature and name
match an id present only in the new one — prints them as suggestions, and `--accept-renames` writes
them. Suggested by default, written only when asked.

**Doctor** prints one page: where the ledger is and what `KRONIKOL_HISTORY` says, format and
generator, damaged lines, the suites with their runs and streams, runs recorded without a suite, the
`merge=union` attribute beside it, the quarantine list with any expired entry, the alias file. Exit 1
with `doctor: N problem(s)` when anything needs a hand; each line says what to run.

**Import** records runs the ledger did not see. A Kronikol reports directory imports from its
`TestRunReport.json` — the run id from the CI metadata, durations, branch and commit — so a ledger
started today can be back-filled from the artifacts kept. `--from-ctrf` reads a
[CTRF](https://ctrf.io) document from any tool: `extra.stableId` when the writer set one, otherwise the
id is computed from `--suite`, the test's `suite` and its name the way Kronikol computes its own;
`retries` becomes attempts, the failure `message` the error key, `environment.branchName` the stream.
`--from-allure` reads an `allure-results` directory: the latest attempt per `historyId`, the attempt
count, `broken` as failed, the `feature` or `suite` label as the feature. `--run-id` and `--branch`
override what the file says. Imported runs carry results, attempts and durations; behaviour verdicts
need the `History.run.json` a Kronikol run writes.

## Options

All on `ReportConfigurationOptions`; see [Report Configuration](Report-Configuration#cross-run-history).

| Option | Default | Purpose |
|---|---|---|
| `HistoryFilePath` | `null` | the ledger, instead of the resolved one |
| `HistoryRunId` | `null` | the run identity on a CI provider Kronikol does not detect |
| `HistoryWindow` | `50` | runs looked back over; also bounds the read cost |
| `HistoryMinRuns` | `5` | verdicts needed before flaky and slower are judged |
| `HistoryDurations` | `true` | record durations (the slower verdict and the duration trend) |
| `HistoryShapes` | `true` | record the interaction fingerprints and call counts |
| `HistoryErrorKeys` | `true` | keep the first line of each failure message (≤ 200 chars) as the cluster key; `false` keeps a hash only, so no message text reaches the ledger |
| `HistoryFlakyRate` | `0.1` | the flip rate at or above which a scenario is flaky |
| `HistorySlowerBy` | `1.5` | the factor over the p95 that makes a run slower |
| `HistoryPartialThreshold` | `0.10` | the share of the previous run a run may lack before it is partial |
| `HistoryPartialRun` | `null` | say outright whether the run is partial |
| `HistoryReordered` | `false` | report a reorder of the same calls |
| `GenerateHistoryFragment` | `true` | write `History.run.json` beside the report |
| `WriteHistoryLedger` | `null` | append to the ledger: `null` = when named explicitly or off CI; `true` always; `false` never |
| `EmbedHistoryInReport` | `true` | render history in `TestRunReport.html` (3.11.0) |

## The file

One header line, roster lines, run lines — each a JSON object on one line, ASCII-escaped, LF-terminated,
keys in a fixed order, so the same run serialises to the same bytes on every platform and git sees one
line. A **roster** is the ordered scenario list a run's results are positional against, interned under
a content hash of the suite and its ids: the same set is the same key on every branch (so `merge=union`
de-duplicates it) and a different set is a different key. A **run** references its roster by hash and
carries one result character per position — `P` passed, `F` failed, `S` skipped, `B` bypassed, `A`
skipped after failure, `?` no verdict, `.` absent — plus attempts, durations, calls, the two
fingerprints, error keys (text per line, so a dropped line loses nothing else) and dependency pairs.

Appends take an exclusive lock with a jittered retry — measured, a plain append from thirty-two
processes silently lost a third of its lines on every file system tried — and a writer that cannot win
the lock within its budget says so and keeps the fragment. Readers scan every line but parse only the
windowed runs per suite; a damaged line (a torn tail from a killed process) is skipped and counted, and
the next append starts on a fresh line. A file declaring a newer `historyFormatVersion` is refused by the
reader and the writer alike: an older line in a newer file is a file neither version reads correctly.

The ledger never holds a request or response body. It holds scenario names, feature names, source
locations, the first line of failure messages (or a hash of it), URI *shapes* with the variable parts
templated away, and branch names and commit shas.

## Diagnostics

| Kind | When |
|---|---|
| `HistoryUnavailable` | no ledger could be found, the file declares a newer format, it stayed locked past the retry budget, a companion file beside it could not be read, or the append failed; the message names what to do |
| `HistoryPartialRun` | the run was recorded as partial by the threshold |
| `HistoryLedgerDamaged` | lines were skipped; `kronikol history verify` names them |

A test run never fails over its history: everything that stops it is one of these.
