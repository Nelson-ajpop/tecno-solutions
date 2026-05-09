---
name: Technical Precision
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#424751'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#737782'
  outline-variant: '#c3c6d3'
  surface-tint: '#2b5ea8'
  primary: '#002f65'
  on-primary: '#ffffff'
  primary-container: '#00458e'
  on-primary-container: '#8db5ff'
  inverse-primary: '#aac7ff'
  secondary: '#006684'
  on-secondary: '#ffffff'
  secondary-container: '#3fccfe'
  on-secondary-container: '#00546c'
  tertiary: '#223146'
  on-tertiary: '#ffffff'
  tertiary-container: '#38485d'
  on-tertiary-container: '#a6b6d0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e3ff'
  primary-fixed-dim: '#aac7ff'
  on-primary-fixed: '#001b3e'
  on-primary-fixed-variant: '#00458e'
  secondary-fixed: '#bde9ff'
  secondary-fixed-dim: '#67d3ff'
  on-secondary-fixed: '#001f2a'
  on-secondary-fixed-variant: '#004d64'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  h1:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Montserrat
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: '0'
  body-lg:
    fontFamily: Open Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Open Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Open Sans
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
  caption:
    fontFamily: Open Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.4'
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
  container-max: 1280px
---

## Brand & Style

This design system is built on the pillars of **reliability, technical precision, and operational efficiency**. It targets a professional audience that values clarity and promptness in tech maintenance. 

The visual style is **Corporate / Modern**, characterized by an intentional use of whitespace, high-legibility type scales, and a structured grid system. It avoids unnecessary ornamentation, favoring a "form follows function" approach that mirrors the company’s commitment to problem-solving. Subtle tech-inspired details—such as thin geometric lines and micro-interactions—signal innovation without compromising the established, trustworthy corporate tone.

## Colors

The color palette is rooted in a **Deep Tech Blue**, which serves as the primary anchor for headers, primary buttons, and critical UI elements to establish authority. The **Vibrant Cyan** is reserved for tactical actions, progress indicators, and visual accents, representing the "arrow" of forward-moving progress and maintenance efficiency.

The neutral palette utilizes a range of cool grays. Backgrounds are primarily clean white or a very soft "Off-White" to minimize eye strain and maximize content focus. Surface colors use a light gray tint to distinguish between different content containers while maintaining a cohesive, airy feel.

## Typography

This design system utilizes a dual-font approach to balance impact with readability. **Montserrat** is the display face, used for all headings to provide a geometric, modern, and confident presence. For long-form text and UI labels, **Open Sans** provides a humanist touch that ensures maximum legibility across different screen resolutions.

Hierarchy is established through significant weight shifts. Headers should utilize the bold weights of Montserrat to anchor sections, while the body text remains light and breathable. Tracking is slightly tightened on large headers to maintain a compact, professional look.

## Layout & Spacing

The layout follows a **Fixed Grid** model for marketing and informational pages, centering content within a 1280px container to ensure a premium, curated feel. Dashboard or tool-heavy views transition into a **Fluid Grid** to maximize data density.

A strictly enforced **8px spacing rhythm** ensures consistency across the interface. Generous margins (48px+) are used between major sections to prevent visual clutter, while internal component padding is kept tight (12px-24px) to reflect the company's efficiency. Elements should align to a 12-column grid system, allowing for flexible layouts while maintaining a disciplined structure.

## Elevation & Depth

To maintain a clean and professional aesthetic, this design system primarily uses **low-contrast outlines** and **tonal layers** rather than heavy drop shadows. Depth is communicated through:

1.  **Ghost Borders:** 1px solid borders in a soft gray (`#E2E8F0`) to define container boundaries.
2.  **Surface Tiers:** Using the neutral background color to lift cards off the pure white base.
3.  **Subtle Ambient Shadows:** Reserved only for high-priority interactive elements (like an active card or a floating action button). These shadows are extra-diffused, using the Primary Blue at a very low 5-8% opacity to provide a "tech-glow" rather than a traditional shadow.
4.  **Glassmorphism Light:** Used sparingly for navigation bars or overlays, with a light backdrop blur (8px-12px) to maintain context of the content beneath.

## Shapes

The shape language is **Soft**, utilizing subtle corner radii to bridge the gap between "industrial" and "approachable." 

A standard 4px (`0.25rem`) radius is applied to buttons, input fields, and small components. Larger containers, such as cards or content blocks, use a slightly more pronounced 8px (`0.5rem`) radius. This subtle rounding maintains a structured, systematic appearance suitable for a maintenance firm, avoiding the "playful" look of highly rounded or pill-shaped designs.

## Components

### Buttons
*   **Primary:** Solid Deep Tech Blue with white text. High emphasis.
*   **Secondary:** Solid Vibrant Cyan. Used for "Start Maintenance" or "Active" states.
*   **Ghost:** Transparent background with a Cyan outline and Cyan text for secondary actions.

### Cards & Containers
*   Cards use a white background with a thin gray border. 
*   **Feature Overlays:** Use a subtle geometric pattern (dots or circuit-style lines) in 5% opacity blue as a background element to emphasize tech expertise.

### Inputs & Forms
*   Input fields feature a 1px gray border that transitions to a 2px Cyan border on focus. 
*   Labels are placed above the field in **Open Sans Bold** at 14px.

### Iconography
*   **Mission, Vision, Values:** Use linear, medium-stroke icons in Primary Blue. 
*   Icons should feature a "break" in the line or a Cyan accent dot to symbolize the "solution" aspect of the brand.

### Lists & Tables
*   Tables are stripped of vertical lines. Row separation is achieved through alternating soft-gray backgrounds or thin horizontal dividers to emphasize a clean, efficient data display.