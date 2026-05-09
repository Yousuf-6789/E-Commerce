---
name: E-Commerce Excellence
colors:
  surface: '#f9f9ff'
  surface-dim: '#cfdaf1'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d8e3fa'
  on-surface: '#111c2c'
  on-surface-variant: '#44474c'
  inverse-surface: '#263142'
  inverse-on-surface: '#ebf1ff'
  outline: '#74777d'
  outline-variant: '#c4c6cd'
  surface-tint: '#4f6073'
  primary: '#041627'
  on-primary: '#ffffff'
  primary-container: '#1a2b3c'
  on-primary-container: '#8192a7'
  inverse-primary: '#b7c8de'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#131617'
  on-tertiary: '#ffffff'
  tertiary-container: '#272a2b'
  on-tertiary-container: '#8f9192'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4fb'
  primary-fixed-dim: '#b7c8de'
  on-primary-fixed: '#0b1d2d'
  on-primary-fixed-variant: '#38485a'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#e1e3e4'
  tertiary-fixed-dim: '#c5c7c8'
  on-tertiary-fixed: '#191c1d'
  on-tertiary-fixed-variant: '#454748'
  background: '#f9f9ff'
  on-background: '#111c2c'
  surface-variant: '#d8e3fa'
typography:
  display-lg:
    fontFamily: Libre Caslon Text
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.01em
  display-lg-mobile:
    fontFamily: Libre Caslon Text
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Libre Caslon Text
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Libre Caslon Text
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  section-gap: 80px
---

## Brand & Style

This design system is built on the pillars of **Trust, Elegance, and Modernity**. It targets a discerning consumer base that values quality over quantity. The brand personality is "The Modern Artisan"—authoritative yet accessible, combining the heritage feel of traditional luxury with the efficiency of modern e-commerce.

The design style follows a **Modern Corporate** aesthetic with a lean toward **Minimalism**. It prioritizes high-quality photography and generous white space over heavy UI decoration. Visual interest is generated through the juxtaposition of sharp serif typography against soft, rounded UI elements, creating a balanced tension between classic and contemporary styles.

## Colors

The palette is anchored by **Sophisticated Navy (#1A2B3C)**, used for primary navigation, headings, and high-impact UI elements to establish immediate trust and authority. **Warm Gold (#D4AF37)** is reserved strictly for Call to Action (CTA) elements and key accents, ensuring they draw the eye without overwhelming the layout.

Backgrounds are kept **Crisp White (#FFFFFF)** to provide a neutral stage for product imagery. A subtle off-white is used for section containers to create soft contrast, while neutral grays handle secondary body text and metadata to maintain a clear visual hierarchy.

## Typography

This design system utilizes a high-contrast typographic pairing. **Libre Caslon Text** provides a scholarly and premium feel for all headings, emphasizing the brand's heritage. **Hanken Grotesk** is used for all functional text, ensuring high legibility across product descriptions, specifications, and interface labels.

Headings should use substantial line height to maintain an airy, editorial feel. Labels and buttons use a slightly heavier weight of the sans-serif to ensure they remain functional and distinct within the layout.

## Layout & Spacing

The design system employs a **Fixed Grid** model for desktop, centered within the viewport at 1280px. A 12-column system is used with generous 24px gutters to allow the content to breathe.

- **Mobile:** 4-column grid with 16px margins. Content flows vertically.
- **Tablet:** 8-column grid with 24px margins.
- **Desktop:** 12-column grid with 40px margins. 

Spacing rhythm follows a base-8 increment. Generous vertical padding between sections (80px+) is encouraged to reinforce the minimal and premium aesthetic, preventing the interface from feeling "cramped" or "discount-oriented."

## Elevation & Depth

This design system avoids heavy drop shadows, opting instead for **Tonal Layers** and **Soft Ambient Depth**. 

- **Level 0 (Base):** Crisp white background.
- **Level 1 (Cards/Containers):** Subtle off-white (#F8F9FA) backgrounds or a 1px border in a very light neutral gray (#E2E8F0).
- **Level 2 (Interactive):** When hovered, cards and buttons may utilize a very soft, highly diffused shadow (0px 10px 30px rgba(26, 43, 60, 0.05)) to suggest lift.

Depth is primarily signaled through color shifts and generous padding rather than physical metaphors.

## Shapes

The shape language is defined by **Rounded (Level 2)** corners. This decision softens the formal nature of the Navy and Serif typography, making the e-commerce experience feel more approachable and user-friendly.

- **Buttons:** 0.5rem (8px) radius.
- **Product Cards:** 1rem (16px) radius for the container, with image corners nested inside matching the same curve.
- **Inputs:** 0.5rem (8px) radius.

## Components

### Buttons
Primary buttons use the Warm Gold background with White or Navy text. They should feature generous horizontal padding (min 24px) to feel substantial. Secondary buttons use a Navy outline or a simple text link with a gold underline on hover.

### Cards
Product cards are the core component. They must feature high-quality photography with no borders around the image itself. The text information (Price, Title) is placed below the image with significant white space.

### Input Fields
Inputs are clean with a 1px light gray border. Upon focus, the border transitions to Navy. Error states are handled with a muted red, never clashing with the primary Gold accent.

### Navigation
The navigation bar is minimal, using Navy for the primary logo and text. It should feel "sticky" with a slight blur effect or a very subtle bottom border to separate it from the content.

### Additional Components
- **Promo Banners:** Use full-bleed Navy backgrounds with Gold text for high-priority sales.
- **Breadcrumbs:** Small-scale Sans-Serif labels to provide clear pathfinding without distracting from product imagery.