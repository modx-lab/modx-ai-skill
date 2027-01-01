# Command line scripts

For 2.x and 3.x, PHP 7+. Change: the path in `boot.php`, `$context` in the copy script. Names and IDs are arguments.

Use a script for one-off jobs on your own site: imports, bulk changes, recovery of a lost password. Keep it outside the web root, run it through SSH and delete it afterwards. Take a [backup](../server/maintenance.md) first.

## Start MODX from a script

```php
<?php
// boot.php
if (PHP_SAPI !== 'cli') {
    http_response_code(404);
    exit(1);
}
define('MODX_API_MODE', true);
require '/var/www/site/public/index.php'; // creates $modx in the web context
ob_end_flush();
$modx->setLogLevel(modX::LOG_LEVEL_WARN);
$modx->setLogTarget('ECHO');
$ns = class_exists('MODX\\Revolution\\modX') ? 'MODX\\Revolution\\' : '';
```

Model classes become `$ns . 'modResource'` on both branches. Run as the account that owns the site files. As root the script leaves cache files that the site cannot replace.

**There are no permission checks here.** A console run has no session, so `checkPolicy()` and `hasPermission()` always return true. Processors still validate fields and fire events. URLs use the host from the config file.

## Reset the password of an existing account

```php
<?php
require __DIR__ . '/boot.php';
$user = $modx->getObject($ns . 'modUser', array('username' => $argv[1] ?? ''));
if (!$user) {
    fwrite(STDERR, "User not found\n");
    exit(1);
}
$password = bin2hex(random_bytes(10));
$user->set('active', 1);
$profile = $user->getOne('Profile');
if ($profile) {
    $profile->fromArray(array(
        'blocked' => 0, 'blockeduntil' => 0, 'blockedafter' => 0, 'failedlogincount' => 0,
    ));
    $profile->save();
}
if (!$user->changePassword($password, '', false)) {
    fwrite(STDERR, "Password was not saved\n");
    exit(1);
}
echo $password, PHP_EOL;
```

The third argument skips the check of the old password. The method hashes the value and fires `OnUserChangePassword`. Never write a password straight into the users table.

## Create an administrator

Use this only when no administrator account is left.

```php
<?php
require __DIR__ . '/boot.php';
$group = $modx->getObject($ns . 'modUserGroup', array('name' => 'Administrator'));
$role = $modx->getObject($ns . 'modUserGroupRole', array('authority' => 0));
if (!$group || !$role) {
    exit("Administrator group or role not found\n");
}
$password = bin2hex(random_bytes(10));
$result = $modx->runProcessor('security/user/create', array(
    'username' => $argv[1] ?? '',
    'email' => $argv[2] ?? '',
    'active' => 1,
    'passwordgenmethod' => 'spec',
    'specifiedpassword' => $password,
    'confirmpassword' => $password,
    'passwordnotifymethod' => 's',
    'groups' => array(array('usergroup' => $group->get('id'), 'role' => $role->get('id'))),
));
if ($result->isError()) {
    print_r($result->getAllErrors());
    exit(1);
}
echo $password, PHP_EOL;
```

Sign in, change the password and review the other Manager accounts.

## Copy a branch to another context

```php
<?php
require __DIR__ . '/boot.php';
$context = 'en'; // target
$source = $modx->getObject($ns . 'modResource', (int) ($argv[1] ?? 0));
if (!$source || !$modx->getObject($ns . 'modContext', $context)) {
    exit("Source or context not found\n");
}
$copy = $source->duplicate(array(
    'parent' => 0,
    'overrides' => array('context_key' => $context),
    'duplicateChildren' => true,
    'preserve_alias' => true,
    'publishedMode' => 'unpublish',
));
echo is_object($copy) ? $copy->get('id') : $copy, PHP_EOL;
```

TV values and resource groups are copied too. Links in content and TVs still hold the old IDs, so search the copies for them. A second run makes a second copy.

## Check

Try each script on a copy of the site. Then clear the cache and read the MODX error log. For bulk creation call [`resource/create`](../content/resources-tv.md) in a loop and store an external ID to skip rows that already exist.
