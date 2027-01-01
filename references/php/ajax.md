# JSON endpoint and dependent selects

For 2.x and 3.x. One resource, two snippets, one script. Change: `roots`, endpoint ID 25, field names.

A MODX resource can serve JSON to your own script. The second select below is filled from the children of the first, and a snippet restores the filter form after reload.

## Endpoint resource

Create a published resource with content type JSON, an empty template and the rich text editor off. Its content is only:

```html
[[!children_json? &roots=`12,15`]]
```

Snippet `children_json`:

```php
<?php
$roots = array_map('intval', explode(',', $modx->getOption('roots', $scriptProperties, '')));
$parent = isset($_GET['parent']) && is_scalar($_GET['parent']) ? (int) $_GET['parent'] : 0;
if ($parent < 1 || !in_array($parent, $roots, true)) {
    return '[]';
}
$query = $modx->newQuery('modResource', array('parent' => $parent, 'published' => 1, 'deleted' => 0));
$query->sortby('menuindex', 'ASC');
$query->sortby('id', 'ASC');
$rows = array();
foreach ($modx->getIterator('modResource', $query) as $page) {
    $title = json_encode((string) $page->get('pagetitle'), JSON_UNESCAPED_UNICODE);
    $title = str_replace(array('[', ']', '{', '}'), array('\u005B', '\u005D', '\u007B', '\u007D'), $title);
    $rows[] = '{"id":' . (int) $page->get('id') . ',"title":' . $title . '}';
}
return '[' . implode(',', $rows) . ']';
```

MODX parses snippet output again, so a title with `[[...]]` would run as a tag. JSON escapes inside the strings prevent that, and the browser decodes them back. The result is a list because an object keyed by ID loses the menu order in JavaScript.

Allowlist only public sections. The query does not check your access rules.

## Browser code

```html
<select id="category" name="category" data-url="[[~25]]">[[!filter_options]]</select>
<select id="item" name="item" data-selected="[[!+f.item]]" disabled></select>
```

Replace 25 with the endpoint ID. `filter_options` stands for your own snippet that prints the first list and marks the saved choice.

```js
const category = document.getElementById('category');
const item = document.getElementById('item');
let request;

async function loadItems() {
    if (request) request.abort();
    const current = request = new AbortController();
    item.disabled = true;
    item.replaceChildren(new Option('- choose -', ''));
    if (!category.value) return;
    const url = new URL(category.dataset.url, document.baseURI);
    url.searchParams.set('parent', category.value);
    try {
        const response = await fetch(url, { signal: current.signal });
        if (!response.ok) throw new Error(response.status);
        const rows = await response.json();
        if (current !== request) return;
        for (const row of rows) item.add(new Option(row.title, row.id));
        item.value = item.dataset.selected;
        if (item.selectedIndex < 0) item.value = '';
        item.disabled = false;
    } catch (error) {
        if (error.name !== 'AbortError') console.error(error);
    }
}

category.addEventListener('change', () => { item.dataset.selected = ''; loadItems(); });
loadItems();
```

`new Option` sets text, not HTML.

## Restore a GET filter form

Never copy all of `$_GET` into placeholders. Any parameter name or value then reaches the page, which allows XSS and MODX tag injection. Read named fields only.

Snippet `filter_state`:

```php
<?php
$text = isset($_GET['q']) && is_string($_GET['q']) ? mb_substr(trim($_GET['q']), 0, 100) : '';
$text = htmlspecialchars($text, ENT_QUOTES, 'UTF-8');
$item = isset($_GET['item']) && is_scalar($_GET['item']) ? (int) $_GET['item'] : 0;
$modx->setPlaceholders(array(
    'q' => str_replace(array('[', ']', '{', '}'), array('&#91;', '&#93;', '&#123;', '&#125;'), $text),
    'item' => $item ?: '',
), 'f.');
return '';
```

Call it before the form and keep the placeholders uncached:

```html
[[!filter_state]]
<form method="get" action="[[~[[*id]]]]">
    <input name="q" value="[[!+f.q]]">
</form>
```

HTML escaping does not stop MODX or Fenom syntax, so brackets and braces are encoded too.

## Test

Open the endpoint with a valid, a foreign and a missing `parent`. Give a child the title `[[++site_name]] "x"` and check that it shows literally. Switch the first select quickly on a slow connection. Reload with `?q=%22%3E%3Cb%3E` and inspect the input value.
