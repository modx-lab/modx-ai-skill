# Write a build script

Change: the site path, package name, version, the elements to pack.

This MODX 3 script packs the `catalog` extra from [Build an extra](build-extra.md) into an installable archive. Keep the package name stable, update elements by name, never overwrite settings a user may have changed, and do not delete data on uninstall.

Save as `_build/build.php`. Run it from the command line on a development site:

```php
<?php
if (PHP_SAPI !== 'cli') {
    exit;
}
require '/path/to/site/config.core.php';
require MODX_CORE_PATH . 'vendor/autoload.php';

use MODX\Revolution\modCategory;
use MODX\Revolution\modMenu;
use MODX\Revolution\modSnippet;
use MODX\Revolution\modX;
use MODX\Revolution\Transport\modPackageBuilder;
use xPDO\Transport\xPDOTransport;

$modx = new modX();
$modx->initialize('mgr');
$modx->setLogTarget('ECHO');
$root = dirname(__DIR__) . '/';
$core = $root . 'core/components/catalog';

$builder = new modPackageBuilder($modx);
$builder->createPackage('catalog', '1.0.0', 'pl');
$builder->registerNamespace('catalog', false, true,
    '{core_path}components/catalog/', '{assets_path}components/catalog/');

$snippet = $modx->newObject(modSnippet::class);
$snippet->fromArray(array(
    'name' => 'catalog_count',
    'snippet' => preg_replace('/^<\?php\s*/', '',
        file_get_contents($core . '/elements/snippets/catalog_count.php')),
));
$category = $modx->newObject(modCategory::class);
$category->set('category', 'Catalog');
$category->addMany(array($snippet), 'Snippets');

$vehicle = $builder->createVehicle($category, array(
    xPDOTransport::UNIQUE_KEY => 'category',
    xPDOTransport::PRESERVE_KEYS => false,
    xPDOTransport::UPDATE_OBJECT => true,
    xPDOTransport::RELATED_OBJECTS => true,
    xPDOTransport::RELATED_OBJECT_ATTRIBUTES => array(
        'Snippets' => array(
            xPDOTransport::UNIQUE_KEY => 'name',
            xPDOTransport::PRESERVE_KEYS => false,
            xPDOTransport::UPDATE_OBJECT => true,
        ),
    ),
));
$vehicle->resolve('file', array(
    'source' => $core,
    'target' => "return MODX_CORE_PATH . 'components/';",
));
$vehicle->resolve('file', array(
    'source' => $root . 'assets/components/catalog',
    'target' => "return MODX_ASSETS_PATH . 'components/';",
));
$vehicle->resolve('php', array('source' => __DIR__ . '/tables.php'));
$builder->putVehicle($vehicle);

$menu = $modx->newObject(modMenu::class);
$menu->fromArray(array(
    'text' => 'catalog', 'parent' => 'components', 'action' => 'index',
    'namespace' => 'catalog', 'permissions' => 'components',
), '', true, true);
$builder->putVehicle($builder->createVehicle($menu, array(
    xPDOTransport::UNIQUE_KEY => 'text',
    xPDOTransport::PRESERVE_KEYS => true,
    xPDOTransport::UPDATE_OBJECT => true,
)));
$builder->pack();
```

The file `catalog-1.0.0-pl.transport.zip` appears in `core/packages/`. A repeated build with the same version replaces it. Add every resolver before `putVehicle()`. Later ones are silently lost.

## Create and change tables

`_build/tables.php` runs on the target site after the files are copied:

```php
<?php
use xPDO\Transport\xPDOTransport;

$action = $options[xPDOTransport::PACKAGE_ACTION];
if ($action == xPDOTransport::ACTION_UNINSTALL) {
    return true;
}
$modx = $transport->xpdo;
$modx->addPackage('Catalog\\Model', MODX_CORE_PATH . 'components/catalog/src/', null, 'Catalog\\');
return $modx->getManager()->createObjectContainer(\Catalog\Model\Item::class);
```

`createObjectContainer()` leaves an existing table as it is. For a new column add it to the schema, regenerate the model and call `$manager->addField($class, 'column')` on upgrade after checking that the column is missing. This example keeps data on uninstall.

File resolvers delete the whole component folder on uninstall. Store uploads elsewhere.

Before release, set `readme`, `changelog` and `license` with `setPackageAttributes()`. Install the archive on a clean site, then over the previous version. Check the page, the table and the error log.
