# SEO recipes

For 2.8 and 3.x. One chunk, two plugins, one console script. Change: the rules, the chunk name in both plugins.

[Audit](canonical-urls.md). Open Graph: [pdoSeo](../templates/pdotools.md).

## Redirect list

Chunk `redirect_list`, rules `source target`: target is a resource ID, path, URL or `gone`. Trailing `*` is a prefix.

```text
old.html 42
shop/* catalog/*
promo/ gone
```

Plugin on `OnPageNotFound`:

```php
<?php
$q = $modx->getOption('request_param_alias', null, 'q');
$path = isset($_REQUEST[$q]) && is_string($_REQUEST[$q]) ? ltrim($_REQUEST[$q], '/') : '';
$chunk = $modx->getObject('modChunk', array('name' => 'redirect_list'));
if ($path === '' || !$chunk) return;
$to = null;
foreach (preg_split('/\R/', $chunk->getContent()) as $line) {
    $rule = preg_split('/\s+/', trim($line));
    if (count($rule) !== 2) continue;
    list($from, $target) = $rule;
    if ($from === $path) { $to = $target; break; }
    if ($to === null && substr($from, -1) === '*' && strpos($path, substr($from, 0, -1)) === 0) {
        $to = substr($target, -1) === '*'
            ? substr($target, 0, -1) . substr($path, strlen($from) - 1) : $target;
    }
}
if ($to === null) return;
if ($to === 'gone') {
    $modx->sendForward($modx->getOption('error_page'), array('response_code' => 'HTTP/1.1 410 Gone'), false);
}
if (ctype_digit($to)) {
    $url = $modx->makeUrl((int) $to, '', '', 'full');
} elseif (strpos($to, '://') !== false) {
    $url = $to;
} else {
    if (ltrim($to, '/') === $path) return; // loop
    $url = $modx->getOption('site_url') . ltrim($to, '/');
}
if ($url === '') return;
$get = $_GET;
unset($get[$q]);
if ($get) $url .= (strpos($url, '?') === false ? '?' : '&') . http_build_query($get);
$modx->sendRedirect($url, array('responseCode' => 'HTTP/1.1 301 Moved Permanently'));
```

## Record changed addresses

Plugin on `OnBeforeDocFormSave` and `OnDocFormSave`. Containers get a prefix rule.

```php
<?php
if ($mode !== 'upd') return;
if ($modx->event->name === 'OnBeforeDocFormSave') {
    $c = $modx->newQuery('modResource', array('id' => $id, 'published' => 1));
    $c->select('uri');
    $modx->setPlaceholder('seo.old', $modx->getValue($c->prepare()));
    return;
}
$old = (string) $modx->getPlaceholder('seo.old');
$new = (string) $resource->get('uri');
$chunk = $modx->getObject('modChunk', array('name' => 'redirect_list'));
if ($old === '' || $old === $new || !$chunk) return;
// drop rules leading away from the new address, or they loop
$list = preg_replace('~^' . preg_quote($new, '~') . '\*?\s.*\R?~m', '', $chunk->getContent());
$list = rtrim($list) . "\n$old $id";
if (substr($old, -1) === '/') $list .= "\n{$old}* {$new}*";
$chunk->setContent($list);
$chunk->save();
```

Tree drag skips these events.

## Report and fill descriptions

[Console](../php/console.md) script, dry run without `--write`.

```php
<?php
require __DIR__ . '/boot.php';
$write = in_array('--write', $argv, true);
$links = '';
foreach (array('Resource' => 'content', 'TemplateVarResource' => 'value', 'Chunk' => 'snippet', 'Template' => 'content') as $class => $field) {
    foreach ($modx->getIterator($ns . 'mod' . $class) as $o) $links .= $o->get($field) . "\n";
}
$titles = array();
foreach ($modx->getIterator($ns . 'modResource', array('published' => 1, 'deleted' => 0, 'searchable' => 1, 'content_type' => 1)) as $r) {
    $id = $r->id;
    $title = trim((string) ($r->get('longtitle') ?: $r->get('pagetitle')));
    $titles[$r->get('context_key') . ': ' . $title][] = $id;
    if (mb_strlen($title) > 60) echo "$id long title\n";
    if ($r->get('hidemenu') && !preg_match('~\[\[\~' . $id . '\D~', $links)
        && strpos($links, (string) $r->get('uri')) === false) echo "$id no links found\n";
    if (trim((string) $r->get('description')) !== '') continue;
    $text = trim(preg_replace('~\[\[.*?\]\]|\s+~su', ' ', strip_tags((string) $r->get('introtext'))));
    if (mb_strlen($text) > 160) $text = preg_replace('~\s+\S*$~u', '', mb_substr($text, 0, 160));
    echo "$id empty description -> $text\n";
    if ($write && $text !== '') {
        $r->set('description', $text);
        $r->save();
    }
}
foreach ($titles as $title => $ids) {
    if (count($ids) > 1) echo 'duplicate ', $title, ': ', implode(',', $ids), "\n";
}
if ($write) $modx->cacheManager->refresh();
```

## Mistakes

- Testing with 301: browsers cache it. Use 302.

Verify with `curl -sI`: a rule, a prefix with a query, `gone`, a rename.
