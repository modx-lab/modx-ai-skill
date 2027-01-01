# Build an extra from scratch

Change: rename `catalog`, `Catalog` and `catalog_items` everywhere, also in [Manager page](manager-page.md) and [build script](build-package.md).

This example is for MODX 3. It creates an extra named `catalog` with its own table, a snippet and a Manager page. Skip the parts you do not need. A single snippet needs no namespace or model. In an existing extra find the source of the file first: the next build can overwrite an installed copy.

## Work in this order

1. Create the folders and the namespace record.
2. Describe the table in a schema and generate classes.
3. Load the classes in `bootstrap.php` and check them from a snippet.
4. Add the [Manager page](manager-page.md) if editors need one.
5. Write the [build script](build-package.md) and test the archive on another site.

```text
_build/                      build scripts, not installed
core/components/catalog/
  bootstrap.php
  controllers/index.class.php
  elements/snippets/
  lexicon/en/default.inc.php
  processors/mgr/item/getlist.class.php
  schema/catalog.mysql.schema.xml
  src/                       PHP classes, generated model
assets/components/catalog/
  connector.php
  js/mgr/
```

PHP belongs in `core`. Only the connector and public files belong in `assets`.

In the Manager open Namespaces and add `catalog` with `{core_path}components/catalog/` and `{assets_path}components/catalog/`. MODX loads `bootstrap.php` from this path on every request.

## Describe the table

Save as `schema/catalog.mysql.schema.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<model package="Catalog\Model" baseClass="xPDO\Om\xPDOObject"
       platform="mysql" defaultEngine="InnoDB" version="3.0">
    <object class="Item" table="catalog_items" extends="xPDO\Om\xPDOSimpleObject">
        <field key="name" dbtype="varchar" precision="190" phptype="string" null="false" default=""/>
        <field key="active" dbtype="tinyint" precision="1" attributes="unsigned" phptype="boolean" null="false" default="1"/>
        <index alias="active" name="active" primary="false" unique="false" type="BTREE">
            <column key="active" length="" collation="A" null="false"/>
        </index>
    </object>
</model>
```

Keep `version="3.0"`. Older values produce a class map that xPDO 3 does not autoload. `xPDOSimpleObject` adds the `id` field. MODX adds the table prefix.

## Generate the classes

Do this before adding `bootstrap.php`. Save as `_build/model.php` and run it only from the command line on a development site:

```php
<?php
if (PHP_SAPI !== 'cli') {
    exit;
}
require '/path/to/site/config.core.php';
require MODX_CORE_PATH . 'vendor/autoload.php';

$modx = new \MODX\Revolution\modX();
$modx->initialize('mgr');
$modx->setLogTarget('ECHO');
$path = dirname(__DIR__) . '/core/components/catalog/';
$manager = $modx->getManager();
$manager->getGenerator()->parseSchema(
    $path . 'schema/catalog.mysql.schema.xml',
    $path . 'src/',
    array('update' => 1, 'namespacePrefix' => 'Catalog')
);
$modx->addPackage('Catalog\\Model', $path . 'src/', null, 'Catalog\\');
$manager->createObjectContainer(\Catalog\Model\Item::class);
```

Expect `src/Model/Item.php`, `src/Model/mysql/Item.php` and `src/Model/metadata.mysql.php`. With `update=1` later runs refresh the field map and keep your methods in `Item.php`. An existing table is not altered. Add new columns with a [migration](build-package.md).

## Load and use the model

`bootstrap.php`:

```php
<?php
/** @var \MODX\Revolution\modX $modx */
/** @var array $namespace */
$modx->addPackage('Catalog\\Model', $namespace['path'] . 'src/', null, 'Catalog\\');
```

It runs before the context is ready. Keep queries, output and context settings out of it.

Snippet `catalog_count`, saved as `elements/snippets/catalog_count.php`. The build script reads this file. To try it now, create a snippet with the same code in the Manager:

```php
<?php
return $modx->getCount(\Catalog\Model\Item::class, array('active' => 1));
```

Expect `0` on an empty table. If the class is missing, check the namespace path, `metadata.mysql.php` and filename case on Linux.

On MODX 2 there is no `bootstrap.php`. Classes have no PHP namespace, the schema uses `version="1.1"` and a service class calls `addPackage()`. Follow an existing 2.x extra instead of adapting this code.
