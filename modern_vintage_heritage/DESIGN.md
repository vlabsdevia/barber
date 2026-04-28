---
name: Modern Vintage Heritage
colors:
  ink: '#0a0b0c'
  background: '#0d0e0f'
  surface: '#121414'
  surface-low: '#1a1c1c'
  surface-mid: '#1e2020'
  surface-high: '#282a2b'
  surface-highest: '#333535'
  on-surface: '#e8e6e2'
  on-surface-variant: '#b8b6b0'
  outline: '#444748'
  outline-variant: '#2a2c2c'
  primary: '#c8c6c5'
  on-primary: '#313030'
  secondary: '#e7bdb1'
  on-secondary: '#442a22'
  tertiary: '#e9c176'
  tertiary-dim: '#c9a25a'
  tertiary-deep: '#7a5a1a'
  on-tertiary: '#1a1000'
  leather: '#3a261c'
  leather-deep: '#241710'
  error: '#ffb4ab'
  on-error: '#690005'
typography:
  display:
    fontFamily: Cormorant Garamond
    fontWeight: '500'
    lineHeight: '0.92'
    letterSpacing: -0.025em
    notes: Used for editorial headlines from clamp(40px) up to clamp(148px). Italic variant ("italic-accent") highlights one emphasis word per heading in the brass tone.
  display-italic-accent:
    fontFamily: Cormorant Garamond
    fontStyle: italic
    fontWeight: '400'
    color: tertiary
    notes: Reserved for one or two emphasis words per headline ("Silence.", "this", "razor-sharp"). Adds tension and rhythm; never used for full lines.
  numeral:
    fontFamily: Cormorant Garamond
    fontStyle: italic
    fontWeight: '400'
    fontSize: 0.95rem
    letterSpacing: 0.4em
    textTransform: uppercase
    color: tertiary
    notes: Editorial section labels in the margin column (e.g. "01 / The Promise"). Inspired by magazine front-of-book numbering.
  pullquote:
    fontFamily: Cormorant Garamond
    fontStyle: italic
    fontWeight: '400'
    fontSize: 24px
    lineHeight: '1.15'
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Manrope
    fontWeight: '300-400'
    fontSize: 18-20px
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontWeight: '400'
    fontSize: 15-16px
    lineHeight: '1.5'
  label-sm:
    fontFamily: Manrope
    fontWeight: '600'
    fontSize: 11-12px
    letterSpacing: 0.18-0.32em
    textTransform: uppercase
    notes: Used for nav, eyebrows, microcopy, CTA copy. Heavier letter-spacing the smaller the size.
rounded:
  sm: 0.125rem
  DEFAULT: 0.125rem
  lg: 0.25rem
  xl: 0.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin: 32px
  container-max: 1280px
  container-padding: 24-40px
---

## Brand & Style

The design system is anchored in a **Modern Vintage Heritage** aesthetic, bridging the gap between old-world barbershop craftsmanship and contemporary editorial precision. It evokes the atmosphere of a high-end barbershop—where the smell of sandalwood meets the gleam of sharp steel, and the page reads like the masthead of a printed lifestyle quarterly.

The visual style is **Editorial, Tactile and Restrained**. It uses subtle skeuomorphic cues — leather grain, brass glints, dotted leader lines, film-grain noise — applied within a structured magazine-grade layout so the interface feels premium and disciplined rather than cluttered. The emotional response is one of reliability, masculine sophistication, and sanctuary. Every interaction should feel intentional and sturdy, reflecting the artistry of a master barber.

The defining tension: **a quiet, dark canvas punctuated by a single warm metal**. Everything else is neutral, structural, or held back so the brass can do the talking.

## Colors

This system is dark-mode only — there is no light variant. The dim, low-contrast canvas simulates the cozy ambient of a luxury grooming lounge in late afternoon.

- **Ink (`#0a0b0c`) and Background (`#0d0e0f`):** The deepest two tones. Ink anchors the footer and the deepest-recess panels. Background is the primary canvas.
- **Surface scale (`surface` → `surface-highest`):** Five neutral charcoal layers used to build hierarchy through tonal stepping rather than shadow. Components stack on each other by stepping up the surface scale, not by floating.
- **On-surface (`#e8e6e2`):** A warm bone tone for body copy. Pure white is never used — it would feel clinical against the warm shadows.
- **On-surface-variant (`#b8b6b0`):** Secondary copy and metadata.
- **Tertiary / Brass (`#e9c176`, with `tertiary-dim` and `tertiary-deep` for gradients):** The single warm accent. Used sparingly for CTAs, italic emphasis words, eyebrow labels, dividers, statistics, and active states. If you wouldn't put a brass fixture there in a real barbershop, don't put the brass color there on the page.
- **Leather (`#3a261c` / `leather-deep`):** A rich aged-leather brown reserved for textured panels (hero CTA banner, master-barbers card, risk-reversal section). Always rendered with a subtle noise/grain blend so it reads tactile, not flat.

