# pdoTools: choices and traps

pdoTools 2.x is for MODX 2, 3.x for MODX 3. `pdoCalendar`, `pdoRelated` and `pdoSeo` exist only in 3.2.0+ (MODX 3, PHP 8.2+). Defaults differ between snippets: read the installed properties.

| Need | Use |
| --- | --- |
| List | `pdoResources` |
| Menu, breadcrumbs | `pdoMenu`, `pdoCrumbs` |
| Pages | `pdoPage` with `element` |
| Previous, next | `pdoNeighbors` |
| Field of another page | `pdoField`; in a list take it from the query |
| Archive, sitemap, title, users | `pdoArchive`, `pdoSitemap`, `pdoTitle`, `pdoUsers` |

## Parameters people get wrong

- `depth=0` is direct children only. `parents=0` removes the restriction. No `parents` means the current page.
- `limit` is 10 if not set. Use `limit=0` for everything.
- `showHidden=1` is the pdoResources default: pages hidden from menus are listed.
- Constrain the context when `parents` is `0`.
- Stable order needs a tie-breaker: ``&sortby=`{"publishedon":"DESC","id":"DESC"}` ``.
- Without `tpl` the output is a dump of fields.
- TVs need `includeTVs`. A row placeholder includes `tvPrefix`, `tv.` by default in most snippets.
- Raw image TV has no path: use `prepareTVs`. `processTVs` is slow; list only the needed TVs.
- `includeContent=1` is required for `content`.
- In inline classic markup write `{{+pagetitle}}`. On a Fenom page use a named chunk.
- `@FILE chunks/card.tpl` is under `pdotools_elements_path`; only `.tpl` and `.html`.

```html
[[pdoResources?
    &parents=`12`
    &depth=`0`
    &limit=`10`
    &sortby=`{"publishedon":"DESC","id":"DESC"}`
    &includeTVs=`subtitle`
    &tvPrefix=`tv.`
    &tpl=`news_row`
]]
```

## pdoPage

```html
<div id="pdopage">
    <div class="rows">
        [[!pdoPage?
            &element=`pdoResources`
            &parents=`12`
            &limit=`10`
            &tpl=`news_row`
            &ajaxMode=`default`
        ]]
    </div>
    [[!+page.nav]]
</div>
```

- Both tags need `!`. In Fenom: `'!pdoPage'` ([why](fenom.md)).
- AJAX needs these wrappers: `#pdopage`, `.rows`, `.pagination`.
- Two lists on a page need their own `pageVarKey`, `pageNavVar`, `totalVar`, `pageCountVar` and selectors.
- A custom `element` must honor `limit` and `offset` and set `totalVar` before the limit.
- `setMeta` is on and prints a canonical. Look for a second one in the template.

## Menu and crumbs

- Keep `[[+wrapper]]` in every row template or children disappear. `[[+classes]]` already holds `class="..."`; `[[+classnames]]` is the bare list.
- Current item: `tplHere`; with children `tplParentRowHere`; ancestor `tplParentRowActive`.
- pdoCrumbs puts an arrow between items: ``&outputSeparator=`` `` for `<li>` markup.

## Other snippets

- pdoArchive: set `dateField` and `sortby` together, both default to `createdon`. Keep `[[+wrapper]]` in each level.
- pdoNeighbors: match the list's sort and filters, set `loop=0`.
- pdoField: `default` is another field name, `output` is literal text.
- pdoSitemap: no permission check by default. XML content type, empty template.
- pdoTitle and pdoSeo: uncached. `seoTitle` is already escaped.
- pdoRelated: 3.2.0 splits values on `@@`, while core stores `||`. Use a single-value TV.
- pdoCalendar: set ``&limit=`0` `` and ``&wrapIfEmpty=`1` ``.

## Diagnose

1. `returnIds=1`: right IDs mean the chunk is wrong, wrong IDs mean the selection.
2. `showLog=1` works for a signed-in manager. In 3.x read `[[!+pdoResourcesLog]]`.
3. Empty list after an update to 3.1.1+: a subquery in `select` or `groupby` is blocked. Read the error log.
4. Stale output: pdoMenu, pdoPage and pdoSitemap have their own cache besides the page cache.

## PHP

MODX 2: `$pdo = $modx->getService('pdoTools');`. MODX 3: `$pdo = $modx->services->get('pdotools');` after `has()`. `getChunk()` processes tags, `parseChunk()` only placeholders.
