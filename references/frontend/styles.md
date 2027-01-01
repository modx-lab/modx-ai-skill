# Styles: classes, nesting, flex, screens

HTML and indents: [markup](markup.md). **The project comes first**: its units, breakpoints, variables and file layout win over this page.

## Files

One file for the site, one per page or one per block: follow the project. Each block has one root class. Chunk, class and own file share the word: `home_news`, `.news`, `_news.scss`. Look for a ready button or form first.

## Class names: no BEM

- A plain word: `.news`, `.heading`, `.photo`. Two words take a hyphen: `.news-card`.
- Never `block__element` or `block--modifier`, also not through `&__title`. State is a second class: `.btn.active`.
- A tag that is clear inside its parent needs no class: `h2`, `ul li a`. Give a class to a `div` or `span` and to equal tags with different roles.
- Name by meaning, not by look: `.price`, `.note`, not `.red`, `.left`, `.text2`.

## Nesting repeats the markup

```scss
.news {
    padding: 80px 0;

    .heading {
        display: flex;

        h2 { margin: 0; }
    }

    ul {
        li {
            min-width: 0;

            &:first-child { order: 1; }

            a {
                color: inherit;

                &:hover { text-decoration: underline; }
            }
        }
    }
}

@media (max-width: 709px) {
    .news {
        .heading { flex-direction: column; }
    }
}
```

1. Everything of a block is inside its root, so a short `.heading` does not touch other blocks.
2. Children follow the order of the markup. Own properties, then states, then children.
3. `&:hover`, `&::before`, `&.active` stand inside their element.
4. A media query repeats the path from the root: a shorter path is weaker and does not override.

`config.rb` means Compass with Ruby Sass: `@import`, not `@use`. Never edit the compiled CSS. No `style=""` or `<style>` in a chunk.

## Flex first

Rows, columns and card lists are `display: flex` with `flex-wrap: wrap` and `gap`. **Grid only where flex cannot do it**: blocks that overlap, a block across several rows, rows and columns aligned together.

- Width of a card: (100% - all gaps in the row) / columns. Three cards with `gap: 24px`: `flex: 0 0 calc((100% - 48px) / 3)`. `flex-grow: 0` keeps the last short row from stretching.
- Write `flex: 1 1 0%` with the unit, and `min-width: 0`, `box-sizing: border-box` on the children.

## Values

- Colors, font, text sizes and container width are variables in one place.
- One variable for the side fields, changed in `:root` by the queries. A background reaches the edges, the content stays aligned in every block:

```scss
:root { --side: calc(max(20px, (100% - 1728px) / 2)); }

.news { padding: 80px var(--side); }
```

- Sizes are fixed and change in the queries. **`clamp()` only where the queries cannot do it.**
- Photos: `width: 100%`, `aspect-ratio`, `object-fit: cover`.
- `transition` lists its properties, not `all`.
- `z-index` is 1-3 inside a block with `isolation: isolate`. Header, overlay and popup share one short scale.
- `!important` only against inline styles of an extra.

## What breaks quietly

- `outline: none` without `:focus-visible` hides the keyboard focus.
- `display: flex` shows an element with `hidden`: write `.cards:not([hidden])`.
- Rich text has no classes: style tags inside `.content`, with `img { max-width: 100%; height: auto; }`. `span { display: block; }` there tears sentences apart.
- Current item: style `[aria-current]`.

## Screens: from phones to 4K

Widths are CSS pixels: a phone is 320-430, a 4K monitor at 150-200% scale is 1920-2560, at 100% 3840. Base styles are for 1641-1920. For a new site:

| Query | Screens | What changes |
| --- | --- | --- |
| `min-width: 2561px` | 4K at 100% | container 2200px, text, gaps larger |
| `min-width: 1921px` | 2K | container 1840px |
| base | 1641-1920 | container 1728px |
| `max-width: 1640px` | large laptop | container 1400px |
| `max-width: 1439px` | laptop | 1200px |
| `max-width: 1240px` | small laptop | 960px, smaller headings |
| `max-width: 999px` | tablet | side fields 4%, 2-3 columns, mobile menu |
| `max-width: 709px` | phone | 1-2 columns, blocks in a column |

- Order: base, `max-width` from large to small, `min-width` from small to large. Write only what changes.
- No own thresholds for one block. No `min-width: 710px` paired with `max-width: 709px`: 709.5 falls between.
- Wide screens: the background goes to the edges, the content stays in the container, a line of text is at most 70-80 characters.
- Phones: buttons at least 44px high, input text at least 16px or iOS zooms in, no scroll to the side. A wide table scrolls in its own wrapper.
- Hover effects go into `@media (hover: hover) and (pointer: fine)`, motion is off in `@media (prefers-reduced-motion: reduce)`.
- `100vh` jumps under the phone address bar: add `min-height: 100svh` after it.
- `overflow-wrap: anywhere` on text.

Check 320, 390, 709/710, 999/1000, 1240/1241, 1439/1440, 1640/1641, 1920, 2560, 3840, with a long title and an empty field.
