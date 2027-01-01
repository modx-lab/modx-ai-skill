# Custom output modifiers

For 2.x and 3.x. Each PHP block is a snippet with the name given above it. Change: word forms, chunk and field names in the calls.

An unknown modifier runs the snippet with that name, in MODX 2.x and 3.x. Check built-ins first, because they win over a snippet of the same name: `default`, `replace`, `ellipsis`, `nl2br`, `htmlent`, `date`, `strtotime`, `contains` (a condition for `:then`) and `tvLabel` (every TV option must be `Label==value`).

## Contract

The snippet receives `$input` (trimmed value), `$options` (the backtick value), `$token`, `$name` and `$tag`. For a snippet named `text_upper`, called as `[[*pagetitle:text_upper]]`:

```php
<?php
return htmlspecialchars(mb_strtoupper((string) $input, 'UTF-8'), ENT_QUOTES, 'UTF-8');
```

**A modifier cannot blank a value.** The result is used only if `!= ''`. After `''`, `null` or `false` the original stays, unescaped. For unsafe input return a non-empty fallback, or use a normal snippet call. Return numbers as strings: PHP 7.4 treats `0 != ''` as false.

## Plural forms

Snippet `text_plural`, for Russian and Ukrainian integers:

```php
<?php
$forms = explode(',', (string) $options);
$n = filter_var($input, FILTER_VALIDATE_INT);
if ($n === false || count($forms) !== 3) {
    return ''; // keeps the original value
}
$n = abs($n);
$tens = $n % 100;
$unit = $n % 10;
$i = 2;
if ($unit === 1 && $tens !== 11) {
    $i = 0;
} elseif ($unit >= 2 && $unit <= 4 && ($tens < 12 || $tens > 14)) {
    $i = 1;
}
return trim($forms[$i]);
```

```html
[[+count]] [[+count:text_plural=`товар,товара,товаров`]]
```

## Phone link

Snippet `phone_link`. An extension such as `ext. 5` would merge into the number.

```php
<?php
$phone = trim((string) $input);
$plus = substr($phone, 0, 1) === '+';
if ($plus) {
    $phone = str_replace('(0)', '', $phone); // trunk prefix
}
$digits = preg_replace('/\D+/', '', $phone);
return $digits === '' ? '#' : 'tel:' . ($plus ? '+' : '') . $digits;
```

```html
<a href="[[+phone:phone_link]]">[[+phone:htmlent]]</a>
```

## Price

Snippet `price_format`, used as `[[+price:price_format]]` or ``[[+price:price_format=`2`]]`` for decimals. Non-numeric text stays unchanged, so the source field must be trusted.

```php
<?php
$value = str_replace(array(' ', ','), array('', '.'), (string) $input);
if (!is_numeric($value)) {
    return '';
}
$decimals = max(0, min(2, (int) $options));
return number_format((float) $value, $decimals, ',', ' ');
```

## List through a chunk

Snippet `list_items` splits by lines, or by commas when there is one line. Chunk `feature_row` holds `<li>[[+item]]</li>`.

```php
<?php
$text = (string) $input;
$pattern = strpos($text, "\n") !== false ? '/\r?\n/' : '/,/';
$out = '';
foreach (preg_split($pattern, $text) as $item) {
    $item = trim($item);
    if ($item === '') {
        continue;
    }
    $safe = htmlspecialchars($item, ENT_QUOTES, 'UTF-8');
    // stop stored text from running as tags
    $safe = str_replace(array('[', ']', '{', '}'), array('&#91;', '&#93;', '&#123;', '&#125;'), $safe);
    $out .= $modx->getChunk($options, array('item' => $safe));
}
return $out !== '' ? $out : '<!-- empty -->';
```

```html
<ul>[[*features:list_items=`feature_row`]]</ul>
```

## Video embed URL

Snippet `video_embed` accepts public YouTube and Vimeo page URLs. Anything else, including unlisted Vimeo links with a hash, becomes `about:blank`.

```php
<?php
$url = parse_url(trim((string) $input));
$host = preg_replace('/^www\./', '', strtolower(isset($url['host']) ? $url['host'] : ''));
$path = isset($url['path']) ? $url['path'] : '';
parse_str(isset($url['query']) ? $url['query'] : '', $query);

if ($host === 'youtube.com' && $path === '/watch' && isset($query['v']) && is_string($query['v'])) {
    $path = '/' . $query['v'];
    $host = 'youtu.be';
}
if ($host === 'youtu.be' && preg_match('~^/([A-Za-z0-9_-]{11})$~D', $path, $m)) {
    return 'https://www.youtube.com/embed/' . $m[1];
}
if ($host === 'vimeo.com' && preg_match('~^/(\d+)/?$~D', $path, $m)) {
    return 'https://player.vimeo.com/video/' . $m[1];
}
return 'about:blank';
```

```html
<iframe src="[[*video_url:video_embed]]" title="Video" allowfullscreen></iframe>
```

## Fenom and testing

Fenom in pdoTools also runs an unknown modifier as a snippet, as in `{$price | price_format}`. See [Fenom](fenom.md) and [classic tags](tags.md).

To test, check `text_plural` with 0, 1, 2, 5, 11, 12, 14, 21, 22, 25, 111 and 121. Give each snippet an empty value, plain text and `[[++site_name]]` stored in a field. Read the HTML source.
