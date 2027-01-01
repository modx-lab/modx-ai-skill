# RSS feed, protected files, redirects, scheduled publishing

For 2.x and 3.x. Change: IDs, `parent` in the call, `$limit` and the description of the feed.

## Resource types

`class_key` is `modWebLink` and so on in 2.x, `MODX\Revolution\modWebLink` in 3.x.

| Type | Content field | Result |
| --- | --- | --- |
| `modDocument` | HTML | Renders the template |
| `modWebLink` | URL, ID or tag | Redirect, 301 by default |
| `modSymLink` | ID or tag giving an ID | Shows the target under its own URL |
| `modStaticResource` | File path | Serves a file |

For a temporary web link redirect, store the full status line once, for example from a [console script](../php/console.md):

```php
<?php
$link = $modx->getObject('modResource', 42);
$link->setProperty('responseCode', 'HTTP/1.1 302 Found');
$link->save();
$modx->cacheManager->refresh();
```

A symlink's own non-empty fields override the target's unless `symlink_merge_fields` is off. `properties` holds per-resource data: `setProperty($key, $value, 'mynamespace')` and `getProperty($key, 'mynamespace')`.

## Protected download

1. Put the file outside the web root. Set `resource_static_path` to that folder, with a trailing slash. Default: `{assets_path}`. It applies to every static resource.
2. Create a static resource, Content = `price.pdf`, Content Type = PDF. The type must be binary: text types are read and parsed for tags.
3. Put it in a resource group that only allowed user groups can access ([ACL](contexts.md)).
4. "Content Disposition: Attachment" forces a download. Binary output sends `Cache-Control: public`. Add the header `Cache-Control: private, no-store` to a separate content type for private files.

## Content types

The resource's content type sets the URL extension and `Content-Type` header. For a feed: content type RSS, template empty, content ``[[!news_rss? &parent=`5`]]``. Snippet `news_rss`:

```php
<?php
$limit = 20;
$about = 'News';
$e = function ($v) {
    return htmlspecialchars((string) $v, ENT_QUOTES | ENT_XML1, 'UTF-8');
};
$query = $modx->newQuery('modResource');
$query->where(array('parent' => (int) $parent, 'published' => 1, 'deleted' => 0));
$query->sortby('publishedon', 'DESC');
$query->limit($limit);
$items = '';
foreach ($modx->getIterator('modResource', $query) as $doc) {
    $url = $e($modx->makeUrl($doc->get('id'), '', '', 'full'));
    $items .= '<item><title>' . $e($doc->get('pagetitle')) . '</title><link>' . $url
        . '</link><guid>' . $url . '</guid><description>' . $e($doc->get('introtext'))
        . '</description></item>';
}
$head = '<title>' . $e($modx->getOption('site_name')) . '</title><link>'
    . $e($modx->getOption('site_url')) . '</link><description>' . $e($about) . '</description>';
// brackets in stored text must not run as tags
return '<?xml version="1.0" encoding="UTF-8"?><rss version="2.0"><channel>' . $head
    . str_replace(array('[', ']'), array('&#91;', '&#93;'), $items) . '</channel></rss>';
```

This query skips resource group checks, so list public sections only.

## Scheduled publishing

`pub_date` and `unpub_date` need no cron. The first web request after the time applies them with direct SQL: `OnDocPublished` does not fire, `OnResourceAutoPublish` does.

MODX caches the next due time. A save in the Manager refreshes it. After `$resource->save()` with a future `pub_date`, set `published` to 0 yourself. After that save, or a processor run with `syncsite` 0, call `$modx->cacheManager->refresh()`. Without traffic nothing runs until a visit.

## Common mistakes

- A static file under `assets` stays open by its direct URL.
- Changing a content type extension changes the URLs of its resources.
- A web link to its own ID loops.

## Check

Request the URL signed out with `curl -I`: check status, `Content-Type`, `Location` and refusal of protected files.
