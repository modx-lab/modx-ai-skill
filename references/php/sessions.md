# Sessions

For 2.x and 3.x. PHP blocks go into an uncached snippet, the queue consumer into a cron script. Change: contexts, the key `mysite`, `$limit`, `$window`.

Both branches keep sessions in `modx_session` (`id`, `access`, `data`) through the handler named in `session_handler_class`. An empty value means PHP's own handler.

## Settings

Cookie: `session_cookie_lifetime` (604800), `session_cookie_domain`, `session_cookie_path` (empty = base URL), `session_cookie_secure` (No), `session_cookie_httponly` (Yes), `session_cookie_samesite`, `session_name` (empty = PHP default). Also `session_gc_maxlifetime` (604800) and `anonymous_sessions` (Yes). `session_enabled` is not installed as a setting; add it per context to turn sessions off. Context settings apply.

## Login to several contexts

```php
<?php
$r = $modx->runProcessor('security/login', array(
    'username' => $username, 'password' => $password,
    'rememberme' => true,          // boolean; a string fails in 3.x
    'login_context' => 'web',
    'add_contexts' => 'en,de',     // comma string
));
if ($r->isError()) {
    return $r->getMessage();
}
```

Logout: `$modx->user->removeSessionContext('web')`. [Login](../site/contexts.md) has its own properties.

## Logged out or login loop

- Cookie domain does not match the host, or users move between `www` and bare host. Separate domains never share a cookie.
- `session_cookie_secure` is on and the page is on `http`. `SameSite=None` requires it.
- Contexts differ in session name, path or domain.
- A cache or proxy serves another visitor's page or `Set-Cookie`.
- `access` is refreshed only when data changes (or with `cache_db_session`), so an unchanged active session can be garbage-collected.
- Session table crashed or disk full: check the error log, run `CHECK TABLE`.
- The table grows if PHP's `session.gc_probability` is 0. Count first: `SELECT COUNT(*) FROM modx_session WHERE access < UNIX_TIMESTAMP() - 604800;` then `DELETE` with that condition. Manage → Logout All Users ends every session.

## Form: CSRF, limit, flash

Call `[[!feedback_form]]` uncached. Keep your data under one key.

```php
<?php
$limit = 5;     // posts per visitor
$window = 600; // seconds
$modx->startSession(); // needed if anonymous_sessions is off
$s = &$_SESSION['mysite'];
$url = $modx->makeUrl($modx->resource->get('id'), '', '', 'full');
if (isset($_POST['msg'])) {
    $cache = $modx->getCacheManager();
    $opt = array($modx::OPT_CACHE_KEY => 'ratelimit');
    $key = md5($_SERVER['REMOTE_ADDR']) . floor(time() / $window);
    $hits = (int) $cache->get($key, $opt);
    $cache->set($key, $hits + 1, $window, $opt);
    $valid = isset($s['csrf'], $_POST['csrf']) && is_string($_POST['csrf'])
        && hash_equals($s['csrf'], $_POST['csrf']);
    if (!$valid) {
        $s['flash'] = 'Form expired, try again.';
    } elseif ($hits >= $limit) {
        $s['flash'] = 'Too many requests.';
    } else {
        // validate and use $_POST['msg'] here
        $s['flash'] = 'Sent.';
    }
    $modx->sendRedirect($url); // POST, redirect, GET
}
if (empty($s['csrf'])) {
    $s['csrf'] = bin2hex(random_bytes(32));
}
$flash = isset($s['flash']) ? $s['flash'] : '';
unset($s['flash']);
return '<p>' . htmlspecialchars($flash) . '</p><form method="post">'
    . '<input type="hidden" name="csrf" value="' . $s['csrf'] . '">'
    . '<textarea name="msg"></textarea><button>Send</button></form>';
```

The limit is soft (not atomic). Behind a proxy `REMOTE_ADDR` is the proxy.

## Own cookie (PHP 7.3+)

```php
<?php
setcookie('theme', 'dark', array('expires' => time() + 2592000, 'path' => '/',
    'secure' => true, 'httponly' => true, 'samesite' => 'Lax'));
```

## Queue between requests

`modRegistry` is shared by all visitors. Give each message a unique key: unkeyed sends in one second overwrite each other.

```php
<?php
$modx->getService('registry', 'registry.modRegistry');
$modx->registry->addRegister('jobs', 'registry.modDbRegister', array('directory' => 'jobs'));
$q = $modx->registry->jobs;
$q->connect();
$q->subscribe('/mail/');
$q->send('/mail/', array(uniqid('j', true) => array('user' => 5)));

// consumer (cron): one at a time
$lock = fopen($modx->getCachePath() . 'jobs.lock', 'c');
if (flock($lock, LOCK_EX | LOCK_NB)) {
    foreach ($q->read(array('poll_limit' => 1, 'msg_limit' => 20)) as $job) {
        // handle $job; it is already removed from the queue
    }
}
```

## Full-page caching

With `anonymous_sessions` on, guests get a session cookie and PHP no-cache headers, which stops proxy caching. Off: a session starts only if the cookie exists or code calls `startSession()`. Without it, `$_SESSION` writes are lost. Load forms with CSRF by [AJAX](ajax.md) on cached pages.

Mistakes: cached call, secrets in cookies.

Verify: in DevTools check the cookie flags, submit twice and reload.
