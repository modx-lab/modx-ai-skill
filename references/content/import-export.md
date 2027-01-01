# Import and export resources as CSV

Change: the columns, the TV list in the export. File, parent and template are arguments.

Console scripts for 2.8 and 3.x. They use `boot.php` from [Command line](../php/console.md). Take a [backup](../server/maintenance.md) first.

## Prepare

- Create a text TV `extid` with an empty default, assigned to the template. It is the repeat-safe key.
- Save UTF-8 CSV with comma delimiters. The first row names the columns. `extid` and `pagetitle` are required. Other columns: `longtitle`, `introtext`, `content`, and `tv.name` for a TV.

## Import

`php import.php items.csv 5 3` is a dry run for parent 5 and template 3. Add `apply` to write.

```php
<?php
require __DIR__ . '/boot.php';
list(, $file, $parent, $template) = $argv;
$apply = ($argv[4] ?? '') === 'apply';
$key = $modx->getObject($ns . 'modTemplateVar', array('name' => 'extid'));
$h = fopen($file, 'r');
if (!$key || !$h) {
    exit("No TV extid or file\n");
}
$raw = function ($doc, $name) use ($modx, $ns) { // stored value, not the rendered one
    $tv = $modx->getObject($ns . 'modTemplateVar', array('name' => $name));
    return $tv ? (string) $tv->getValue($doc->get('id')) : '';
};
$head = fgetcsv($h, 0, ',', '"', '');
$head[0] = preg_replace('/^\xEF\xBB\xBF/', '', $head[0]); // Excel BOM
$fields = array_flip(array('pagetitle', 'longtitle', 'introtext', 'content'));
while (($line = fgetcsv($h, 0, ',', '"', '')) !== false) {
    $row = count($line) === count($head) ? array_combine($head, array_map('trim', $line)) : array();
    $id = $row['extid'] ?? '';
    if ($id === '' || ($row['pagetitle'] ?? '') === '') {
        echo 'SKIP bad row: ', implode(',', $line), PHP_EOL;
        continue;
    }
    $link = $modx->getObject($ns . 'modTemplateVarResource',
        array('tmplvarid' => $key->get('id'), 'value' => $id));
    $doc = $link ? $modx->getObject($ns . 'modResource', $link->get('contentid')) : null;
    $data = array_intersect_key($row, $fields);
    $tvs = array('extid' => $id);
    foreach ($row as $name => $value) {
        if (strpos($name, 'tv.') === 0) {
            $tvs[substr($name, 3)] = $value;
        }
    }
    $changed = !$doc;
    foreach ($doc ? $data : array() as $name => $value) {
        $changed = $changed || (string) $doc->get($name) !== $value;
    }
    foreach ($doc ? $tvs : array() as $name => $value) {
        $changed = $changed || $raw($doc, $name) !== $value;
    }
    $action = !$doc ? 'create' : ($changed ? 'update' : 'same');
    echo $action, ' ', $id, PHP_EOL;
    if (!$apply || !$changed) {
        continue;
    }
    if ($doc) {
        // update needs all fields
        $data = array_merge($doc->toArray(), $data, array('syncsite' => 0));
    } else {
        $data += array('parent' => (int) $parent, 'template' => (int) $template,
            'published' => 0, 'syncsite' => 0,
            'alias' => $modx->newObject($ns . 'modResource')->cleanAlias($row['pagetitle'] . '-' . $id));
    }
    $result = $modx->runProcessor($doc ? 'resource/update' : 'resource/create', $data);
    if ($result->isError()) {
        echo 'FAIL ', $id, ': ', implode('; ', $result->getAllErrors()), PHP_EOL;
        continue;
    }
    $object = $result->getObject();
    $doc = $modx->getObject($ns . 'modResource', $object['id']);
    foreach ($tvs as $name => $value) {
        if (!$doc->setTVValue($name, $value)) {
            echo 'FAIL TV ', $name, ' for ', $id, PHP_EOL;
        }
    }
}
if ($apply) {
    $modx->cacheManager->refresh();
}
```

## Export

`php export.php 5 > items.csv` writes the direct children in the same columns.

```php
<?php
require __DIR__ . '/boot.php';
$columns = array('pagetitle', 'longtitle', 'introtext', 'content');
$tvs = array();
foreach (array('extid' => 'extid', 'tv.price' => 'price') as $column => $name) { // add your TVs
    $tvs[$column] = $modx->getObject($ns . 'modTemplateVar', array('name' => $name));
}
$out = fopen('php://output', 'w');
fputcsv($out, array_merge(array_keys($tvs), $columns), ',', '"', '');
$where = array('parent' => (int) $argv[1], 'deleted' => 0);
foreach ($modx->getIterator($ns . 'modResource', $where) as $doc) {
    $row = array();
    foreach ($tvs as $tv) {
        $row[] = $tv->getValue($doc->get('id'));
    }
    fputcsv($out, array_merge($row, array_values($doc->get($columns))), ',', '"', '');
}
```

## Common mistakes

- `getTVValue()` returns rendered output, so compare and export `getValue()`.
- Stored `[[...]]` runs as MODX tags. Encode `[` and `]` in untrusted data.
- Spreadsheets run cells starting with `=`, `+`, `-` or `@` as formulas.

## Check

Apply, then run again: every row must print `same`.
