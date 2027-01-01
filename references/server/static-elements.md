# Static elements: code in files

For 2.8 and 3.x. Change: `$categories`, `$source`, `$base`.

Templates, TVs, chunks, snippets and plugins can read their content from a file. Three fields do it: `static`, `source` (media source ID) and `static_file` (path inside that source). The database record stays and keeps a copy.

Layout: `core/elements/{templates,chunks,snippets,plugins}/`. Use source `1` (Filesystem, by default the site root) and paths such as `core/elements/chunks/card.tpl`. Keep `core/` [blocked from the web](../site/contexts.md). To link an existing file, tick **Is Static**, choose the source and path, then save. The file content is imported.

## Which side wins

- A page render or opening the edit form reads the file and copies it into the database. A cached page keeps old chunk and template output until you clear the cache.
- Save in the Manager overwrites the file with the form. Reload a form opened before a file edit.
- Save that changes the path or source: a non-empty file wins.
- Read-only file: the file wins, and Manager content edits are rejected.
- **A missing file gives empty output, and that emptiness is saved to the database and to a new empty file.** A wrong source ID or a branch without the file can do this.
- Snippets and plugins recompile when the file is newer than the cache. If a deploy preserves old timestamps, clear the cache.

## Automatic paths

Settings area **Static Elements**: `static_elements_automate_chunks` (also `templates`, `tvs`, `snippets`, `plugins`), `static_elements_default_mediasource`, `static_elements_basepath` (end it with `/`). They prefill new elements in the Manager only. Names become lowercase and lose dots and non-Latin letters: [names that survive](../frontend/naming.md).

## Link existing elements

Save as `staticize.php` beside [`boot.php`](../php/console.md). Back up. Run it for a dry run, check the paths, then add `--apply`. TVs are not handled.

```php
<?php
require __DIR__ . '/boot.php';
$apply = in_array('--apply', $argv, true);
$categories = array(); // your category IDs; empty = all, extras included
$source = 1; // media source ID
$base = 'core/elements/';
$types = array(
    'modTemplate' => array('templates', 'templatename', '.tpl'),
    'modChunk'    => array('chunks', 'name', '.tpl'),
    'modSnippet'  => array('snippets', 'name', '.php'),
    'modPlugin'   => array('plugins', 'name', '.php'),
);
foreach ($types as $class => $t) {
    list($dir, $field, $ext) = $t;
    $where = $categories ? array('category:IN' => $categories) : array();
    foreach ($modx->getIterator($ns . $class, $where) as $el) {
        $name = $el->get($field);
        if ($el->get('static')) {
            continue;
        }
        $slug = preg_replace('/[^a-z0-9_]+/', '-', strtolower($name));
        if ($slug !== $name) {
            $slug = trim($slug . '-' . $el->get('id'), '-'); // the ID keeps it unique
        }
        $el->set('source', $source);
        $el->set('static_file', "$base$dir/$slug$ext");
        $el->set('static', true);
        $file = $el->getSourceFile();
        if (file_exists($file) || !$el->isStaticSourceMutable()) {
            echo "SKIP $name: exists or not writable: $file\n";
        } elseif (!$apply) {
            echo "WOULD $name -> $file\n";
        } else {
            $ok = $el->save() && file_exists($file);
            echo ($ok ? 'OK ' : 'FAIL ') . "$name -> $file\n";
        }
    }
}
if ($apply) {
    $modx->cacheManager->refresh();
}
```

## Git and deployment

Git carries files only. Element records, plugin events, TVs, their template access and settings stay in each database. Move them with a [transport package](../extras/build-package.md) or repeat them in the live Manager. Deploy files first, then link records, then clear the cache. Edit code in one place: a Manager save on live dirties its working tree.

Without records: pdoTools `@FILE chunks/card.tpl` reads from `pdotools_elements_path`, default `core/elements/`. See [pdoTools](../templates/pdotools.md).

## Common mistakes

- Closing `?>` in a snippet file. With a newline after it, the output can gain a stray `return;`. Put `<?php` on the first byte, without a BOM.
- A server path with source **(None)**. While the file is missing, MODX looks for it under `core/components/`.
- The PHP user cannot write the folder, so Manager saves fail.

Verify: change a file, clear the cache, reload the page, then open the element in the Manager.
