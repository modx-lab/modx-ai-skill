# Template tricks without an extra

For 2.x and 3.x, classic tags. Change: file paths, page IDs, TV and chunk names in the calls, `$ips` in staff_block.

Each PHP block is a snippet named after its heading.

## asset_version: new CSS or JS after each change

```php
<?php
$file = ltrim($modx->getOption('file', $scriptProperties, ''), '/');
$path = MODX_BASE_PATH . $file;
return $file . '?v=' . (is_file($path) ? filemtime($path) : 0);
```

```html
<link rel="stylesheet" href="[[++base_url]][[!asset_version? &file=`assets/css/site.css`]]">
```

Cached, the old number stays until the cache is cleared.

## section_id: top parent ID, body class, active link

```php
<?php
$id = $modx->resource->get('id');
$parents = array_filter($modx->getParentIds($id)); // drops the root 0
return (string) ($parents ? end($parents) : $id);
```

```html
<body class="tpl-[[*template]] sec-[[section_id]]">
<a class="[[section_id:is=`5`:then=`active`]]" href="[[~5]]">Catalog</a>
[[[[*id:is=`[[++site_start]]`:then=`$home_banner`:else=`-`]]]]
```

The last line shows a chunk on the home page only. See [nested tags](tags.md).

## tv_inherit: TV from the nearest parent

```php
<?php
$name = $modx->getOption('tv', $scriptProperties, '');
$id = $modx->resource->get('id');
foreach (array_merge(array($id), array_filter($modx->getParentIds($id))) as $rid) {
    $r = $modx->getObject('modResource', $rid);
    $value = $r ? (string) $r->getTVValue($name) : '';
    if ($value !== '') {
        return $value;
    }
}
return '';
```

Call ``[[tv_inherit? &tv=`banner`]]``. A TV default stops the walk at once. A TV can also use [@INHERIT](../content/resources-tv.md).

## staff_block: a block for Manager users

```php
<?php
$ips = array('203.0.113.7'); // admin IPs
$ip = isset($_SERVER['REMOTE_ADDR']) ? $_SERVER['REMOTE_ADDR'] : '';
$ok = $modx->user->hasSessionContext('mgr') || in_array($ip, $ips, true);
return $ok ? $modx->getChunk($tpl) : '';
```

Call ``[[!staff_block? &tpl=`staff_bar`]]``. Keep `!`. `hasPermission()` checks the current context, so it does not identify staff. Behind a proxy `REMOTE_ADDR` is the proxy.

## html_polish: lazy images, rel on external links

```php
<?php
$html = preg_replace('/<img(?![^>]*\sloading=)/i', '<img loading="lazy"', $input);
$host = parse_url($modx->getOption('site_url'), PHP_URL_HOST);
return preg_replace_callback('~<a\s[^>]*href="https?://([^/"?#]+)[^>]*>~i', function ($m) use ($host) {
    if (strcasecmp($m[1], $host) === 0 || stripos($m[0], ' rel=') !== false) {
        return $m[0];
    }
    return substr($m[0], 0, -1) . ' rel="noopener">';
}, $html);
```

`[[*content:html_polish]]`. Add `nofollow` or `sponsored` only for paid or untrusted links. It does not see output of tags inside the content. Keep the top image out of the content, or it loads lazily too.

## One-liners

- Fallback image: ``[[*image:default=`assets/img/empty.png`]]``. Check the [media source path](../content/resources-tv.md).
- Year: snippet `current_year` with `return date('Y');`.
- Email: `<a href="mailto:[[*email:htmlent]]">`. Phone: [phone_link](output-modifiers.md).
- Show tags as text: write `&#91;&#91;*id&#93;&#93;`. An HTML comment does not stop a tag.
- Field of another page: [pdoField](pdotools.md).
- Random block, page still cached: snippet called with `!` that picks a name by `array_rand()` and returns `$modx->getChunk()`.
- Two columns: a snippet splits `$modx->resource->get('content')` with `explode('<!-- col -->', $content, 2)` and returns the part chosen by `&n`. A modifier would print the whole text for an empty part. A rich editor may move the marker.
- Another resource inside this one: a snippet returns its `content` after checking `published` and `deleted`. `[[*...]]` tags in that text read the current page.

## Verify

Clear the cache, view the HTML as a guest in a private window, then as a Manager user. Open a top page and a third-level page.
