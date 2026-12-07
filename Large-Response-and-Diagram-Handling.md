> **Note:** This page covers **diagram splitting** — when a diagram has too many interactions to fit in a single image. For truncating or redacting content **within** individual diagram notes (wide tokens, large bodies, sensitive data), see [[Filtering and Redacting Diagram Content]].

The library automatically handles large content using three splitting mechanisms:

## Splitting Triggers

| Trigger | Threshold | What it does |
|---|---|---|
| **Encoded PlantUML length** | 2,000 characters (`DefaultMaxEncodedDiagramLength`) | When the URL-encoded PlantUML exceeds this limit, the diagram is split to stay within PlantUML server URL length limits. |
| **Response note size** | 15,000 characters (`MaxResponseNoteChunkLength`) | Under `NodeJs`, `Local` and `Server`, large response bodies are split across multiple diagram segments with "Continued From Previous Diagram" / "Continued On Next Diagram" markers when the diagram is generated. Under `BrowserJs` the page splits them instead, when it draws the diagram; since 5.4.0 it first draws a payload longer than `PayloadScrollLines` body lines (40 by default) that many lines tall, with a scroll box over it, and splits only what is still over the limit (see [A Long Payload Scrolls in Its Box](#a-long-payload-scrolls-in-its-box-540)). Since 3.30.1 the split falls between lines, and a single line longer than the limit is cut after the last space that fits, so an escaped character is never cut in two. |
| **Estimated diagram height** | 12,000 pixels (`MaxEstimatedDiagramHeight`; for `BrowserJs` reports `ReportConfigurationOptions.BrowserFragmentMaxHeight`) | When the estimated rendered height exceeds this limit (calculated from arrow count × 45px + note lines × 18px), the diagram is split to prevent excessively tall images. In the browser the split produces separately rendered fragments (`div.puml-fragment`), which since 5.7.0 act as one diagram: one zoom, their participants lined up, one picture when copied (see [[PlantUML Browser Rendering › A Diagram Drawn in Parts|PlantUML-Browser-Rendering#a-diagram-drawn-in-parts-522-one-diagram-since-570]]). On the current engine smaller fragments are slower, not faster: at 4,000 px a note-heavy report took 56–66 % longer to render than at the 12,000 default and 41–77 % longer to re-render on a note toggle (3.31.1; the 1.2026.6 engine had it the other way round) — see [[PlantUML Browser Rendering › How Rendering Runs (3.0.45+)|PlantUML-Browser-Rendering#how-rendering-runs-3045]]. Since 5.4.0 a payload drawn with its scroll box adds only the lines it draws to the estimate, not its whole body (see [A Long Payload Scrolls in Its Box](#a-long-payload-scrolls-in-its-box-540)). |

Additionally:

- **Long URLs exceeding 100 characters** are wrapped across multiple lines in the diagram.
- **Lines exceeding 800 characters** (`MaxLineWidth`) are wrapped to prevent rendering issues.

When a split occurs, the new diagram continues with the same participants and auto-numbered steps, maintaining visual continuity.

None of these line-wrapping or splitting mechanisms hide text from the report's search: deep filtering (3.0.70+, see [[Search and Filter Syntax|Search Syntax]]) normalizes the formatter's line breaks away, so a long token, URL or minified payload that is physically wrapped across several diagram lines is still found as one contiguous string.

In browser-rendered reports a note split across fragments is still **one note**: the hover buttons (**+**/**−**, the arrows, double-click) and the `Y`/`J` format toggle on any of its chunks act on the whole note, and the right-click copy commands read the same shared state — so collapsing or converting it from the third fragment behaves exactly like doing so from the first (fixed in 3.0.67; previously buttons on continuation chunks could drive an unrelated note). From 5.4.0 fewer notes are split: a payload longer than `PayloadScrollLines` body lines (40 by default) is drawn that many lines tall with a scroll box, and the page splits a note only where what it draws is still over 15,000 characters (with the option at `0`, every note over that size, as before; see [A Long Payload Scrolls in Its Box](#a-long-payload-scrolls-in-its-box-540)).

## A Long Payload Scrolls in Its Box (5.4.0+)

Under `BrowserJs` a payload whose body would draw more than `ReportConfigurationOptions.PayloadScrollLines` lines is drawn that many lines tall, and a scroll box over it holds the whole body. The option is 40 by default, the figure used below. That covers an expanded payload longer than 40 body lines, and one truncated at a Payload length of 50, 60, 80 or 100 lines, whose box holds the lines that length keeps and its `...`. A payload truncated at 40 lines or fewer, and a collapsed payload, draw as before.

Such a note draws its header lines (`Content-Type` and the others) as before, then the first 40 lines of its body, a `...` line, and one clear row as wide as the widest line of the whole body, which paints nothing and keeps the note as wide as the full payload. Where that line is wider than the note wraps at, the row is cut at a space to what fits on one row, the width the whole payload draws at. Where the body's lines are so long that 40 of them would carry the note past the 15,000 characters at which the page splits a note across diagrams, it draws fewer, so it stays one note with one box. The scroll box, an HTML element inside the SVG (in a `foreignObject`), lies over the body rows and holds the body as text in the note's font; the rows under it are hidden once it is filled. The headers stay drawn above the box.

Before 5.4.0 an expanded payload was drawn in full. The engine draws each word and each space as a `<text>` of its own, so a payload of 1,500 lines was about 11,000 drawn elements, cut into three diagrams with "Continued On Next Diagram". On a test of 40 calls with every payload expanded, four of them 1,500 lines long and twelve 150, the diagram drawn in full came to 17 fragments and 53,854 drawn text elements and took 2.5 s; capped, it comes to 3 fragments and 6,218 elements and takes 1.2 s.

Reading a payload in its box:

- **The box is made and filled** only when its note comes within a window height of the window. Until then the note shows its 40 lines and `...`.
- **The wheel** over the box scrolls the box, not the page, and the box keeps its place in the note at every zoom (in WebKit too from 5.11.0, which until then drew the box outside its card while the diagram was zoomed or shrunk to fit).
- **The box is a Tab stop** named for what it holds, such as "Payload, 1,500 lines". While it has the focus, the arrow keys, Page Up, Page Down, Home and End scroll it, and the report's own keyboard shortcuts leave it alone.
- **A drag** inside the box selects its text and a click places the caret, without panning the diagram or changing whether it is selected. The note's hover buttons show over the box as over the rest of the note.
- **A `FocusFields` payload's emphasis** shows in the box as bold and coloured text, and a form body's grey `&` after each field and a long URL's grey "[Full path]" line show as the note draws them.
- **A box drawn again**, by a toggle or a JSON/YAML switch, starts where the reader left it.
- **The browser's own find** (Ctrl+F) reads the box's text once the box is filled; until then it sees only the 40 lines drawn.
- **A search result's line** in the payload (5.11.0) builds the box if it is not built yet, scrolls it to the words and marks them there ([[Search and Filter Syntax › The search and its results|Search-Syntax#the-search-and-its-results]]).

**Copies.** Copy Highlighted Text keeps the line breaks of what is selected in the box, and a selection from the note's headers down into the box copies the headers and the lines of the box it takes in. Copy box text gives the whole payload, and Copy current box text what the note shows, its headers and the text in its box, never the rows drawn under the box. A copied or saved picture (Copy as SVG, Copy as PNG) draws the note's 40 lines and its `...`, never the box, and Copy current PlantUML source copies the source before the cap. See [[Inline SVG Rendering]] and [[PlantUML Browser Rendering › Copying Note Text (3.0.86+)|PlantUML-Browser-Rendering#copying-note-text-3086]].

**The option.** It is on by default from 5.4.0, so a report that sets nothing draws its long payloads this way. `0` never caps: every payload is drawn in full, as through 5.3, and one longer than 15,000 characters is split across diagrams as the table above says. Otherwise the value must be 10 to 1000; any other value fails report generation, whatever draws the diagrams, with an error naming the range. The `Server`, `Local` and `NodeJs` renderers and the CI summary run none of the page's scripts and always draw every payload in full. `kronikol merge` and `kronikol ingest` write their reports at 40: the option has no command-line equivalent. See [[Report Configuration|Report-Configuration#reportconfigurationoptions]].

---

## Statement-Length Limits (3.0.48+)

Splitting happens *between* lines. It cannot help when a **single statement** is longer than PlantUML's parser accepts — and the parser does not report that as a length problem:

- an over-long **message** matches no parse rule, so the parser abandons the whole diagram and the fragment renders as `Syntax Error?`, taking every other call in it down with it;
- an over-long **coloured note bar** overflows the engine's own JavaScript stack (`RangeError: Maximum call stack size exceeded`) and produces no SVG at all, only the error's text. The same stack runs out, since the 1.2026.8beta1 build, on a long **block opener** (on the 1.2026.6 build openers were a parse limit like messages), and on a long **component diagram edge label**, **participant name**, **activity action** or **swimlane**: the engine draws its `RangeError` picture, or `Syntax Error?` where the overflow happens while it chooses a command (an opener, a name or an action), in place of the whole diagram (capped since 4.14.5).

**5.0.0's engine draws far past every stack limit here.** Its TeaVM, 0.17.0-dev-2, no longer walks a pattern once per character on the stack: in node it draws a `loop` label of 16,000 characters, a coloured bar of 6,000 and a participant's name of 8,000, and fails past those only where the diagram is wider than its 98,304-pixel limit; in a Chrome worker an earlier master on the same TeaVM drew an edge label of 102,400 characters and a participant's name of 12,800, in both its engines. It still runs out of stack on deep nesting (from about 2,000 groups inside one another in node), and fails that as text. The constants below stay where the 4.x engine's worker put them in 5.0.0 (see [[The Wasm engine|PlantUML-Browser-Rendering#the-wasm-engine-500]]).

**The message limit is PlantUML's own; every other limit here belongs to the JavaScript build.** Measured both ways — real Java PlantUML via `Kronikol.PlantUml.Ikvm`, and by extension `PlantUmlRendering.Local`, refuses a 2,001-character message exactly as the JS build does, but draws a 2,000-character `loop` label and a 3,000-character coloured `hnote` without complaint. So the 2,000 cap is load-bearing whichever renderer you use, while every other cap is a concession to the TeaVM build that `BrowserJs` and `NodeJs` use — which is the default, and the one that produces a self-contained report anyone can open. Because the same generated source may be rendered either way, every cap is applied when the source is written rather than when a renderer is chosen.

> **Measuring this is easy to get wrong.** When a message statement is too long the parser falls back to reading the source as a *class* diagram, and that fallback often succeeds — drawing classes named after the tokens, echoing the label text, and emitting no `Syntax Error?` banner at all. A check of the form "is the label in the SVG?" therefore passes for both outcomes. The signal that separates them is that a sequence diagram draws each participant **twice**, as a head box and a foot box.

Kronikol caps what it emits against the engine it ships. The caps were measured on `plantuml-js …@v1.2026.3beta6-patched`, re-verified on the `@v1.2026.6-patched` build that replaced it in 3.0.50, re-measured on the stock `@v1.2026.8beta1-0e4f452` build of 3.0.76, and measured again on `@plantuml/core@1.2026.8`, the npm release Kronikol loads since 3.31.1, where every pin holds and every edge sits within a few characters of the build before. On these builds the block-opener and coloured-bar edges are not parser limits: they are where V8's stack runs out, so they move with the runtime. Under node 25.9 with its default stack they sit near 2,000 characters, where the node of 2026-09-04 gave 3,660 to 5,641, and a larger stack draws past 5,000. The engine's regex library (TeaVM's port of `java.util.regex`) walks some patterns once per character on the JavaScript stack, which the JVM does not, so `Server` and `Local` rendering never meet these edges. Since 4.14.5 every stack cap is set where the stack is smallest: the Web Worker `BrowserJs` renders in, whose stack is half the page's, with V8's optimizing compilers off (as an enterprise policy or a browser's security mode can set). Chromium 147 and Chrome 154 on Windows and Chromium 147 on Linux agree there to the character (`tools/render-bench/results/statement-limits-worker-2026-10-10.txt`). Until 4.14.5 the block-opener and coloured-bar caps came from node, whose stack is the page's, and both failed in a cold worker with the JIT on, the default. The constants sit under the lowest measurement, so neither an engine drift nor a runtime with a smaller stack reopens the bug:

| Statement | Measured cap | Kronikol's constant |
|---|---|---|
| `caller -[#colour]> service: label` | **exactly 2,000** characters of *whole trimmed statement*, on every build measured — a longer participant alias leaves a shorter label, not a longer statement | `MaxMessageStatementChars` = 2,000 |
| `loop`, `alt`, `opt`, `group` | 1,476–1,484 on 1.2026.6 (a parse limit); from 1.2026.8beta1 a stack overflow, so the edge moves with the runtime and wobbles between processes: 1,980–2,041 on npm 1.2026.8 under node 25.9, 3,660–5,641 under the node of 2026-09-04. In the worker: from 1,010 cold with the JIT on, 840 with the optimizing compilers off | `MaxBlockLabelChars` = 600 (1,471 until 4.14.5) |
| `hnote across … #black:<color:white>…` (the plain step-delimiter bar) | 1,458 on 1.2026.6; from 1.2026.8beta1 a stack overflow too: 2,005–2,008 on npm 1.2026.8 under node 25.9, about 4,124 under the node of 2026-09-04. In the worker: from 1,040 cold with the JIT on, 880 with the optimizing compilers off | `MaxColouredNoteBarChars` = 600 (1,400 until 4.14.5) |
| `hnote across <<stepDelimiter>><<stepBody>>: …` (v3.0.78's table/doc-string-carrying bar — no inline colour tags, styled via `.stepBody`) | no crash and no size refusal measured at 15.9k characters | rides `MaxNoteLineChars` = 16,000 |
| note bodies, `note over a : …`, uncoloured `hnote across` | 16,371–16,398 (16,370–16,377 on 1.2026.8beta1 and on npm 1.2026.8, unchanged) | `MaxNoteLineChars` = 16,000 |
| the text inside an internal-flow link: `[[#iflow-<id> …]]` on a request arrow, `[[#iflow-rel-… …]]` on a component edge drawn with stats through the public API (3.30.4) | not a parser limit: the Chromium worker `BrowserJs` renders in overflows its stack parsing a long link, from 980 characters in a worker whose JIT has not warmed up and from 475 with V8's optimizing compilers off; the page's main thread, node, Firefox and WebKit draw every length measured. On a component edge the engine walks the whole label, link or not, so the edge's own cap, in the next row, binds first | `MaxLinkedLabelChars` = 350 |
| a component diagram edge's label, as written, linked or not (4.14.5) | not a parser limit: the engine walks the whole label on the stack, so the worker fails from 550 characters with the optimizing compilers off and from 1,750 to 1,910 cold with the JIT on; the main thread with the optimizing compilers off from 1,080; Firefox and WebKit draw every length to 2,000 | `MaxComponentEdgeLabelChars` = 375 |
| a participant's name and alias, in a sequence or component diagram, and an activity diagram's swimlane (4.14.5) | in the worker with the optimizing compilers off: from 280 characters of a sequence participant's name, 310 to 340 of a component node's, 540 of a swimlane | `MaxParticipantNameChars` = 200 |
| an activity diagram's action, a span's name (an instrumentation may name a span after its SQL) (4.14.5) | in the worker: from 820 characters with the optimizing compilers off, 990 cold with the JIT on | `MaxActivityActionChars` = 600 |

`PlantUmlCreator`'s `maxUrlLength` (default 100) controls where a long URL **wraps for display**, not how long the label may get: a 5,300-character path becomes 53 display chunks joined by a literal `\n` escape plus indentation, and one 5,410-character statement. That is what this cap exists for.

**Nothing is lost when a request label is truncated.** The untruncated `PathAndQuery` is appended to the note beside the arrow, under a `[Full path]` heading and chunked like every other note value, so it stays visible, searchable and copyable. Note bodies are not capped at the message limit, and the plain step-delimiter bar is the only note form that is capped low. Since v3.0.78 a bar carrying a data table, a doc string or multi-line step text switches to the styled `<<stepBody>>` form, which has no inline colour tags and therefore escapes the coloured-bar crash cap entirely — it truncates only at the 16,000-character note ceiling. A pathologically wide table under that ceiling cannot crash the engine either: past the `maxSvgSize` limit it refuses with a legible "Diagram too large" message, and hiding steps re-renders the diagram without the bar.

A message from a participant whose alias is a block's or a note's keyword (a service called Group, Loop or Note) is
capped as a message (5.9.1): the guard read `group -> svc : …` as a block's label and cut it at that limit, or as a note
and never cut it. A block opener is read as the engine reads one, in any case, `par2` too, and after a `&`.

The request label is not the only capped emitter. User-action arrow labels (a long Playwright locator is one message statement), response arrow labels, and `loop`/`partition` labels (capped at the block-opener limit) are cut the same way. Only the request label gets the `[Full path]` note preservation; the others are simply truncated with the marker. Since 4.14.5 a component diagram edge's method list is cut by whole entries and ends `…, +N more`, keeping its call and test counts (every call is still in its scenario's sequence diagram), and a `RelationshipLabelFormatter`'s label is cut at its end. A participant's name is cut at 200 characters and its alias takes a hash of the whole name, so two services whose names share their first 200 characters keep a participant each. Since 4.14.10 a name holding any character outside ASCII takes the hash too: an alias keeps only ASCII letters, digits and underscores, so two names of one length written in another script came out as the same run of underscores and drew as one participant. An activity action is cut at 600, and the note a scenario gets when its diagram cannot be produced is held to the 16,000-character note ceiling.

**The text inside a link is capped lower (3.30.4).** With internal-flow tracking on, the default, a request
label sits inside its `[[#iflow-<id> …]]` link. A component diagram edge's method list sits inside
`[[#iflow-rel-… …]]` only when the diagram is generated with stats through the public API, which no generated
report does (see [[Component-Diagrams|Component-Diagrams#stats-driven-labels]]). Parsing a long link overflows the stack of the Chromium worker that `BrowserJs` renders
in, and the diagram's place then holds `RangeError: Maximum call stack size exceeded` and nothing else, so the
text inside a link is cut at 350 characters, measured as written. The link always stays closed, a cut request
label keeps its `[Full path]` note, and a component edge keeps the stats line after its link. Without
internal-flow tracking a request label keeps the 2,000-character limit.

A truncated statement ends with `…`. A cut, and a name or label broken onto display lines, never falls between the two halves of a character written as two UTF-16 code units, such as an emoji, which would draw as `�` (until 4.14.10 they could).

Capture-time truncation of *bodies* (`…truncated (N chars total)`) is visible from the query tool too:
`kronikol query values` and `kronikol query diff` surface the marker the same way `kronikol query body`
does, so an aggregate or a diff computed over a capped body is never mistaken for one over the full
payload.

## Diagram Width (3.0.85+)

Length caps and height splitting both leave one axis unbounded: **how wide a diagram draws**. That
matters twice over.

- A diagram wider than its container is **scaled down**, not scrolled (`svg { max-width: 100% }`), so
  past the container more pixels mean smaller text. An over-wide diagram is unreadable in the report
  long before anything crops it.
- PlantUML's default `PLANTUML_LIMIT_SIZE` is **4096 pixels**, and a diagram past it is not
  rejected — it is **cropped**, silently, keeping the top-left corner and discarding the rest, with
  no error in the output and nothing in the log. From a reader's side the diagram is simply missing
  most of what it should show.

> **The 4096 limit is raster-only.** Measured through real Java PlantUML, the same source drew SVG at
> **24,185 px uncropped** and PNG at **exactly 4,096**. So the crop bites `PlantUmlImageFormat.Png`
> rendering and a source someone copies out of the report and rasterises on plantuml.com — never the
> in-report browser render, whose engine runs at `maxSvgSize: 98304`. The width bounds below are
> nonetheless applied to everything Kronikol emits, because the scaled-down-and-unreadable problem
> applies to every renderer.

`skinparam wrapWidth` is no substitute for them. Measured against real Java PlantUML it does not
reach message labels, `loop`/`group` labels, participant boxes, titles or activity diagrams at all,
and where it does apply it only breaks at **whitespace** — and the text that gets long (locator
chains, connection strings, tokens, fully-qualified type names, minified payloads) frequently has
none. The line breaks have to be in the source.

| Emitter | Bound | Was |
|---|---|---|
| Sequence **participant names** (`ServiceName` / `CallerName`) | broken onto 80-character display lines | unbounded; an 800-character name drew **5,650 px** (610 after) |
| Sequence **user-action labels** (a Playwright locator chain, a UI adapter action) | broken onto 100-character display lines, before the 2,000-character statement cap | unbounded below the cap; **11,154 px** measured |
| **User-action note bodies** (`trace.Content`) | creole-neutralised and broken like every other note body | bypassed the note formatter entirely; **13,165 px**, and a `**` in a detail string styled the text instead of showing |
| **Assertion notes** | broken onto 110-character display lines | bypassed the note formatter; **8,003 px** for a connection string |
| **Step-delimiter bars** | broken onto 110-character display lines | **9,450 px** for a step quoting a JWT |
| **Step-bar table cells** | elided against a shared row budget | creole cells never wrap, not even at spaces; **5,243 px** for one payload cell |
| **Activity diagrams** (internal flow) | `skinparam wrapWidth` **and** a 100-character budget, on node labels and swimlane names | the only family with neither; **11,032 px** for one EF-shaped `DisplayName` |
| **Diagram titles** (component diagram and its diff) | broken onto 100-character display lines | titles never wrap at any width; **7,978 px** |
| **Participant count** | a diagram splits when its participant row would grow past the budget, and each fragment declares only the participants it draws | no width or count guard of any kind |

The participant-count guard is the one an ordinary suite reaches without any pathological input:
sequence width accumulates about **78 px per participant** even with names as short as `Service37`,
so 50 services drew 4,035 px and 60 drew 4,817 px — in **one** diagram, because encoded length and
estimated height were the only split triggers and a test that is merely *wide* reaches neither.

> Splitting alone was no width bound either. The prefix is built from the whole test's traces, so
> every fragment re-declared every participant the test ever touched and each fragment came out as
> wide as the unsplit diagram. Each fragment now declares only the participants it actually draws.
> Single-fragment diagrams — that is, nearly all of them — are unchanged byte for byte.

Unlike the other two triggers, the participant guard applies under `BrowserJs` as well. The encoded
length and estimated height of a diagram both change with note state, which is why browser reports
leave them to the browser to re-derive after every toggle; the number of participants a diagram
draws does not, so splitting on it at generation time is stable.

From 5.9.1 the estimate of the participant row starts again with each diagram. Until then it was kept, so once a
test had split for width every later call started a diagram of its own, a call's request and its answer apart: a test
touching 120 services drew 168 diagrams, and now draws four. A split that falls after the setup's last call no longer
starts the next diagram with an empty Setup box (`SeparateSetup`): the box is opened again only for setup that follows.

**Where the budget does not reach.** `DefaultTrackingDiagramOverride.InsertPlantUml` is arbitrary
user-authored PlantUML and is unbounded by design — if you inject a very wide construct, it draws
that wide. Activity diagrams have no **height** guard either — nothing corresponding to the sequence
path's `MaxEstimatedDiagramHeight`, and the internal-flow batcher splits on span count rather than
height. Because the 4096 limit is raster-only and these diagrams always render client-side, that
costs nothing in the report itself: a tall activity diagram is simply tall and the page scrolls. It
shows up where the width axis also does — a PNG render, or a source copied out and rasterised — at
around seventy nodes. Separate axes, neither closed by this work.

---

**Backstop.** Every generated line passes through one guard in `DiagramBuilder`, which classifies it (message, block opener, coloured note bar, note, note body, comment, directive) and caps only what the engine caps — so a future emitter that forgets cannot reintroduce the failure. Notes, comments, preprocessor directives and participant declarations are left exactly as they were.

**Diagnosis.** If a statement past the limit ever does reach the engine, the `BrowserJs` renderer's failure block now names the offending line, its kind and its length, instead of showing a bare `Syntax Error?` with the raw source. See [[PlantUML Browser Rendering › When the Engine Cannot Draw a Diagram|PlantUML-Browser-Rendering#when-the-engine-cannot-draw-a-diagram]] for the browser-side view of both failure modes.

## Very Large Reports and `kronikol merge` (5.35.1+)

A report file larger than one string can hold reads and writes: since 5.35.1 `kronikol merge` reads each shard one
scenario at a time, and a run or a merge writes an uncompressed data file (`CompressTestRunReport = false`) as a stream,
as the compressed one always was. What a merge needs in memory, and what it says when it runs out, is under
[[Merging Parallel Reports › Memory|Merging-Parallel-Reports#memory]].