**Color usage discipline:** Brass is a punctuation mark, not a paragraph. A given screen should typically have no more than ~5–8% of its area in brass. Maintain a 90/10 split: 90% charcoal+bone neutral, 10% brass+leather warmth.

## Typography

The typography pairs **Cormorant Garamond** (a modern revival of an old-style book serif, with strong italic forms) for display work, against **Manrope** (a refined geometric sans) for everything functional.

- **Display headlines** use Cormorant Garamond at weight 500 with tight tracking (`-0.025em`) and a near-1 line-height (`0.92`). Sizes use `clamp()` to fluidly scale from ~40px at mobile up to **148px** on the hero. The serif's elongated counters and high-contrast strokes give the page an editorial-masthead feel — closer to a printed magazine cover than a website.
- **The italic accent** is a signature device. Each major headline highlights one or two emphasis words in italic Cormorant in the brass tertiary tone (e.g., "Steel. Steam. *Silence.*", "Why *this* chair?", "Cuts that hold *four weeks.*"). This is the system's most recognizable rhythm — never let it become decoration; use it to mark the load-bearing word in each line.
- **Section numerals** (`01 / The Promise`, `02 / The Studio`, etc.) sit in a left-margin column at small italic Cormorant with extreme letter-spacing (`0.4em`). They function like magazine running heads.
- **Pullquotes** (testimonials, risk-reversal copy) are italic Cormorant at ~24px with tight line-height — they should read as if lifted from a printed feature.
- **Body, UI, and microcopy** all use Manrope. Body copy at 15–18px with line-height 1.5–1.7. Labels and microcopy are uppercase with generous tracking (`0.18em`–`0.32em`) and weight 600, evoking vintage apothecary stencils. The smaller the label, the wider the tracking.

Avoid: any other display serif (Playfair, Noto, system serif), any sans-serif besides Manrope, and italic Manrope (the system uses italic only via Cormorant).

## Layout & Spacing

The system uses a **fixed editorial grid**: content centered in a `1280px` max-width container with `24px` padding on mobile and `40px` on desktop. The 12-column grid governs all major sections.

A defining layout pattern is the **3/9 editorial split**: section eyebrows and numerals live in a 3-column left margin, while the headline and content occupy the remaining 9 columns. This creates the white-margin tension of a printed magazine spread.

The spacing rhythm is generous, favoring negative space (here: dark space) so the brass details and grain texture have room to breathe. Section vertical padding is `py-24` to `py-32` (96–128px), with even wider rhythm (`py-32 md:py-40`) on the final CTA. Margins and gutters are wide to mimic the layout of a luxury lifestyle magazine. Elements align strictly to the grid.

## Elevation & Depth

Hierarchy is conveyed through **tonal layering, surface texture, and brass illumination** — never through drop shadows on flat panels.

1. **Base layer:** Background `#0d0e0f`, the deepest tone the eye sees most often.
2. **Surface stepping:** Cards and sections step up the surface scale (`surface-low`, `surface-mid`, `surface-high`) by ~5–10 luminance points each. The eye reads layering by tone, not by shadow.
3. **Grain overlay:** A fixed film-grain SVG noise overlay (~8% opacity, overlay blend mode) sits over the entire page. It softens the digital flatness and gives every surface a tactile, printed-paper quality.
4. **Hairline dividers:** Thin (1px) brass-tinted gradient rules separate sections. Two variants: full-width centered gradients (`hairline`) and short 80px brass bars (`hairline-short`).
5. **Leather panels:** Hero CTA banner, master-barbers panel, and risk-reversal section use a `leather-panel` background — a layered gradient + SVG noise blend that simulates oiled-leather texture.
6. **Brass illumination:** Primary CTAs and active states cast a soft warm glow (`brass-glow`, `brass-glow-strong`) — `box-shadow` with `rgba(233,193,118,0.35–0.55)` plus an inset highlight on the top edge. This suggests the element is lit by an overhead warm tungsten source.

## Shapes

The shape language is **Sharp and Architectural**. Default border-radius is `0.125rem` (2px) — a hairline softening, not visible rounding. Larger components (sections, banners, hero blocks) maintain a 0px radius for a monumental, architectural feel. Pill-shaped or fully-rounded elements are forbidden — they would break the editorial discipline.

## Motion

Motion is **disciplined and editorial**, not playful. Three motion patterns:

1. **Scroll-reveal:** Sections fade up `28px` with a `1s` cubic-bezier ease as they enter the viewport (handled via IntersectionObserver). Staggered delays (`reveal-delay-1` through `reveal-delay-5`, ~80ms apart) let related elements cascade in.
2. **Hero load:** On first paint, the hero kicker, headline, subhead, CTAs, microcopy, and trust strip reveal in sequence using the same delay chain — building a single orchestrated entrance rather than scattered animations.
3. **Micro-interactions:** CTA arrows shift `4px` right on hover; primary CTA lifts `1px` and intensifies its brass glow; the open-status dot pulses with a 2.4s shimmer; the marquee ticker scrolls infinitely at a 38s loop.

