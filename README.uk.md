<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/header-dark.svg">
  <img src="assets/branding/header.svg" width="740" alt="MODX AI Skill for Claude Code, OpenAI Codex or GitHub Copilot">
</picture>

**MODX AI Skill** — відкритий скіл для Claude Code, OpenAI Codex і GitHub Copilot. Він допомагає ШІ-агентам розробляти, налагоджувати й переносити сайти на MODX Revolution 2.x і 3.x. Усередині стислі довідники та приклади коду: сніпети, плагіни, TV, xPDO, pdoTools, Fenom, FormIt, MIGX, miniShop2 і технічне SEO.

[English](README.md) · [Русский](README.ru.md) · **Українська**

![Version 1.0](https://img.shields.io/badge/version-1.0-8250df?logo=github&logoColor=white) ![MODX 2.x / 3.x](https://img.shields.io/badge/MODX-2.x%20%7C%203.x-22863a?logo=modx&logoColor=white) [![MIT](https://img.shields.io/badge/license-MIT-0969da)](LICENSE)

## Встановлення у VS Code

Виберіть один зі способів встановлення.

### Через Skills CLI

Відкрийте папку сайту у VS Code. У вбудованому терміналі виконайте команду.

```sh
npx skills@1.13.1 add modx-lab/modx-ai-skill -a codex claude-code github-copilot -y --copy
```

Після `-a` залиште лише потрібних агентів. Щоб скіл був доступний у всіх проєктах, додайте `-g`.

### Вручну

Завантажте репозиторій кнопкою **Code → Download ZIP** і розпакуйте. Створіть папку для свого агента в корені проєкту або в домашньому каталозі (`~`).

| Агент | Для одного проєкту | Для всіх проєктів |
|---|---|---|
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/modx/` | `~/.agents/skills/modx/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/modx/` | `~/.claude/skills/modx/` |
| [GitHub Copilot](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `.github/skills/modx/` | `~/.copilot/skills/modx/` |

Скопіюйте до неї файли `SKILL.md` і `LICENSE` та папки `references/` і `agents/`. Перевірте шлях до файлу. Наприклад, для Codex у проєкті це `.agents/skills/modx/SKILL.md`. Локальні сеанси Copilot у VS Code також бачать скіли в папках Codex і Claude Code, тож дублювати файли не потрібно.

Щоб оновити скіл, повторіть команду або замініть його файли новими з репозиторію. Щоб видалити скіл, видаліть лише створену для нього папку `modx/`.

## Приклади запитів

Відкрийте новий чат і перевірте, чи агент звертається до відповідного довідника.

> Скористайся скілом modx і визнач версію MODX за файлами проєкту. Покажи, які файли ти перевірив. Нічого не змінюй.

> Після публікації новини список на головній сторінці оновлюється лише після очищення кешу. Перевір виклик pdoResources і чанк на Fenom. Що саме кешується?

> Які виклики API в цьому сніпеті варто перевірити перед переходом із MODX 2 на MODX 3?

## Пастки

Скіл не переказує документацію MODX. У ньому помилки, яких зазвичай припускаються агенти, правила проти них і готові рішення.

| Тема | Що йде не так без скілу |
|---|---|
| [Верстка](references/frontend/markup.md) | `<div>` на все підряд, чанк рядка не підходить батьківському тегу |
| [SCSS та екрани](references/frontend/styles.md) | Класи за БЕМ у проєкті, де їх немає |
| [Класичні теги](references/templates/tags.md) | Виведення, що залежить від користувача, потрапляє в кеш без `!` |
| [Fenom](references/templates/fenom.md) | `{literal}` зі Smarty ламає шаблон |
| [pdoTools](references/templates/pdotools.md) | `limit` за замовчуванням 10, без `includeTVs` немає TV |
| [Ресурси, TV, MIGX](references/content/resources-tv.md) | Фільтр втрачає сторінки, де TV дорівнює значенню за замовчуванням |
| [Сніпети, кеш, процесори](references/php/snippets.md) | Іменована `function` падає під час другого виклику |
| [xPDO](references/php/xpdo.md) | Умова без двокрапки, `id>`, вибирає всі рядки |
| [Плагіни й події](references/php/plugins.md) | `return` замість `output()` не скасовує збереження |
| [Форми й пошта](references/forms/formit.md) | Лист іде з адреси відвідувача й не проходить SPF |
| [miniShop2, MiniShop3](references/shop/minishop.md) | Пишеться код для безкоштовної доставки, хоча є налаштування |
| [Пошук і теги](references/site/search.md) | Порожній результат пошуку показує всі ресурси |
| [Контексти, ЧПУ, доступ](references/site/contexts.md) | Доступ перевіряють під адміністратором, а він обходить заборони |
| [2.x і 3.x, міграція](references/server/versions.md) | Імена класів змінюють наосліп і псують серіалізовані дані |

## Правила імен

Агент продовжує імена, які вже є в проєкті. На новому сайті діє одне правило: `розділ_роль`. Ім’я елемента = ім’я файлу.

| Елемент | Шаблон імені | Приклад |
|---|---|---|
| Шаблон | `{section}_{role}` | `news_item` |
| Чанк: блок сторінки | `{section}_{block}` | `home_hero` |
| Чанк: рядок списку | `{section}_row` | `news_row` |
| Чанк: форма, лист | `{section}_form`, `{section}_mail` | `contact_form` |
| Сніпет | `{subject}_{result}` | `news_related` |
| TV | `{block}_{field}` | `hero_image` |
| Налаштування | `{project}_{area}_{name}` | `mysite_phone_main` |

Чому `hero-image` ламається у Fenom і які імена MODX не прийме: [усі правила](references/frontend/naming.md).

## Готові рецепти

| Розділ | Рецепти |
|---|---|
| Шаблони | [Прийоми для шаблонів](references/templates/template-tricks.md) · [Власні модифікатори](references/templates/output-modifiers.md) · [Дати](references/templates/dates.md) |
| TV | [TV у PHP](references/content/tv-php.md) · [Опції та списки](references/content/tv-lists.md) · [Власний тип TV](references/content/custom-tv.md) · [MIGXdb](references/content/migxdb.md) |
| SEO | [Дублі, canonical, hreflang](references/site/canonical-urls.md) · [Редиректи й описи](references/site/seo.md) |
| Запити | [JSON і залежні списки](references/php/ajax.md) · [REST і зовнішні API](references/php/api.md) · [Деталі форм](references/forms/form-parts.md) · [Сесії та CSRF](references/php/sessions.md) · [Завантаження файлів і мініатюри](references/php/files.md) · [RSS і закриті файли](references/site/feeds-downloads.md) |
| Код | [Готові плагіни](references/php/plugin-examples.md) · [Пошук і масові зміни](references/php/dev-tricks.md) · [Пошук і заміна](references/php/find-replace.md) · [Командний рядок](references/php/console.md) · [Імпорт та експорт CSV](references/content/import-export.md) · [Елементи у файлах](references/server/static-elements.md) |
| Адмінка | [Віджети](references/manager/dashboard.md) · [Доступ редактора](references/manager/editor-access.md) · [Form Customization](references/manager/form-customization.md) |
| Магазин | [Замовлення miniShop2](references/shop/orders.md) |
| Компоненти | [Компонент з нуля](references/extras/build-extra.md) · [Сторінка в адмінці](references/extras/manager-page.md) · [Збірка пакета](references/extras/build-package.md) |
| Сервер | [nginx і Apache](references/server/web-server.md) · [WebP, кеш, боти](references/server/assets.md) · [Бекап і перенесення](references/server/maintenance.md) |

## Перевірка й обмеження

На Windows перевірено копіювання файлів через Skills CLI 1.13.1. Активацію скіла в чатах Codex, Claude Code і GitHub Copilot ще не перевіряли.

У панелі керування MODX перевірте версії встановлених доповнень, їхню активність і прив’язку елементів до файлів. Версію PHP уточніть на сервері, де працює сайт.

## Автор і ліцензія

Автор — [Yaro](https://github.com/modx-lab). Ліцензія [MIT](LICENSE). Якщо поширюєте копію або змінену версію, збережіть зазначення авторства й текст ліцензії.

## Джерела

- MODX: [docs.modx.com](https://docs.modx.com/3.x/en/), [вихідний код](https://github.com/modxcms/revolution)
- Доповнення: [docs.modx.pro](https://docs.modx.pro/), [modstore.pro](https://modstore.pro/)
- Проєкти спільноти: [crecorn](https://github.com/crecorn/MODX-ClaudeSkill-), [maksimkoshman](https://github.com/maksimkoshman/modx-fenom-skills), [BloodyEagle](https://github.com/BloodyEagle/agent-skills), [jdaehne](https://github.com/jdaehne/modx-snippets), [MicrowaveDev](https://github.com/MicrowaveDev/ModX-tehniques), [webinmd](https://github.com/webinmd/modx-tricks), [craftsmancoding](https://github.com/craftsmancoding/modx_utils)

Багато чого тут перероблено й засновано на особистому досвіді: за ним роки розробки на MODX, живі проєкти, власні помилки та рішення, перевірені практикою.
