---
name: Vanguard Archive
colors:
  surface: '#fbf9f9'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#5b403f'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#8f6f6e'
  outline-variant: '#e3bebb'
  surface-tint: '#b91a2a'
  primary: '#98001b'
  on-primary: '#ffffff'
  primary-container: '#be1e2d'
  on-primary-container: '#ffd3d1'
  inverse-primary: '#ffb3b0'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#484a4a'
  on-tertiary: '#ffffff'
  tertiary-container: '#606262'
  on-tertiary-container: '#dddede'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad8'
  primary-fixed-dim: '#ffb3b0'
  on-primary-fixed: '#410006'
  on-primary-fixed-variant: '#930019'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#fbf9f9'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 72px
    fontWeight: '700'
    lineHeight: 80px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 40px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  price-display:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 24px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  section-gap: 120px
---

## Brand & Style
The design system is engineered for a high-end, multi-brand sneaker boutique that treats footwear as wearable art. The brand personality is authoritative, curated, and uncompromisingly modern. By blending **Minimalism** with an **Editorial** layout, the system creates a digital environment that mirrors a premium physical gallery.

The target audience consists of discerning collectors and fashion-forward individuals who value craftsmanship and exclusivity. The UI evokes a sense of "quiet luxury"—where the product is the hero, framed by generous whitespace, razor-sharp lines, and a sophisticated interplay between classical typography and bold, contemporary accents.

## Colors
The palette is directly informed by the high-gloss performance of the reference footwear. 
- **Primary (Varsity Red):** A high-energy, saturated red used sparingly for calls to action, price alerts, and critical brand moments. It represents the "pulse" of sneaker culture.
- **Secondary (Obsidian):** A deep, near-black used for all primary text and structural elements to provide a grounded, premium feel.
- **Tertiary (Gallery White):** A slightly warm off-white that serves as the primary canvas, reducing eye strain while maintaining a high-fashion editorial look.
- **Neutral (Industrial Grey):** Used for secondary labels, borders, and disabled states, echoing the concrete and metal textures of urban architecture.

## Typography
The typography strategy creates a tension between the traditional and the technical. **Playfair Display** provides an editorial, high-contrast serif look for headlines, immediately signaling a luxury position. **Hanken Grotesk** is used for body and functional text; its clean, geometric sans-serif construction ensures maximum readability and a contemporary edge.

Key typographic rules:
- Use `display-lg` for hero sections with minimal text.
- `label-caps` should be used for categories, breadcrumbs, and small UI meta-data to create a structured, "catalog" feel.
- Maintain generous line heights to preserve the airy, minimalist aesthetic.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to maintain the integrity of the editorial compositions, transitioning to a fluid model on mobile devices. 

- **Desktop (1440px):** A 12-column grid with 24px gutters. The wide 64px margins ensure the content feels framed and exclusive.
- **Sectioning:** Vertical rhythm is driven by large gaps (120px+) between major content blocks to allow the product photography to "breathe."
- **Alignment:** Use asymmetrical placements for secondary images to mimic high-end magazine layouts, while keeping primary shopping actions strictly aligned to the grid for usability.

## Elevation & Depth
In keeping with the minimalist theme, depth is achieved through **Tonal Layers** and **Low-contrast outlines** rather than traditional shadows. 

- **Surfaces:** Use flat, solid fills of Gallery White and light grey to distinguish content areas.
- **Borders:** A 1px solid border in `#E5E5E5` is the primary method for defining card boundaries and input fields.
- **Depth on Hover:** When interacting with product cards, a subtle, highly-diffused ambient shadow (Primary Red tinted at 5% opacity) may be used to provide a "glow" effect, suggesting the energy of the sneaker underneath.

## Shapes
The shape language is **Sharp (0px)**. 

To reflect the precision of high-performance footwear and the architectural nature of luxury retail, all buttons, input fields, and containers utilize hard 90-degree corners. This "sharp" approach distinguishes the brand from more casual, mass-market e-commerce platforms that rely on rounded corners. The only exception to this rule is the product itself, which provides the organic curves against the rigid UI.

## Components
- **Buttons:** Primary buttons are solid Obsidian with Gallery White text, utilizing `label-caps`. Hover states shift to Varsity Red. Secondary buttons use a 1px Obsidian border with a transparent background.
- **Product Cards:** Minimalist frames with no visible borders until hover. Product name in `body-md` (bold) and price in `price-display`.
- **Input Fields:** Bottom-border only (1px Obsidian) to maintain a clean, "form-like" editorial appearance. Labels appear in `label-caps` above the line.
- **Chips/Filters:** Rectangular boxes with 1px borders. Selected states feature a Varsity Red fill with white text.
- **Navigation:** A persistent, high-transparency top bar that blurs the background slightly, featuring a centered logo and minimalist icon set (2px stroke weight).
- **Cart/Bag:** A slide-out "drawer" from the right, maintaining the 120px vertical padding for item lists to ensure the luxury feel persists even in transactional moments.