# Find and replace text across the site

For 2.x and 3.x. One script. Change: the `$fields` list if some places must stay untouched.

For an old domain, phone, class name or snippet name. Covers resources, TV values, templates, chunks, snippets, plugins and settings. Search only, with unused elements: [audit](dev-tricks.md).

Save as `replace.php` beside [`boot.php`](console.md) and take a [backup](../server/maintenance.md). There is no undo.

```bash
php replace.php "old.tld" "new.tld"           # dry run
php replace.php "old.tld" "new.tld" --apply
```

```php
<?php
require __DIR__ . '/boot.php';
$apply = in_array('--apply', $argv, true);
$old = isset($argv[1]) ? $argv[1] : '';
$new = isset($argv[2]) ? $argv[2] : '';
if ($old === '' || !isset($argv[2]) || $new === '--apply') {
    exit("Usage: php replace.php old new [--apply]\n");
}
$fields = array(
    'modResource' => array('pagetitle', 'longtitle', 'description', 'introtext', 'content'),
    'modTemplateVarResource' => array('value'),
    'modTemplateVar' => array('default_text', 'elements'),
    'modTemplate' => array('content'),
    'modChunk' => array('snippet'),
    'modSnippet' => array('snippet'),
    'modPlugin' => array('plugincode'),
    'modSystemSetting' => array('value'),
    'modContextSetting' => array('value'),
);
// MIGX JSON stores "/" as "\/" and may store letters as \uXXXX
$map = array(substr(json_encode($old), 1, -1) => substr(json_encode($new), 1, -1));
$map[$old] = $new;
foreach ($fields as $class => $names) {
    foreach ($modx->getIterator($ns . $class) as $o) {
        $label = $class . ' ' . implode('-', (array) $o->getPrimaryKey());
        $changed = false;
        foreach ($names as $name) {
            $text = (string) $o->get($name);
            $result = strtr($text, $map); // one pass: old may be part of new
            if ($result === $text) {
                continue;
            }
            if (is_array(json_decode($text, true)) && !is_array(json_decode($result, true))) {
                echo "SKIP $label $name: JSON would break\n";
                continue;
            }
            echo "$label $name\n";
            $o->set($name, $result);
            $changed = true;
        }
        if (!$changed || !$apply) {
            continue;
        }
        if ($o->get('static')) {
            echo "SKIP $label: static, edit the file\n";
        } else {
            echo $o->save() ? "saved\n" : "FAILED\n";
        }
    }
}
if ($apply) {
    $modx->cacheManager->refresh();
}
```

## Limits

- The match is exact and case-sensitive, also inside words: `cat` changes `catalog`. Use a long, unique string.
- Renaming a snippet or chunk changes its calls, not the element name. Rename the element yourself.
- Aliases and URIs are not touched.
- `save()` fires no Manager form events, and search indexes are not updated: rebuild them.
- Static elements are found by their database copy, which can be old. Search the files too: `grep -rn "old.tld" core/elements`.
- Not covered: extra tables, element properties, MIGX configs. Never run a plain SQL `REPLACE()` on serialized PHP: string lengths stop matching and the value is lost.

Verify: run the dry run again, it should print nothing except skipped items. Then open key pages and read the error log.
