> **Note:** This page covers **diagram splitting** — when a diagram has too many interactions to fit in a single image. For truncating or redacting content **within** individual diagram notes (wide tokens, large bodies, sensitive data), see [[Filtering and Redacting Diagram Content]].

The library automatically handles large content using three splitting mechanisms:

## Splitting Triggers

| Trigger | Threshold | What it does |
|---|---|---|
| **Encoded PlantUML length** | 2,000 characters (`DefaultMaxEncodedDiagramLength`) | When the URL-encoded PlantUML exceeds this limit, the diagram is split to stay within PlantUML server URL length limits. |
| **Response note size** | 15,000 characters (`MaxResponseNoteChunkLength`) | Large response bodies are split across multiple diagram segments with "Continued From Previous Diagram" / "Continued On Next Diagram" markers. |
| **Estimated diagram height** | 12,000 pixels (`MaxEstimatedDiagramHeight`; for `BrowserJs` reports `ReportConfigurationOptions.BrowserFragmentMaxHeight`) | When the estimated rendered height exceeds this limit (calculated from arrow count × 45px + note lines × 18px), the diagram is split to prevent excessively tall images. In the browser the split produces separately rendered fragments (`div.puml-fragment`); smaller fragments render and re-render faster on the render workers (4,000–6,000 measured ~20 % faster on note-heavy reports) at the cost of more fragment seams — see [[PlantUML Browser Rendering#how-rendering-runs-3045]]. |

Additionally:

- **Long URLs exceeding 100 characters** are wrapped across multiple lines in the diagram.
- **Lines exceeding 800 characters** (`MaxLineWidth`) are wrapped to prevent rendering issues.

When a split occurs, the new diagram continues with the same participants and auto-numbered steps, maintaining visual continuity.

None of these line-wrapping or splitting mechanisms hide text from the report search: deep search (3.0.70+, see [[Search Syntax]]) normalizes the formatter's line breaks away, so a long token, URL or minified payload that is physically wrapped across several diagram lines is still found as one contiguous string.

In browser-rendered reports a note split across fragments is still **one note**: the hover buttons (**+**/**−**, the arrows, double-click) and the `Y`/`J` format toggle on any of its chunks act on the whole note, and the right-click copy commands read the same shared state — so collapsing or converting it from the third fragment behaves exactly like doing so from the first (fixed in 3.0.67; previously buttons on continuation chunks could drive an unrelated note).

---

## Statement-Length Limits (3.0.48+)

Splitting happens *between* lines. It cannot help when a **single statement** is longer than PlantUML's parser accepts — and the parser does not report that as a length problem:

- an over-long **message** matches no parse rule, so the parser abandons the whole diagram and the fragment renders as `Syntax Error?`, taking every other call in it down with it;
- an over-long **coloured note bar** — and, on the 1.2026.8beta1 build, an over-long **block opener** — overflows the engine's own JavaScript stack (`RangeError: Maximum call stack size exceeded`) and produces no SVG at all (on the 1.2026.6 build block openers were a parse limit like messages).

**The message limit is PlantUML's own; the other two belong to the JavaScript build.** Measured both ways — real Java PlantUML via `Kronikol.PlantUml.Ikvm`, and by extension `PlantUmlRendering.Local`, refuses a 2,001-character message exactly as the JS build does, but draws a 2,000-character `loop` label and a 3,000-character coloured `hnote` without complaint. So the 2,000 cap is load-bearing whichever renderer you use, while `MaxBlockLabelChars` and `MaxColouredNoteBarChars` are concessions to the TeaVM build that `BrowserJs` and `NodeJs` use — which is the default, and the one that produces a self-contained report anyone can open. Because the same generated source may be rendered either way, every cap is applied when the source is written rather than when a renderer is chosen.

> **Measuring this is easy to get wrong.** When a message statement is too long the parser falls back to reading the source as a *class* diagram, and that fallback often succeeds — drawing classes named after the tokens, echoing the label text, and emitting no `Syntax Error?` banner at all. A check of the form "is the label in the SVG?" therefore passes for both outcomes. The signal that separates them is that a sequence diagram draws each participant **twice**, as a head box and a foot box.

Kronikol caps what it emits against the engine it ships (measured on `plantuml-js …@v1.2026.3beta6-patched`, re-verified unchanged on the `@v1.2026.6-patched` build that replaced it in 3.0.50, and re-measured on the stock `@v1.2026.8beta1-0e4f452` build that replaced *that* in 3.0.76 — only the TeaVM-build artifacts moved, all upward, so every constant stays safely under its cap); the constants sit under the measurements so a small engine drift does not reopen the bug:

| Statement | Measured cap | Kronikol's constant |
|---|---|---|
| `caller -[#colour]> service: label` | **exactly 2,000** characters of *whole trimmed statement*, on every build measured — a longer participant alias leaves a shorter label, not a longer statement | `MaxMessageStatementChars` = 2,000 |
| `loop`, `alt`, `opt`, `group` | 1,476–1,484 on 1.2026.6 (a parse limit); ~3,660–5,641 on 1.2026.8beta1 (a stack overflow, so the edge wobbles between processes) | `MaxBlockLabelChars` = 1,471 |
| `hnote across … #black:<color:white>…` (the plain step-delimiter bar) | 1,458 on 1.2026.6; ~4,124 on 1.2026.8beta1 (same wobble) | `MaxColouredNoteBarChars` = 1,400 |
| `hnote across <<stepDelimiter>><<stepBody>>: …` (v3.0.78's table/doc-string-carrying bar — no inline colour tags, styled via `.stepBody`) | no crash and no size refusal measured at 15.9k characters | rides `MaxNoteLineChars` = 16,000 |
| note bodies, `note over a : …`, uncoloured `hnote across` | 16,371–16,398 (16,370–16,377 on 1.2026.8beta1 — unchanged) | `MaxNoteLineChars` = 16,000 |

`PlantUmlCreator`'s `maxUrlLength` (default 100) controls where a long URL **wraps for display**, not how long the label may get: a 5,300-character path becomes 53 display chunks joined by a literal `\n` escape plus indentation, and one 5,410-character statement. That is what this cap exists for.

**Nothing is lost when a request label is truncated.** The untruncated `PathAndQuery` is appended to the note beside the arrow, under a `[Full path]` heading and chunked like every other note value, so it stays visible, searchable and copyable. Note bodies are not capped at the message limit, and the plain step-delimiter bar is the only note form that is capped low. Since v3.0.78 a bar carrying a data table, a doc string or multi-line step text switches to the styled `<<stepBody>>` form, which has no inline colour tags and therefore escapes the coloured-bar crash cap entirely — it truncates only at the 16,000-character note ceiling. A pathologically wide table under that ceiling cannot crash the engine either: past the `maxSvgSize` limit it refuses with a legible "Diagram too large" message, and hiding steps re-renders the diagram without the bar.

The request label is not the only capped emitter. User-action arrow labels (a long Playwright locator is one message statement), response arrow labels, and `loop`/`partition` labels (capped at the block-opener limit) are cut the same way. Only the request label gets the `[Full path]` note preservation; the others are simply truncated with the marker.

A truncated statement ends with `…`.

Capture-time truncation of *bodies* (`…truncated (N chars total)`) is visible from the query tool too:
`kronikol query values` and `kronikol query diff` surface the marker the same way `kronikol query body`
does, so an aggregate or a diff computed over a capped body is never mistaken for one over the full
payload.

**Backstop.** Every generated line passes through one guard in `DiagramBuilder`, which classifies it (message, block opener, coloured note bar, note, note body, comment, directive) and caps only what the engine caps — so a future emitter that forgets cannot reintroduce the failure. Notes, comments, preprocessor directives and participant declarations are left exactly as they were.

**Diagnosis.** If a statement past the limit ever does reach the engine, the `BrowserJs` renderer's failure block now names the offending line, its kind and its length, instead of showing a bare `Syntax Error?` with the raw source. See [[PlantUML Browser Rendering#when-the-engine-cannot-draw-a-diagram]] for the browser-side view of both failure modes.
