---
name: Obsidian Cyber
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#849495'
  outline-variant: '#3a494b'
  surface-tint: '#00dbe7'
  primary: '#e1fdff'
  on-primary: '#00363a'
  primary-container: '#00f2ff'
  on-primary-container: '#006a71'
  inverse-primary: '#00696f'
  secondary: '#c9c6c5'
  on-secondary: '#313030'
  secondary-container: '#4a4949'
  on-secondary-container: '#bab8b7'
  tertiary: '#fff6e4'
  on-tertiary: '#3b2f00'
  tertiary-container: '#fed83a'
  on-tertiary-container: '#725e00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#74f5ff'
  primary-fixed-dim: '#00dbe7'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c9c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474646'
  tertiary-fixed: '#ffe173'
  tertiary-fixed-dim: '#e8c423'
  on-tertiary-fixed: '#221b00'
  on-tertiary-fixed-variant: '#554500'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.15em
  mono-data:
    fontFamily: JetBrains Mono
    fontSize: 14px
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
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style

The brand identity is rooted in hyper-premium, futuristic luxury streetwear—a digital-first aesthetic that feels like a high-end physical space. The target audience is the "digital elite": collectors and enthusiasts of high-fashion and tech-wear.

The design system employs a **Futuristic Glassmorphic** style. It prioritizes depth through layered translucency and atmospheric lighting rather than traditional flat surfaces. The UI should evoke a sense of exclusivity, mystery, and technological precision. Every element must feel like it belongs in a high-fidelity heads-up display (HUD) or an ultra-exclusive digital showroom. Minimalist layouts ensure that high-quality product photography remains the central focus, while neon accents guide the user's intent.

## Colors

The palette is strictly dark to maintain an "Obsidian" aesthetic.
- **Pitch Black (#000000):** Used for the base canvas and primary backgrounds to provide infinite depth.
- **Deep Obsidian (#0A0A0A):** Used for glass panels and containers to create subtle contrast against the base.
- **Neon Cyan (#00F2FF):** The "Pulse" color. Used sparingly for critical CTAs, active states, and interactive hardware elements.
- **Text & Accents:** High-contrast white is used for primary readability, while a muted silver-gray is used for secondary information.

Colors are often applied with varying opacities to support the glassmorphism, creating "layers of shadow" rather than flat gray blocks.

## Typography

The typography strategy balances the bold authority of high fashion with the technical precision of a futuristic interface.
- **Headlines:** Use **Inter** with tight tracking and heavy weights. Large display type should feel monolithic and imposing.
- **Body:** **Inter** provides a clean, neutral canvas that doesn't distract from the visual assets.
- **Accents/Data:** **JetBrains Mono** is used for metadata, SKU numbers, prices, and technical specs. It should always be used for "Label Caps" to provide a rhythmic, utilitarian contrast to the organic flow of Inter.

## Layout & Spacing

This design system utilizes a **Fluid Grid** with generous negative space to emphasize luxury.
- **Desktop:** A 12-column grid with wide 64px margins. Content is often center-aligned or intentionally asymmetrical to mimic editorial lookbooks.
- **Mobile:** A 4-column grid. Margins shrink to 20px, and vertical spacing increases to keep the UI "breathable."
- **Rhythm:** Spacing follows an 8px base unit. Component internal padding should be generous (e.g., 24px or 32px) to prevent the glass panels from feeling cramped. 
- **Reflow:** On smaller screens, side-by-side product cards stack vertically, and the monospaced labels shift from inline to "above-item" positioning to maintain legibility.

## Elevation & Depth

Depth is achieved through the simulation of light passing through glass and atmospheric fog.
- **Base Layer:** Pure #000000.
- **Surface Layer:** Glass panels with a `backdrop-filter: blur(20px)` and a background color of `rgba(10, 10, 10, 0.6)`.
- **Border Tiers:** Surfaces are defined by 1px solid borders. Primary panels use a subtle white-to-transparent gradient border, while interactive or "active" panels use the Neon Cyan at 20% opacity.
- **Shadows:** No traditional drop shadows. Use "Glows"—a soft, 40px spread of Cyan with 10% opacity—underneath primary call-to-action buttons to simulate light emanating from the screen.

## Shapes

The shape language is sharp and precise. 
- **Standard Corners:** 4px (Soft) radius for a "precision-milled" feel. 
- **Interactive Elements:** Buttons and inputs use a strict 4px radius. Avoid pill shapes or circles, as they feel too "friendly" for this aesthetic.
- **Imagery:** Product images should have no border-radius (0px) to maintain a harsh, editorial luxury edge.

## Components

### Buttons
Primary buttons are high-contrast: White background with Black text. On hover, they develop a Neon Cyan outer glow and a 1px Cyan border. Secondary buttons are "Ghost" style: Transparent background, 1px border, and Monospaced text.

### Chips & Tags
Used for "Limited Edition" or "Sold Out" statuses. Styled using the Monospaced font with a light-gray border and no background.

### Input Fields
Strictly 1px bottom-border only or fully enclosed glass panels. Text labels are always Monospaced and uppercase. The cursor/caret should be Neon Cyan.

### Cards
Cards are the primary expression of glassmorphism. They feature a 20px backdrop blur, a 1px subtle top-to-bottom gradient border, and an image that occupies at least 70% of the card area.

### Progress Bars / Loaders
Ultra-thin (2px) Neon Cyan lines. Loading states should include a "scanning" animation—a vertical Cyan line passing over the glass panels.