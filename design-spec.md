# Demo Restaurante — Internal Design Spec

*Notes for whoever maintains or adapts this template.*

## Aesthetic direction

**Modern Bogotá street food.** Late-night food cart energy meets design hotel. Visually loud, typographically confident, motion-rich. Anti-pattern: the rustic-abuela / weathered-wood / hand-drawn-pollo template every Latin restaurant defaults to.

The page is dark-dominant with one electric accent (yellow) doing the heavy lifting. Red is a secondary that punches in at moments of edge (CTAs, hot tags, the gradient bar between Pedir and Visita). Blue is sparing — only in the gradient bar and one sticker.

This version merges the local Claude Code build with design wins from the cloud Claude Design tool (see `chat history` in the bundle).

## Tokens

```css
--bg:        #0B0B10     /* near-black charcoal background */
--surface:   #14141C     /* elevated surface */
--surface-2: #1B1B26     /* hover state */
--line:        rgba(245,242,234,0.08)
--line-strong: rgba(245,242,234,0.18)
--text:        #F5F2EA   /* warm off-white, NOT pure white */
--text-dim:    rgba(245,242,234,0.62)
--text-mute:   rgba(245,242,234,0.38)
--yellow:      #FFD24A
--yellow-deep: #E8B92E
--red:         #E63946
--blue:        #1D3FB8
```

**Why warm off-white instead of pure white:** gives the page a print/film quality. Pure white on dark feels CRT-screen; #F5F2EA feels paper.

## Type stack

- **Anton** — display, all caps, condensed. Used for hero, section titles, prices, brand wordmark, dish names. Set HUGE (up to `clamp(58px, 10.5vw, 184px)` in hero).
- **Bricolage Grotesque** — body copy, button labels, paragraph text. Has slightly variable weight that gives it character without being decorative.
- **Caveat** — handwritten accent. Available, currently unused — pull in for pull-quotes if a "La Historia" section comes back.
- **JetBrains Mono** — technical labels (eyebrows, prices in receipt, info-block labels, footer copyright, stickers, mono captions). Communicates precision.

**Rejected fonts:** Inter, Roboto, Arial, system stacks. Specifically rejected during design — too generic.

## Fluid scale

All major sizes use `clamp()`:
- Hero title: `clamp(58px, 10.5vw, 184px)`
- Section titles: `clamp(52px, 9.5vw, 148px)`
- Footer wordmark: `clamp(48px, 9vw, 140px)`
- Body copy: 17px base, `letter-spacing: -0.005em`

## Layout

- Container max-width: 1360px
- Side padding: 40px desktop, 22px mobile (≤720px)
- Grid breakpoints:
  - 1280px: hero-visual shrinks
  - 1180px: hero stacks (visual under content), padding tightens
  - 960px: dish grid 3-up → 2-up
  - 900px: order grid + visit grid + historia grid → 1 column
  - 820px: footer 4-col → 2-col
  - 760px: nav links collapse
  - 720px: container padding shrinks, menu-group head stacks
  - 640px: dish grid 2-up → 1-up

## Sections (in order)

| # | Section | Anchor | Single purpose |
|---|---------|--------|----------------|
| 1 | Floating capsule nav | (fixed top) | Brand + section anchors + primary CTA |
| 2 | Hero | (top) | Brand promise + bandeja paisa SVG illustration + 3 floating stickers + social proof + 4 hero foot stats |
| 3 | Tilted yellow marquee | (none) | Visual rhythm break, brand keywords |
| 4 | La Carta | `#carta` | 3 dish groups with click-to-add interaction |
| 5 | Pedí Ahora | `#pedir` | Order receipt with qty controls + Stripe Payment Link button |
| 6 | Gradient accent bar | (none) | Color transition (yellow → red → blue), 3px |
| 7 | Visítanos | `#visita` | Info card + hand-drawn dark map with pulse pin |
| 8 | Footer | (bottom) | Massive wordmark + nav columns + demo chip |

**No "La Historia" section.** Removed deliberately for tighter UX flow (visitors reach the menu and order in two scrolls). If the client wants brand depth back, see "Future enhancements."

