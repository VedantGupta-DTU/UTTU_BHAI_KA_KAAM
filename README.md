# Nyra — start & grow your own business

A modern **white + yellow** e-commerce / B2B landing site. Nyra is a platform where
anyone can become a founder — connect with verified manufacturers and sellers, build a
community, compare and source smart, and launch your own brand.

The UI was redesigned from an earlier monochrome "blueprint" concept into a bright,
catchy, Pallet-Ross-inspired look: a floating rounded white panel, bold rounded
headlines, a fanned deck of product cards with `@founder` chat bubbles, a scattered
community section, full-color imagery, soft shadows, and a light/dark toggle.

## Pages

| File | What it is |
|------|-----------|
| [`index.html`](index.html) | Landing page — hero, opportunities, categories, compare & source, community, manufacturers, hubs map, stories, comparison, CTA |
| [`marketplace.html`](marketplace.html) | Product marketplace — search, filters, and verified product cards |

Both pages are **self-contained** (all CSS/JS inline) and need no build step.

## Run locally

```bash
# from the project folder
python3 -m http.server 8123
# then open http://localhost:8123/
```

Or just open `index.html` directly in a browser.

## Tech

- Plain HTML + CSS + a little vanilla JS — no framework, no build
- Font: [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)
- Theming via CSS custom properties + a `data-theme="dark"` toggle (remembered in `localStorage`)
- Placeholder imagery from Unsplash and pravatar.cc — swap for real product/founder photos

## Notes

The `_ds/`, `classical/`, `modernist/`, `ds-base.js` and `image-slot.js` files are the
earlier "blueprint" design system and are no longer used by the current pages.
