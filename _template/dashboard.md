# 🧠 Dashboard

## Inbox
`$= dv.pages('"raw"').length` files in raw/

## Recently updated
```dataview
TABLE file.mtime AS "Modified", type
FROM "wiki" SORT file.mtime DESC LIMIT 10
```

## Orphans (link these or kill these)
```dataview
LIST FROM "wiki" WHERE length(file.inlinks) = 0 AND length(file.outlinks) = 0
```
