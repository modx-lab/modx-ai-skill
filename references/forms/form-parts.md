# Form recipes

For FormIt on 2.x and 3.x. Each PHP block is a snippet. Change: field names and labels, size, `$allowed`.

Fixes for common contact form tasks with [FormIt](formit.md). Test uploads and delivery on staging with a test mailbox.

## Send through SMTP

Set in System Settings: `mail_use_smtp` and `mail_smtp_auth` on, plus `mail_smtp_hosts`, `mail_smtp_port`, `mail_smtp_user`, `mail_smtp_pass`. Encryption is `mail_smtp_prefix` in 2.8 and `mail_smtp_secure` in 3.0 (the upgrade renames it). Use `ssl` with port 465 and `tls` with 587. Keep `mail_smtp_autotls` on. Set `mail_smtp_helo` only if the server requires it.

Set `emailsender` to a mailbox this SMTP account may send from. Mailbox providers often require an app password.

Always set `&emailFrom` to that address. Without it FormIt sends from the posted `email` field, which often fails SMTP, SPF or DMARC checks. Replies still go to the visitor, because `emailReplyTo` defaults to `email`.

## One letter hook for many forms

Without `emailTpl` FormIt lists every posted field. For chosen labelled fields, save this as `letter_body`:

```php
<?php
$out = '';
$list = $modx->getOption('letterFields', $hook->formit->config, '');
foreach (explode(',', $list) as $item) {
    list($name, $label) = array_pad(explode(':', trim($item), 2), 2, '');
    $value = $hook->getValue($name);
    $value = is_array($value) ? implode(', ', array_filter($value, 'is_string')) : (string) $value;
    if ($value === '' || isset($_FILES[$name])) {
        continue;
    }
    // false: FormIt may have escaped the value already
    $value = htmlspecialchars($value, ENT_QUOTES, 'UTF-8', false);
    $out .= '<p><b>' . htmlspecialchars($label ?: $name) . ':</b> ' . nl2br($value) . '</p>';
}
$hook->setValue('letter_body', $out);
return true;
```

Put `[[+letter_body]]` in the `contact_mail` chunk and set ``&hooks=`letter_body,email` ``, ``&emailTpl=`contact_mail` `` and ``&letterFields=`name:Name,phone:Phone,message:Message` ``. Use FormIt 5.2.5+, which neutralizes MODX tags in posted values.

## Honeypot

A bot fills a field that people cannot see. Add ``&validate=`nospam:blank` `` to your rules. Hide the wrapper with CSS (`.hp { display: none; }`), not with `type="hidden"`.

```html
<div class="hp"><input type="text" name="nospam" autocomplete="off" tabindex="-1"></div>
```

## Limit upload size

Save as `file_check`:

```php
<?php
$allowed = array('pdf', 'jpg', 'png');
if ($value === '' || (isset($value['error']) && $value['error'] === UPLOAD_ERR_NO_FILE)) {
    return true;
}
if (!isset($value['error'], $value['name'], $value['size'])
    || $value['error'] !== UPLOAD_ERR_OK || $value['size'] > (int) $param
    || !in_array(strtolower(pathinfo($value['name'], PATHINFO_EXTENSION)), $allowed, true)) {
    $validator->addError($key, 'Attach one file within the size limit: ' . implode(', ', $allowed));
    return false;
}
return true;
```

Add to the FormIt call:

```html
&customValidators=`file_check`
&validate=`cv:file_check=2097152`
&allowFiles=`1`
&attachFilesToEmail=`1`
```

An unlisted validator is skipped and the value passes. The form needs `enctype="multipart/form-data"`. Set both file properties: their defaults are changing to off in the next release. The extension check does not prove the content type. A request over PHP `post_max_size` arrives empty.

## reCAPTCHA

The `recaptcha` hook in FormIt 5.2.1+ uses v3. Set `formit.recaptcha_site_key`, `formit.recaptcha_secret_key` and optionally `formit.recaptcha_min_score` (default 0.5). Put `[[!+fi.recaptcha_html]]` inside the form, show `[[!+fi.error.recaptcha]]`, and list `recaptcha` before `email`. The token is filled by FormIt's own script (`formit.frontend_js`). Older releases use v2 and other keys. Test it with the submit method your form uses.

## Test

Submit as a guest: valid data, a filled honeypot, a wrong and a large file. Check the received headers. To close a dialog after AJAX success, see [AjaxForm](formit.md). To debug delivery, see [mail](formit.md).
