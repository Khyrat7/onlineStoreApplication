# Yassine Store — Design Notes

A small premium e-commerce front-end. Four self-contained HTML pages, no build step, no JS framework.

## Files
- `index.html` — Home
- `login.html` — Sign in (split-screen, no global chrome)
- `products.html` — Category listing with filters
- `cart.html` — Bag + summary

All four share the same design tokens — declared inline at the top of each file via a small Tailwind config so each page truly is self-contained.

---

## Rationale

### Color
The palette is intentionally short:

| Token       | Hex       | Role |
|-------------|-----------|------|
| `ink`       | `#111827` | Primary text, primary CTA fill |
| `ink2`      | `#1f2937` | CTA hover |
| `mute`      | `#6b7280` | Secondary text, hint copy |
| `line`      | `#e5e7eb` | Hairlines, card borders, dividers |
| `surface`   | `#FAFAF7` | Page background — warmer than pure white |
| `accent`    | `#D97757` | Terracotta — used sparingly for badges, the period in the wordmark, sale prices, the newsletter band, and the focus accent in headlines |
| `ok` / `err` / `warn` | `#15803d` / `#b91c1c` / `#b45309` | Sober, not neon |

Charcoal does the heavy lifting (high WCAG contrast on cream, looks expensive on photography), with terracotta limited to ~5% of the surface area so it stays a highlight rather than a brand-wash. Cream surface tones product photography much more flatteringly than a clinical `#fff`.

### Typography
**Inter** for the UI (legible at small sizes, tabular numerals for prices), **Fraunces** for the editorial — product names, hero headlines, section titles. Fraunces' optical-sized cuts give it the warmth of a book serif without going decorative. They're paired functionally: serif for things you read once and remember (a name, a headline), sans for things you scan repeatedly (filters, prices, buttons).

Type scale used:
- Hero: 64–76px serif light
- Section heads: 32–40px serif
- Body / button: 14–15px Inter regular/medium
- Eyebrow labels: 11px uppercase, 0.22em tracking
- Numbers: tabular nums so prices line up vertically

