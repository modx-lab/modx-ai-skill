# MIGXdb

Needs MIGX, for 2.x and 3.x. Change: package `agenda`, class, table, fields, chunk names.

MIGXdb is the part of [MIGX](resources-tv.md) that edits rows of a custom table in a Manager grid. Choose it when rows are searched, sorted, joined or counted. For a few rows that belong to one page plain MIGX is simpler. For a product with its own logic and permissions [build an extra](../extras/build-extra.md).

MIGX 3.0.2 contains fixes for MODX 3 and PHP 8. The processors do not check permissions of their own, and the config defines table and class. Give access to trusted Manager users only.

## Schema

```xml
<?xml version="1.0" encoding="UTF-8"?>
<model package="agenda" baseClass="xPDOObject" platform="mysql" defaultEngine="InnoDB" version="1.1">
    <object class="AgendaEvent" table="agenda_events" extends="xPDOSimpleObject">
        <field key="resource_id" dbtype="int" precision="10" attributes="unsigned" phptype="integer" null="false" default="0" index="index" />
        <field key="title" dbtype="varchar" precision="191" phptype="string" null="false" default="" />
        <field key="starts" dbtype="datetime" phptype="datetime" null="true" />
        <field key="published" dbtype="tinyint" precision="1" phptype="integer" null="false" default="1" />
        <field key="deleted" dbtype="tinyint" precision="1" phptype="integer" null="false" default="0" />
    </object>
</model>
```

On the MIGX page open Package Manager and create the package, save the schema, parse it and create the tables. The files go to `core/components/agenda/`.

On MODX 3 the generator puts the package name into the class name, for example `agenda\AgendaEvent`. Open the generated model and use the exact class name below.

Keep `resource_id` if rows belong to a page. Keep `deleted` and `published` for the stock trash and publish buttons.

## Grid in a resource

1. On the MIGX tab add a configuration named `events`.
2. In the MIGXdb settings set the package `agenda` and the class name. Turn on **Check Resource** to filter rows by `resource_id`.
3. Add form fields `title` and `starts`, and grid columns `id`, `title` and `starts`. The names must match the schema.
4. Add the `addItem` action button and the `update` context menu entry.
5. Create a TV with input type `migxdb`, enter `events` in its Configurations field and assign it to the template.

Save a new page before adding rows. Rows need its ID. Rows live in the table, so the TV itself stays empty. Copying or deleting a page does not copy or delete its rows.

Export the configuration and keep it with the project, because it is stored only in the database.

## Output

```html
[[!migxLoopCollection?
    &packageName=`agenda`
    &classname=`AgendaEvent`
    &where=`{"resource_id":"[[*id]]","published":"1","deleted":"0"}`
    &sortConfig=`[{"sortby":"starts","sortdir":"ASC"}]`
    &limit=`20`
    &tpl=`event_row`
    &emptyTpl=`event_empty`
]]
```

event_row:

```html
<li>[[+starts:date=`%d.%m.%Y`]] [[+title:htmlent]]</li>
```

- Unlike a resource list, nothing is filtered for you. Put `published` and `deleted` into `where`.
- Row placeholders include `idx`, `_first`, `_last` and `_total`. The `total` placeholder holds the count without the limit.
- Columns of a related table come from `joins`, for example `[{"alias":"Place","selectfields":"id,name"}]`. They appear as `Place_name`.
- Never build `where` from raw request values. Cast or allowlist them in a snippet first.

## When it fails

- **Empty grid.** Check the class name, the table prefix and whether the rows belong to this resource ID.
- **Class not found.** The model folder or the namespace differs from the configuration. Test with one `getCount` call after `addPackage`.
- **A new column is not saved.** Change the schema, parse it again and add the missing field to the table.
- **A dump instead of rows.** The chunk in `tpl` does not exist.

Test create, edit and delete on two pages. Confirm that each page shows only its own rows.
