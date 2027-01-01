# Markup: tags, indents, MODX tags in HTML

SCSS and screen sizes: [styles](styles.md).

**The project comes first.** Read its style notes (`CLAUDE.md`, `AGENTS.md`, `docs/`) and one finished block. Repeat its manner. Change only what you were asked about.

## A tag is chosen by meaning

| Content | Tag |
| --- | --- |
| Page frame | `header`, `nav`, one `main`, `footer` |
| Part of a page with its own heading | `section` |
| Complete on its own: news, product, review | `article` |
| Equal items, menu, cards | `ul` + `li`; steps, breadcrumbs: `ol` |
| Goes to an address / does something here | `a href` / `button type="button"` |
| Name and value pairs | `dl`, `dt`, `dd` |
| Data in rows and columns | `table` with `th`, never for layout |
| Picture with a caption; date; quote; contacts | `figure` + `figcaption`; `time datetime`; `blockquote`; `address` |
| Form field | `label` tied to the input, groups in `fieldset` |
| Only a box for styles | `div`, in a line `span` |

- One `h1`, then `h2`, `h3` without gaps. Choose the level by structure, the size by CSS.
- `strong` and `em` carry meaning. Bold or italics for looks is CSS. No `<br>` for spacing.
- Broken nesting: `div`, `ul` or `h2` inside `p`; `a` or `button` inside `a`; anything except `li` directly in `ul`.
- No extra wrappers: if a `div` has no style and no role, remove it.
- **A row chunk fits its parent**: `ul` calls a chunk that starts with `<li>`, `tbody` one with `<tr>`.
- pdoCrumbs with `<li>` rows needs ``&outputSeparator=`` ``, or an arrow lands between the items.
- A chunk closes every tag it opens. `[[*content]]` stands in a `div`, not in `p`: it has its own paragraphs.

## Indents and lines

- 4 spaces per level in HTML, SCSS, JS and PHP, no tabs. A project with another step keeps it.
- A child is one level deeper, the closing tag or `}` stands under the start of the opening line. MODX tags count as levels too.
- **Snippet call: one or two properties stay on one line. From three, each property takes its own line**, one level deeper, and `]]` stands under `[[`.
- **Never break a property value**: lists and JSON stay on one line, however long. Only HTML inside `:then` or `:notempty` may take lines of its own.
- A tag with its attributes is one line. Short text stays on the line of its tag: `<h2>News</h2>`.
- SCSS: one property per line, a space after `:` and before `{`, an empty line between blocks. A rule with one property may be one line.
- No spaces for aligning columns, no spaces at line ends, no double empty lines.

```html
<section class="news">
    <div class="heading">
        <h2>News</h2>
        <a class="btn-link" href="[[~12]]">All news</a>
    </div>
    <ul>
        [[pdoResources?
            &parents=`12`
            &limit=`3`
            &includeTVs=`image,author`
            &sortby=`{"publishedon":"DESC","id":"DESC"}`
            &tpl=`news_row`
        ]]
    </ul>
</section>
```

Chunk `news_row`:

```html
<li>
    [[+tv.image:notempty=`
        <img src="[[+tv.image]]" width="425" height="425" alt="" loading="lazy">
    `]]
    <h3><a href="[[~[[+id]]]]">[[+pagetitle:htmlent]]</a></h3>
</li>
```

Fenom: the same, `{'pdoResources' | snippet : [`, one `'key' => 'value',` per line, `]}` under `{`.

## From a mockup to MODX

- **Finished HTML keeps its tags, classes and order.** Only put MODX tags in.
- Links go by ID: `[[~12]]`, `[[~12]]#prices`. No leftover `href="#"`.
- `css/a.css` breaks on a nested address without `<base>`: write `/css/a.css`. `url()` counts from the compiled CSS.
- An empty field leaves no `<img src="">` or empty heading: use `:notempty`.
- Interface words in several languages: lexicon, not ``:is=`ru`:then=`` in every line.
- Images have `width`, `height`, `alt` (empty for decoration) and `loading="lazy"` below the first screen. Sizes: [image_thumb](../php/files.md).
