# Forms and mail: traps

Ready parts: letter, spam protection, file size, reCAPTCHA, SMTP in [recipes](form-parts.md).

Use one submit handler per form: plain FormIt, AjaxForm or SendIt. Two handlers send two letters.

## FormIt

```html
[[!FormIt?
    &submitVar=`contact`
    &hooks=`topic_check,email,redirect`
    &validate=`name:required,email:required:email,topic:required`
    &emailTpl=`contact_mail`
    &emailTo=`office@example.com`
    &emailFrom=`site@example.com`
    &redirectTo=`15`
]]
<form method="post" action="[[~[[*id]]]]">
    <input type="email" name="email" value="[[!+fi.email]]"> [[!+fi.error.email]]
    <button name="contact" value="1">Send</button>
</form>
```

- FormIt is uncached and stands above the form. All `fi.` placeholders need `!`.
- The button name must match `submitVar`. Several forms on a page need different `submitVar` and `placeholderPrefix`.
- `validate` separates fields with commas, rules with colons: `email:required:email`.
- Hooks run in order and stop at the first failure. Checks first, `email` next, `redirect` last.
- Without `emailFrom` the letter is sent from the visitor's address and fails SPF or DMARC. Replies already go to the visitor.
- An unlisted custom validator is skipped and the value passes: add it to `customValidators`.
- A hook is a snippet with `$hook`. Return `true` to continue:

```php
<?php
if (!in_array($hook->getValue('topic'), array('sales', 'support'), true)) {
    $hook->addError('topic', 'Select a topic.');
    return false;
}
return true;
```

## AjaxForm

- Support ended in 2023; needs jQuery. Prefer SendIt for a new form.
- Errors need an element with the class `error_` + field name. Inside the chunk use `[[+fi.error.name]]`.
- Parameters live in the session: a page from a static or proxy cache fails.
- The `redirect` hook breaks the JSON. Redirect on the `af_complete` event.
- Your own handler also runs when the page is rendered: start with `if (empty($_POST)) return '';`, answer with `$AjaxForm->success()` or `->error()`.

## SendIt

- The form has `data-si-form="id"` and `data-si-preset="key"`. Presets are a PHP array in the file from `si_path_to_presets`.
- A form without a preset can use defaults that send mail. Check that the key resolves.

## Mail from PHP

2.x: `$modx->getService('mail', 'mail.modPHPMailer'); $mail = $modx->mail;`. 3.x: `$mail = new \MODX\Revolution\Mail\modPHPMailer($modx);`.

- `set($mail::MAIL_BODY, ...)`, `setHTML(true)`, `address('to', ...)`, `send()`, then always `reset()`, or the next letter gets old recipients.
- `send()` = true means accepted, not delivered. The error is in `$mail->mailer->ErrorInfo`.
- Never take recipient or sender from posted fields.

Test as a guest: empty form, wrong email, valid form. Expect one letter.
