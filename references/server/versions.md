# 2.x and 3.x: differences and migration

## Identify first

- 2.x: `core/model/modx/modx.class.php`. 3.x: `core/src/Revolution/modX.php`.
- Exact version: `core/docs/version.inc.php`. Read as text.
- The core can be outside the site: follow `config.core.php`. An extra's folder does not prove it is active.

## What differs

| | 2.x | 3.x |
| --- | --- | --- |
| Model class | `modResource` | `MODX\Revolution\modResource` |
| `class_key` | `modDocument` | `MODX\Revolution\modDocument` |
| Base processor | `modObjectGetListProcessor` | `MODX\Revolution\Processors\Model\GetListProcessor` |
| Own service | `getService()` with a path | `$modx->services`, registered in `bootstrap.php` |
| Mail | `getService('mail', 'mail.modPHPMailer')` | `new MODX\Revolution\Mail\modPHPMailer($modx)` |
| SMTP encryption | `mail_smtp_prefix` | `mail_smtp_secure` |
| Media source class | `sources.modMediaSource` | `MODX\Revolution\Sources\modMediaSource` |
| `@EVAL` in TVs | works | removed |
| `@SNIPPET` in TVs | no | works |
| Schema `version` | `1.1` | `3.0`, or classes do not load |
| Modifiers `dirname`, `basename`, `filename`, `extension` | run a snippet | built in |
| Move `core/` | possible | no |

- `getObject('modResource')` with a string works in both. In code for one version keep the project's style.
- Global names such as `modX` or `modProcessor` in 3.x come from `core/include/deprecated.php` and can be switched off.
- On Linux processor paths are case-sensitive in 3.x: `Security/Access/UserGroup/Context/Create`.
- `strftime()` is deprecated since PHP 8.1, and `:date` uses it: [replacement](../templates/dates.md).
- pdoTools, Tagger and MIGX need other versions on 3.x: [pdoTools](../templates/pdotools.md). MIGX 3.0.2+.

## Move 2.x to 3.x

1. Update to the latest 2.8 first. Back up files **and** database together, and test the restore: [maintenance](maintenance.md).
2. Blockers: core moved outside the site, extras without a 3.x version, PHP version, `@EVAL`, direct `include` of core files, classes that extend core processors, `getService` with old paths.
3. List the extras from the Manager, not from folders. Check each for a 3.x release. Upgrade the shop separately from the CMS.
4. Search the database too: snippets, plugins, TV options, chunks.
5. Rehearse on a copy with mail, payments and cron disabled.
6. Setup → Upgrade. Then extras, then your code. Clear the cache.
7. Compare with the old site: statuses and redirects, login, restricted page, resource save with TVs, a form, the cart, error log.

Do not replace class names blindly across the database: serialized values and `class_key` break.

For a review only, return the list of blockers with files and lines. Change nothing.
