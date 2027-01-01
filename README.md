# suzuri-testbed

A test vault for [Suzuri](https://github.com/harrywang/suzuri). Every folder exercises one rendering surface, and the fixtures are written so a human can open them and verify behavior by eye — several are self-checking notes with a checklist at the top.

Open this folder itself in Suzuri. The wikilinks and the Python kernel discovery both assume the vault root is the worktree root.

## Layout

```
md/       markdown live preview (image-reload/ holds the image-caching check)
code/     Python REPL and notebook execution
latex/    LaTeX preview
typst/    Typst preview
quarto/   Quarto (.qmd) live preview and PDF preview
pdf/      PDF viewer
canvas/   JSON Canvas viewer
graph/    local graph of linked notes
screenshots/  the vaults suzuri.ai's screenshots are taken from
```

## md/ — markdown live preview

A small interlinked vault themed around inkstones (suzuri, 硯).

- `grinding-the-ink.md` is the hub note. It packs the whole live-preview feature surface into one screen — bold, wikilinks, an embedded image with a width attribute (`![|450](...)`), a pandoc-style citation, inline and display math, and a table.
- `duan-ratios.md`, `inkstone-care.md`, and `reading-list.md` are satellites. They exist so the hub's wikilinks resolve and markdown-oxide has something to complete and backlink against. `inkstone-care.md` carries three `##` sections because `embed-rendering-check.md` transcludes them; editing its headings will break that note's section checks.
- `callout-rendering-check.md` covers Obsidian callouts (`> [!note] Title`): the six visual families and the aliases that collapse onto them, an untitled callout taking its type's name, the `+`/`-` fold and the click that toggles it without also revealing source, an unknown type still rendering as a callout, and — the case most likely to regress — an ordinary block quote staying an ordinary block quote.
- `inline-rendering-check.md` covers `==highlight==`, `#tag`, and `[^footnote]`. All three are found by scanning prose rather than by the markdown grammar, so most of the note is near-misses that must stay prose: `a == b == c`, a URL fragment, a wikilink's heading target, `#1`, a hex color, and every one of the note's own headings.
- `embed-rendering-check.md` covers note transclusion (`![[Note]]`, `![[Note#Section]]`), using `inkstone-care.md`'s sections as targets. It checks whole-note and single-section embeds, the muted card an unresolvable target draws, inline and image embeds staying out of it, and — with a shell command the note carries — the cache eviction that makes an edited target update in place.
- `math-rendering-check.md` and `table-rendering-check.md` are self-verifying regression checks: open one in live preview, park the cursor where the note says, and tick the checkboxes against what each section says it should look like. The sections cover edge cases that have actually broken before — mid-line `$$`, dollar amounts that must stay prose, a tall inline matrix overlapping its neighbors, `<br>` inside table cells, wikilinks and math in cells, and a table wider than the pane wrapping every column to fit ([suzuri#177](https://github.com/harrywang/suzuri/issues/177)).
- `frontmatter-rendering-check.md` covers the Properties card: YAML frontmatter rendering as a Zed-preview-style two-column table (quoted strings, booleans as checkboxes, block lists and inline arrays as pills, an empty value), in-place value editing, the `+ Add property` flow, the `</>` source reveal, and the toolbar's source-mode toggle. Its editing checks rewrite the note's own frontmatter; the note carries the `git checkout` to restore it.
- `mermaid-rendering-check.md` covers mermaid diagrams, which come from upstream Zed rather than the fork: a fence becoming a drawn diagram, the Preview/Code tabs and copy button, cmd-scroll zoom and sideways scrolling on a too-wide diagram, the `mermaid 150` scale suffix Obsidian has no equivalent for, tilde fences, theme recoloring, CJK entity names in an ER diagram, a diagram nested in a callout, and the near-misses that must stay code blocks. Section 10 pins the known gap on purpose — Zed allowlists fifteen diagram types and leaves the rest (`requirementDiagram`, `sankey-beta`) as plain code blocks until their CSS guarantees readable text, so those two rendering as source is the pass, not the failure.
- `block-interaction-check.md` covers editing at rendered-block edges: forward-delete/backspace of a line bordering a rendered heading must take only the newline (deleting the block's whole replaced range shipped once), and clicking a widget's own text must reveal source at the clicked character while code-block copy buttons keep winning the click.
- `citation-insert-check.md` covers the citation picker (`cmd-alt-c`): inserting a paper from Zotero's local API and getting it recorded in `refs/refs.bib` plus a PDF copy under a Suzuri-minted key, vault-first results and de-duplication, multi-select with `tab`, the hover card and the `## References` block both following the frontmatter `csl:` style, `cmd-alt-o` opening the PDF in a split, and the `\cite{}` / `@key` syntaxes in `.tex` and `.typ`. Needs Zotero running with "Allow other applications on this computer to communicate with Zotero" ticked; the note carries the expected key for the SkillsBench preprint.
- `link-wrap-crash-check.md` covers [suzuri#56](https://github.com/harrywang/suzuri/issues/56): a long soft-wrapping line holding several links, followed by a heading, used to kill the app on a fold-map assertion before a window was usable, because the wrap map could break a line inside an unmeasured link placeholder. The note carries the reporter's file verbatim, a bare-URL label with no space to break at, a label over 128 bytes, and the two control shapes that never crashed. Launch it from a terminal as the note says, since on the dev channel a panic reaches only stderr.
- `minimap-rendering-check.md` covers [suzuri#103](https://github.com/harrywang/suzuri/issues/103): with the minimap on, live preview's links, bullets, citation chips, footnote markers, and inline math must draw at minimap scale, not at full buffer size over the minimap's rows. The minimap shares the main editor's display map, so it draws those widgets too, and they used to size themselves from settings instead of from the editor drawing them. Section 1 is the reporter's shape, a bulleted list of wikilinks, and section 5 is plain prose to compare against.
- `image-reload/image-reload-check.md` covers image caching: overwrite a fixture from a terminal and the preview should update without reopening the note. It deliberately sits one folder down, with one image beside it and one in `attachments/` reached through `../`, because those two spellings of a path used to be cached under different keys. The fixtures are numbered grids so a crop is unmistakable, and the note carries the `sips` commands to crop them and the `git checkout` to restore them.

**Convention:** when a live-preview bug gets fixed, add a section for it to the relevant check note (or start a new `*-rendering-check.md`), so the fix stays verifiable on every later build.

## code/ — Python execution

- `python-rendering-check.py` — a `# %%`-celled script for the inline REPL. Put the cursor in a cell and run `repl::Run` (`ctrl-shift-enter`).
- `notebook-rendering-check.ipynb` — a run-through for the notebook editor whose cells produce each output kind in turn: an image, an HTML table, a traceback, interleaved stdout/stderr streams, plus markdown cells with math and a deliberately unexecuted cell.
- `notebook-image-fit-check.ipynb` — covers [suzuri#74](https://github.com/harrywang/suzuri/pull/74): a chart wider than the notebook pane must shrink to fit instead of being clipped on the right, keep its aspect ratio as the pane is resized, and a chart smaller than the pane must stay at its natural size.
- `kernel-cwd/kernel-cwd-check.ipynb` — covers [suzuri#87](https://github.com/harrywang/suzuri/pull/87): the notebook kernel must start in the notebook's own folder, as Jupyter and VS Code do, not at the vault root. The notebook sits two folders down beside its own `train.csv`; the first cell asserts the kernel's directory and the second reads the CSV by a bare relative path, which raised `FileNotFoundError` before the fix.

- `notebook-cell-history-check.ipynb` — covers [suzuri#236](https://github.com/harrywang/suzuri/issues/236): forty numbered cells for the notebook's scrollbar (it appears, drags to the end, and follows `scrollbar.show`) and for undo and redo of moving, inserting and deleting cells, in command mode and right after a change while editing. Only its section 6 needs a kernel.

All five need a Python environment with `ipykernel` at the vault root. One-time setup, following the [uv project workflow](https://docs.astral.sh/uv/guides/integration/jupyter/):

```sh
cd ~/sandbox/suzuri-testbed
uv init
uv add ipykernel numpy pandas matplotlib
```

`uv add` creates `.venv/` and pins everything in `pyproject.toml` and `uv.lock`. No `jupyter` install and no kernelspec registration are needed — Suzuri launches the kernel from `.venv` directly. If no kernel shows up, run `repl: refresh kernelspecs` from the command palette and check that `uv run python -c "import ipykernel"` succeeds.

## latex/ and typst/ — typeset preview

Each folder holds one source document (`latex-rendering-check.tex`, `typst-rendering-check.typ`), the `references.bib` it cites, and the reference PDF it should produce. Together they exercise the `.tex`/`.typ` preview button end to end, including bibliography resolution.

`latex/aaai/` covers the case those two cannot: a document that dictates its engine. AAAI's style calls `\RequirePDFTeX`, so `aaai-pdftex-check.tex` builds under pdfTeX and aborts under XeTeX with "pdfTeX is required to compile this document. Sorry!" — the check is that preview picks an engine the template accepts. Many IEEE styles pin the engine the same way. It ships the unmodified `aaai2027.sty` and `.bst` it needs, and the reference PDF is the two-column output a correct build produces.

`latex/aaai/expected/` holds what the first preview should look like on a machine with no TeX at all: `install-prompt.png` is the offer, and `installing-toolchain.png` is the toast that replaces it once accepted. The second one matters — provisioning takes far longer than a compile, so if that toast ever says "Compiling…" again, a first run will look like a hang.

Two things about the source are load-bearing and easy to "fix" into breakage: the empty `\affiliations{}` block is required even for an anonymous submission (`\maketitle` expands it unconditionally), and there is deliberately no `\bibliographystyle` line, because the style file sets it and a second one makes bibtex fail.

It also exercises on-demand package installation: the template pulls in `newtx`, `caption`, `courier`, and `tex-gyre`, among others, which a minimal TeX Live will not have until something fetches them.

`latex/neurips/` is the other half of that pair. NeurIPS pins no engine, so it builds under pdfTeX, XeTeX, or LuaTeX alike — what it covers instead is a different package set (`lineno`, `environ`, `units`, `microtype`) and a visibly different page. Left in submission mode, `neurips-rendering-check.tex` anonymises the authors and prints line numbers down the left margin, so a preview that silently loses `lineno` is obvious at a glance rather than only in a log. Adding a `preprint` or `final` option to the `\usepackage` line switches both off, which is a quick way to check the template still responds to its options.

## quarto/ — Quarto documents

Quarto support ([suzuri#211](https://github.com/harrywang/suzuri/pull/211)) has two halves, and `quarto-rendering-check.qmd` walks both: writing a `.qmd` with live preview, and previewing it as a PDF that re-renders on save. Open it and tick through its checklist. It covers citation chips from `references.bib`, Quarto cross-references (`@fig-…`, `@tbl-…`, `[@sec-…]`, `@Fig-…`) staying plain rather than flagged as unknown citations, the toolbar's PDF preview button with the source-mode toggle kept, the offer to download Quarto when none is on your PATH, and the PDF following each save, including a save made mid-render.

Its Callouts section covers [suzuri#213](https://github.com/harrywang/suzuri/pull/213): `::: {.callout-*}` fenced divs drawn as callout cards with Quarto's titles (from `title=`, from a heading that opens the body, or the type's own name) and colors (`important` red, `caution` orange), a callout folded by `collapse="true"`, and a table inside a callout. The same section holds the near-misses that must stay as written: `:::` fences inside a code block, and a `::: {.column-margin}` fence, whose attribute stays visible so it never reads as a bare closing `:::`. Attribute blocks (`{#sec-intro}`, `{#tbl-ratios}`, `{.smallcaps}`) are hidden until the cursor touches them, while `$\frac{a}{b}$` and `{like this}` keep their braces.

Its front matter is load-bearing. `number-sections: true` is what lets `[@sec-intro]` resolve; without it the Typst build fails with "cannot reference heading without numbering". The `include-in-header` rule sets ☐ and ☒ in DejaVu Sans Mono, because Quarto's default Typst font lacks them and every task-list box would otherwise print as macOS's LastResort "?" glyph. Do not add an unknown citation key to it either: through Typst, one missing key fails the whole render.

`quarto-latex-check.qmd` declares `format: pdf`, so it takes Quarto's LaTeX route. On a machine with no TeX, the install offer should name TeX Live alongside Quarto, and the first render pauses while Quarto installs missing LaTeX packages into it. `quarto-python-check.qmd` runs a Python chunk: without Jupyter in the Python Quarto finds, the check is that the toast ends on "Jupyter is not available in this Python installation" instead of a page of progress output.

To try a fresh install without touching your own setup, run the build isolated: `ZED_RELEASE_CHANNEL=nightly <zed-binary> --user-data-dir <scratch> <vault> <vault>/quarto/quarto-rendering-check.qmd`. The Quarto download then lands in `<scratch>/typeset_compilers/` and goes away with it.

## canvas/ — JSON Canvas viewer

- `canvas-rendering-check.md` is the checklist for the read-only `.canvas` viewer. It walks the canvases beside it section by section.
- `canvas-rendering-check.canvas` is the feature map: colored and uncolored groups, note cards (a whole note, a `#heading` subpath, a note with frontmatter, a missing file), an image and a PDF card, a hex-colored card, web and `file://` links, a markdown text card, a card of unknown type, and edges covering explicit and inferred sides, each arrow-end combination, preset and hex colors, and labels. Its `file` paths are relative to the testbed root, so open the root.
- `edge-cases.canvas` holds what the viewer must tolerate rather than reject: extra fields, a node with no position, a color that is not a preset, an empty text card, fractional coordinates, and edges to missing nodes.
- `empty.canvas` is a zero-byte file, which is how a new canvas looks before anything writes to it.
- `live-reload/agent-writes.canvas` starts empty, and `live-reload/simulate-agent.py` rewrites it step by step the way an agent would, including a write cut off halfway. Its `reset` step empties the file again so git stays clean.
- `notes/frontmatter-note.md` exists so a note card can be checked for leaking frontmatter.

## graph/ — local graph

- `local-graph-check.md` is the checklist for the local graph ([suzuri#166](https://github.com/harrywang/suzuri/pull/166)): the pane that shows the active note with the notes linked to and from it. It names the fixtures in code spans, never as links, so it stays out of their graphs.
- `centre.md` is where the check starts. It links out once in each shape the graph counts (a wikilink, an alias, a heading link, an embed, a markdown link) and once in each shape it must ignore (a missing note, a web link, a heading in the same note, a code span, a fenced block, frontmatter). Its graph has exactly six neighbours, so a seventh or a fifth is a regression.
- `backlink.md` links to the centre without being linked from it, `second-hop.md` and `third-hop.md` sit two and three links out for the depth buttons, and `only-in-code.md` is the note that must never appear.
- `twin.md` and `elsewhere/twin.md` share a name. `[[twin]]` in the centre must resolve to the one beside it, the same note a click on the link in the editor opens.
- `hub/` is one note with sixty others linking to it, for the crowded layout. The `md/` vault is the realistic case: `md/grinding-the-ink.md` has a dozen neighbours that also link to each other.

## pdf/ — PDF viewer

`tanaka-2019.pdf` — the (fictional) paper the markdown notes cite, doing double duty as the PDF-viewer fixture.

`zoom-resize/pdf-zoom-resize-check.md` covers keeping your place in a long PDF: resizing the pane by toggling side panels ([suzuri#199](https://github.com/harrywang/suzuri/issues/199)), pinch to zoom around the pointer ([suzuri#200](https://github.com/harrywang/suzuri/issues/200)), Cmd+scroll zooming without also scrolling, and the zoom buttons and keys holding the line being read. Its `zoom-resize.pdf` is 30 Typst-built pages where every line names its page and line (`p12 · L17`), so where the view lands after each step is readable at a glance, and each page carries a figure of 3pt fine print to pinch into. Rebuild it with `typst compile zoom-resize.typ`.

## screenshots/ — suzuri.ai screenshots

Unlike the rest of the testbed, these are not checks. They are the small, tidy vaults the [suzuri.ai](https://suzuri.ai) showcase screenshots are taken from, kept here so a retake after a UI change looks like the others.

- `inkstone-notes/` — the Typst preview (`paper/ink-density.typ`) and Agents shots. `analysis/density_fit.py` fits the paper's curve to `samples.csv` and gives the agent a Python file to work beside; the 2026-09 Agents shot asked Claude Agent for an ink-diffusion simulation. `paper/inkstone-guide.pdf` is for the PDF sidebar shot in the docs: five short chapters, so its outline has something to show. Its source is `screenshots/tools/inkstone-guide.typ`, kept outside the vault so the project panel stays tidy.
- `suzuri-notes/` — the Zotero, Mermaid, and Jupyter shots. `analysis/pilot.ipynb` is saved executed, so its chart shows before any kernel runs; its data is simulated and the notebook says so.

`open.sh <vault> [file ...]` copies a vault to `/tmp/suzuri-shots`, makes the copy its own git repo (so the title bar reads the vault's name, and autosave never dirties the fixtures), gives it a `.venv` with `ipykernel` if it holds a notebook, and opens it in an isolated Suzuri at 1430×825 pt using `config/`. It prints the app's pid. `capture.sh <pid> <out.png>` then saves the window alone, without shadow, at 2000 px wide, which is how the site's images are framed.

```sh
pid=$(screenshots/open.sh inkstone-notes notes/grinding-the-ink.md paper/ink-density.typ)
cliclick c:175,348                              # select ink-density.typ in the project panel
screenshots/tools/chord.sh $pid page-up         # typeset_preview::OpenLivePreview
screenshots/capture.sh $pid typeset.png
```

`config/keymap.json` binds `ctrl-alt-cmd-pageup` to the Typst/LaTeX preview and `ctrl-alt-cmd-pagedown` to the agent panel; `tools/chord.sh` presses them after checking the window has focus. Clicking the file in the project panel is the reliable way to choose the active tab, since the order tabs open in varies between runs. The window opens at (60, 60), so panel rows sit at fixed screen positions.

Things that have gone wrong before:

- **Keep plots narrower than the pane.** A notebook image wider than the pane is scaled down to fit, and the code cell above it shrinks to about half size with it. The retina `figure_format` does the same.
- **The site crops to 2:1 from the top.** A capture is 2000×1154, so its bottom 154 px disappear unless the showcase entry sets its own `aspect`. Check what sits in that band.
- **The Agents shot needs a live agent turn.** It depends on your own login, so its settings stay out of `config/`: put a full settings file with your `agent_servers` block at `/tmp/suzuri-shots/data-<vault>/config/settings.local.json`, and `open.sh` uses it instead. The data dir is kept between runs for the same reason, and because the typst-extension offer can only be dismissed in the app, not turned off in settings.
