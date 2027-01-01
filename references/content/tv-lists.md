# TV options and lists

For 2.x and 3.x; the TV filter needs pdoTools. Change: parent ID, TV and chunk names.

Recipes for list TVs and for lists driven by resource data. The PHP uses short class names, which work in MODX 2.x and through aliases in 3.x.

## Options from the database

Put an `@SELECT` binding in the input options of a list TV. MODX adds `SELECT` in front of your text. The first column is the label and the second is the value. This lists the pages of parent 5 below an empty choice:

```sql
@SELECT t.label, t.value FROM (
  SELECT '- none -' AS label, '' AS value, 0 AS grp, 0 AS pos
  UNION ALL
  SELECT pagetitle, id, 1, menuindex FROM [[+PREFIX]]site_content
  WHERE parent = 5 AND published = 1 AND deleted = 0
) AS t ORDER BY t.grp, t.pos, t.label
```

`[[+PREFIX]]` is the table prefix and `[[+DBASE]]` the database name. Fields of the current resource, such as `[[+id]]` and `[[+parent]]`, are inserted into the SQL as raw text. Use only numeric ones. A text field such as `pagetitle` allows SQL injection. Never build a binding from request data.

A `UNION` has no reliable order of its own, so sort the outer query by explicit columns. Titles containing `||` or `==` break the option format. For `@EVAL` see [bindings](resources-tv.md).

## Print TV options on the page

Save as snippet `tv_options`:

```php
<?php
$tv = $modx->getObject('modTemplateVar', array('name' => $modx->getOption('tv', $scriptProperties, '')));
if (!$tv || empty($modx->resource)) {
    return '';
}
$id = (int) $modx->resource->get('id');
$selected = (string) $modx->getOption('selected', $scriptProperties, '');
$esc = function ($text) {
    return str_replace(array('[', ']'), array('&#91;', '&#93;'), htmlspecialchars($text, ENT_QUOTES, 'UTF-8'));
};
$out = '';
foreach ($tv->parseInputOptions($tv->processBindings($tv->get('elements'), $id)) as $option) {
    if ($option === '') {
        continue;
    }
    $pair = explode('==', $option, 2);
    $value = isset($pair[1]) ? $pair[1] : $pair[0];
    $attr = $value === $selected ? ' selected' : '';
    $out .= '<option value="' . $esc($value) . '"' . $attr . '>' . $esc($pair[0]) . '</option>';
}
return $out;
```

```html
<select name="size">[[!tv_options? &tv=`size`]]</select>
```

Keep it uncached if the options change. On a page, binding fields come from the current resource.

## Filter and sort by a TV

Name the TV in `where` and `sortbyTV`. Without a type the values are compared as text, and 100 comes before 20.

```html
[[pdoResources?
    &parents=`12`
    &includeTVs=`price`
    &tvPrefix=`tv.`
    &where=`{"price:!=":""}`
    &sortbyTV=`price`
    &sortdirTV=`ASC`
    &sortbyTVType=`decimal`
    &tpl=`product_row`
]]
```

A resource that uses the TV default may have no stored row. The condition above leaves it out, and sorting cannot see the default. Save explicit values where order matters. Types are `decimal`, `integer` and `datetime`. Choose a TV name that is not also a word in another condition, because pdoTools replaces it wherever it stands alone.

## Redirect a section to its first child

Snippet `child_redirect`, called as `[[!child_redirect]]` in the section template:

```php
<?php
$query = $modx->newQuery('modResource', array(
    'parent' => $modx->resource->get('id'),
    'published' => 1,
    'deleted' => 0,
));
$query->sortby('menuindex', 'ASC');
$query->sortby('id', 'ASC');
$query->limit(1);
$child = $modx->getObject('modResource', $query);
if ($child) {
    $url = $modx->makeUrl($child->get('id'), $child->get('context_key'));
    if ($url !== '') {
        $modx->sendRedirect($url);
    }
}
return '';
```

Without a child the page renders normally. The redirect is a 302. For a permanent one pass `array('responseCode' => 'HTTP/1.1 301 Moved Permanently')` as the second argument.

News feed and archive: [pdoTools](../templates/pdotools.md).

To test, check the options in the Manager and on the page, include a title with quotes, and open a section with and without published children.
