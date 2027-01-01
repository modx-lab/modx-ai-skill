# Classic tags: syntax and traps

For `{...}` see [Fenom](fenom.md). Dates: [recipe](dates.md).

```html
[[!Name:modifier=`value`@PropertySet? &first=`one` &second=`two`]]
[[*field]] [[*tv]] [[+placeholder]] [[++setting]] [[$Chunk]] [[Snippet]] [[~15]]
[[%catalog.empty? &namespace=`shop`]] [[- comment, inner tags do not run]]
```

## Syntax that fails silently

- No `?` before properties: they become part of the name and nothing is found.
- A value without backticks is cut at `&` or `?`. A missing backtick swallows the next properties.
- `[[product_card]]` without `$` calls a snippet. A missing chunk prints nothing and logs nothing.
- `Name@Set:modifier`, as the docs show, loses both. Write `Name:modifier@Set`.
- `[[1,2]]` inside a value is a tag. Write `[ [1,2] ]` and keep spaces around a nested tag: ``&where=`{"id:IN":[ [[+ids]] ]}` ``.
- An HTML comment does not stop a tag. Use `[[- ... ]]` with no space after `[[`.
- A resource field wins over a TV with the same name.
- In a list row `[[*pagetitle]]` is the page, `[[+pagetitle]]` is the row.
- `[[#15.pagetitle]]` works only with the pdoTools parser. The year and other dates of today need a snippet: [current_year](template-tricks.md).

## When to use `!`

The cached pass runs first. Tags with `!` stay unrun in the page cache and run on every request. The cache key is context + resource ID: query string and user are not in it.

- `!` is for output that depends on user, session, GET, POST, time or random. Lists and menus stay cached: saving in the Manager clears them.
- An uncached snippet needs uncached placeholders below it: `[[!viewer_data]] [[!+viewer.id]]`.
- `[[user_box? &user=`[[!+modx.user.id]]`]]` is wrong. Put `!` on the outer tag.
- `[[!+title]]` inside a cached chunk no longer sees the chunk property.

## Conditions

Both branches run before the condition is applied. To run one, return the tag name and add the outer brackets. `-` prints nothing:

```html
[[[[*template:is=`7`:then=`$event_facts`:else=`-`]]]]
[[[[!+modx.user.id:gt=`0`:then=`!account_menu`:else=`$login_link`]]]]
```

- One tag holds one condition. There is no else-if: use ``:select=`0=No&1=Yes` `` or nesting.
- `:default` also replaces `0`. `:notempty` leaves `0` as it is, so `0` prints.
- `isloggedin` returns `1` or empty. Add ``:is=`1` `` before `:then`.
- An unknown modifier runs a snippet of that name. If it is missing or returns an empty string, **the value passes unchanged**: a typo goes unnoticed and a custom modifier cannot blank a value.
- In 2.x a line break right after `=` loses the option.

## Escaping

- `htmlent` escapes HTML but leaves `[[ ]]` alive. For visitor text use `esc`.
- `limit` and `ellipsis` decode entities, so escape after them: ``:limit=`100`:esc``.
- Snippet output is parsed again, so stored `[[...]]` in it runs.

## Title with a fallback

```html
<title>[[*longtitle:default=`[[*pagetitle]]`:htmlent]]</title>
```

## Dates

- `:date` takes `%d.%m.%Y`. `d.m.Y` prints as letters.
- `[[*publishedon]]` is already text. `0` gives 1970: guard it with `:strtotime:notempty`.

## Links

- `[[~5]]` is relative and needs `<base href="[[++site_url]]">`. With `<base>`, write anchors as `[[~[[*id]]]]#top`.
- Absolute: ``[[~5? &scheme=`full`]]``. Avoid `scheme` `0` and `1`.
- Home page: `[[++site_url]]`. Extra properties become the query string.
- An empty ID logs `Bad link tag`, even in a losing branch.
