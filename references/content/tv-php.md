# Read and write TVs in PHP

For 2.x and 3.x. Fragments for a snippet, plugin or [console script](../php/console.md). Change: TV names, parent, template ID.

The class strings such as `'modResource'` work in 2.x and 3.x. Concepts and storage rules: [template variables](resources-tv.md). `$page` is a resource object.

## Read

```php
$out = $page->getTVValue('price');      // name or ID; output type applied

$tv = $modx->getObject('modTemplateVar', array('name' => 'price'));
$raw = $tv->getValue($page->get('id')); // stored value, else default
$html = $tv->renderOutput($page->get('id'));

foreach ($page->getTemplateVars() as $item) { // TVs of its template
    $values[$item->get('name')] = $item->get('value'); // raw or default
}
```

For many resources use [one batch query](../php/xpdo.md).

## Filter and sort

A LEFT JOIN keeps resources without a row; `IFNULL` gives them the default. `CAST` compares numbers.

```php
$parent = 12;
$min = 100;
$tv = $modx->getObject('modTemplateVar', array('name' => 'price'));
$expr = 'CAST(IFNULL(Price.value, ' . $modx->quote($tv->get('default_text'))
    . ') AS DECIMAL(12,2))';

$q = $modx->newQuery('modResource', array(
    'parent' => $parent, 'published' => 1, 'deleted' => 0,
));
$q->leftJoin('modTemplateVarResource', 'Price', array(
    'Price.contentid = modResource.id',
    'Price.tmplvarid' => $tv->get('id'),
));
$q->where(array($expr . ' >= ' . (float) $min));
$q->sortby($expr, 'ASC');
$q->limit(20);
$pages = $modx->getCollection('modResource', $q);
```

Keep request values out of the SQL strings; cast them with `(float)`. A binding default is compared as text, so handle it separately.

## Convert values

```php
$list = array_values(array_filter(explode('||', $raw), 'strlen')); // checkbox, multi-list
$tags = array_filter(array_map('trim', explode(',', $raw)), 'strlen'); // tag, autotag
$rows = json_decode($raw, true);                                   // MIGX
$rows = is_array($rows) ? $rows : array();
$url = $tv->prepareOutput($raw, $page->get('id'));                 // image, file
```

`prepareOutput()` adds the media source `baseUrl`, only if the TV has a source row for the context. For a URL built by the source:

```php
$source = $tv->getSource($page->get('context_key'));
$source->initialize();
$url = $raw === '' ? '' : $source->getObjectUrl($raw);
```

## Write

`$page->setTVValue('price', '150')` saves at once. A value identical to the default string removes the row. It does not check the template, fire resource events or clear the cache. Pass strings, not `null`. Reject visitor input starting with `@`.

## Copy or change many values

Dry run first. This copies stored `old_price` rows into `price`, skipping filled targets. Default-only resources have no row.

```php
$dry = true;
$from = $modx->getObject('modTemplateVar', array('name' => 'old_price'));
$to = $modx->getObject('modTemplateVar', array('name' => 'price'));
if (!$from || !$to) { return 'TV not found'; }

$rows = $modx->getCollection('modTemplateVarResource', array('tmplvarid' => $from->get('id')));
foreach ($rows as $row) {
    $id = $row->get('contentid');
    $key = array('tmplvarid' => $to->get('id'), 'contentid' => $id);
    if ($modx->getCount('modTemplateVarResource', $key)) { continue; }
    $value = str_replace(',', '.', trim($row->get('value'))); // your change
    echo $id . ': ' . $row->get('value') . ' -> ' . $value . "\n";
    if ($dry || $value === $to->get('default_text')) { continue; }
    $new = $modx->newObject('modTemplateVarResource');
    $new->set('tmplvarid', $to->get('id'));
    $new->set('contentid', $id);
    $new->set('value', $value);
    $new->save();
}
if (!$dry) {
    $modx->getCacheManager()->refresh(array(
        'db' => array(), 'resource' => array('contexts' => array('web')),
    ));
}
```

## Create and attach

```php
$name = 'price';
$template = 3;
$tv = $modx->getObject('modTemplateVar', array('name' => $name));
if (!$tv) {
    $tv = $modx->newObject('modTemplateVar');
    $tv->fromArray(array('name' => $name, 'caption' => 'Price', 'type' => 'number', 'default_text' => '0'));
    if (!$tv->save()) { return 'TV not saved'; }
}
$link = array('tmplvarid' => $tv->get('id'), 'templateid' => $template);
if (!$modx->getObject('modTemplateVarTemplate', $link)) {
    $row = $modx->newObject('modTemplateVarTemplate');
    $row->set('tmplvarid', $link['tmplvarid']);
    $row->set('templateid', $link['templateid']);
    $row->save();
}
```

Image TVs also need a media source, set in the Manager.

## Common mistakes

- Using `getTVValue()` for raw data: it returns rendered output.
- Saving a resource with `newObject()` and expecting TV rows.

To verify, read the value in a new request and check the page.
