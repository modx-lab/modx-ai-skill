# Fenom: syntax and traps

pdoTools chunks use Fenom by default. Page templates need `pdotools_fenom_parser`. Literal braces on the page but not in rows mean this setting is off.

| Classic | Fenom |
| --- | --- |
| `[[*pagetitle]]`, TV | `{$_modx->resource.pagetitle}` |
| `[[+title]]` in a chunk | `{$title}` |
| `[[+page.nav]]` | `{'page.nav' \| placeholder}` |
| `[[+tv.price]]` (dot or hyphen) | `{$_pls['tv.price']}` |
| `[[++site_name]]` | `{'site_name' \| option}` |
| ``[[$product_card? &id=`15`]]`` | `{'product_card' \| chunk : ['id' => 15]}` |
| ``[[!Name? &limit=`5`]]`` | `{'!Name' \| snippet : ['limit' => 5]}` |
| `[[~15]]` | `{15 \| url}` |
| `[[~[[+id]]]]` | `{$id \| url}` |
| Field or TV of another page | `{$parent \| resource : 'pagetitle'}` |
| `[[%shop.empty]]` | `{'shop.empty' \| lexicon}` |

- `{$pagetitle}` is the row, `{$_modx->resource.pagetitle}` is the open page.
- Modifiers chain. Link to the parent of a page whose ID is in a placeholder: `{'my.id' | placeholder | resource : 'parent' | url}`.
- `?:` replaces empty and `0`. `!:` replaces only a missing value.
- Do not put braces inside an expression: `{15 | resource : 'faq' | fromJSON}`.
- An unknown modifier is called as a snippet; a typo returns the value unchanged.
- `{include 'product_card' id=15}` passes current variables too; `chunk` passes only the array.
- `isAuthenticated()` without an argument checks `web`. Pass `$_modx->context.key`.

## Cache: the page.nav trap

With page parsing on, Fenom runs on every request, after the page cache. `{'pdoPage' | snippet : [...]}` without `!` then returns stored output and **its placeholders are empty**: pagination shows once and disappears. Write `'!pdoPage'`.

Inside a cached `[[pdoResources]]` row everything is frozen, `!` included. Make the outer tag uncached.

`pdotools_fenom_cache` is compiled templates, not HTML.

## Braces in JS and CSS

`{` followed by anything except whitespace or `}` is a Fenom tag. `{color:red}`, `{"id":1}` and `${name}` break the template.

- Put a space or line break after `{`. This is always safe.
- Fenom is not Smarty: **`{literal}`, `{ldelim}` and `{rdelim}` do not exist** and break the template.
- `{ignore}...{/ignore}` prints its content as is, so variables inside do not work. It works in a page template but not in an included chunk: parsing runs twice.
- Pass data through an attribute, not inline JSON:

```html
{set $card = ['id' => $id, 'title' => $pagetitle]}
<article data-card="{$card | toJSON | esc}"></article>
```

## Escaping

- `escape` leaves braces alive, and the second pass runs them. Use `esc` for visitor and editor text.
- pdoTools 3.2.0: `escape`, `truncate`, `replace`, `date` fail on null and the whole chunk is lost. Write `{($subtitle ?: '') | esc}`.

## Inheritance

`{extends 'template:Base'}` or `{extends 'file:layouts/base.tpl'}`. Only blocks are printed. `{set}` outside a block has no effect in it. A wrong block name is ignored without an error.

## JSON TV

```html
{set $rows = $_modx->resource.faq | fromJSON}
{if $rows | iterable}
    {foreach $rows as $row}<p>{($row.q ?: '') | esc}</p>{/foreach}
{/if}
```

Do not enable `pdotools_fenom_php` or `pdotools_fenom_modx` to fix a missing variable. Pass it from a snippet.
