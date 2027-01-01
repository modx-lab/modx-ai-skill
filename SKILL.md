---
name: modx
description: Traps, rules and recipes for MODX Revolution 2.x and 3.x - pdoTools, Fenom (not Smarty, {literal} does not exist, put a space after { in JS), TVs, MIGX, snippets, plugins, xPDO, FormIt, miniShop2, names of new elements. Skip for small text or tag edits. Not for Evolution CMS or plain PHP.
license: MIT
metadata:
  author: Yaro (https://github.com/modx-lab)
---

# MODX Revolution

Reply in the user's language. **If a rule below answers the task, open no file.** Otherwise open one file. New layout: `markup` and `styles` first.

## Rules

- Check the parser (classic or Fenom), version and storage (file or database).
- Names: continue the project's. New site: `section_role`, lowercase, same as the file: template `news_item`, chunks `site_header`, `home_hero`, list row `news_row`, `contact_mail`, snippet `news_related`, TV `hero_image`.
- Prefer a built-in setting to code. Do not invent events, properties or settings: search the installed code.
- Answer short: one solution, the code, where to put it, at most three notes.
- Indent 4 spaces. Three or more snippet properties: one per line, value unbroken.
- Never edit the core, `core/cache/` or installed extras.
- For database elements give name, code, events and where to click. Say what was not tested.

## Frequent traps

- `!` only for output that depends on user, request or time. Placeholders of an uncached snippet need `!` too.
- Fenom page: `{'pdoPage' | snippet}` returns cached output and leaves `page.nav` empty on the next view. Use `'!pdoPage'`.
- List row: `[[+field]]`, not `[[*field]]`. `getImageList` needs ``&docid=`[[+id]]` ``.
- pdoTools: `depth=0` is direct children, default `limit` is 10, TVs need `includeTVs` and print as `[[+tv.name]]`.
- A TV equal to its default has no stored row: LEFT JOIN with `IFNULL(value, default)`, and `CAST` for numbers.
- `$page->get('editedon')` returns text: `strtotime()` before `date()`.
- xPDO: `'id:>' => 5`. Without the colon the condition is dropped and all rows match.
- `resource/update` needs all fields. `$resource->save()` fires no form events.
- Block a save: `OnBeforeDocFormSave` and `$modx->event->output('Text')`, not `return`.
- Escape stored text for HTML and for `[[ ]]`, `{ }`: output is parsed again.
- FormIt: set `emailFrom`, or mail goes out from the visitor's address.
- miniShop2 free delivery: delivery method, "Free shipping threshold". Weight price is still added.

## Files: `references/<folder>/<name>.md`

After "code:": working bases. Take the code, set the project's IDs and paths, keep its checks.

- frontend/: `naming`; `markup`; `styles`
- templates/: `tags` classic, modifiers; `fenom`; `pdotools`; code: `template-tricks`; `output-modifiers` plural, phone; `dates`
- content/: `resources-tv` TVs, images, MIGX; code: `tv-lists`; `tv-php` filter; `custom-tv`; `migxdb`; `import-export`
- php/: `snippets` cache, security; `xpdo` slow pages; `plugins` events; code: `plugin-examples`; `ajax`; `api`; `sessions` CSRF; `files` uploads; `console` lost password; `dev-tricks` bulk edit
- forms/: `formit` AjaxForm, SendIt, mail; code: `form-parts` SMTP, spam
- shop/: `minishop` 2 and 3, mFilter2; code: `orders`
- site/: `contexts` URLs, access, Login; `search` Tagger; code: `seo` redirects; `canonical-urls` 301, hreflang; `feeds-downloads` RSS, protected files
- manager/: code: `editor-access`; `form-customization`; `dashboard`
- extras/ 3.x: code: `build-extra`; `build-package`; `manager-page`
- server/: `versions`; code: `static-elements`; `web-server`; `maintenance` backup
