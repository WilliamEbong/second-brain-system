# 🧠 Dashboard

## Inbox
`$= dv.pages('"raw"').length` files in raw/ · inbox.md: open it → [[inbox]]

## Recently updated
```dataview
TABLE file.mtime AS "Modified", type
FROM "wiki" SORT file.mtime DESC LIMIT 10
```

## Resurfacing (still true? still agree?)
```dataview
LIST FROM "wiki" WHERE file.mtime <= date(today) - dur(90 days)
SORT file.mtime ASC LIMIT 3
```

## Open questions
```dataview
LIST FROM "wiki" AND #open-question
```

## Needs attention
```dataview
LIST FROM "wiki" AND (#stale OR #contradiction)
```

## Orphans (link these or kill these)
```dataview
LIST FROM "wiki" WHERE length(file.inlinks) = 0 AND length(file.outlinks) = 0
```
