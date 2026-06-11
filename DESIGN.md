---
name: Royal Gala
colors:
  surface: '#6a0000'
  surface-dim: '#6a0000'
  surface-bright: '#b30000'
  surface-container-lowest: '#3d0000'
  surface-container-low: '#520000'
  surface-container: '#7a0000'
  surface-container-high: '#8a0000'
  surface-container-highest: '#9e0000'
  on-surface: '#ffdad4'
  on-surface-variant: '#ff8a80'
  inverse-surface: '#ffdad4'
  inverse-on-surface: '#8a0000'
  outline: '#d98888'
  outline-variant: '#b35454'
  surface-tint: '#ff5252'
  primary: '#ff5252'
  on-primary: '#4a0000'
  primary-container: '#e53935'
  on-primary-container: '#ffebee'
  inverse-primary: '#ff5252'
  secondary: '#e9c349'
  on-secondary: '#3c2f00'
  secondary-container: '#af8d11'
  on-secondary-container: '#342800'
  tertiary: '#e3c600'
  on-tertiary: '#393000'
  tertiary-container: '#c3aa00'
  on-tertiary-container: '#493f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ff5252'
  on-primary-fixed: '#3d0000'
  on-primary-fixed-variant: '#f44336'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#ffe243'
  tertiary-fixed-dim: '#e3c600'
  on-tertiary-fixed: '#211b00'
  on-tertiary-fixed-variant: '#524700'
  background: '#6a0000'
  on-background: '#ffdad4'
  surface-variant: '#8a0000'
typography:
  display-hero:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  body-md:
    fontFamily: Source Serif 4
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.15em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  margin-page: 2rem
  gutter-inner: 1rem
  stack-sm: 0.5rem
  stack-md: 1.5rem
  stack-lg: 3rem
---

## Brand & Style

This design system is curated for a luxury Quinceañera or high-end celebratory event. The personality is opulent, regal, and deeply festive, aiming to evoke a sense of exclusive "coming-of-age" grandeur. 

The aesthetic leans into **Skeuomorphic Glamour**, utilizing physical metaphors of high-end stationery: metallic foils, glitter textures, and deep velvet backgrounds. It prioritizes a tactile sense of quality through high-contrast accents and layered depth. The target audience expects a premium digital experience that feels as significant and heavy as a physical, gold-leafed invitation.

## Colors

The palette is anchored by **Vivid Crimson**, serving as the primary atmospheric base. It is complemented by **Metallic Gold** for structural elements and borders, and **Bright Sparkle** for interactive highlights.

- **Primary (#E53935):** Used for large surface areas and hero text to establish a passionate, vibrant tone.
- **Secondary (#D4AF37):** A classic gold foil hue used for borders, dividers, and call-to-action iconography.
- **Tertiary (#FFDF00):** A high-brightness gold used sparingly for "glitter" highlights and shimmer effects.
- **Neutral (#3D0000):** A near-black red used for deep shadows and background gradients to create a sense of infinite depth.

## Typography

The typographic system utilizes a "High-Contrast Trio" to balance celebration with legibility:

1.  **Playfair Display (Display/Headings):** Chosen for its elegant, high-contrast serifs that mimic traditional calligraphy. It should be used for names and primary titles.
2.  **Source Serif 4 (Body):** A highly readable, scholarly serif that provides an authoritative and premium feel for event details, addresses, and formal descriptions.
3.  **Montserrat (Labels/Utility):** A clean geometric sans-serif used in all-caps for metadata (dates, times, RSVP headers) to provide a modern, organized counterpoint to the decorative serifs.

## Layout & Spacing

This design system uses a **Fixed-Width Centered Layout** to mimic the proportions of a physical invitation card. On desktop, the "card" container is capped at 600px width.

The layout philosophy relies on **Symmetrical Balance**. Text is predominantly center-aligned to maintain a formal, ceremonial feel. Vertical rhythm is generous; use `stack-lg` between major sections (e.g., between the "The Honor of your Presence" and the Date/Time block) to ensure each detail feels momentous.

## Elevation & Depth

Depth is achieved through **Tonal Layering** and **Lustrous Textures**:

- **Layer 0 (Background):** A radial gradient starting from `#7A0000` in the center to `#3D0000` at the edges.
- **Layer 1 (The Card):** Subtle texture overlays resembling high-quality watercolor paper or velvet.
- **Layer 2 (The Accents):** Gold borders utilize a multi-stop linear gradient (shading from dark gold to bright yellow) to simulate light reflecting off metallic foil.
- **Layer 3 (The Shimmer):** Interactive elements should feature a "glitter" mask—a high-frequency noise texture that moves slightly on hover or tilt, creating a sparkling effect.

## Shapes

To maintain a sophisticated and classic look, the design system uses **Soft Roundedness**. 

Corners are slightly softened (0.25rem) rather than fully rounded, echoing the die-cut edges of premium cardstock. Decorative frames and "ornate" corners are encouraged, where the golden border might feature a slight inward curve or "scalloped" detail at the corners of the main container.

## Components

### Buttons (Primary CTA)
Buttons are "Gold Foil" style. Use a gradient of `#D4AF37` to `#FFDF00`. Text should be `label-caps` in the dark neutral color `#3D0000`. On hover, add a subtle white inner-glow to simulate a light flash on metal.

### Golden Borders
The main container must feature a double-lined border. The outer line is 1px thick, and the inner line is 3px thick, both using the metallic gold gradient.

### Input Fields
Used for RSVP forms. Dark crimson background with a 1px gold bottom-border only. Labels use `label-caps` in the secondary gold color.

### Divider Elements
Instead of flat lines, use a "Ornamental Flourish" divider. This is a horizontal gold line that tapers at the ends and features a small diamond or floral motif in the center.

### RSVP Chips
Used for selecting the number of guests. Transparent backgrounds with a gold border. When selected, the chip fills with a glitter texture and white text.

### Cards (Info Sections)
Information sections (like Venue or Registry) are grouped within containers that have a slightly lighter red tint than the background, separated by a thin gold-dust shadow.