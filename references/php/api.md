# REST API and outgoing requests

Change: `PARENT_ID`, the returned fields, the setting name, the external URL.

For one JSON list for your own page, a resource is enough: see [JSON endpoint](ajax.md). Use `modRestService` for routes such as `/rest/items/5`.

## Entry point

`rest/index.php`, for 2.8 and 3.x:

```php
<?php
define('MODX_API_MODE', true);
require dirname(__DIR__) . '/index.php';

if (class_exists('MODX\Revolution\Rest\modRestService')) {
    class_alias('MODX\Revolution\Rest\modRestController', 'modRestController');
    $class = 'MODX\Revolution\Rest\modRestService';
} else {
    $class = $modx->loadClass('rest.modRestService', '', false, true);
}
$rest = new $class($modx, array(
    'basePath' => __DIR__ . '/Controllers/',
    'controllerClassPrefix' => 'Api',
    'defaultFailureStatusCode' => 400, // default is 200
));
$rest->prepare();
$rest->process();
```

Without rewriting, call `rest/index.php?_rest=items`. For Apache, `rest/.htaccess`:

```apache
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ index.php?_rest=$1 [QSA,L]
```

## Controller

`rest/Controllers/Items.php`. Create the setting `mysite_api_token` with a long random value.

```php
<?php
class ApiItems extends modRestController
{
    const PARENT_ID = 5; // the public section
    public $classKey = 'modResource';

    public function verifyAuthentication()
    {
        $headers = array_change_key_case($this->headers);
        $sent = isset($headers['x-api-key']) ? (string) $headers['x-api-key'] : '';
        $token = (string) $this->modx->getOption('mysite_api_token');
        return $token !== '' && hash_equals($token, $sent);
    }

    public function initialize()
    {
        $this->setProperty('sort', 'menuindex');
        $this->setProperty('dir', 'ASC');
        $this->setProperty('limit', 20);
    }

    public function getPrimaryKeyCriteria($id)
    {
        return array('id' => (int) $id, 'parent' => self::PARENT_ID, 'published' => 1, 'deleted' => 0);
    }

    protected function prepareListQueryBeforeCount(xPDOQuery $c)
    {
        $c->where(array('parent' => self::PARENT_ID, 'published' => 1, 'deleted' => 0));
        return $c;
    }

    protected function prepareListObject(xPDOObject $object)
    {
        return $object->get(array('id', 'pagetitle'));
    }

    public function afterRead(array &$objectArray)
    {
        $objectArray = array_intersect_key($objectArray, array('id' => 1, 'pagetitle' => 1));
        return true;
    }

    public function post() { $this->failure('Read only', array(), 405); }
    public function put() { $this->failure('Read only', array(), 405); }
    public function delete() { $this->failure('Read only', array(), 405); }
}
```

## Call an external API

A snippet. Plain cURL works in both branches. Always set timeouts and cache the answer: see [cache](snippets.md).

```php
<?php
$options = array(xPDO::OPT_CACHE_KEY => 'mysite');
$data = $modx->cacheManager->get('rates', $options);
if (!is_array($data)) {
    $curl = curl_init('https://api.example.com/rates');
    curl_setopt_array($curl, array(
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_CONNECTTIMEOUT => 3,
        CURLOPT_TIMEOUT => 5,
    ));
    $body = curl_exec($curl);
    $code = curl_getinfo($curl, CURLINFO_HTTP_CODE);
    $data = $code === 200 ? json_decode((string) $body, true) : null;
    if (!is_array($data)) {
        $modx->log(xPDO::LOG_LEVEL_ERROR, 'Rates request failed, HTTP ' . $code);
        return '';
    }
    $modx->cacheManager->set('rates', $data, 3600, $options);
}
return isset($data['usd']) ? (string) (float) $data['usd'] : '';
```

## Common mistakes

- Leaving the defaults: `verifyAuthentication()` returns `true`, and the base class already implements create, update and delete.
- Returning all fields, drafts included: the base `read` and `getList` filter nothing.
- Expecting `checkPermissions()` or `allowedMethods` to block a request inside `process()`.

Verify: call the list and `items/<id>` without the key (401), with it, with a draft ID, and send `DELETE`.
