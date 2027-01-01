# Contexts, URLs, access, settings: traps

Server rules: [nginx, Apache](../server/web-server.md). Duplicate addresses and canonical: [recipe](canonical-urls.md). Redirect list: [recipe](seo.md).

## Where things live

Elements, resources, TVs, settings and plugin events are in the database. A file found in the project may not be the one in use: check **Is Static**, source and path. If only the Manager can change it, give the element name, its code, events and where to click.

Edit your own folders in `core/components/`, `assets/components/` and `core/elements/`. Never edit the core, `core/cache/` or an installed extra: use settings, chunk copies, plugins.

Use `MODX_ASSETS_PATH`, `[[++assets_url]]` and so on. `manager/` and `connectors/` can be renamed.

## Settings

- Order, later wins: system, context, user group, user.
- A Fenom key with a hyphen: `{'support-phone' | option}`.

## Contexts and languages

- Each context needs its own `site_start`, `site_url`, `base_url`, `cultureKey`, `error_page`. Visitors need `load` access to it.
- Switching a context does not translate an ID. Pass the translated ID and its context: `$modx->makeUrl($id, 'en', '', 'full')`.
- Switch contexts on `OnHandleRequest`: [plugin](../php/plugin-examples.md).
- Polylang keeps one resource with translated fields. Do not create copies. A direct xPDO query returns the original language.
- Interface words go to lexicons. A printed key means a wrong namespace or topic: `$modx->lexicon->load('shop:default')`.

## Addresses and errors

- Server 404: rewrite rules. MODX 404: alias, context, publication, access.
- Guests get 404 on a page without access. 401 appears only with Load Only access.
- `error_page` and `unauthorized_page` are 1 by default, so errors show the home page.
- robots.txt as a resource: alias `robots`, content type Text, empty template, rich text off. A real file wins.
- Moving a parent or changing the alias settings changes child addresses. Plan redirects.
- After changing alias settings rebuild URIs: [refreshURIs](../php/dev-tricks.md).

## Access

- Never test as an administrator: sudo bypasses checks. Use the real role in a private window.
- A policy works only through an entry: group + context or resource group + role + policy. Lower authority number is stronger.
- After changes flush permissions and sign in again.
- Do not edit stock policies, copy them: [editor account](../manager/editor-access.md).
- Form Customization hides fields but protects nothing: [recipe](../manager/form-customization.md).
- A Manager login is not a site login. `[[!+modx.user.id]]` shows a manager too.
- `hasPermission()` checks the current context.

## Login extra

- `[[!Login]]` is uncached. Copy the stock chunk and keep its hidden fields. The action parameter is `service`.
- It signs in to the current context; others go to `contexts`. A successful login gives no resource access by itself.
- Login loop or sudden logout: [sessions](../php/sessions.md).

## Setup

- Upgrade an existing site with **Upgrade**, never New Installation.
- CLI setup exits with code 0 even on failure: read the output.
- `setup` drops custom lines in `config.inc.php` outside `$config_options`.
- In 3.x `core/` stays in place; block it from the web.
