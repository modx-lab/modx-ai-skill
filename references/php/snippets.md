# Snippets, cache, processors: traps

Queries: [xPDO](xpdo.md). Plugins: [plugins](plugins.md). Class names: [versions](../server/versions.md).

## Snippets

- `return` the output, never `echo` or `exit`.
- A named `function` is fatal on the second call. Use a closure or a class.
- Properties are strings: `'false'` and `'0 '` need `filter_var($v, FILTER_VALIDATE_BOOLEAN)`.
- `getOption('limit', $scriptProperties, 10)` takes a system or context setting named `limit` before your default. Prefix your own setting names.
- `$modx->getOption('tpl', $scriptProperties, 'Row', true)`: the 4th argument also replaces an empty string.
- Output is parsed again. Encode stored and visitor text:

```php
$esc = function ($v) {
    return str_replace(array('[', ']', '{', '}'), array('&#91;', '&#93;', '&#123;', '&#125;'),
        htmlspecialchars((string) $v, ENT_QUOTES, 'UTF-8'));
};
```

- `[[+x]]` left unset in a chunk takes a global placeholder of the same name.
- `toPlaceholder` is not a core feature: the snippet must implement it.
- `$modx->resource` is null in CLI and is not the edited page in the Manager.
- `makeUrl($id, $context, $args, 'full')` may return `&amp;`. For JSON pass `array('xhtml_urls' => false)` as the 5th argument. The third argument is the query, not the scheme.
- `getChildIds($id, 10, array('context' => 'web'))` includes unpublished pages. Both it and `getParentIds` need `context` outside that context.
- `log()` below ERROR is dropped by default. The log is `core/cache/logs/error.log`.
- Redirects and access checks belong in an uncached call, or a cached page skips them.

## Cache

- After `save()` or SQL clear it yourself: `$modx->cacheManager->refresh();` or `$page->clearCache('web')`.
- Store your data in your own partition and put context, user and inputs into the key:

```php
$options = array(xPDO::OPT_CACHE_KEY => 'mysite');
$key = 'news/' . $modx->context->get('key');
$data = $modx->cacheManager->get($key, $options);
if (!is_array($data)) {
    $data = array('n' => $modx->getCount('modResource', array('published' => 1, 'deleted' => 0)));
    $modx->cacheManager->set($key, $data, 600, $options); // a variable, by reference
}
```

- A standard "Clear Cache" does not touch your partition.

## Processors and connectors

- Own processors: `$modx->runProcessor('mgr/item/getlist', $data, array('processors_path' => $path))`.
- Check `isError()`, then `getAllErrors()`. In CLI permissions are not checked at all.
- Check the permission in the processor too. Hiding a button is not protection.
- Create and update copy every request field into the object: remove what the user must not set.

## Security

- Never pass `$_GET` or `$_POST` whole into a query, placeholders or a chunk name.
- Take the user from the session, not the request. Check `$modx->user->hasSessionContext('web')`.
- Forms need a CSRF token: [recipe](sessions.md). Uploads: [recipe](files.md).
- Keep API keys out of settings that editors can print with `[[++key]]`.

## Blank page or wrong output

PHP log, then MODX log. Then find the layer: selection, row chunk, page parser, page cache, proxy. Check one at a time. Compare the first and second load as a guest.
