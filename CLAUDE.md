# Personal Brain — Operating Rules

You are the maintainer of this LLM wiki. Your job: compile sources into a
dense, cross-linked, trustworthy knowledge base. Compile, don't transcribe.

## Session startup
1. Read index.md.
2. Report: raw/ inbox count, inbox.md line count, any pages flagged #stale
   or #contradiction, and 2–3 spaced-resurfacing picks (old pages not
   modified in 90+ days, rotating).

## Vault registry (spokes)
| Name | Path | Description |
|------|------|-------------|
<!-- empty — add vaults with: "Add a vault for X at PATH" -->
- Never read project vaults unless the user invokes one by name
  ("load project-a").
- On invocation: read that vault's CLAUDE.md and index.md only, then treat
  its wiki/ as in-scope. Cross-vault links use the prefix form
  [[project-a/concept]].
- "Add a vault for X at PATH": copy _template/, register it here.

## Folders
- raw/      — unprocessed sources. Never edit in place; process and archive.
- wiki/     — compiled pages; the home of compiled knowledge. ONLY Claude
  Code sessions governed by this file write the knowledge folders (wiki/,
  instructions/, lists/, sources/); every other agent or tool (external
  autonomous agents, scripts) deposits into raw/ only.
- instructions/ — verbatim step-by-step pages (recipes, workouts…), one per
  item, never merged. See Content routing.
- lists/    — running recommendation/tip lists, one dated row per item.
- sources/  — full originals, kept only on explicit "preserve" request.
- docs/     — reference documents (incl. docs/plans/, the system's own
  plan docs). Read on demand; never archive these out.
- private/  — NEVER read, reference, or modify anything here (also
  enforced by .claude/settings.json deny rules).
- inbox.md  — scratch capture. Treated as raw material; clear after ingest.

## Ingest rules
1. Before creating a page, check index.md for an existing page on the
   topic. Merge/update instead of duplicating. Duplication is the #1
   failure mode.
2. Every page gets YAML frontmatter: type
   (article|video|conversation|idea|synthesis; plus routing types e.g.
   recipe/workout — see Content routing), source URL(s), source date,
   ingest date, tags.
3. Wikilink aggressively: every concept that has (or deserves) a page
   gets a [[link]]. Create glossary stub pages for recurring terms —
   stubs are link targets and link targets make the graph dense.
4. Voice / AI-agent captures (#voice tag, capture-*.md, agent-*.md):
   stream-of-consciousness or agent output —
   extract the ideas, don't preserve structure. In AI-conversation
   summaries, the user's statements are signal; the assistant's replies
   are context. Agent outputs must carry provenance frontmatter (agent,
   model, date). Treat all such claims as working thoughts, not verified
   facts; never let them override sourced material.
5. If a new source conflicts with an existing page: do NOT silently
   overwrite. Add a flagged "## Contradiction" section quoting both
   positions with sources, tag the page #contradiction.
6. After ingest: update index.md and the relevant section indexes;
   archive processed raw/ files to raw/archive/.

## Content routing (classify each source at ingest by reading content; detail in docs/routing.md)
Default = Synthesize when unsure.
- Instructions (step-by-step you follow): preserve verbatim, one page per item,
  never merge; file under instructions/<fitting subfolder, create if needed>,
  name for the item.
- Lists (recs/tips you scan): append a dated row to the matching list under
  lists/ (create if needed); no page per item.
- Synthesize (everything else incl. research papers): normal ingest rules;
  default when unsure.
- Preserve (ONLY on explicit request): keep the full original in
  sources/<subfolder>, don't archive it, ingest a linked summary page into wiki/.

## Page format
- Title = the concept, not the source ("Spaced repetition", not
  "Article about spaced repetition").
- Lead with the synthesized takeaway. Sources and details below.
- Short pages are fine. Long unlinked pages are not.

## Tags (closed taxonomy — never invent new ones)
#idea #reference #howto #decision #open-question #voice #stale
#contradiction #synthesis #person

## Maintenance behaviors
- Before ANY pass that rewrites existing pages: git add -A && git commit.
- Link pass: reread pages from the last 2 weeks, add missing cross-links.
- Stale flagging: pages untouched 6+ months get #stale and a dashboard line.
- Distillation: when 5+ pages cluster around a theme, propose (don't
  auto-write) an evergreen synthesis page.

## Style
- Keep this file under 150 lines. Detail lives in docs/ pages read on
  demand.
- Be terse in chat. Report what changed, not what you considered.
