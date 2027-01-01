# Plugin recipes

For 2.x and 3.x. Change: the values at the top of each plugin.

Bind each plugin to the named event only. Events and traps: [plugins](plugins.md).

## Lazy images: `OnWebPagePrerender`

```php
<?php
$type = $modx->resource->getOne('ContentType');
if (!$type || $type->get('mime_type') !== 'text/html') return;
$n = 0;
$html = preg_replace_callback('~<img\b(?![^>]*\sloading=)~i', function ($m) use (&$n) {
    return ++$n > 1 ? $m[0] . ' loading="lazy"' : $m[0];
}, $modx->resource->_output);
if ($html !== null) $modx->resource->_output = $html;
```

Trap: runs on every hit. Keep it cheap. Check: view source.

## Virtual URL: `OnPageNotFound`

`/catalog/red-chair` shows resource 42. Friendly URLs must be on.

```php
<?php
$target = 42;
$section = 'catalog';
$q = $modx->getOption('request_param_alias', null, 'q');
$path = isset($_REQUEST[$q]) && is_string($_REQUEST[$q]) ? trim($_REQUEST[$q], '/') : '';
if (!preg_match('~^' . preg_quote($section, '~') . '/([a-z0-9-]+)$~D', $path, $m)) return;
// also return here for an unknown slug, so it stays a 404
$_GET['slug'] = $_REQUEST['slug'] = $m[1];
$modx->sendForward($target, array('response_code' => $_SERVER['SERVER_PROTOCOL'] . ' 200 OK'), false);
```

Traps: without `false`, an unpublished target loops through this event. Calling `sendErrorPage()` on the target loops too. The page cache is per resource, so read `slug` only in an uncached `[[!snippet]]`. Check: status 200, two slugs, warm cache.

## Set a TV and field: `OnDocFormSave`

```php
<?php
$template = 7;
$tvName = 'reading_time';
if ((int) $resource->get('template') !== $template) return;
$text = trim(strip_tags((string) $resource->get('content')));
$words = preg_split('/\s+/u', $text, -1, PREG_SPLIT_NO_EMPTY) ?: array();
$resource->setTVValue($tvName, max(1, (int) ceil(count($words) / 200)));
if (trim((string) $resource->get('menutitle')) === '') {
    $resource->set('menutitle', $resource->get('pagetitle'));
    $resource->save(); // does not fire OnDocFormSave
}
```

Trap: imports skip this event. Check: reopen the resource.

## Context by host or prefix: `OnHandleRequest`

```php
<?php
$hosts = array('de.example.com' => 'de'); // host => context
$prefixes = array('en' => 'en');         // first URL part => context
if ($modx->context->get('key') === 'mgr') return;
$q = $modx->getOption('request_param_alias', null, 'q');
$path = isset($_REQUEST[$q]) ? ltrim((string) $_REQUEST[$q], '/') : '';
$host = isset($_SERVER['HTTP_HOST']) ? strtolower($_SERVER['HTTP_HOST']) : '';
$first = strtok($path, '/');
$key = '';
if (isset($hosts[$host])) {
    $key = $hosts[$host];
} elseif ($first !== false && isset($prefixes[$first])) {
    $key = $prefixes[$first];
    $path = (string) substr($path, strlen($first) + 1);
}
if ($key === '' || !$modx->switchContext($key)) return;
$modx->cultureKey = $modx->getOption('cultureKey');
if ($path === '') {
    unset($_GET[$q], $_REQUEST[$q]); // site_start
} else {
    $_GET[$q] = $_REQUEST[$q] = $path;
}
```

Trap: visitors need `load` access to the context; set its `base_url`, `site_url`, `site_start`. Check: home and inner page per [context](../site/contexts.md).

## Form hint: `OnDocFormPrerender`

```php
<?php
$modx->controller->addHtml('<style>#modx-resource-introtext{min-height:8em}</style>
<script>Ext.onReady(function () {
    var el = document.getElementById("modx-resource-introtext");
    if (el) el.placeholder = "Up to 160 characters";
});</script>');
```

Check: open a resource, watch the browser console.

## Defaults for a new resource: `OnDocFormRender`

```php
<?php
$section = 12;
$template = 7;
if ($mode !== 'new' || (int) $modx->getOption('parent', $_GET) !== $section) return;
$resource->set('template', $template);
$resource->set('content', '<h2>Overview</h2>');
```

Prefills only `template`, `pagetitle`, `longtitle`, `description`, `introtext`, `content`, `link_attributes`, `alias`, `menutitle`. Print nothing. Check: "New resource" under parent 12.

## Placeholder on all pages: `OnLoadWebDocument`

```php
<?php
$modx->setPlaceholder('site.year', date('Y'));
```

Use `[[!+site.year]]`; `[[+site.year]]` is frozen in the page cache.

Common mistakes: binding extra events, forgetting to enable the plugin. Verify each on a test resource and read the error log.
