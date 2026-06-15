# Second Brain — an LLM-maintained knowledge wiki (system template)

A template for a **compiled** personal knowledge base: instead of hoarding raw
notes, a governed Claude Code session continuously **compiles** your inputs into
a dense, cross-linked Obsidian wiki and maintains it over time. This repository
ships the **system only** — the rulebook, folder structure, slash commands, and
privacy wall — with **no personal content**. Clone it, point an AI maintainer at
it, and start feeding it.

> **Inspiration & credit.** The core idea — an LLM that maintains a personal,
> cross-linked wiki rather than a pile of notes — is Andrej Karpathy's
> "LLM Wiki" concept. This template builds on that foundation and adds four
> original extensions: **the content-routing system**, **the enforced privacy
> wall**, **the one-maintainer / many-feeders architecture**, and **the
> maintenance command suite**. Those four are called out explicitly below.

---

## A) Features

- **Compile, don't transcribe.** The defining principle. An LLM maintainer
  reads your raw inputs and *compiles* them into evergreen, concept-titled wiki
  pages — merging new material into existing pages rather than storing another
  copy of the source. The wiki is the distilled knowledge; the raw input is
  disposable once compiled.

- **Closed-taxonomy rulebook.** A single `CLAUDE.md` governs the whole system:
  how to ingest, how to format pages, and a **fixed tag vocabulary** the
  maintainer may never extend. A closed taxonomy stops tag sprawl and keeps the
  graph queryable.

- **Hub-and-spoke vaults.** One personal *hub* vault plus any number of dormant
  *per-project spoke* vaults stamped from `_template/`. Spokes stay untouched
  until you invoke one by name, so project knowledge is isolated but reachable
  via cross-vault links (`[[project-a/concept]]`).

- **Enforced privacy wall** *(original extension).* The `private/` folder is not
  merely *asked* to be off-limits — it is **blocked at the tool level** by deny
  rules in `.claude/settings.json` (`Read`, `Edit`, and `Write` on
  `./private/**` are all denied). The AI maintainer physically cannot read or
  modify anything there, regardless of what any prompt says.

- **One maintainer, many feeders** *(original extension).* Exactly one actor —
  the Claude Code session governed by `CLAUDE.md` — is allowed to write the
  knowledge folders (`wiki/`, `instructions/`, `lists/`, `sources/`). Every
  other agent, script, or capture tool may only *deposit raw material* into
  `raw/`. This keeps the wiki internally consistent: there is a single editor of
  record, and everything else is an inbox.

- **Content-routing system** *(original extension).* Inputs are not treated
  uniformly. At ingest, each item is classified by reading its content and
  routed to the right home:
  - **Instructions** (step-by-step you follow — recipes, workouts, repair
    guides) are preserved **verbatim**, one page per item, never merged.
  - **Lists** (recommendations/tips you scan — books, films, restaurants) get a
    single dated row appended to a running list — no page per item.
  - **Synthesize** (everything else, including research papers) follows the
    normal compile-and-cross-link rules. This is the default when unsure.
  - **Preserve** (only on explicit request) keeps the full original in
    `sources/` and ingests a linked summary page. Full detail lives in
    `docs/routing.md`.

- **Contradiction flagging.** When a new source conflicts with an existing page,
  the maintainer never silently overwrites. It adds a flagged
  `## Contradiction` section quoting both positions with their sources and tags
  the page `#contradiction` for your review.