Avoid: bounce, elastic, or playful springs. All easing curves are `cubic-bezier(.2,.8,.2,1)` — a fast-out, slow-settle feel that reads as "considered," not "energetic."

## Components

### Navigation (`nav-blur`)
Fixed top bar, full-width to a centered `1280px` content row. Backdrop-blur over a `rgba(13,14,15,0.7)` tint with a hairline brass border-bottom. Holds: wordmark with the italic-accent ampersand, a row of uppercase tracked labels, the click-to-call phone link, and the primary CTA. Tightens its padding subtly past 80px scroll.

### Buttons
- **Primary CTA (`cta`):** Brass gradient (`#f0cb84 → #c9a25a`), dark `#1a1000` text, uppercase 13px Manrope at weight 700 with `0.18em` tracking. Always carries an animated arrow glyph. Lift + glow on hover.
- **Ghost CTA (`cta-ghost`):** 1px `rgba(brass, 0.35)` border on transparent. Used as the secondary in CTA pairs (typically the `tel:` link).
- Both buttons share the same height and tracking so a CTA pair reads as one composition.

### Eyebrows
A small uppercase brass label preceded by a 36px brass rule. Used to label sections inline ("The Chairs", "The Menu", "Address", etc.) — distinct from the editorial section numerals which live in the margin.

### Cards & Panels
Cards stack onto the background with a 1px `outline/30` border and a tonal-step background. Variants:
- **Leather panel:** for narrative or guarantee blocks (master barbers, risk-reversal).
- **Surface card:** for testimonials and the menu — flat, restrained, lets the typography lead.
- All cards have generous interior padding (`p-10` to `p-14`).

### Service Menu
Mimics a printed barbershop menu: serif service name on the left, a 1.5px dotted leader line, and a Cormorant brass price on the right at `2xl`. The dotted leader is the most recognizable component pattern in the system — keep it, even if the spec around it changes.

### Marquee Ticker
Infinite horizontal scroll of editorial trust signals (publications, awards, accolades). Items are italic Cormorant body with brass dot separators. Mask gradient on both edges so items fade in/out instead of clipping. Used once per page, directly under the hero, as a "featured-in" trust strip.

### Section Numerals
Italic Cormorant labels in the left-margin 3-col gutter ("01 / The Promise", "02 / The Studio", etc.). Functions as both navigation hint and editorial structure.

### Statistic Block (`stat-num`)
Cormorant Garamond at weight 500, brass color, `text-6xl`–`text-7xl`. Numbers run hard up against the unit (e.g. `82%`, `30 min`) with the unit at half size. Used in the metrics row beneath the bento grid.

### Testimonial
Quote cards with an oversize italic-brass `"` mark, italic Cormorant pullquote at `text-2xl`, and a divider above the attribution row. Attribution shows: avatar (`56px` circular, brass-bordered), real name, neighborhood, and service taken — never just a generic name.

### FAQ Accordion
CSS-only via `<details>` / `<summary>`. Default marker hidden; replaced by an italic brass `+` that swaps to `—` on `[open]`. Hairline rules between rows. Summary text in Cormorant at `clamp(20px, 2.4vw, 28px)`. Body copy in Manrope at 16px with relaxed line-height.

### Risk-Reversal Banner
Centered, `leather-panel` background, with the headline carrying the italic brass accent ("Your first cut, *on us*"). Always followed by a subhead and a single primary CTA — never two competing CTAs in this section.

### Sticky Mobile CTA Bar (`mobile-bar`)
Hidden above the hero, slides up after the hero leaves the viewport. Two equal cells: left = `tel:` call link, right = brass-gradient Reserve button. Hidden entirely at `≥ 768px`.

### Map Pin
Animated brass pulse: a static brass dot with a `ping` halo, centered over a desaturated stylized map image with a brass color-wash overlay.

### Open-Status Indicator
A small green dot (`#6dd96d`) with matching glow that pulses at `2.4s` ease-in-out. Paired with a tracked-uppercase label like *"Open today until 7 PM · Next chair: 4:30 PM"*. This is the page's primary urgency signal — keep it visible above the fold.

### Vertical Edge Label
A `writing-mode: vertical-rl` rotated label in tracked Cormorant brass-dim, anchored to the left edge of the hero. Reads "Est. MMXXIV · Southside Studio" — a small editorial flourish that disappears below `lg` breakpoint.

### Selection Color
Browser text-selection is overridden to brass background with `#1a1000` text — a small touch but it preserves the brand voice into the act of reading itself.
