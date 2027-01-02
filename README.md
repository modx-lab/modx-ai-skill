<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/header-dark.svg">
  <img src="assets/branding/header.svg" width="740" alt="MODX AI Skill for Claude Code, OpenAI Codex or GitHub Copilot">
</picture>

**MODX AI Skill** is an open-source Agent Skill that teaches Claude Code, OpenAI Codex and GitHub Copilot to build, debug and migrate MODX Revolution 2.x and 3.x sites. It lists common mistakes, working rules and ready recipes for snippets, plugins, TVs, xPDO, pdoTools, Fenom, FormIt, MIGX, miniShop2 and technical SEO.

**English** · [Русский](README.ru.md) · [Українська](README.uk.md)

![Version 1.0](https://img.shields.io/badge/version-1.0-8250df?logo=github&logoColor=white) ![MODX 2.x / 3.x](https://img.shields.io/badge/MODX-2.x%20%7C%203.x-22863a?logo=modx&logoColor=white) [![MIT](https://img.shields.io/badge/license-MIT-0969da)](LICENSE)

## Install in VS Code

Choose one installation method.

### Skills CLI

Open a terminal at the root of your MODX project. Keep only the agents you use. Add `-g` to install for all your projects.

```sh
npx skills@1.13.1 add modx-lab/modx-ai-skill -a codex claude-code github-copilot -y --copy
```

### Manual installation

Download this repository with **Code → Download ZIP** and extract it. Copy `SKILL.md`, `references/`, `agents/` and `LICENSE` directly into one of these folders. Project paths start at the site root. Personal paths start in your home directory.

| Agent | This project | All projects |
|---|---|---|
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/modx/` | `~/.agents/skills/modx/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/modx/` | `~/.claude/skills/modx/` |
| [GitHub Copilot](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `.github/skills/modx/` | `~/.copilot/skills/modx/` |

Local Copilot sessions can reuse a Codex or Claude Code installation. Avoid duplicate copies.

To update, run the same command again or replace the skill files with fresh ones from the repository. To uninstall, remove only the `modx/` folder you created.

## Try it

Start a new chat in your project and check which guide the agent opens.

> Use the modx skill to identify the MODX version from project files. Show your evidence and leave the files unchanged.

> Review this pdoResources call and its Fenom chunk. Why does the news list stay stale after I publish a new article?

## Traps

The skill does not retell the MODX documentation. It holds the mistakes agents usually make, rules that prevent them, and ready solutions.

| Topic | What goes wrong without the skill |
|---|---|
| [Markup](references/frontend/markup.md) | A `<div>` for everything, a row chunk that does not fit its parent |
| [SCSS and screens](references/frontend/styles.md) | BEM classes in a project that does not use them |
| [Classic tags](references/templates/tags.md) | Output that depends on the user gets cached without `!` |
| [Fenom](references/templates/fenom.md) | `{literal}` from Smarty breaks the template |
| [pdoTools](references/templates/pdotools.md) | Default `limit` is 10, TVs are missing without `includeTVs` |
| [Resources, TVs, MIGX](references/content/resources-tv.md) | A filter loses pages whose TV equals its default |
| [Snippets, cache, processors](references/php/snippets.md) | A named `function` is fatal on the second call |
| [xPDO](references/php/xpdo.md) | A condition without the colon, `id>`, matches every row |
| [Plugins and events](references/php/plugins.md) | `return` instead of `output()` does not block a save |
| [Forms and mail](references/forms/formit.md) | Mail goes out from the visitor’s address and fails SPF |
| [miniShop2, MiniShop3](references/shop/minishop.md) | Code is written for free delivery that is already a setting |
| [Search and tags](references/site/search.md) | An empty result list shows all resources |
| [Contexts, URLs, access](references/site/contexts.md) | Access is tested as an administrator, who bypasses it |
| [2.x and 3.x, migration](references/server/versions.md) | Class names are replaced blindly and serialized data breaks |

## Naming

The agent continues the names your project already has. A new site follows one rule: `section_role`. The element name is the file name.

| Element | Pattern | Example |
|---|---|---|
| Template | `{section}_{role}` | `news_item` |
| Chunk: page block | `{section}_{block}` | `home_hero` |
| Chunk: list row | `{section}_row` | `news_row` |
| Chunk: form, letter | `{section}_form`, `{section}_mail` | `contact_form` |
| Snippet | `{subject}_{result}` | `news_related` |
| TV | `{block}_{field}` | `hero_image` |
| Setting | `{project}_{area}_{name}` | `mysite_phone_main` |

Why `hero-image` breaks in Fenom and which names MODX rejects: [all rules](references/frontend/naming.md).

## Ready recipes

| Section | Recipes |
|---|---|
| Templates | [Template tricks](references/templates/template-tricks.md) · [Custom modifiers](references/templates/output-modifiers.md) · [Dates](references/templates/dates.md) |
| TV | [TVs in PHP](references/content/tv-php.md) · [Options and lists](references/content/tv-lists.md) · [Custom TV type](references/content/custom-tv.md) · [MIGXdb](references/content/migxdb.md) |
| SEO | [Duplicates, canonical, hreflang](references/site/canonical-urls.md) · [Redirects and descriptions](references/site/seo.md) |
| Requests | [JSON and dependent selects](references/php/ajax.md) · [REST and external APIs](references/php/api.md) · [Form parts](references/forms/form-parts.md) · [Sessions and CSRF](references/php/sessions.md) · [Uploads and thumbnails](references/php/files.md) · [RSS and protected files](references/site/feeds-downloads.md) |
| Code | [Ready plugins](references/php/plugin-examples.md) · [Search and bulk changes](references/php/dev-tricks.md) · [Find and replace](references/php/find-replace.md) · [Command line](references/php/console.md) · [CSV import and export](references/content/import-export.md) · [Elements in files](references/server/static-elements.md) |
| Manager | [Home widgets](references/manager/dashboard.md) · [Editor access](references/manager/editor-access.md) · [Form Customization](references/manager/form-customization.md) |
| Shop | [miniShop2 orders](references/shop/orders.md) |
| Extras | [Build an extra](references/extras/build-extra.md) · [Manager page](references/extras/manager-page.md) · [Package](references/extras/build-package.md) |
| Server | [nginx and Apache](references/server/web-server.md) · [WebP, cache, bots](references/server/assets.md) · [Backup and moving](references/server/maintenance.md) |

## Checks and limitations

The Skills CLI installation was tested on Windows with version 1.13.1. Chat activation remains unverified for all three agents.

## Author and license

Created by [Yaro](https://github.com/modx-lab). [MIT License](LICENSE). Keep the copyright notice when you share copies or modified versions.

## Sources

- MODX: [docs.modx.com](https://docs.modx.com/3.x/en/), [source code](https://github.com/modxcms/revolution)
- Extras: [docs.modx.pro](https://docs.modx.pro/), [modstore.pro](https://modstore.pro/)
- Community projects: [crecorn](https://github.com/crecorn/MODX-ClaudeSkill-), [maksimkoshman](https://github.com/maksimkoshman/modx-fenom-skills), [BloodyEagle](https://github.com/BloodyEagle/agent-skills), [jdaehne](https://github.com/jdaehne/modx-snippets), [MicrowaveDev](https://github.com/MicrowaveDev/ModX-tehniques), [webinmd](https://github.com/webinmd/modx-tricks), [craftsmancoding](https://github.com/craftsmancoding/modx_utils)

Much of this has been reworked and rests on personal experience: many years of building MODX sites, with real projects, real mistakes and solutions that proved themselves in practice.