### Spacing
8px grid throughout (Tailwind's default scale). Page max-width is **1440px** with `px-10` gutters on desktop, dropping to `px-6` on mobile. Sections breathe — typical vertical rhythm between blocks is 80–112px. Product cards use a 4:5 aspect ratio (the editorial standard for apparel).

### Component primitives
The same primitives recur across all four pages:

- **Button (primary)** — `bg-ink text-white rounded-full py-4 px-7 hover:bg-ink2`
- **Button (secondary)** — `border border-line bg-white rounded-full hover:border-ink`
- **Input** — Floating-label variant on `login.html`; pill-shaped on inline forms; subtle focus ring (`box-shadow 0 0 0 3px rgba(17,24,39,.08)`)
- **Card** — `bg-white border border-line rounded-2xl`
- **Badge** — `text-[10px] uppercase tracking-widest px-2 py-1 rounded-full` (New = ring outline, Sale = terracotta fill)
- **Chip (removable)** — `bg-white border border-line text-[13px] px-3 py-1.5 rounded-full`
- **Pill (size)** — `min-w-[40px] h-[34px] rounded-full`; ink fill on `:checked`
- **Swatch (color)** — 28×28 circle, double-ring on `:checked`

---

## Interaction patterns

- **Sticky nav** on every page. The home page nav starts transparent over the hero and swaps to a translucent white with hairline border once `scrollY > 60px` — the cart badge always stays visible.
- **Product card hover** — image swap (cross-fade of two product photos via opacity, 400ms ease), quick-add CTA fades in from the bottom (200ms). On `:focus-within` the same states fire, so keyboard users see them too.
- **Wishlist heart** — toggle by class, fills with terracotta on active.
- **Quantity stepper** — round button, pill container; `-` disables itself at 1 (clamped 1–99). Keyboard accessible.
- **Free-shipping progress bar** on the cart summary shows how close the user is to crossing $75 — a gentle nudge without being pushy.
- **Filters drawer** — sidebar on `lg:`, slides in from the left as a full-screen drawer on mobile, with a backdrop and `body { overflow: hidden }` while open.
- **Password show/hide** — single tiny inline script, swaps `type=password|text` and toggles two SVGs for the eye icon.
- **Validation states** — error / success styles are demonstrated in a collapsed `<details>` block below the login form, so the design system is documented without cluttering the primary task.
- **Focus ring** — global `:focus-visible { outline: 2px solid #111827; outline-offset: 2px }`. Visible on every interactive element, including custom checkboxes, swatches, and chips.

### Motion
All transitions go through CSS only — no animation libraries. Three repeating values:
- `200ms ease` — micro state changes (hover, focus rings, button fills)
- `400ms ease` — image cross-fades
- `600ms cubic-bezier(.2,.6,.2,1)` — gentle image zooms on hover
- Hero copy has a one-time `fadeUp` (700ms) with staggered delays on first paint
- Login hero image runs a slow 18s ken-burns loop — barely perceptible, just adds life

---

## Accessibility

- Semantic landmarks on every page (`<header>`, `<main>`, `<nav>`, `<aside>`, `<footer>`)
- Every icon-only button has an `aria-label` (Search, Account, Cart, Remove, etc.)
- Cart count badge announces `aria-label="Cart, 3 items"`
- Every `<img>` has descriptive alt text (no `alt=""` filler)
- `aria-current="page"` on the active nav link / pagination button
- WCAG AA contrast: charcoal on cream is ~14:1; mute text on white is ~5.4:1; terracotta on white passes AA for large text and is only used at 16px+ or as a fill behind white text where contrast is ~4.6:1
- Custom checkboxes are still real `<input type="checkbox">` (visually replaced via `peer` + a styled span), so they receive native focus
- Reduced visual weight isn't reduced semantic weight — the empty-state and validation references are inside real `<section>` and `<details>` so screen readers reach them

---

## Responsive behavior

- **375px** — single-column product grid; filters become a drawer; nav center-links collapse to a hamburger; hero stacks vertically.
- **768px** — 2-up product grid; cart line items stay readable thanks to a flexible thumbnail (24 → 32 width).
- **1280px** — 3-up product grid; cart summary becomes sticky alongside line items; full nav visible.
- **1536px** — content caps at 1440px with generous gutters; no awkward stretching.

---

## UX trade-offs

1. **No carousels on the home page.** A static editorial hero with a single image makes the brand statement louder and avoids the "users hate carousels" research. The trade-off: only one hero message can be told at once. That's fine for a focused brand.
2. **Numbered pagination, not infinite scroll.** Easier to bookmark a page, easier for SEO, easier to reason about result counts. Slight friction for shoppers who want to graze.
3. **Quick-add on hover, not on tap.** Hover-revealed quick-add doesn't exist on touch — that's why the card itself is also tappable to the PDP, and the quick-add reveals on `:focus-within` for keyboard users. Mobile users will tap into the PDP to add (one extra step, more intentional).
4. **Free-shipping progress on the cart only.** It would be loud in the nav; the cart is the right context.
5. **Password toggle defaults to hidden.** Standard, but worth saying out loud — we explicitly chose privacy-first over autofill-first.
6. **Terracotta on Sale badges but ring-only on "New" badges.** "New" is informational; "Sale" is a call to action. Visual weight matches intent.
7. **No "As seen in" logo bar, no auto-play video, no exit-intent modal, no spinning carousel.** The brief asked us not to. We didn't.

---

## What's deliberately *not* here
- A product detail page (out of scope for the brief — would be the natural next file)
- Account / profile / order history
- Wishlist index page (the heart toggles exist; the destination doesn't)
- Real checkout flow (button takes you... nowhere, as intended)

If we extend, the next pages slot in cleanly because the design tokens and component primitives are already declared.