## Hero illustration — SVG bandeja paisa

The right side of the hero is a stylized SVG illustration (~80 lines of `<path>` and `<ellipse>` markup) of a Colombian bandeja paisa: dark ceramic plate with white rice mound, red beans, chorizo (rotated), avocado slices (3 paths), fried egg (yolk + white), plantain, and arepa. Three animated steam curls (`stroke-dasharray` animation) drift up.

The whole illustration sits in a `floatY` keyframe (7s loop, ±14px) and has a heavy drop-shadow filter.

**To swap for a real photo:** replace `<svg class="dish-svg">` with `<img class="dish-svg" src="./images/hero-dish.jpg" alt="..." />`. Keep the same wrapper for positioning.

## Floating stickers

Three monospace pill badges over the hero illustration:
- `stk-1` (top-left): yellow, `100% Masa fresca`
- `stk-2` (bottom-right): red, `✦ Bogotá 2.600m`
- `stk-3` (top-right): blue, `Reina Pepiada`

Each has `backdrop-filter: blur(6px)`. They're absolute-positioned over the hero-visual container.

## Marquee

```css
transform: rotate(-1.2deg);
margin: 40px -20px;
```

The negative horizontal margin lets it extend past the viewport edges, then the rotation makes it look like a misaligned poster strip. Background is solid `--yellow` with `#141008` text — the only "loud" surface on the page.

Animation: `slide` keyframe, 34s linear infinite. Two duplicate `<span>` blocks inside `.marquee-track` so the loop is seamless.

## Dish cards — click to add

Each `<article class="dish">` carries `data-id` and `data-price` attributes. The vanilla JS receipt script attaches a click listener to every dish card — click adds the item to the cart (or increments qty if already there) and smooth-scrolls to `#pedir`.

This is a bonus interaction not in the cloud version. The receipt's qty +/− buttons can also remove items entirely (qty 0 deletes from cart).

## Receipt — thermal paper aesthetic

```css
background: #F5F2EA;     /* warm off-white — same as text token */
color: #141008;          /* nearly black ink */
font-family: var(--mono);
transform: rotate(-0.6deg);
```

Top and bottom edges have a perforated pattern via `radial-gradient` masks. Bottom shows a fake barcode (`repeating-linear-gradient`). Order ID + date/time generated on page load.

**Implementation:** vanilla JS, ~80 lines. State held in a single `state` object, full re-render on every change (cheap because the receipt DOM is small). Click handlers re-attached after each render — fine at this scale, would need event delegation if scaled.

## Stripe Payment Link

```js
const STRIPE_PAYMENT_LINK = "https://buy.stripe.com/test_REPLACE_ME";
```

Defined at the top of the receipt script. The pay button is a real `<a href>` (not a `<button>`) so it gets the right semantics for a navigation. `target="_blank"` opens Stripe in a new tab — keeps the demo's flow intact.

For multi-item dynamic checkout, switch to Stripe Checkout Sessions (server-side) — out of scope for this template.

## Map — hand-drawn dark style

Pure CSS + a few divs. No third-party API. Components:
- `.map` — base background with two radial gradient washes (blue + yellow tint) over near-black
- `.map-lines` — 48px grid via two linear gradients
- `.map-road .rd1-4` — 4 thin rotated divs simulating streets
- `.map-block .mb1-5` — 5 building outlines
- `.pin` — yellow dot with two `ping` animations (concentric rings expanding outward) + label tooltip
- `.map-compass` — small "N" disc top-right
- `.map-corner` — coordinate string bottom-left

To match a real location: change the road positions/rotations and block sizes to roughly mimic the actual neighborhood, or replace this whole `.map` block with a styled Mapbox / Maptiler embed (dark theme).

## Status pill

Green pill in the Visítanos info card: `Abierto ahora · cierra a las 23h`. Pulsing green dot. Currently hardcoded — to make it real, wrap in a small JS function that checks `new Date().getHours()` against operating hours.

## Footer wordmark