- **Provenance discipline.** Machine-generated material (voice dumps, other
  agents' output) is marked with provenance frontmatter (agent, model, date) and
  treated as a *working thought, not a verified fact* — it can never override
  sourced material during compilation.

- **Weekly maintenance pipeline** *(original extension).* A single `/weekly`
  command runs the whole upkeep routine in order: commit → ingest → dedup →
  link pass → stale-flagging → spaced resurfacing → dashboard refresh → status
  briefing → run-record → commit. The knowledge base maintains itself on a
  cadence rather than rotting.

- **Spaced resurfacing.** On startup and during weekly runs, the maintainer
  surfaces a rotating handful of old pages (untouched for 90+ days) so you
  periodically re-examine whether they're still true and still useful.

---

## B) How to use

### Prerequisites
- **[Obsidian](https://obsidian.md/)** — the editor/graph viewer for the vault.
- **[Claude Code](https://www.anthropic.com/claude-code)** — the AI maintainer
  that reads `CLAUDE.md` and runs the slash commands.
- **git** — version control; every maintenance pass commits first so changes are
  reversible.
- **Dataview** (Obsidian community plugin) — powers the live dashboard queries.

### Setup
1. **Clone** this repository to wherever you keep your vault.
2. **Open the folder as an Obsidian vault** (Obsidian → *Open folder as vault*).
3. **Install Dataview**: Settings → Community plugins → Browse → *Dataview* →
   Install → Enable.
4. **Enable JavaScript queries** in the Dataview settings (required for the
   inline `$=` count in `dashboard.md`).
5. Open the folder in **Claude Code**. The session automatically reads
   `CLAUDE.md` and inherits the privacy deny rules from `.claude/settings.json`.

### The daily loop
1. **Capture** anything new into `raw/` (drop files) or `inbox.md` (quick
   scratch). Don't organize it — that's the maintainer's job.
2. **Run `/ingest`** in Claude Code. It classifies and compiles everything in
   `raw/` and `inbox.md`, updates the index, and archives what it processed.
3. **Read the wiki.** Browse `index.md`, the graph view, or `dashboard.md`.

### What each command does
- **`/ingest`** — processes everything in `raw/` and `inbox.md`: classifies each
  item by routing mode, compiles/merges into the wiki, appends list rows,
  preserves instructions verbatim, flags contradictions, updates the index, and
  archives processed inputs.
- **`/status`** — writes a short prose briefing: what was ingested, what newly
  connected to what, what's gone stale, open questions, and proposed
  distillations.
- **`/health`** — audits `wiki/` only: orphan pages, duplicate-topic candidates,
  missing frontmatter, tag-taxonomy violations, and stale/contradiction pages.
  Proposes fixes; applies only after you confirm.
- **`/link-pass`** — commits, then rereads recently changed pages and adds
  missing cross-links, creating glossary stubs where a recurring concept has no
  page yet.
- **`/weekly`** — the full maintenance pipeline (see Features), summarized in a
  few lines at the end.

### How to add a feeder
A *feeder* is any tool, script, or agent that captures material for you (a voice
transcriber, a clipper, another agent). The rule is simple: **feeders write only
to `raw/`** — never to `wiki/` or the other knowledge folders. Point the feeder's
output at `raw/`, give voice/agent dumps a recognizable filename (e.g.
`capture-*.md`), and the next `/ingest` will classify and compile it. The single
maintainer remains the only writer of the wiki.

For a concrete example, see
[**video-to-notes**](https://github.com/WilliamEbong/video-to-notes) — a
companion project that turns videos into notes and deposits them into `raw/` for
the maintainer to compile. It's an optional illustration of the feeder pattern,
not a requirement: any tool that writes only to `raw/` works the same way.

### How to add a project vault from the template
Project knowledge lives in its own spoke vault stamped from `_template/`:
1. Copy `_template/` to a new location (or subfolder) for the project.
2. In its `CLAUDE.md`, replace the `<PROJECT>` and `<ALLOWLIST PATHS>`
   placeholders with the project name and the paths the maintainer may read
   (e.g. a source tree).
3. **Register it** in the hub `CLAUDE.md` "Vault registry" table.
4. The spoke stays dormant until you invoke it by name in a session
   (e.g. *"load project-a"*); cross-links between hub and spoke use the
   `[[vault/concept]]` prefix form.

---

## C) Rationale

- **Why compilation beats retrieval.** Retrieval-only systems (search, RAG over
  raw notes) make you re-read and re-synthesize the same material every time you
  need it; duplicates and near-duplicates accumulate and the signal degrades.
  Compiling up front means the synthesis is done *once*, lives in one canonical
  place, and improves as new sources are merged in. You read a finished page, not
  a pile of search hits.

- **Why a closed taxonomy keeps the graph coherent.** If the maintainer can
  invent a new tag whenever it likes, you end up with `#ml`, `#machine-learning`,
  and `#ML` all meaning the same thing, and every Dataview query becomes
  unreliable. A small fixed vocabulary forces consistent classification and keeps
  the graph queryable for the long haul.

- **Why privacy is enforced at the settings level, not by prose.** A prompt
  instruction like "please don't read `private/`" is a *request* — it can be
  overridden, forgotten across context windows, or defeated by a cleverly worded
  follow-up. A deny rule in `settings.json` is enforced by the tool layer
  *before* the model acts, so the guarantee doesn't depend on the model's
  cooperation. For anything genuinely sensitive, that distinction matters.

- **Why the maintainer is separated from the feeders.** A knowledge base with
  many writers drifts: inconsistent formatting, duplicated pages, conflicting
  edits. Designating a single governed writer — with everything else relegated to
  an inbox — gives the wiki one editorial standard and one place where merge,
  dedup, and cross-linking decisions are made.

- **Why content is routed by type instead of treated uniformly.** Different
  inputs want different handling: a recipe is useless if "synthesized" (you need
  the exact steps), while an article is useless if stored verbatim (you want the
  distilled idea, cross-linked). Routing by type means each kind of input lands
  in the form that's actually useful later — verbatim where fidelity matters,
  compiled where synthesis matters, a one-line row where a full page would be
  overkill.

---

## Repository layout

```
.
├── CLAUDE.md            # the rulebook the AI maintainer obeys
├── dashboard.md         # live Dataview dashboard (recent / stale / orphans / …)
├── index.md             # hub index of the wiki
├── inbox.md             # quick scratch capture (treated as raw)
├── .claude/
│   ├── settings.json    # ENFORCED privacy deny rules (private/** blocked)
│   └── commands/        # /ingest /status /health /link-pass /weekly
├── docs/
│   ├── routing.md       # full content-routing specification
│   └── plans/           # (your design/plan docs live here)
├── raw/                 # drop zone for unprocessed inputs (+ archive/)
├── wiki/                # compiled, cross-linked knowledge pages
├── instructions/        # verbatim step-by-step pages (never merged)
├── lists/               # running recommendation/tip lists
├── sources/             # full originals preserved on request
├── private/             # OFF-LIMITS — blocked at the tool level
└── _template/           # skeleton for new per-project spoke vaults
```

Folders ship empty (each kept by a `.gitkeep`); a `.gitignore` ensures your
future personal content in `wiki/`, `private/`, `raw/`, `instructions/`,
`lists/`, and `sources/` is never committed while the structure is preserved.

## License

[MIT](./LICENSE).
