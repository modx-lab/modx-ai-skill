# One address per page: canonical, 301, hreflang

For 2.8 and 3.x. Two snippets and one plugin. Change: `site.tld`, the `page` parameter, `$langs`, the TV name.

Redirects and report: [recipes](seo.md). Check as a guest:

```bash
curl -s -o /dev/null -w '%{http_code} %{redirect_url}\n' 'https://site.tld/index.php?id=5'
```

Core behaviour with friendly URLs on, MODX 2.8 and 3.0:

| Request | Result, cause | Fix |
| --- | --- | --- |
| `/index.php?id=5`, `/?id=5` | 200, `id` is read | redirect plugin |
| `/index.php?q=about.html` | 200 | `friendly_urls_strict=1` (301) or plugin |
| `/About.html` | 200 with a case-insensitive database | plugin |
| `/blog`, `/about.html/` | 301, `container_suffix` is `/` | none |
| alias of `site_start` | 301 home; confirm | plugin |
| `?utm_source=x` | 200 | canonical |

`request_method_strict=1` ignores `id` instead: `/index.php?id=5` goes 301 to the home page and `/?id=5` shows the home page with 200.

## Robots and canonical

```html
<meta name="robots" content="[[*searchable:is=`1`:then=`index,follow`:else=`noindex,follow`]]">
<link rel="canonical" href="[[!page_canonical]]">
```

Snippet `page_canonical` keeps the page number only:

```php
<?php
$page = isset($_GET['page']) && is_string($_GET['page']) ? (int) $_GET['page'] : 0;
$url = $modx->makeUrl($modx->resource->get('id'), '', $page > 1 ? array('page' => $page) : '', 'full');
return htmlspecialchars($url, ENT_QUOTES, 'UTF-8');
```

## One address per page

Plugin on `OnWebPageInit`. Each context needs a correct `base_url`, or it loops.

```php
<?php
if (!in_array($_SERVER['REQUEST_METHOD'], array('GET', 'HEAD'), true)
    || !$modx->getOption('friendly_urls') || !$modx->checkSiteStatus()) return;
$id = (int) $modx->resourceIdentifier;
$url = $modx->makeUrl($id, '', '', 'abs');
if ($url === '' || rawurldecode((string) strtok($_SERVER['REQUEST_URI'], '?')) === $url) return;
if (!$modx->getCount('modResource', array('id' => $id, 'published' => 1, 'deleted' => 0))) return;
$get = $_GET;
unset($get['id'], $get[$modx->getOption('request_param_alias', null, 'q')]);
$modx->sendRedirect($modx->makeUrl($id, '', $get, 'full'), array('responseCode' => 'HTTP/1.1 301 Moved Permanently'));
```

## hreflang between contexts

Snippet `[[page_hreflang]]` in `<head>`. Versions of a page in different [contexts](contexts.md) share the value of TV `lang_key`.

```php
<?php
$langs = array('web' => 'ru', 'en' => 'en'); // context => language; first is x-default
$name = 'lang_key';
$tv = $modx->getObject('modTemplateVar', array('name' => $name));
$key = $modx->resource ? trim((string) $modx->resource->getTVValue($name)) : '';
if (!$tv || $key === '') return '';
$urls = array();
foreach ($modx->getIterator('modTemplateVarResource', array('tmplvarid' => $tv->get('id'), 'value' => $key)) as $row) {
    $r = $modx->getObject('modResource', array('id' => $row->get('contentid'), 'published' => 1, 'deleted' => 0));
    if ($r && isset($langs[$r->get('context_key')])) {
        $urls[$r->get('context_key')] = $modx->makeUrl($r->get('id'), $r->get('context_key'), '', 'full');
    }
}
if (count($urls) < 2) return '';
$out = '';
foreach ($langs as $ctx => $lang) {
    if (!isset($urls[$ctx])) continue;
    foreach ($out === '' ? array('x-default', $lang) : array($lang) as $code) {
        $out .= '<link rel="alternate" hreflang="' . $code . '" href="' . htmlspecialchars($urls[$ctx]) . "\">\n";
    }
}
return $out;
```

## Host and protocol

Apache, above the MODX rules:

```apacheconf
RewriteCond %{HTTPS} off [OR]
RewriteCond %{HTTP_HOST} ^www\. [NC]
RewriteRule ^ https://site.tld%{REQUEST_URI} [R=301,L]
```

Behind a TLS proxy test `X-Forwarded-Proto`, or it loops. Check `site_url` per context.

## Status codes

- A missing URL must return 404. The `error_page` resource returns 200 by its own URL: mark it noindex.
- Removed pages: 410 through the redirect list. Weblinks redirect with 301.

## Page content

- Title, description: [fallbacks](../templates/tags.md). Pagination needs one canonical: [pdoSeo](../templates/pdotools.md), [pdoPage](../templates/pdotools.md) `setMeta`.
- One `<h1>`: `curl -s URL | grep -c '<h1'`. Breadcrumbs: [pdoCrumbs](../templates/pdotools.md).
- Images without alt: `curl -s URL | grep -oE '<img[^>]*>' | grep -vc ' alt='`.
- MODX sends no `Last-Modified`. Publish `editedon` in the [sitemap](../templates/pdotools.md).
- [robots.txt](contexts.md) names the sitemap. [Speed](../php/xpdo.md).

## Staging site

Use HTTP authentication or an `X-Robots-Tag: noindex` header. `Disallow` alone does not remove indexed URLs. Check production with `curl -sI`.

Mistakes: a canonical built from the request URL, testing while logged in to the Manager.

Verify: repeat the requests with a cleared cache.