`<div class="foot-huge">Demo <span class="a">Restaurante.</span></div>` — Anton, `clamp(48px, 9vw, 140px)`. Yellow italic accent on "Restaurante." The most editorial moment on the page.

## Motion

- **Hero entrance**: each line of the H1 rises in sequence (`riseIn` keyframe + staggered delays at 0.12s, 0.22s)
- **Hero illustration**: 7s `floatY` loop (±14px)
- **Steam curls**: 3.5s `steam` keyframe with offset delays for each curl
- **Marquee**: 34s `slide` infinite
- **Brand dot in nav**: 1.6s `blink` infinite
- **Hero tag pip**: 1.6s `blink` infinite
- **Map pin rings**: 2.4s `ping` keyframe (offset delay on second ring)
- **Status pill dot**: 2s `pulse` infinite
- **Reveal-on-scroll**: section heads, dishes, info card, map, order grid items fade up via IntersectionObserver (threshold 0.12)
- **Receipt**: rotated -0.6° statically, no animation
- **Dish hover**: translateY(-6px), border tint to yellow, photo placeholder scale 1.04

**Reduced-motion respect:** all animations clamp to 0.001ms via media query, reveal transforms disabled, hero text appears immediately.

## Accessibility

- [x] WCAG AA contrast (`#F5F2EA` on `#0B0B10` ≈ 16:1)
- [x] All interactive elements are real `<button>` or `<a>` (focusable by keyboard)
- [x] `aria-label` on `<nav>` and `aria-hidden` on decorative SVGs/stickers
- [x] `aria-label` on receipt qty buttons (Spanish: "menos" / "más")
- [x] `aria-disabled` on pay button when cart is empty
- [x] `prefers-reduced-motion` respected
- [x] Lang attribute set to `es`
- [ ] Real `<img>` elements need alt text in Spanish (currently striped placeholders are aria-hidden)

## Performance targets

- File size: ~52KB unminified HTML+CSS+JS, ~13KB gzipped
- Lighthouse perf: 95+ (single file, no JS framework, fonts via CDN)
- LCP candidate: hero title (text — fast) or SVG dish illustration (still fast — pure SVG, no image fetch)
- CLS: 0 (all aspect-ratios pre-set, no late-loading images)
- No third-party scripts at all — Stripe loads only when user clicks the button (new tab)

## Browser support

- Modern Chrome, Safari, Firefox, Edge
- `backdrop-filter` requires Safari 9+ / Chrome 76+ — falls back to opaque dark background
- `aspect-ratio` requires Safari 15+ / Chrome 88+ — graceful degradation
- `IntersectionObserver` for reveal-on-scroll: feature-detected before running
- `structuredClone` for cart state init: requires Chrome 98+ / Safari 15.4+

## What you can change without breaking the design

- Copy text (Spanish strings throughout)
- Dish names, descriptions, prices, tags, `data-id`, `data-price`
- Address, hours, phone, email, coordinates
- Stripe Payment Link URL (top of receipt script)
- Sticker text on hero
- Hero foot stats (4 items)
- Footer wordmark text

## What you should NOT change without re-thinking

- Color tokens (changing `--yellow` breaks the hierarchy)
- Anton as display font (replacing it changes the entire visual register)
- Section ordering (hero → marquee → carta → pedir → visita → footer is intentional pacing)
- Marquee yellow background + tilt (it's the only "loud" surface — straight or different color kills the rhythm)
- Receipt warm-off-white background (must match `--text` token; the perforated edges use `--bg` to punch through)

## Future enhancements (NOT scope)

- Real menu CMS (Airtable + a small fetch script, or Sanity)
- Multi-item Stripe Checkout Sessions with dynamic line items + tax
- Reservation form (OpenTable embed or custom)
- Bilingual ES/EN toggle (re-architect copy as a JS object)
- Customer reviews block (the 4.8 / 1,200 reseñas count is currently static text)
- Photo gallery
- Newsletter signup
- Online ordering with delivery zone validation
- Real-time "open / closed" status calculated from current time
- Real Google Maps or Mapbox embed (replace the hand-drawn map)
- "La Historia" section back (with Caveat pull-quote + 4-stat grid)
