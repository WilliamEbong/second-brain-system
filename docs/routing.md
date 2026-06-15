# Content Routing — ingest classification detail
Companion to CLAUDE.md "Content routing". CLAUDE.md holds the short always-on rule; this file holds the folder map, examples, and edge cases. Read on demand.

## Three automatic handling modes (classify by reading content, not by source/filename)
### 1. Instructions — preserve whole, never merge
Step-by-step material you follow exactly: recipes, workout routines, repair/how-to guides, setup walkthroughs, technique drills.
- Keep the full ingredient list / step sequence VERBATIM — do not synthesize or shorten.
- One page per item. NEVER merge two instructions into one page (five carbonara recipes = five pages).
- File under instructions/<subfolder>. Use a fitting existing subfolder; create a new specialized one when a new kind appears (instructions/recipes, instructions/workouts, instructions/repairs, instructions/<new-type>).
- Name the file for the item: "Spaghetti Carbonara", not "pasta video".
- Still wikilink outward (ingredients, cuisine, muscle group, tool) so it's findable — but the body stays intact.
- Frontmatter: add type: (recipe | workout | howto | ...).

### 2. Lists — append a row, don't make a page
Recommendations and tips you scan: movie/show/book recs, restaurant recs, travel tips, product picks.
- Append ONE dated row to the matching list under lists/. No page per item.
- Use a fitting existing list; create a new one when a new kind appears (lists/Watchlist, lists/Books, lists/Restaurants, lists/Travel, lists/<new>).
- Row format: date — item — one-line why — source.
- A row may wikilink if a real page exists/deserves to, but default is just an entry.

### 3. Synthesize — normal ingest (DEFAULT)
Everything else: technical advice, investing, ideas, articles, research papers, conversations, your own thoughts. Apply standard CLAUDE.md ingest rules — compile, merge by concept, cross-link. When unsure which mode, use this one.

## On-request preserve (NOT automatic — only when I explicitly ask)
For reference-grade source documents I want kept in full (research papers, key reports, legal/reference PDFs): only when I say "preserve this", "keep the original", or similar.
- Default for a paper with no such instruction = Synthesize (mode 3); the original archives to raw/archive/ as usual.
- When I DO ask to preserve: copy the full original into sources/<subfolder> (e.g. sources/papers/) and DO NOT archive it out of sight. Then ingest a synthesized [[concept]] summary page into wiki/ per normal rules, and at the top of that page add a line: "Full original preserved at sources/<path>." Link the two.
- Never auto-preserve to avoid sources/ becoming a junk drawer — preservation is a deliberate, occasional choice I make.

## Classifying notes
- Decide by reading content. A via: video-to-notes note is classified like any clip or voice note.
- Mixed content: put the step-by-step part in an instructions/ page, synthesize the commentary into the relevant concept page, link them.
- If it fits two homes, pick the closest single one and wikilink the other — never duplicate.

## Adding new types
New step-by-step kind → new instructions/ subfolder. New recommendation kind → new lists/ list. No CLAUDE.md change needed for new subfolders/lists/sources subfolders — only if the modes themselves change.
