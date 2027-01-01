# Form Customization

For 2.8 and 3.x. Change: the three names and `$rules` in the script.

Manager: gear menu > Form Customization; 2.x: gear > Manager Customization (permission `customize_forms`). Profile (user groups, none = everyone) > Set (action, template, constraint) > rules. Only resource forms. Make one set for `resource/create` and one for `resource/update`.

- No sudo exemption. Only the user's **primary** group counts unless `form_customization_use_all_groups` is on. A user in no group gets **every** active profile.
- Constraint: `parent` = `12` means direct children of 12. Lists (`12,15`) work for fields; TV rules accept them only in 2.8.
- Any hide wins. Conflicting renames or defaults between profiles have no reliable order (profile rank is ignored).
- **Not security.** Hidden values stay in the form, processors check no rules. Use [ACL](../site/contexts.md).

## Names

Fields: `pagetitle longtitle alias description introtext modx-resource-content template published publishedon pub_date unpub_date menutitle link_attributes hidemenu menuindex parent-cmb class_key content_type content_dispo isfolder uri_override uri richtext cacheable searchable deleted`.

Tabs: `modx-resource-settings` (Document), `modx-page-settings` (Settings), `modx-panel-resource-tv`, `modx-resource-access-permissions`. The set editor also hides, renames and sets defaults for TVs, and creates tabs. Move TVs into the tabs above, `modx-resource-main-left` or a new tab's ID; "Tab Rank" orders them.

## Example: news editor

Run after `boot.php` from [command line](../php/console.md). Keeps title, summary, content, image TV. Set `$dry = false` to write.

```php
<?php
$dry = true;
$name = 'News editor';
$group = $modx->getObject('modUserGroup', ['name' => 'News editors']);
$tpl = $modx->getObject('modTemplate', ['templatename' => 'News']);
$tv = $modx->getObject('modTemplateVar', ['name' => 'image']);
if (!$group || !$tpl || !$tv || $modx->getCount('modFormCustomizationProfile', ['name' => $name])) { echo 'missing object or profile exists'; return; }

$rules = [
    ['introtext', 'fieldTitle', 'Summary', 4],
    ['tv' . $tv->get('id'), 'tvMove', 'modx-resource-main-left', 20],
    ['modx-page-settings', 'tabVisible', 0, 2],
    ['modx-resource-access-permissions', 'tabVisible', 0, 2],
];
foreach (explode(' ', 'longtitle description alias template menutitle link_attributes hidemenu') as $f) {
    $rules[] = [$f, 'fieldVisible', 0, 5];
}
if ($dry) { print_r($rules); return; }

$make = function ($class, array $data) use ($modx) {
    $o = $modx->newObject($class);
    $o->fromArray($data, '', true, true);
    $o->save();
    return $o->get('id');
};
$pid = $make('modFormCustomizationProfile', ['name' => $name, 'active' => 1]);
$make('modFormCustomizationProfileUserGroup', ['profile' => $pid, 'usergroup' => $group->get('id')]);
foreach (['resource/create', 'resource/update'] as $action) {
    $sid = $make('modFormCustomizationSet', [
        'profile' => $pid, 'action' => $action, 'active' => 1, 'template' => $tpl->get('id'),
        'constraint_class' => class_exists('MODX\Revolution\modResource') ? 'MODX\Revolution\modResource' : 'modResource',
    ]);
    $own = $action === 'resource/create' ? [['template', 'fieldDefault', $tpl->get('id'), 0]] : [];
    foreach (array_merge($rules, $own) as $r) {
        $make('modActionDom', [
            'set' => $sid, 'action' => $action, 'name' => $r[0], 'rule' => $r[1], 'value' => $r[2], 'rank' => $r[3], 'active' => 1,
            'container' => $r[1] === 'tabVisible' ? 'modx-resource-tabs' : 'modx-panel-resource',
        ]);
    }
}
echo 'done';
```

## Common mistakes

- Default value in an **update** set: it replaces the saved value in the form, and Save stores it. TVs too.
- Default template ignores the set's template restriction and applies to all the group's new resources. Limit it with a `parent` constraint.
- XML export/import (right-click a set; Import button) loses renamed tabs, and imported TV rules do nothing (saved without the `tv` prefix). Re-enter them, or move setups with a script like the one above.

Other tools: TV categories as tabs, [OnDocFormPrerender](../php/plugin-examples.md), [moving fields](editor-access.md).

Verify: sign in as an editor in a private window; create and edit a news resource.
