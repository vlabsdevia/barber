---
name: Modern Vintage Heritage
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0d0e0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c8c6c5'
  primary: '#c8c6c5'
  on-primary: '#313030'
  primary-container: '#121212'
  on-primary-container: '#7e7d7d'
  inverse-primary: '#5f5e5e'
  secondary: '#e7bdb1'
  on-secondary: '#442a22'
  secondary-container: '#5d4037'
  on-secondary-container: '#d4aca0'
  tertiary: '#e9c176'
  on-tertiary: '#412d00'
  tertiary-container: '#1a1000'
  on-tertiary-container: '#997835'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#e7bdb1'
  on-secondary-fixed: '#2c160e'
  on-secondary-fixed-variant: '#5d4037'
  tertiary-fixed: '#ffdea5'
  tertiary-fixed-dim: '#e9c176'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5d4201'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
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
---

## Brand & Style

The design system is anchored in a "Modern Vintage" aesthetic, bridging the gap between old-world craftsmanship and contemporary digital precision. It evokes the atmosphere of a high-end barbershop—where the smell of sandalwood meets the gleam of sharp steel. 

The visual style is **Tactile and Minimalist**. It utilizes subtle skeuomorphic cues, such as leather grains and metallic luster, but applies them within a structured, clean framework to ensure the interface feels premium and efficient rather than cluttered. The emotional response is one of reliability, masculine sophistication, and sanctuary. Every interaction should feel intentional and sturdy, reflecting the artistry of a master barber.

## Colors

This design system utilizes a dark-mode default to simulate the cozy, dim-lit ambiance of a luxury grooming lounge.

- **Primary (Deep Charcoal):** Used for the core canvas and structural backgrounds, providing a high-end, obsidian-like finish.
- **Secondary (Aged Leather):** A rich, warm brown used for surfaces, container backgrounds, and accents that require a sense of organic warmth.
- **Tertiary (Brass/Gold):** Reserved for high-priority actions, brand highlights, and decorative borders. It provides a metallic "glint" against the dark palette.
- **Neutral (Bone/Silver):** An off-white used for body text and icons to ensure legibility without the harshness of pure white.

## Typography

The typography strategy pairs a literary, authoritative serif with a highly functional sans-serif to achieve the "Modern Vintage" balance.

**Headlines** utilize a classic serif to ground the brand in tradition and heritage. Large displays should use tighter letter spacing to feel like premium editorial mastheads.

**Body and UI labels** use a refined sans-serif. This ensures that technical details—like booking times, price lists, and service descriptions—remain hyper-readable and modern. Labels and small metadata should be set in uppercase with generous letter spacing to evoke the feel of vintage apothecary labels.

## Layout & Spacing

The design system employs a **Fixed Grid** model to maintain a sense of architectural stability. On desktop, content is centered within a 1200px container, utilizing a 12-column grid. 

The spacing rhythm is generous, favoring "white space" (or in this case, "dark space") to prevent the premium textures from feeling claustrophobic. Margins and gutters are wide to mimic the layout of a luxury lifestyle magazine. Elements should align strictly to the grid to maintain a disciplined, masculine structure.

## Elevation & Depth

Hierarchy in this design system is conveyed through **Tonal Layers** and subtle physical metaphors rather than floating shadows.

1.  **Base Layer:** The Deep Charcoal primary color.
2.  **Surface Layer:** Deep brown (Aged Leather) surfaces used for cards or secondary navigation, appearing to sit "on" the charcoal.
3.  **Inset Depth:** Input fields and secondary containers should use subtle inner shadows to appear carved into the surface, like a glass top on a wooden desk.
4.  **Accent Elevation:** Primary buttons and active states use a "Brass" outer glow—a soft, warm-tinted amber shadow—to suggest the element is illuminated by an overhead warm light.

## Shapes

The shape language is **Structured and Softened**. A "Sharp" aesthetic is avoided to remain welcoming, but "Pill-shaped" elements are avoided to maintain a serious, masculine tone.

Small radius corners (0.25rem to 0.5rem) are applied to buttons, cards, and image containers. This subtle rounding mimics the edges of a leather-bound book or a finished wood grain. Larger components like sections or prominent banners should maintain 0px radius for a more monumental, architectural feel.

## Components

### Buttons
Primary buttons are styled as solid "Brass" blocks with dark text, using a subtle gradient to imply a brushed metal finish. Secondary buttons use a "Ghost" style with a thin brass border and serif typography.

### Cards
Cards utilize the "Aged Leather" brown as a background. To enhance the tactile feel, cards should feature a very subtle 1px border in a slightly lighter brown or brass to separate them from the primary charcoal background.

### Input Fields
Inputs are dark-themed with a thin, brass-colored bottom border (vintage-minimalist style) or a full 1px charcoal border that brightens to brass upon focus. Labels should always sit above the field in uppercase sans-serif.

### Lists & Menus
Service menus should mimic the look of a physical barbershop menu—clean serif headings for service names, followed by a dotted leader line to the price, ensuring a classic, timeless presentation.

### Chips & Tags
Used for status or categories (e.g., "Available", "Master Barber"), these should be small, rectangular with minimal rounding, using the brass color for text and a low-opacity brass tint for the background.

### Additional Components
- **Booking Calendar:** A custom component using a dark grid with brass highlights for available dates.
- **Texture Overlays:** Use a subtle "noise" or "grain" texture on leather-colored surfaces to enhance the tactile perception of the UI.