---
name: Engineering Elegance
colors:
  surface: '#101417'
  surface-dim: '#101417'
  surface-bright: '#36393e'
  surface-container-lowest: '#0b0f12'
  surface-container-low: '#181c20'
  surface-container: '#1c2024'
  surface-container-high: '#272a2e'
  surface-container-highest: '#323539'
  on-surface: '#e0e2e8'
  on-surface-variant: '#c6c6cb'
  inverse-surface: '#e0e2e8'
  inverse-on-surface: '#2d3135'
  outline: '#909095'
  outline-variant: '#45474b'
  surface-tint: '#c6c6cc'
  primary: '#c6c6cc'
  on-primary: '#2f3035'
  primary-container: '#0f1115'
  on-primary-container: '#7b7c82'
  inverse-primary: '#5d5e63'
  secondary: '#c4c6ce'
  on-secondary: '#2d3037'
  secondary-container: '#464950'
  on-secondary-container: '#b6b8c0'
  tertiary: '#c6c6ca'
  on-tertiary: '#2f3034'
  tertiary-container: '#0f1114'
  on-tertiary-container: '#7c7c80'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e8'
  primary-fixed-dim: '#c6c6cc'
  on-primary-fixed: '#1a1c20'
  on-primary-fixed-variant: '#45474b'
  secondary-fixed: '#e1e2ea'
  secondary-fixed-dim: '#c4c6ce'
  on-secondary-fixed: '#191c22'
  on-secondary-fixed-variant: '#44474d'
  tertiary-fixed: '#e2e2e6'
  tertiary-fixed-dim: '#c6c6ca'
  on-tertiary-fixed: '#1a1c1f'
  on-tertiary-fixed-variant: '#45474a'
  background: '#101417'
  on-background: '#e0e2e8'
  surface-variant: '#323539'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 64px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.2'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  spec-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  spec-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '400'
    lineHeight: '1.2'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system is built upon the philosophy of "Engineering Elegance," bridging the gap between raw mechanical precision and high-luxury refinement. It targets connoisseurs of horology who appreciate the intricate "micro-architecture" of watch movements. 

The aesthetic is a fusion of **Corporate Modern** and **Technical Minimalism**. It prioritizes extreme legibility, intentional negative space to signify luxury, and tactile details that mimic the finish of brushed steel and sapphire crystal. The UI should evoke the feeling of an elite watchmaker's loupe—focused, sharp, and revealing high-density information through a sophisticated lens.

## Colors
The palette is rooted in the "Midnight Workshop" concept. The primary background uses a deep charcoal (`#0F1115`), providing a high-contrast foundation for metallic accents. 

- **Primary & Secondary:** Deep, near-black tones represent the depths of a watch casing.
- **Metallic Silver (Tertiary):** Used for borders, iconography, and high-level headings to simulate brushed rhodium or stainless steel.
- **Midnight Blue:** Reserved for subtle interactive states or depth-defining gradients.
- **Technical Blue (Accent):** A precise, high-chroma blue used sparingly for functional indicators, reminiscent of heat-blued screws in a mechanical movement.

## Typography
Typography is split between two distinct roles: **Narrative** and **Technical Data**.

- **Inter** is the primary typeface, utilized for brand storytelling and navigation. It provides a modern, neutral, and premium feel.
- **JetBrains Mono** is used for all "Spec Data"—caliber numbers, power reserve figures, water resistance, and dimensions. This creates a clear visual distinction between the luxury marketing and the engineering reality.
- **Hierarchy:** Use tight tracking on display type to mimic precision machining, and wider tracking on monospaced labels to ensure legibility in technical tables.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to maintain "horological symmetry." A 12-column grid is used with generous margins to emphasize exclusivity through whitespace.

- **The Chronograph Grid:** Elements should align to a 4px baseline shift, ensuring that every component feels mathematically placed.
- **Desktop:** 64px outer margins create a "framed" effect, similar to a watch display case.
- **Mobile:** The layout shifts to a fluid 4-column structure with 20px margins, prioritizing high-quality vertical imagery of movements and dials.
- **Rhythm:** Spacing between sections should be expansive (80px–120px) to allow the "mechanics" of the design to breathe.

## Elevation & Depth
Depth is conveyed through **Tonal Layering** and **Micro-Shadows**, avoiding heavy blurs in favor of "machined" sharpness.

- **Plates & Bridges:** Surfaces are stacked like the plates of a movement. A container sits slightly lighter (`#1A1D23`) against the background.
- **Metallic Borders:** Instead of shadows, use 1px solid or gradient strokes in `#C0C0C4` (at 10-20% opacity) to define edges. This simulates the chamfered edges of a watch bridge.
- **Glassmorphism:** Use "Sapphire Layers"—extreme backdrop blurs (20px+) with low-opacity white tints—for overlays and dropdowns to mimic watch crystals.

## Shapes
The shape language is primarily **Industrial & Linear**, with specific exceptions for "circular complications."

- **Containers:** Use a "Soft" (0.25rem) radius for most UI cards and buttons to suggest a precision-milled edge that has been hand-polished.
- **Circular Elements:** Use full-circle (pill) shapes exclusively for elements that represent movement parts, such as status indicators, progress rings (complications), or image masks for gears.
- **Dividers:** Horizontal rules should be hair-line thin (0.5px or 1px) to represent the precision of a technical drawing.

## Components
- **Buttons:** Primary buttons use a subtle "brushed metal" linear gradient. Labels are in `spec-sm` (monospaced) for an industrial feel. Hover states should trigger a light-sweep effect across the surface.
- **Spec Cards:** High-density data cards using `spec-md` for values and `spec-sm` for labels. All values should be right-aligned to suggest a technical ledger.
- **Inputs:** Minimalist bottom-border only or 1px outlined fields. Focus states should use the "Technical Blue" accent.
- **Chips/Status:** Small, circular "jewel" indicators (referencing synthetic rubies in movements) to show availability or limited edition status.
- **The "Complication" Widget:** A specialized component for displaying metrics (e.g., price, size, weight) in a circular layout, mimicking sub-dials on a chronograph.