# Dates in tags

For 2.x and 3.x. `date_local` is a snippet used as a modifier. Change: the pattern in the call.

## What a date field returns

`createdon`, `editedon`, `publishedon`, `pub_date` and `unpub_date` are stored as integer timestamps. A resource field tag such as `[[*publishedon]]` prints `Y-m-d H:i:s` text, or `0` when never set. Raw database rows hold the integer.

`date` (alias `strftime`) accepts both. Do not add `strtotime`: on an integer it returns empty. On `0`, `date` prints 1970, so guard empty dates:

```html
[[*publishedon:strtotime:notempty=`<time datetime="[[*publishedon:date=`%Y-%m-%d`]]">[[*publishedon:date=`%d.%m.%Y`]]</time>`]]
```

`strtotime` turns `0` into an empty string. `:notempty` alone keeps the `0` and prints it.

## Format codes

`date` takes `strftime()` codes, not `date()` codes. `manager_date_format` (such as `Y-m-d`) prints as literal letters here.

| Code | Result |
| --- | --- |
| `%d`, `%e` | day: `05`, ` 5` |
| `%m`, `%b`, `%B` | month: `01`, `Jan`, `January` |
| `%Y`, `%y` | year: `2027`, `27` |
| `%H`, `%M`, `%S` | hour (24), minute, second |
| `%a`, `%A` | weekday: `Tue`, `Tuesday` |
| `%j`, `%%` | day of year `005`, percent sign |

Names follow the `locale` system setting, such as `de_DE.UTF-8`. The server must have that locale, else the error log says `Could not set the locale`.

## strftime is deprecated

PHP 8.1 deprecated `strftime()`, and PHP 9 is planned to remove it. MODX 3.0.5 still calls it with no replacement. The notice is logged at warning level. Support depends on the platform: `%e` fails on Windows, including in the `fuzzydate` default.

## Safe replacement: date_local

Create snippet `date_local`. It takes an [ICU pattern](https://unicode-org.github.io/icu/userguide/format_parse/datetime/) or `iso`, the language from `cultureKey`, and the PHP time zone.

```php
<?php
$value = trim((string) $input);
$time = filter_var($value, FILTER_VALIDATE_INT);
if ($time === false) {
    $time = strtotime($value);
}
if ($value === '0' || $time === false) {
    return ''; // keeps the original value
}
if ($options === 'iso') {
    return date('c', $time);
}
if (class_exists('IntlDateFormatter')) {
    $lang = (string) $modx->getOption('cultureKey', null, 'en');
    // cultureKey can come from the request
    if (!preg_match('/^[a-z]{2,3}([_-][a-z]{2,4})?$/iD', $lang)) {
        $lang = 'en';
    }
    try {
        $formatter = new IntlDateFormatter(
            $lang,
            IntlDateFormatter::LONG,
            IntlDateFormatter::NONE,
            date_default_timezone_get(),
            IntlDateFormatter::GREGORIAN,
            (string) $options // empty: long date of the language
        );
        $text = $formatter->format($time);
        if ($text !== false) {
            return $text;
        }
    } catch (Throwable $e) {
        // use the fallback
    }
}
return date('Y-m-d', $time); // no intl extension
```

```html
<time datetime="[[*publishedon:date_local=`iso`]]">[[*publishedon:date_local=`d MMMM y`]]</time>
```

Put this inside the guard above: a [modifier cannot blank a value](output-modifiers.md), so `0` stays `0`.

## Relative dates

```html
[[!*publishedon:ago]]
[[!*publishedon:fuzzydate=`%d.%m.%Y`]]
```

- Pass the field text. An integer timestamp gives a wrong result in both.
- `ago` prints up to two units, such as years and months. A future date counts as 0 seconds.
- `fuzzydate` prints "today at" or "yesterday at", else the format (default `%b %e`). A future date also prints "today at". Empty or `0` gives a dash.
- Their words follow `cultureKey`. Call them uncached, or the text freezes in the cache.

## Time zone

The `date_timezone` setting sets the PHP time zone for parsing and output. If it is empty, `date.timezone` from php.ini applies, else UTC. Use a name such as `Europe/Berlin`. `server_offset_time` does not affect these modifiers.

## Common mistakes

- ``date=`d.m.Y` `` prints `d.m.Y`. Write `%d.%m.%Y`.
- `strtotime:date` on a raw timestamp prints nothing.
- Without the guard, a never-published resource shows 1970.

More: [tags and modifiers](tags.md).

To verify, view a page with a published and a never-published resource, then read the HTML and the error log.
