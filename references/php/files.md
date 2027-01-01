# Files and images in PHP

For 2.x and 3.x. Two snippets; thumbnails need GD with WebP. Change: source ID, field name, the values at the top of the code.

Setup: [media sources](../content/resources-tv.md).

## Safe visitor upload

``[[!upload_save? &source=`3`]]``, form field `photo`, `multipart/form-data`. Add [CSRF protection](sessions.md), rate limit.

```php
<?php
$folder = 'visitors';
$max = 1048576; // bytes
$f = isset($_FILES['photo']) ? $_FILES['photo'] : null;
if (!$f) { return ''; }
$types = array('image/jpeg' => 'jpg', 'image/png' => 'png', 'image/webp' => 'webp');
if ($f['error'] || !is_uploaded_file($f['tmp_name']) || $f['size'] > $max) { return 'Rejected'; }
$info = new finfo(FILEINFO_MIME_TYPE);
$mime = $info->file($f['tmp_name']); // never trust $f['type']
if (!isset($types[$mime])) { return 'JPG, PNG or WebP only'; }

$class = class_exists('MODX\\Revolution\\Sources\\modMediaSource')
    ? 'MODX\\Revolution\\Sources\\modMediaSource' : 'sources.modMediaSource';
$source = $modx->getObject($class, (int) $modx->getOption('source', $scriptProperties));
if (!$source || !$source->initialize()) { return 'No source'; }

is_dir($source->getBasePath() . $folder) || $source->createContainer($folder, '/');
$f['name'] = bin2hex(random_bytes(16)) . '.' . $types[$mime];
$source->setOption('allowedFileTypes', implode(',', $types)); // the property is ignored here
if (!$source->uploadObjectsToContainer($folder . '/', array($f))) {
    return htmlspecialchars(implode(' ', $source->getErrors()), ENT_QUOTES, 'UTF-8');
}
$path = $folder . '/' . $f['name']; // store this
return $source->getObjectUrl($path);
```

TV: `$resource->setTVValue('photo', $path)`, with the TV on this source ([TVs in PHP](../content/tv-php.md)). In 2.x `initialize()` fails for visitors if the source has ACL entries.

## List, read, create, delete

Check `$path` against your own pattern.

```php
$files = glob($source->getBasePath() . 'visitors/*'); // local only
$data = $source->getObjectContents($path);            // $data['content']
$source->createObject('visitors/', 'note.txt', 'text'); // keep the slash
$source->removeObject($path);
```

`getContainerList()` is empty for visitors (permissions). On an existing file 3.x `createObject()` errors, 2.x keeps the old file and reports success. No method here checks the source ACL.

## Thumbnails and srcset

Snippet `image_thumb`: ``600`` gives a URL, ``400,800`` a `srcset`.

```php
<?php
$widths = array_filter(array_map('intval', explode(',', (string) $options)));
$base = $modx->getOption('base_url', null, '/');
$rel = strpos($input, $base) === 0 ? substr($input, strlen($base)) : ltrim($input, '/');
$file = realpath(MODX_BASE_PATH . rawurldecode($rel));
$root = realpath(MODX_ASSETS_PATH) . DIRECTORY_SEPARATOR;
if (!$widths || !$file || strpos($file, $root) !== 0 || !function_exists('imagewebp')) { return $input; }
$size = getimagesize($file);
$types = array(IMAGETYPE_JPEG => 'jpeg', IMAGETYPE_PNG => 'png', IMAGETYPE_WEBP => 'webp');
if (!$size || !isset($types[$size[2]]) || $size[0] * $size[1] > 24000000) { return $input; }
$exif = $size[2] === IMAGETYPE_JPEG && function_exists('exif_read_data') ? @exif_read_data($file) : array();
$map = array(3 => 180, 6 => 270, 8 => 90);
$turn = isset($exif['Orientation'], $map[$exif['Orientation']]) ? $map[$exif['Orientation']] : 0;
list($sw, $sh) = $turn % 180 ? array($size[1], $size[0]) : $size;
$dir = MODX_ASSETS_PATH . 'thumbs/';
is_dir($dir) || mkdir($dir, 0755, true);
$img = $out = null;
foreach ($widths as $w) {
    $w = max(1, min($w, $sw, 2000));
    $name = md5($file) . '-' . $w . '.webp';
    if (!is_file($dir . $name) || filemtime($dir . $name) < filemtime($file)) {
        if (!$img) {
            $load = 'imagecreatefrom' . $types[$size[2]];
            if (!($img = @$load($file))) { return $input; }
            imagepalettetotruecolor($img);
            if ($turn) { $img = imagerotate($img, $turn, 0); }
        }
        $h = max(1, (int) round($sh * $w / $sw));
        $new = imagecreatetruecolor($w, $h);
        imagealphablending($new, false); // keep transparency
        imagesavealpha($new, true);
        imagecopyresampled($new, $img, 0, 0, 0, 0, $w, $h, $sw, $sh);
        imagewebp($new, $dir . $name, 80);
    }
    $out[$w] = MODX_ASSETS_URL . 'thumbs/' . $name . (strpos($options, ',') ? " {$w}w" : '');
}
return implode(', ', $out);
```

```html
<img src="[[*image:image_thumb=`800`]]" srcset="[[*image:image_thumb=`400,800,1200`]]"
     sizes="(max-width: 600px) 100vw, 50vw" alt="[[*pagetitle:htmlent]]">
```

In [chunks](../templates/tags.md) use `[[+image]]`.

To verify, upload a renamed `.php` file and a phone photo.
