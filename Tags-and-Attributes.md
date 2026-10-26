Tags group and filter the scenarios in the generated reports. Kronikol also reads two markers of its own, the happy path and the endpoint, and neither of them is a tag.

## Happy Path

Mark a scenario as a "happy path" to support filtering in the HTML reports.

| Framework | How to mark |
|---|---|
| **xUnit** | `[HappyPath]` attribute on the test method |
| **NUnit** | `[HappyPath]` attribute on the test method; on a `[TestCase]` method it marks every case (since 5.0.0) |
| **MSTest** | `[HappyPath]` attribute on the test method |
| **TUnit** | `[HappyPath]` attribute on the test method, or on the class to mark every test in it (it is TUnit's `[Category("Happy Path")]`) |
| **BDDfy** | `.WithTags("happy-path")` |
| **LightBDD** | `[HappyPath]` attribute on the scenario method (from `Kronikol.LightBDD.Core`; it extends `LabelAttribute`) |
| **ReqNRoll** | `@happy-path` tag on the Gherkin scenario or its `Examples:` block |

The happy-path names are `happy-path`, `happy_path`, `happypath` and, since 5.0.0, `Happy Path`, in any case. A category or label the framework gives a test marks the happy path too when it has one of these names, so NUnit's `[Category("happy-path")]` means what `@happy-path` means in Gherkin. A happy-path name sets the happy-path flag and is not a tag.

In the HTML reports, happy path scenarios are **sorted first** within each feature and display a "Happy Path" badge.
Set the **Happy paths** filter to **Only** to show only happy path scenarios, or to **Hide** to leave them out (5.0.0;
before, a "Happy Paths Only" toggle in the filtering toolbar). The report's Tags row starts with a Happy Path chip,
and `@"Happy Path"` in the search keeps them.

## Endpoint

Associate a feature/test class with an API endpoint. This appears as metadata in the reports.

| Framework | How to set |
|---|---|
| **xUnit** | `[Endpoint("/api/cake")]` attribute on the test class |
| **NUnit** | `[Endpoint("/api/cake")]` attribute on the test fixture class |
| **MSTest** | `[Endpoint("/api/cake")]` attribute on the test class |
| **BDDfy** | `.WithTags("endpoint:/api/cake")` |
| **ReqNRoll** | `@endpoint:/api/cake` tag on the Gherkin `Feature` |

## Tags

A tag is a name on a feature or on a scenario, given through the framework's own tagging. Each level keeps its own list, and a scenario's tags in the report are its feature's tags, then its own, each once.

| Framework | Scenario tags | Feature tags |
|---|---|---|
| **xUnit v3** | `[Trait("Category", "smoke")]` on the test method | `[Trait("Category", "smoke")]` on the test class |
| **xUnit v2** | `[Trait("Category", "smoke")]` on the test method | `[Trait("Category", "smoke")]` on the test class or one of its base classes |
| **NUnit 4** | `[Category("smoke")]` on the test; for a `[TestCase]`, its `Category = "smoke"` and the method's `[Category]` | `[Category]` or `[TestFixture(Category = "smoke")]` on the fixture, `[Category]` on a `[SetUpFixture]` above it, and `[assembly: Category("smoke")]` |
| **MSTest** | `[TestCategory("smoke")]`, or any other `TestCategoryBaseAttribute`, on the test method | the same on the test class (a base class's included) and on the assembly |
| **TUnit** | `[Category("smoke")]` on the test method | `[Category]` on the test class (a base class's included) and on the assembly |
| **BDDfy** | the scenario's `.WithTags("smoke")`, then the xUnit test's `Category` traits | none: a story has no tags |
| **LightBDD** | `[Label("smoke")]` and `[ScenarioCategory("smoke")]` on the scenario method | `[Label]` on the feature class |
| **ReqNRoll** | the scenario's own Gherkin tags, its `Rule:`'s and its `Examples:` block's | the `Feature:`'s tags (Reqnroll's `FeatureInfo.Tags`) |
| **Cucumber Messages** (`kronikol ingest`) | the scenario's own Gherkin tags, its `Rule:`'s and its `Examples:` block's | the `Feature:`'s tags |
| **Tests NDJSON** (`kronikol ingest`) | the `tags` of the test's `start` record | the tags every scenario of the feature carries |

- **The `category:` prefix is read and dropped.** `@category:smoke` in Gherkin and `.WithTags("category:smoke")` in BDDfy are the tag `smoke`, with no warning, so a scenario tagged both `@smoke` and `@category:smoke` has one tag. A `category:` value is a tag whatever it spells: `@category:happy-path` is the tag `happy-path`, not the happy path.
- **Kronikol's markers are not tags.** A happy-path name sets the happy-path flag (see [Happy Path](#happy-path)). `endpoint:/x` sets the feature's endpoint where tags are the framework's own markup: ReqNRoll's and Cucumber's Gherkin tags, BDDfy's tags and a tests capture's `tags`. NUnit, MSTest, xUnit and TUnit take the endpoint from `[Endpoint]` (see [Endpoint](#endpoint)), and a category or a LightBDD label written `endpoint:/x` is neither a tag nor the endpoint. No xUnit trait key other than `Category` is read, and no NUnit or TUnit property, so `[HappyPath]`, `[Endpoint]` and a trait such as `[Trait("Produces", "openapi.json")]` add no tag.
- **Case.** Tags that differ only in the case of an ASCII letter are one tag (`Smoke` and `smoke`), spelled as the report first meets it. Other letters do not fold: `Über` and `über` are two tags.
- **A feature's tags count for every one of its scenarios** and are drawn once, on the feature. A tag a scenario repeats from its feature is the feature's and is not drawn again on the scenario.
- **A feature made of several parts carries the tags all its parts share** (5.2.7): two NUnit fixtures of one class (`[TestFixture("chrome", Category = "Chrome")]` and `[TestFixture("firefox", Category = "Firefox")]`), two classes of one name in two namespaces, or two feature files of one title. Each scenario keeps its own part's other tags. Before 5.2.7 the feature took the tags of whichever part's test came first, so every test of the other parts carried them and their own were nowhere.
- **Gherkin.** A `Rule:`'s tags reach its scenarios and no others. The happy path is read from a scenario's own tags and its `Examples:` block's only.
- **LightBDD.** `[HappyPath]` sets the flag and is not a tag. A `[ScenarioCategory]` on the class reaches every scenario without saying which level it came from, so it stays on each scenario.
- **xUnit v2** reads the traits on both of its capture paths, the test framework's results sink and the `[TestTracking]` attribute. Assembly-level traits are not read.
- **Retries.** A retried scenario shows one retry badge, drawn from its attempt (`retry 2` for a third attempt). The ingest lanes no longer add `retry N` labels, so an author's own `retry 2` tag is an ordinary tag.

### In the report

- The filter box has one **Tags** row: a chip per tag with the number of scenarios carrying it, Happy Path first, and **Untagged** for the scenarios with no tag (a happy path counts as tagged). A click turns a chip on or off; with the row's 2-WAY / 3-WAY switch on 3-WAY, it cycles through has, has not and off, and Alt+click or right-click sets has not (5.10.0; before, every row was three-way). The row's ANY/ALL switch says whether a scenario needs any of the chosen tags or all of them. It starts on ANY, or where `ReportToggleDefaults.TagFilterMode` sets it ([[Report Configuration › Toggle Default Start States|Report-Configuration#toggle-default-start-states]]).
- Choosing a feature's tag picks every scenario of that feature.
- A row of more than 30 tags starts with the 30 the most scenarios carry and an "N more" chip that shows the rest.
- `@smoke` in the search, or from 5.11.0 `tag:smoke`, reads the same tags as the row, Happy Path included, ignoring case, and `@"two words"` finds a tag with a space. See [[Search and Filter Syntax › Tag Filtering (@tag)|Search-Syntax#tag-filtering-tag]].
- Each scenario's element carries `data-tags`: its tags, each percent-encoded, joined with commas. It replaces `data-labels` and `data-categories`.
- A link to a filtered report names the tags in `tags=` (has), `tagx=` (has not), `tagmode=` and, when the reader turned the row three-way, `tagstates=3` ([[Generated Reports › Deep links|Generated-Reports#deep-links-scenario--and-sid-]]).

Before 5.0.0 a scenario had two lists, labels and categories. Only a category had a button in the report (in a Categories row), only LightBDD and ReqNRoll made categories, and the xUnit, NUnit, MSTest and TUnit adapters read neither. [[Migrating to v5: tags|Migrating-to-v5-Tags]] lists what the change means for code, data files and links.

To mark the tests a pull request added or edited, as worked out by your own detector and without changing the test code, see [[Marking New and Changed Tests]].

## DocString

Gherkin DocString content (triple-quoted blocks in `.feature` files) is captured as part of scenario steps and rendered as `<pre>` code blocks in the HTML reports. The optional media type (e.g. `json`, `xml`) specified after the opening `"""` delimiter controls syntax highlighting in the rendered output.

| Framework | How to use |
|---|---|
| **ReqNRoll** | Use triple-quoted `"""` blocks in `.feature` files. Optionally specify a media type: `"""json` |

## Step Comments

Step comments (text annotations on individual test steps) are captured and rendered in the HTML reports below the step text. In LightBDD, step comments are added via the `StepExecution.Current.Comment()` API.
