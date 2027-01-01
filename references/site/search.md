# Search and tags: traps

For filters with products see [shop](../shop/minishop.md).

## mSearch2

```html
<form action="[[~45]]" method="get"><input type="search" name="query"></form>
[[!pdoPage?
    &element=`mSearch2`
    &parents=`12`
    &limit=`8`
]]
[[!+page.nav]]
```

- It searches its own index. A missing page usually means a stale index, not a wrong call. Changing the chunk does not help.
- The input name must match `queryVar` (`query`). `minQuery` hides short words.
- An empty `returnIds` list passed to another snippet can show all resources. Stop on empty.

## SimpleSearch

- `SimpleSearchForm` and `SimpleSearch` are both uncached. `searchIndex` must be the same in both and equal to the input name.
- `idType=parents` with `ids` and `depth` limits a section; `documents` is a fixed list.
- `includeTVs` prints TVs in rows; it does not search them.

## Tagger

Version 1.x is for MODX 2, 2.x for MODX 3.

```html
[[!TaggerGetTags?
    &groups=`topics`
    &target=`24`
    &rowTpl=`topic_row`
]]
[[!pdoResources?
    &parents=`24`
    &tpl=`news_row`
    &where=`[[!TaggerGetResourcesWhere? &groups=`topics` &where=`{"template":4}`]]`
]]
```

- Move existing conditions into the inner `where`, or they are lost.
- Both tags are uncached: they read the address.
- `groups` takes the group alias. With friendly URLs the path is read in `OnPageNotFound`, so another plugin there can take it first.
- An unknown tag returns an empty page with status 200. Set ``&errorOnInvalidTags=`1` `` (1.12+).
- Do not call `TaggerGetTags` in each row of a long list.

Show the visitor's query with `esc`. Close result pages from indexing.
