# Dashboard widgets

For 2.x and 3.x. Change: the lists in `site_report`, `$name`, `$snippet`, `$size` in the script.

Manage at `?a=system/dashboards` (permission `dashboards`). A user group has one dashboard (group edit form); a user gets the one of their primary group, else dashboard 1.

| Type | `content` holds |
| --- | --- |
| `html` | markup; `[[++manager_url]]`, `[[$chunk]]` work |
| `file` | path; `[[++core_path]]`, `[[++base_path]]`, `[[++assets_path]]`, `[[++manager_path]]` work. The file returns text or a class name |
| `snippet` | snippet name only |
| `php` | PHP code, `eval`ed |

Empty output hides the widget. Sizes: 2.x `half`, `full`, `double`; 3.x adds `quarter`, `one-third`, `two-thirds`, `three-quarters` (the 3.0.5 form saves `two-third`, which has no style). The title is the widget name, or its lexicon entry if lexicon is `namespace:topic`.

3.x: `permission` hides a widget from users without it. On a `customizable` dashboard each user gets a copy of the layout, and its size replaces the widget's size.

## Snippet `site_report`

The output is parsed for MODX tags, so encode brackets in stored text, not only HTML.

```php
<?php
if (!$modx->hasPermission('view_document')) {
    return '';
}
$out = '';
foreach (array(
    'Drafts' => array('published' => 0),
    'Recently edited' => array('editedon:>' => 0),
    'No description' => array('description' => ''),
) as $label => $where) {
    $c = $modx->newQuery('modResource', $where + array('deleted' => 0));
    $total = $modx->getCount('modResource', $c);
    $c->select('id,pagetitle,class_key,context_key');
    $c->sortby('editedon', 'DESC');
    $c->limit(5);
    $out .= "<h4>$label: $total</h4><ul>";
    foreach ($modx->getIterator('modResource', $c) as $r) {
        $title = htmlspecialchars($r->get('pagetitle'), ENT_QUOTES, 'UTF-8');
        $title = str_replace(array('[', ']', '{', '}'), array('&#91;', '&#93;', '&#123;', '&#125;'), $title);
        $out .= '<li><a href="' . $modx->getOption('manager_url')
            . '?a=resource/update&id=' . $r->get('id') . '">' . $title . '</a></li>';
    }
    $out .= '</ul>';
}
return $out;
```

## File widget class (2.x and 3.x)

Content: `[[++core_path]]components/site/status.php`

```php
<?php
if (!class_exists('SiteStatusWidget')) {
    class SiteStatusWidget extends modDashboardWidgetInterface
    {
        public function render()
        {
            return $this->modx->runSnippet('site_report');
        }
    }
}
return 'SiteStatusWidget';
```

## HTML help panel

```html
<ul>
    <li><a href="[[++manager_url]]?a=resource/create">Add a page</a></li>
    <li><a href="[[++manager_url]]?a=media/browser">Upload files</a></li>
    <li><a href="[[++manager_url]]?a=security/profile">Change password</a></li>
</ul>
```

## Create and place

`php widget.php 1` is a dry run for dashboard 1; add `--apply`. Uses [boot.php](../php/console.md).

```php
<?php
require __DIR__ . '/boot.php';
$apply = in_array('--apply', $argv, true);
$name = 'Site status';
$snippet = 'site_report';
$size = 'half';
$id = (int) ($argv[1] ?? 0);
$board = $modx->getObject($ns . 'modDashboard', $id);
$widget = $modx->getObject($ns . 'modDashboardWidget', array('name' => $name))
    ?: $modx->newObject($ns . 'modDashboardWidget', array('name' => $name,
        'type' => 'snippet', 'content' => $snippet, 'namespace' => 'core',
        'size' => $size, 'permission' => 'view_document'));
if (!$board) {
    exit("Dashboard not found\n");
}
if ($apply && $widget->isNew() && !$widget->save()) {
    exit("Widget not saved\n");
}
$P = $ns . 'modDashboardWidgetPlacement';
$users = array(0); // 0 = template
if ($ns && $board->get('customizable')) { // plus existing personal copies
    foreach ($modx->getIterator($P, array('dashboard' => $id, 'user:>' => 0)) as $p) {
        $users[] = $p->get('user');
    }
}
foreach (array_unique($users) as $user) {
    $where = array('dashboard' => $id) + ($ns ? array('user' => $user) : array());
    $key = $where + array('widget' => (int) $widget->get('id'));
    if ($modx->getCount($P, $key)) {
        continue;
    }
    echo "place for user $user\n";
    if ($apply) {
        $p = $modx->newObject($P);
        $p->fromArray($key + array('rank' => $modx->getCount($P, $where), 'size' => $size), '', true, true);
        $p->save();
    }
}
echo $apply ? "Done\n" : "Dry run\n";
```

## Traps

- To show a date add `editedon` to `select()` and print `date('d.m.Y', strtotime($r->get('editedon')))`. `get()` returns text: without `strtotime()` you get 1970 or an error.
- 3.0.5: saving a dashboard in the Manager resets template placements to `half`.
- `[[!Tag]]` in widget output is removed.
- A `file` path that does not exist shows nothing.
- `php` type strips every `<?php` and `?>`, even inside strings.
- Counts ignore resource groups; lists respect them.

Verify: sign in as a user of that group, follow one link of each kind, read the MODX error log.
