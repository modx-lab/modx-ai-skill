# Create a Manager page

Change: the name `catalog` in files, classes and URLs, the fields, the permission.

This MODX 3 example lists the `catalog` items from [Build an extra](build-extra.md). The menu opens a controller. The controller loads JavaScript. The grid calls a connector, and the connector runs a [processor](../php/snippets.md).

## Menu and controller

In the Manager open Menus and add an item under Extras with namespace `catalog`, action `index` and permission `components`. An empty permission shows the page to every Manager user. A custom permission must first exist in an access policy, or the item disappears even for administrators.

`controllers/index.class.php`:

```php
<?php
class CatalogIndexManagerController extends \MODX\Revolution\modExtraManagerController
{
    public function checkPermissions()
    {
        return $this->modx->hasPermission('components');
    }

    public function getLanguageTopics()
    {
        return array('catalog:default');
    }

    public function getPageTitle()
    {
        return $this->modx->lexicon('catalog');
    }

    public function process(array $scriptProperties = array())
    {
        return '<div id="catalog-items"></div>';
    }

    public function loadCustomCssJs()
    {
        $url = $this->modx->getOption('assets_url') . 'components/catalog/';
        $this->addHtml('<script>var CatalogConnector = '
            . json_encode($url . 'connector.php') . ';</script>');
        $this->addLastJavascript($url . 'js/mgr/items.js');
    }
}
```

The class name is the namespace, the action and `ManagerController`. The filename is the action in lowercase. The base `checkPermissions()` always allows access, so override it.

Define `catalog` and `catalog.name` in `lexicon/en/default.inc.php`.

## Connector

`assets/components/catalog/connector.php`:

```php
<?php
require_once dirname(__DIR__, 3) . '/config.core.php';
require_once MODX_CORE_PATH . 'config/' . MODX_CONFIG_KEY . '.inc.php';
require_once MODX_CONNECTORS_PATH . 'index.php';

$namespace = $modx->getObject(\MODX\Revolution\modNamespace::class, 'catalog');
$modx->request->handleRequest(array(
    'processors_path' => $namespace->getCorePath() . 'processors/',
));
```

MODX rejects calls without a Manager session and its token. MODExt sends the token itself. Opening this URL directly returns an access error, which is correct.

## Processor

`processors/mgr/item/getlist.class.php`:

```php
<?php
class CatalogItemGetListProcessor extends \MODX\Revolution\Processors\Model\GetListProcessor
{
    public $classKey = \Catalog\Model\Item::class;
    public $defaultSortField = 'name';
    public $permission = 'components';

    public function prepareRow(\xPDO\Om\xPDOObject $object)
    {
        return $object->get(array('id', 'name', 'active'));
    }
}
return 'CatalogItemGetListProcessor';
```

Check the permission here too. A user can call the connector without opening the page. For writes extend `CreateProcessor`, `UpdateProcessor` or `RemoveProcessor` from the same namespace. Create and update copy all request properties into the object, so remove fields that the user must not set.

## Grid

`assets/components/catalog/js/mgr/items.js`:

```js
Ext.onReady(function () {
    new MODx.grid.Grid({
        renderTo: 'catalog-items',
        url: CatalogConnector,
        baseParams: { action: 'mgr/item/getlist' },
        fields: ['id', 'name', 'active'],
        paging: true,
        remoteSort: true,
        showActionsColumn: false,
        columns: [
            { header: 'ID', dataIndex: 'id', width: 50, sortable: true },
            { header: _('catalog.name'), dataIndex: 'name', sortable: true,
              renderer: Ext.util.Format.htmlEncode }
        ]
    });
});
```

Ext prints cell values as HTML. Keep `htmlEncode` for stored text.

## When it fails

- **Controller not found** — compare the class name, lowercase filename and namespace path.
- **Empty grid** — open the connector response in the browser network panel. 401 means a session or token problem. "Requested processor not found" means the action and file path differ, often only in case.
- **Lexicon keys on screen** — check the topic and clear the cache.

Test an administrator, an editor without the permission and a guest. Call the connector as each of them.
