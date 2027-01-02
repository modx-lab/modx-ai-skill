<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/branding/header-dark.svg">
  <img src="assets/branding/header.svg" width="740" alt="MODX AI Skill for Claude Code, OpenAI Codex or GitHub Copilot">
</picture>

**MODX AI Skill** — открытый скилл для Claude Code, OpenAI Codex и GitHub Copilot. Он помогает ИИ-агентам разрабатывать, отлаживать и переносить сайты на MODX Revolution 2.x и 3.x. Внутри типичные ошибки, рабочие правила и готовые рецепты: сниппеты, плагины, TV, xPDO, pdoTools, Fenom, FormIt, MIGX, miniShop2 и технический SEO.

[English](README.md) · **Русский** · [Українська](README.uk.md)

![Version 1.0](https://img.shields.io/badge/version-1.0-8250df?logo=github&logoColor=white) ![MODX 2.x / 3.x](https://img.shields.io/badge/MODX-2.x%20%7C%203.x-22863a?logo=modx&logoColor=white) [![MIT](https://img.shields.io/badge/license-MIT-0969da)](LICENSE)

## Установка в VS Code

### Через Skills CLI

В терминале VS Code откройте корень сайта и выполните команду. Оставьте после `-a` только нужных агентов.

```sh
npx skills@1.13.1 add modx-lab/modx-ai-skill -a codex claude-code github-copilot -y --copy
```

Для установки во все проекты добавьте `-g`.

### Вручную

Скачайте репозиторий кнопкой **Code → Download ZIP** и распакуйте. Скопируйте `SKILL.md`, `references/`, `agents/` и `LICENSE` прямо в папку `modx/` из таблицы.

| Агент | В корне проекта | Для всех проектов |
|---|---|---|
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `.agents/skills/modx/` | `~/.agents/skills/modx/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/modx/` | `~/.claude/skills/modx/` |
| [GitHub Copilot](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) | `.github/skills/modx/` | `~/.copilot/skills/modx/` |

Локальные сеансы Copilot также видят скиллы Codex и Claude Code. Если скилл уже доступен, вторую копию создавать не нужно.

Для обновления повторите команду или замените файлы скилла свежими из репозитория. Для удаления уберите только созданную папку `modx/`.

## Примеры запросов

> Используй скилл modx. Определи версию MODX по файлам проекта и покажи, как ты её определил. Ничего не меняй.

> Новости обновляются только после очистки кеша. Проверь вызов pdoResources и чанк на Fenom.

> Переносим магазин с MODX 2.8 на 3.x. Ядро вынесено за пределы сайта, в каталоге используется msProducts. Что проверить до переноса?

## Ловушки

Скилл не пересказывает документацию MODX. В нём ошибки, которые обычно делают агенты, правила против них и готовые решения.

| Тема | Что идёт не так без скилла |
|---|---|
| [Вёрстка](references/frontend/markup.md) | `<div>` на всё подряд, чанк строки не подходит родителю |
| [SCSS и экраны](references/frontend/styles.md) | Классы по БЭМ в проекте, где их нет |
| [Классические теги](references/templates/tags.md) | Вывод, зависящий от пользователя, попадает в кеш без `!` |
| [Fenom](references/templates/fenom.md) | `{literal}` из Smarty ломает шаблон |
| [pdoTools](references/templates/pdotools.md) | `limit` по умолчанию 10, без `includeTVs` нет TV |
| [Ресурсы, TV, MIGX](references/content/resources-tv.md) | Фильтр теряет страницы, где TV равен значению по умолчанию |
| [Сниппеты, кеш, процессоры](references/php/snippets.md) | Именованная `function` падает при втором вызове |
| [xPDO](references/php/xpdo.md) | Условие без двоеточия, `id>`, выбирает все строки |
| [Плагины и события](references/php/plugins.md) | `return` вместо `output()` не отменяет сохранение |
| [Формы и почта](references/forms/formit.md) | Письмо уходит с адреса посетителя и не проходит SPF |
| [miniShop2, MiniShop3](references/shop/minishop.md) | Пишется код для бесплатной доставки, хотя есть настройка |
| [Поиск и теги](references/site/search.md) | Пустой результат поиска показывает все ресурсы |
| [Контексты, ЧПУ, доступ](references/site/contexts.md) | Доступ проверяют под администратором, а он обходит запреты |
| [2.x и 3.x, миграция](references/server/versions.md) | Имена классов меняют вслепую и портят сериализованные данные |

## Правила имён

Агент продолжает имена, которые уже есть в проекте. На новом сайте действует одно правило: `раздел_роль`. Имя элемента = имя файла.

| Элемент | Шаблон имени | Пример |
|---|---|---|
| Шаблон | `{section}_{role}` | `news_item` |
| Чанк: блок страницы | `{section}_{block}` | `home_hero` |
| Чанк: строка списка | `{section}_row` | `news_row` |
| Чанк: форма, письмо | `{section}_form`, `{section}_mail` | `contact_form` |
| Сниппет | `{subject}_{result}` | `news_related` |
| TV | `{block}_{field}` | `hero_image` |
| Настройка | `{project}_{area}_{name}` | `mysite_phone_main` |

Почему `hero-image` ломается в Fenom и какие имена MODX не примет: [все правила](references/frontend/naming.md).

## Готовые рецепты

| Раздел | Рецепты |
|---|---|
| Шаблоны | [Приёмы для шаблонов](references/templates/template-tricks.md) · [Свои модификаторы](references/templates/output-modifiers.md) · [Даты](references/templates/dates.md) |
| TV | [TV в PHP](references/content/tv-php.md) · [Опции и списки](references/content/tv-lists.md) · [Свой тип TV](references/content/custom-tv.md) · [MIGXdb](references/content/migxdb.md) |
| SEO | [Дубли, canonical, hreflang](references/site/canonical-urls.md) · [Редиректы и описания](references/site/seo.md) |
| Запросы | [JSON и зависимые списки](references/php/ajax.md) · [REST и внешние API](references/php/api.md) · [Детали форм](references/forms/form-parts.md) · [Сессии и CSRF](references/php/sessions.md) · [Загрузка файлов и миниатюры](references/php/files.md) · [RSS и закрытые файлы](references/site/feeds-downloads.md) |
| Код | [Готовые плагины](references/php/plugin-examples.md) · [Поиск и массовые правки](references/php/dev-tricks.md) · [Поиск и замена](references/php/find-replace.md) · [Командная строка](references/php/console.md) · [Импорт и экспорт CSV](references/content/import-export.md) · [Элементы в файлах](references/server/static-elements.md) |
| Админка | [Виджеты](references/manager/dashboard.md) · [Доступ редактора](references/manager/editor-access.md) · [Form Customization](references/manager/form-customization.md) |
| Магазин | [Заказы miniShop2](references/shop/orders.md) |
| Компоненты | [Компонент с нуля](references/extras/build-extra.md) · [Страница в админке](references/extras/manager-page.md) · [Сборка пакета](references/extras/build-package.md) |
| Сервер | [nginx и Apache](references/server/web-server.md) · [WebP, кеш, боты](references/server/assets.md) · [Бэкап и перенос](references/server/maintenance.md) |

## Проверка и ограничения

Копирование через Skills CLI 1.13.1 проверено на Windows. Активация в чатах пока не проверена. Откройте новый чат, отправьте один из запросов выше и проверьте, прочитал ли агент нужный справочник.

## Автор и лицензия

Автор — [Yaro](https://github.com/modx-lab). Лицензия [MIT](LICENSE). Если распространяете копию или переделанную версию, сохраните указание авторства и текст лицензии.

## Источники

- MODX: [docs.modx.com](https://docs.modx.com/3.x/en/), [исходный код](https://github.com/modxcms/revolution)
- Дополнения: [docs.modx.pro](https://docs.modx.pro/), [modstore.pro](https://modstore.pro/)
- Проекты сообщества: [crecorn](https://github.com/crecorn/MODX-ClaudeSkill-), [maksimkoshman](https://github.com/maksimkoshman/modx-fenom-skills), [BloodyEagle](https://github.com/BloodyEagle/agent-skills), [jdaehne](https://github.com/jdaehne/modx-snippets), [MicrowaveDev](https://github.com/MicrowaveDev/ModX-tehniques), [webinmd](https://github.com/webinmd/modx-tricks), [craftsmancoding](https://github.com/craftsmancoding/modx_utils)

Многое здесь переделано и основано на личном опыте: за ним годы разработки на MODX, живые проекты, свои ошибки и решения, проверенные практикой.
