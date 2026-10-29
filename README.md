# Kaushika Wijerathne

One page, one screen. No build step, no framework, no JavaScript.

The deployable artifact is `site/`: `index.html`, `styles.css`, and the static
assets beside them. GitHub Pages serves it from `main` via
`.github/workflows/deploy.yml`.

## The constraint

The page is exactly one viewport tall and **never scrolls**. Five research
projects are a radio-driven accordion — one card open at a time, the open card
taking whatever height the collapsed rows leave behind.

Three details make that hold, and all three are easy to get wrong:

- **Radio inputs, not `<details>`.** `<details>` wraps its content in an
  anonymous slot that cannot be made a flex child, so an open card's body could
  not be clamped to the space available and painted over the cards below it.
  A hidden `:checked` radio plus a sibling `.card` puts the box tree under our
  control. Arrow keys move between cards for free.
- **`flex: 1 1 0` on the open card**, not `flex: 1 1 auto`. With an `auto`
  basis the open card's hypothetical size is its full text height, and a column
  flex container overflows rather than shrinking it back down.
- **A grid, not CSS multicol, for the two-column body.** In a fixed-height box
  `column-fill` lays the overflow columns *outside* the container. A grid with
  `grid-auto-flow: column` and a fixed row count cannot: paragraphs fill the
  first column top to bottom, then the second.

`overflow: auto` on the card body is a safety valve, not the reading mode. It
only engages on phones and on unusually short windows, where this much text
cannot fit a fixed viewport; the page itself still does not scroll.

## Content

Every card is written in [ASD-STE100 Simplified Technical
English](https://www.asd-ste100.org/) — the controlled language used for
aircraft maintenance manuals. Short active sentences, one idea each, and the
same word for the same thing every time. Keep it that way when editing.

## Design

| Role | Light | Dark |
| --- | --- | --- |
| Ground | `#edf0e9` | `#151a16` |
| Card | `#e3e7dc` | `#1d241e` |
| Ink | `#171d18` | `#e7ece4` |
| Viridian (interaction) | `#1f6b5c` | `#6cbfa6` |
| Brass (numerals, metadata) | `#9a7429` | `#d2a95f` |

Lichen on wet stone: a cool sage ground rather than a warm ivory, inks with a
green cast rather than neutral grey, and two accents doing separate jobs. Both
schemes are driven entirely by `prefers-color-scheme`; there is no toggle.

Type is **Fraunces** for display (its optical-size, `SOFT` and `WONK` axes are
set per use), **Atkinson Hyperlegible** for body text, and **DM Mono** for
numerals and metadata.

## Editing

Open `site/index.html` directly, or serve the folder:

```bash
python -m http.server 4173 --directory site
```

After any content change, confirm the constraint still holds. At 1440×900 and
1366×768, open each card and check in the console that the body is not
scrolling and the page is not either:

```js
[...document.querySelectorAll('.toggle')].map(t => { t.checked = true; const b = t.nextElementSibling.querySelector('.body'); return b.scrollHeight - b.clientHeight })
```

Every entry must be `0`. If one is not, the text is too long for the card —
shorten it rather than letting it scroll.

Earlier versions of this site (a longer scrolling page, and the generated
botanical line ornaments that went with it) are in the git history.
