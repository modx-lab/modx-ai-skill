# Plugins and events: traps

Ready plugins: [recipes](plugin-examples.md).

- A file registers nothing. The plugin needs a record and ticked events.
- To block an action call `$modx->event->output('Text')`. `return 'Text'` or `return false` only logs an error.
- Parameters are local variables: `$resource`, `$mode` (`new`, `upd`), `$id`. Assigning them changes a copy. For scalars and arrays write `$modx->event->params['key']`.
- In the Manager use `$resource`, not `$modx->resource`.
- No named functions: the file is included on every call.
- `$resource->save()` in `OnDocFormSave` is safe. `runProcessor('resource/update')` fires the event again: add a guard flag. `save()` on users and elements also fires their events.
- Read `$modx->event->name` and call `output()` before any nested save: it replaces `$modx->event`.

## Choose the event

| Task | Event | Trap |
| --- | --- | --- |
| Validate before save | `OnBeforeDocFormSave` | `$id` is 0 for a new page. Runs for the form and for `runProcessor`, not for `$resource->save()`; no event covers a plain `save()` |
| Act after save | `OnDocFormSave` | Not fired by `$resource->save()`, duplicate, tree drag or auto publishing |
| Copy | `OnResourceDuplicate` | `newResource`, `oldResource` |
| Publish | `OnDocPublished` | Only the Publish action, not the form checkbox or schedule (`OnResourceAutoPublish`) |
| Trash, permanent removal | `OnResourceDelete`, `OnEmptyTrash` | The first is a soft delete |
| Switch context | `OnHandleRequest` | Also runs in the Manager: exit for `mgr` |
| Redirect known addresses | `OnWebPageInit` | `$modx->resource` is not set; use `$modx->resourceIdentifier` |
| Unknown address | `OnPageNotFound` | `sendForward` to an unpublished page loops |
| Placeholder on all pages | `OnLoadWebDocument` | Read it with `[[!+x]]` |
| Change final HTML | `OnWebPagePrerender` | Edit `$modx->resource->_output`; runs on every hit |
| Script in the resource form | `OnDocFormPrerender` | `$modx->controller->addHtml()` |
| User saved anywhere | `OnUserSave` | `OnUserFormSave` is Manager only |
| Cache cleared by button | `OnSiteRefresh` | `OnCacheUpdate` fires on every refresh |

Avoid `OnParseDocument`: it runs many times per page.

Before using another event, search the installed core or extra for `invokeEvent('Name'`. Do not invent names.

## A plugin does not run

Check: enabled, event ticked, the save goes through a processor, context, cache after direct DB edits. In SQL:

```sql
SELECT p.id, p.name, p.disabled, e.event FROM modx_site_plugin_events e
JOIN modx_site_plugins p ON p.id = e.pluginid WHERE e.event = 'OnDocFormSave';
```

## A plugin broke the site

The log path `modplugin/5.include.cache.php` gives the ID. Run `UPDATE modx_site_plugins SET disabled = 1 WHERE id = 5;` and delete `core/cache/context_settings/`. Use the real table prefix.
