# Editor access and Manager tweaks

For 2.x and 3.x. Change: policy, group and user names, `$template`, `$field`.

## Give a client a limited Manager account

The stock Content Editor policy edits resources but cannot publish them or upload files. Do not change a stock policy. Work on a copy.

1. In Access Control Lists, open Access Policies and duplicate **Content Editor**. Name the copy `Site editor`.
2. Enable what the client needs. For publishing: `publish_document`, `unpublish_document`, `undelete_document`. For files: `file_manager`, `file_tree`, `file_list`, `file_view`, `file_upload`, `directory_list`, `directory_create`. Add `empty_cache` if the client clears the cache.
3. Leave out `settings`, `packages`, `access_permissions`, `element_tree`, and every permission that saves snippets, plugins, chunks or templates. Saving a snippet means running PHP.
4. Create a user group with this policy in the `mgr` context and the Context policy in `web`.
5. Create the user with a generated password and the Member role. A password equal to the login is a common hole in setup scripts.

Step 4 can run in a [console script](../php/console.md) started with `boot.php`:

```php
<?php
require __DIR__ . '/boot.php';
$result = $modx->runProcessor('security/group/create', array(
    'name' => 'Editors',
    'aw_contexts' => 'web',
    'aw_manager_policy' => 'Site editor',
    'aw_users' => 'anna:Member',
));
if ($result->isError()) {
    print_r($result->getAllErrors());
    exit(1);
}
```

The policy and the user must exist already. The processor skips unknown names without an error.

On MODX 3 some old action names fail on Linux. The class folder is `UserGroup`, so write `Security/Access/UserGroup/Context/Create`, not `security/access/usergroup/context/create`.

## Limit files to one folder

Create a media source for `assets/uploads/`. On its access tab add two entries: the editors group and the Administrator group, both with Media Source Admin. Then add the same Administrator entry to the default Filesystem source.

A source without any entry is open to every Manager user. This is why the default one needs an entry as well. Assign the new source to the image TVs for the needed context and check that [stored paths](../content/resources-tv.md) still resolve.

Test with the client's account in a private window: menu items, publishing, upload, the default source and a direct link to a snippet. See [access checks](../site/contexts.md) if something is missing.

## Rich text editor for the summary field

A plugin on `OnDocFormRender`.

```php
<?php
$template = 7;
$field = 'modx-resource-introtext';
if ($modx->event->name !== 'OnDocFormRender' || empty($resource)) {
    return;
}
if ((int) $resource->get('template') !== $template || !$resource->get('richtext')) {
    return;
}
$modx->controller->addHtml('<script>
Ext.onReady(function () {
    if (MODx.config.use_editor && MODx.loadRTE) {
        MODx.loadRTE("' . $field . '");
    }
});
</script>');
```

The summary now holds HTML. Update templates that escape it and lists that cut it by length. Confirm that the text is saved, because editors differ in how they return the value to the field.

## Move a field

Use [Form Customization](form-customization.md) first. It moves TVs, renames fields and hides tabs without code. Write a plugin only for what it cannot do, for example for a field added by an extra. Manager element IDs change between releases, so check them after each update.

## Extra plugin for CKEditor 4

Put the plugin folder into the editor's `plugins` folder inside the CKEditor extra and add its name to the `ckeditor.extra_plugins` setting. An update of the extra can remove the folder, so keep a copy in the project.
