---
name: KendraOps Modern Heritage
colors:
  surface: '#fef9f2'
  surface-dim: '#ded9d3'
  surface-bright: '#fef9f2'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f8f3ec'
  surface-container: '#f2ede6'
  surface-container-high: '#ece7e1'
  surface-container-highest: '#e6e2db'
  on-surface: '#1d1c18'
  on-surface-variant: '#534434'
  inverse-surface: '#32302c'
  inverse-on-surface: '#f5f0e9'
  outline: '#867461'
  outline-variant: '#d8c3ad'
  surface-tint: '#855300'
  primary: '#855300'
  on-primary: '#ffffff'
  primary-container: '#f59e0b'
  on-primary-container: '#613b00'
  inverse-primary: '#ffb95f'
  secondary: '#5654a8'
  on-secondary: '#ffffff'
  secondary-container: '#a7a5ff'
  on-secondary-container: '#393689'
  tertiary: '#b02d29'
  on-tertiary: '#ffffff'
  tertiary-container: '#ff9389'
  on-tertiary-container: '#8a0d12'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffddb8'
  primary-fixed-dim: '#ffb95f'
  on-primary-fixed: '#2a1700'
  on-primary-fixed-variant: '#653e00'
  secondary-fixed: '#e2dfff'
  secondary-fixed-dim: '#c3c0ff'
  on-secondary-fixed: '#100563'
  on-secondary-fixed-variant: '#3e3c8f'
  tertiary-fixed: '#ffdad6'
  tertiary-fixed-dim: '#ffb4ac'
  on-tertiary-fixed: '#410002'
  on-tertiary-fixed-variant: '#8e1214'
  background: '#fef9f2'
  on-background: '#1d1c18'
  surface-variant: '#e6e2db'
typography:
  h1:
    fontFamily: Manrope
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  button:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '600'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 24px
  margin: 32px
  max_width: 1440px
---

## Brand & Style

The brand personality is **Centralized, Professional, Culturally Inspired, and Operationally Robust**. This design system balances the high-velocity requirements of a SaaS operations portal with the warmth and geometric intricacy of contemporary Indian design. 

The visual style is a sophisticated **Corporate Modern** approach infused with **Minimalist** clarity. It avoids clichéd motifs, instead using color theory and structural rhythm to evoke a "Modern Indian" aesthetic. The interface should feel like a premium, well-organized workspace—grounded and dependable, yet vibrant enough to inspire action. The target audience consists of operations managers and business leaders who require a single source of truth that feels both technologically advanced and human-centric.

## Colors

The palette is anchored by **Marigold (#F59E0B)**, a color signifying prosperity and energy, used exclusively for primary actions and key highlights. This is balanced by **Deep Indigo (#312E81)**, which provides the "Operational Robustness" and professional grounding required for a SaaS environment.

To ensure the "Indian vibes" are felt without overwhelming the user, we utilize **Warm Neutrals** for the background surfaces. Instead of stark white, the system uses a very light cream (#FDF8F1), which reduces eye strain and adds a premium, paper-like quality to the interface. Success states should utilize a deep Teal, while errors leverage a muted Crimson (#991B1B) to maintain a cohesive, rich tonal range.

## Typography

This design system utilizes a dual-font strategy. **Manrope** is used for headlines to provide a modern, geometric, and slightly more expressive feel that aligns with the brand's "Culturally Inspired" pillar. **Inter** is the workhorse for body copy and data-heavy tables, chosen for its exceptional legibility and neutral, systematic tone.

Text hierarchy is strictly maintained to ensure "Centralized" clarity. Indigo is the default color for headings to provide strong visual anchoring, while a slightly lightened Charcoal is used for body text to ensure readability against the warm neutral backgrounds.

## Layout & Spacing

The design system employs a **Fixed Grid** philosophy for dashboard views to maintain a sense of order and "Robustness." A standard 12-column grid is used for desktop layouts, with a 24px gutter to allow the content significant breathing room.

Spacing follows a strict 4px soft-grid scale. Larger increments (40px+) should be used to separate major operational sections, while smaller increments (16px) should be used within cards and data clusters. This rhythm creates a predictable, professional cadence throughout the portal.

## Elevation & Depth

Visual hierarchy is established using **Tonal Layers** combined with **Ambient Shadows**. Surfaces are tiered to represent different levels of operational focus:
- **Level 0 (Background):** The warmest neutral (#FDF8F1).
- **Level 1 (Cards/Containers):** Pure white surfaces to make data pop.
- **Level 2 (Modals/Overlays):** Pure white with a distinctive soft shadow.

Shadows are not black; they are tinted with a hint of Indigo to maintain color harmony. They should feel diffused and natural—avoiding harsh edges to reflect the "Professional" and "Modern" aesthetic. Subtle, low-opacity borders in a slightly darker neutral (#E5E7EB) may be used on Level 1 cards to provide structure without adding visual noise.

## Shapes

The shape language uses **Rounded (Medium)** corners to strike a balance between friendly approachability and corporate precision. A base radius of 8px (0.5rem) is applied to buttons, input fields, and small components. 

Larger containers, such as dashboard cards and modals, utilize a 16px (1rem) radius. This softening of the geometry helps humanize the "Operationally Robust" data, making the portal feel more like a modern service and less like a legacy tool. Iconography should follow this language, utilizing consistent stroke weights and slightly rounded terminals.

## Components

- **Buttons:** Primary buttons use the Marigold background with white text for maximum "Action" visibility. Secondary buttons use an Indigo outline or ghost style. All buttons feature an 8px corner radius.
- **Inputs:** Fields use a white background with a subtle 1px border in a mid-tone neutral. On focus, the border transitions to Marigold with a soft glow (2px spread).
- **Cards:** White surfaces with 16px rounded corners and a very soft, Indigo-tinted shadow. Use consistent internal padding (24px).
- **Chips/Badges:** Used for status indicators. Use high-chroma versions of the palette (e.g., Marigold for "Pending", Indigo for "Archived") with 40% opacity backgrounds to keep text legible.
- **Lists & Tables:** Rows should have subtle hover states (Warm Neutral). Use Inter at 14px for table data to maximize information density while maintaining readability.
- **Navigation:** A vertical side-rail using the Deep Indigo as the background. Active states are indicated by a Marigold vertical "accent" bar on the left edge of the menu item.
- **Data Visualizations:** Charts should utilize a palette of Saffron, Indigo, Teal, and Terracotta to maintain the "Indian Vibes" across complex analytical views.