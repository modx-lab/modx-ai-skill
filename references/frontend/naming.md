# Names of elements

**The project comes first.** Look at 5-10 existing names and continue them, even if they are `tplNewsCard` or `heroImage`. Use this system for a new site or when there is no visible order. Never rename an existing element on your own: templates, chunks, TVs, settings and PHP refer to it by name.

## One rule

**`section_role`: lowercase Latin letters, digits and `_`. The section is first, the role is last. The element name is the file name.**

MODX builds automatic static paths from names: it lowercases them and removes dots. `row.News` becomes `rownews`, while `news_row` in category `news` becomes `chunks/news/news_row.chunk.tpl`. Such a name also works in classic tags, in Fenom, as a modifier and as a TV.

| Element | Pattern | Examples |
| --- | --- | --- |
| Template | `{section}_{role}` | `home`, `news_list`, `news_item`, `error_404` |
| Chunk: common part | `site_{part}` | `site_head`, `site_header`, `site_footer` |
| Chunk: block | `{section}_{block}` | `home_hero`, `contact_map` |
| Chunk: row of a list | `{section}_row` | `news_row`, `product_row` |
| Chunk: menu | `menu_{place}_{part}` | `menu_main_outer`, `menu_main_row` |
| Chunk: MIGX row | `{section}_migx` | `gallery_migx`, `faq_migx` |
| Chunk: form, letter | `{section}_form`, `{section}_mail` | `contact_form`, `contact_mail` |
| Snippet, hook, modifier | `{subject}_{result}` | `news_related`, `topic_check`, `price_format` |
| Plugin | `{subject}_{action}` | `url_redirect` |
| TV | `{block}_{field}` | `hero_image`, `seo_title`, `gallery` |
| Setting | `{project}_{area}_{name}` | `mysite_phone_main` |
| Category | `{section}` | `news`, `site` |

Two variants of one thing: add a word before the role, `news_short_row`. Three words are enough. English, no abbreviations except common ones.

## The role tells which tags work inside

| Chunk | Use |
| --- | --- |
| `_row` | `[[+pagetitle]]`, `[[+tv.hero_image]]`. `[[*id]]` is the open page, not the row |
| `menu_..._row` | `[[+link]]`, `[[+menutitle]]`, `[[+wrapper]]` |
| `_migx` | `[[+image]]`: names from the MIGX form |
| `_form` | `[[!+fi.email]]`, `[[*id]]` in `action` |
| `_mail` | `[[+email]]`: posted fields |
| all others | `[[*pagetitle]]`, `[[*hero_image]]` |

## Wrong and right

| Wrong | Right | Why |
| --- | --- | --- |
| TV `hero-image` | `hero_image` | Fenom reads `resource.hero-image` as subtraction |
| TV `seo.title` | `seo_title` | Fenom reads the dot as a nested array |
| TV `introtext`, `uri`, `properties` | `news_intro` | resource fields are reserved, the TV is not saved |
| snippet `text.plural` | `text_plural` | a Fenom modifier cannot contain a dot |
| snippet `limit`, `date_format` | `date_local` | as a modifier the built-in one wins (`date_format` in Fenom) |
| chunk `News`, file `news.tpl` | `news_row` for both | Linux sees `News.tpl` as another file |
| chunk `hero!`, `news (new)` | `home_hero` | allowed: letters, digits, space, `_ - . /` |
| chunk `шапка` | `site_header` | automatic paths drop such letters |
| setting `limit`, `tpl` | `mysite_news_limit` | `getOption()` takes it instead of a snippet default |
| context `shop_en` | `shop-en` | the exception: `_` is rejected in a context key |

Other exceptions: page aliases use hyphens, `red-chair`. Snippet properties stay as in MODX, `&sortBy`. Placeholders get a prefix with a dot, `cart.total`. PHP classes are PascalCase.

## TV names

- The block goes first, so the list reads in order: `hero_title`, `hero_text`, `hero_image`.
- List or MIGX: plural, `faqs`, `team_members`. Yes or no: `is_hit`, `show_form`. Number with a unit: `weight_kg`.
- One meaning, one name: not `img`, `photo` and `picture` on three templates.

## Limits

Up to 50 characters for templates, chunks, snippets, plugins and TVs, 45 for a category.

Before creating, search for the name among elements and files. After a requested rename search templates, chunks, content, TVs, PHP and settings for the old one: [search script](../php/dev-tricks.md).
