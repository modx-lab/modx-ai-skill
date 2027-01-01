# Resources, TVs, MIGX: traps

PHP for TVs: [recipe](tv-php.md). Lists of options: [recipe](tv-lists.md). Scheduled publishing and files: [recipe](../site/feeds-downloads.md).

## Save resources through processors

`$resource->save()` skips form events, alias and URI handling and the cache.

```php
$r = $modx->runProcessor('resource/create', array(
    'context_key' => 'web', 'parent' => 12, 'template' => 3,
    'pagetitle' => $title, 'published' => 0,
));
if (!$r || $r->isError()) {
    return 'Not created';
}
$id = $r->getObject()['id'];
```

- `resource/update` needs all fields: merge changes into `$page->toArray()`. Without `deleted` a trashed page is restored.
- `tvs=1` with only some `tvN` resets the other TVs to defaults. Write them with `$page->setTVValue('name', 'value')`. It saves at once, fires no events and clears no cache.
- Delete with `resource/delete` (to trash), not `remove()`.
- Dates from `$page->get('editedon')` are `Y-m-d H:i:s` **text**, or `0`. `date('d.m.Y', $page->get('editedon'))` gives 1970 or an error. Use `strtotime()` first. Conditions on these fields and raw SQL rows use an integer timestamp.

## TVs

- A TV not assigned to the template has no form field.
- **A value equal to the default has no row in `site_tmplvar_contentvalues`.** A filter or sort on stored rows misses those pages. Use LEFT JOIN with `IFNULL` ([code](tv-php.md)).
- Values are text: `100` sorts before `20`. Use `CAST` or ``&sortbyTVType=`decimal` ``.
- `getTVValue()` returns rendered output. The stored value is `$tv->getValue($id)`.
- Checkbox and multi-select store `a||b`, tags `a,b`, MIGX JSON. With the default output type `||` items are glued: use `delim`.
- Image TV stores a path relative to its media source. Set the source for every context.
- Options are `Label==value||Label==value`.
- In `@SELECT` the prefix is `[[+PREFIX]]`; `{table_prefix}` is not replaced. Text fields in it allow SQL injection.
- `@EVAL` is removed in 3.x and stays as visible text. `@SNIPPET` is 3.x only.
- A value starting with `@` runs as a binding. Never store visitor text like that.

## Media sources

- `allowedFileTypes` filters the list but does not block uploads.
- A source without access entries is open to every Manager user.
- `phpthumb.php` in connectors needs a Manager session. Use [image_thumb](../php/files.md) on the site.

## MIGX

```html
[[getImageList?
    &tvname=`gallery`
    &docid=`[[+id]]`
    &tpl=`gallery_migx`
    &limit=`1`
]]
```

- **In a list row pass `docid`**, or every row shows the current page's rows. `[[+id]]` is the row ID.
- In a Fenom row: `{'getImageList' | snippet : ['tvname' => 'gallery', 'docid' => $id, 'tpl' => 'gallery_migx']}`.
- Inline: `@CODE:` with `{{+image}}`. `[[+image]]` there is replaced too early if the row or page has a placeholder with that name. pdoTools uses `@INLINE`; they are not interchangeable.
- The default total is `total`, which clashes with pagination: set `totalVar`.
- Values are not escaped. `where` is JSON: `{"active:=":"1"}`.
- When writing JSON give each row a unique `MIGX_id`; duplicates hide rows.
- Never set `allowRequest` for visitors.
- Rows that are searched or shared between pages: [MIGXdb](migxdb.md).
