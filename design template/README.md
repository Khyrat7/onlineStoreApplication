# Yassine Store

A small, premium e-commerce front-end. Four self-contained HTML pages — no build step, no JS framework.

## Pages

| File              | Purpose                                                 |
|-------------------|---------------------------------------------------------|
| `index.html`      | Home — editorial hero, categories, featured, story      |
| `login.html`      | Sign in — split-screen, floating labels, social logins  |
| `products.html`   | Category listing with filters, grid, pagination         |
| `cart.html`       | Bag + sticky order summary                              |
| `DESIGN_NOTES.md` | Rationale, tokens, interaction patterns, trade-offs     |

## Running locally

Everything is self-contained. Open any file directly in a browser, or serve the folder:

```bash
# Python 3
python3 -m http.server 8000

# Node
npx serve .
```

Then visit `http://localhost:8000/index.html`.

## Stack

- HTML5 + semantic landmarks
- Tailwind CSS via CDN (config inlined per page)
- Inter + Fraunces via Google Fonts
- Tiny vanilla JS for password show/hide, mobile menu, filter drawer, qty steppers, and scroll-aware nav
- Heroicons-style SVGs inlined

## Design system

See [`DESIGN_NOTES.md`](./DESIGN_NOTES.md) for the full breakdown — color tokens, type scale, spacing, component primitives, accessibility, responsive behavior, and UX trade-offs.

## License

MIT
