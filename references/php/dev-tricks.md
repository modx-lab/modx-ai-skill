# PHP tricks for an existing site

For 2.x and 3.x. Change: `$where` and `$set` in the bulk script.

Scripts start with `boot.php` from [console scripts](console.md). Take a [backup](../server/maintenance.md) before any write.

## Search all text, find missing and unused elements

Run `php audit.php "text"`.

```php
<?php
require __DIR__ . '/boot.php';
$texts = $names = array();
foreach (array('modTemplate', 'modChunk', 'modSnippet', 'modPlugin', 'modTemplateVar', 'modPropertySet',
    'modResource', 'modTemplateVarResource', 'modSystemSetting', 'modContextSetting') as $class) {
    foreach ($modx->getIterator($ns . $class) as $o) {
        $key = $class . ' ' . implode('-', (array) $o->getPrimaryKey());
        $texts[$key] = print_r($o->toArray(), true);
        if ($o->get('static')) {
            $texts[$key] .= $o->getContent(); // the file
        }
        if ($class === 'modChunk' || $class === 'modSnippet') {
            $names[strtolower($o->get('name'))] = $key;
        }
    }
}
$needle = isset($argv[1]) ? $argv[1] : '';
$missing = array();
foreach ($texts as $key => $text) {
    if ($needle !== '' && mb_stripos($text, $needle) !== false) {
        echo "found: $key\n";
    }
    preg_match_all('/\[\[!?\$?([A-Za-z_][\w.\-]*)/', $text, $m);
    foreach ($m[1] as $name) {
        if (!isset($names[strtolower($name)])) {
            $missing[$name] = $key;
        }
    }
}
foreach ($missing as $name => $key) {
    echo "missing: $name in $key\n";
}
foreach ($names as $name => $own) {
    $others = $texts;
    unset($others[$own]);
    if (mb_stripos(implode("\n", $others), $name) === false) {
        echo "unused?: $own $name\n";
    }
}
foreach ($modx->getIterator($ns . 'modTemplateVar') as $tv) {
    $others = $texts;
    unset($others['modTemplateVar ' . $tv->get('id')]);
    if (!$modx->getCount($ns . 'modTemplateVarResource', array('tmplvarid' => $tv->get('id')))
        && mb_stripos(implode("\n", $others), $tv->get('name')) === false) {
        echo 'unused TV?: ', $tv->get('name'), "\n";
    }
}
foreach ($modx->getIterator($ns . 'modTemplate') as $t) {
    if (!$modx->getCount($ns . 'modResource', array('template' => $t->get('id')))) {
        echo 'template without pages: ', $t->get('templatename'), "\n";
    }
}
```

Treat results as candidates. Files, Fenom, extra tables and names built at run time are not seen. A short name matches by chance.

## Bulk change with a dry run

Writes only with `--apply`.

```php
<?php
require __DIR__ . '/boot.php';
$apply = in_array('--apply', $argv, true);
$where = array('parent' => 12);
$set = array('template' => 7); // or parent, published
foreach ($modx->getIterator($ns . 'modResource', $where) as $r) {
    echo $r->get('id'), ' ', $r->get('pagetitle'), "\n";
    if ($apply) {
        $r->fromArray($set);
        echo $r->save() ? "saved\n" : "FAILED\n";
    }
}
if ($apply) {
    $modx->cacheManager->refresh();
}
```

`save()` fires no Manager form events. To rebuild URIs after changing alias settings, call `$modx->call($ns . 'modResource', 'refreshURIs', array(&$modx, 0));`. Old URLs stop working, so plan redirects.

## Own log file, SQL, timing

```php
$log = array('target' => 'FILE', 'options' => array('filename' => 'debug.log'));
$t = microtime(true);
$n = $modx->executedQueries;
$q = $modx->newQuery('modResource', array('parent' => 5));
$q->prepare();
$modx->log($modx::LOG_LEVEL_ERROR, $q->toSQL(), $log);
$rows = $modx->getCollection('modResource', $q);
$modx->log($modx::LOG_LEVEL_ERROR, sprintf('%.3f s, %d queries, %d KB peak',
    microtime(true) - $t, $modx->executedQueries - $n, memory_get_peak_usage() / 1024), $log);
```

The file is in `core/cache/logs/`. ERROR passes the default `log_level`. A custom PSR-3 logger in 3.x ignores the target. To time a snippet, wrap `$modx->runSnippet('Name', $params)`.

## Clear only what changed

```php
$modx->getCacheManager()->refresh(array(
    'scripts' => array(),
    'resource' => array('contexts' => array('web')),
));
$page = $modx->getObject('modResource', 42);
if ($page) {
    $page->clearCache('web'); // one page only
}
```

Use the first call or the second, as needed. For settings add `system_settings` and `context_settings`.

## Maintenance mode

Set the `site_status` setting to No. Guests get 503 with `site_unavailable_page` or `site_unavailable_message`. Users with `view_offline` still see the site. Check in a private window.

More: [staff-only blocks](../templates/template-tricks.md), [batch TV reads](xpdo.md).

To verify, run the dry run, apply on a copy, then read the error log.
