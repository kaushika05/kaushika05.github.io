# Kaushika Wijerathne

A single-page academic site. One file, `site/index.html`, holds all the CSS and
JavaScript. It loads Google Fonts and nothing else. No build step.

GitHub Pages serves `site/` from `main` via `.github/workflows/deploy.yml`.
The custom domain is in `site/CNAME`.

## The constraint: nothing scrolls

The page is exactly one viewport tall, at every size. The section links switch
panels instead of scrolling. Abstracts, findings and BibTeX open in a tabbed
dialog that also fits the window.

Each panel, the rail and the dialog body carry the class `fit`. Their sizes are
in `em`, and `fit()` in the script finds the largest scale (1 down to 0.72) at
which the content shows in full. Below 760px of height the figure is dropped, and below
700px the paper summaries too. Only if 0.72 is still too small does a panel get
`overflow-y: auto`, as a safety valve. Checked on 2026-12-03 at 1440x900,
1280x720, 1024x640, 768x1024, 375x812, 375x667 and 360x640: no panel needed it.

## Editing

- Colours, fonts and spacing are CSS variables at the top of the `<style>` block.
- Every placeholder carries an `<!-- UPDATE LINK: ... -->` or `<!-- UPDATE: ... -->`
  comment. Search for `UPDATE` to find them all: Google Scholar, the two paper
  PDFs, the co-author list for the spatial-audio paper, and the two abstracts.
- A link with `href="#"` does nothing when clicked, so placeholders are safe to ship.
- The portrait is `site/assets/headshot.webp`. If it is missing, a `KW` monogram shows.

## Copy rules

Visible prose uses no em dashes and no semicolons, and avoids stock phrases
("passionate about", "delve into", "at the intersection of" and similar).
Keep sentences short, active and concrete.

The previous one-screen version is in `archive/2026-12-03/`.
