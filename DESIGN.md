---
name: Glacier
colors:
  surface: '#081326'
  surface-dim: '#081326'
  surface-bright: '#2f394e'
  surface-container-lowest: '#040e21'
  surface-container-low: '#111b2f'
  surface-container: '#151f33'
  surface-container-high: '#202a3e'
  surface-container-highest: '#2b354a'
  on-surface: '#d8e2fd'
  on-surface-variant: '#bec8ce'
  inverse-surface: '#d8e2fd'
  inverse-on-surface: '#263045'
  outline: '#899298'
  outline-variant: '#3f484e'
  surface-tint: '#7bd1fa'
  primary: '#c5eaff'
  on-primary: '#003547'
  primary-container: '#7dd3fc'
  on-primary-container: '#005b78'
  inverse-primary: '#006686'
  secondary: '#a0cde5'
  on-secondary: '#003548'
  secondary-container: '#1f4e63'
  on-secondary-container: '#92bed7'
  tertiary: '#f1ddff'
  on-tertiary: '#411e65'
  tertiary-container: '#ddbaff'
  on-tertiary-container: '#66438b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#c0e8ff'
  primary-fixed-dim: '#7bd1fa'
  on-primary-fixed: '#001e2b'
  on-primary-fixed-variant: '#004d66'
  secondary-fixed: '#c0e8ff'
  secondary-fixed-dim: '#a0cde5'
  on-secondary-fixed: '#001e2b'
  on-secondary-fixed-variant: '#1c4c60'
  tertiary-fixed: '#f0dbff'
  tertiary-fixed-dim: '#dcb8ff'
  on-tertiary-fixed: '#2b024f'
  on-tertiary-fixed-variant: '#59367d'
  background: '#081326'
  on-background: '#d8e2fd'
  surface-variant: '#2b354a'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: '600'
    lineHeight: 64px
    letterSpacing: -0.03em
  headline-xl-mobile:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
    letterSpacing: -0.015em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: -0.01em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2rem
---

## Brand & Style
The design system embraces a **Modern & Vibrant** aesthetic tailored for a dark color mode environment. It evokes a sense of clarity, efficiency, and high-tech sophistication, using crisp contrast and luminous accents to guide the user's attention.

## Colors
The Glacier palette combines deep navy surfaces (`#081326`) with crisp cyan accents (`#7dd3fc`), cool secondary tones (`#a0cde5`), and soft lavender highlights (`#f1ddff`).

## Typography
**Inter** is used across headlines, body text, and labels for a legible, modern voice. **JetBrains Mono** is reserved for code-like identifiers and technical readouts.

## Layout & Spacing
The responsive fluid grid uses a `1rem` gutter and `1.5rem` outer margin. Spacing tokens from `space-xs` through `space-xl` maintain a consistent rhythm across device sizes.

## Elevation & Depth
This design system avoids traditional drop shadows in favor of **structural illumination and ambient optical diffusion**:

- **Low-Contrast Hairlines:** Elevation levels use subtle blue-gray outlines (`#3f484e`) and low-contrast surface layering.
- **Glassmorphic Tiers:**
  - *Tier 0 (Base Canvas):* `#081326`.
  - *Tier 1 (Cards and Panels):* `#111b2f` and `#151f33`.
  - *Tier 2 (Raised Surfaces):* `#202a3e` and `#2b354a`.
- **Cyan Accents:** Primary controls and active states use `#7dd3fc`, with `#7bd1fa` for softer ambient highlights.

## Shapes
A consistent radius scale softens the interface while keeping controls and panels structured.

- **Small Elements:** `4px` (`0.25rem`).
- **Default Controls:** `8px` (`0.5rem`).
- **Cards and Dialogs:** `12px` to `24px` (`0.75rem` to `1.5rem`).
- **Pills (Strict Exception):** Terminal status dots and live pulse indicators remain strictly round (`50%`), whereas category tags remain boxed with gentle 4px edges.

## Components

### Buttons
- **Primary:** Background in cyan (`#7dd3fc`), text in `#005b78`, font `Inter` 500, `rounded` (8px). On hover: shifts toward pale blue (`#c5eaff`) with a subtle cyan backlight glow.
- **Secondary / Outline:** Background in `rgba(21, 31, 51, 0.6)`, border `1px solid rgba(63, 72, 78, 0.9)`, text in `#d8e2fd`. On hover: border transitions to `rgba(125, 211, 252, 0.5)` and text shifts to `#c5eaff`.
- **Ghost / Code Action:** Monospace font (`JetBrains Mono`), transparent background, muted blue-gray text (`#bec8ce`). On hover: text turns `#d8e2fd` with a background fill of `rgba(32, 42, 62, 0.4)`.

### Chips & Badges
- Built using `Inter` at `label-sm` or `label-md`.
- Encased in a `1px` border of `rgba(63, 72, 78, 0.9)` with a tinted background (`rgba(21, 31, 51, 0.5)`).
- Tech stack chips (e.g., `Kubernetes`, `Go`, `TypeScript`, `Distributed Systems`) feature a subtle left-side dot indicator colored in cyan or pale blue.

### Cards & Project Showcases
- Surface: Glassmorphic navy (`rgba(21, 31, 51, 0.6)`), border `1px solid rgba(63, 72, 78, 0.8)`.
- Internal Layout: Card headers include a monospace breadcrumb path (e.g., `projects/engine/core.go`) or timestamp, a bold `headline-sm` title, structured metadata bullet metrics, and interactive link anchors.
- Interactive state: Gentle vertical translation (`translate-y(-2px)`) accompanied by border illumination (`rgba(125, 211, 252, 0.4)`).

### Input Fields & Search Bars
- Used for interactive demo toggles, repository filtering, or contact terminal prompts.
- Background: `#081326`, border `1px solid #3f484e`, text `#d8e2fd`, placeholder `#899298`.
- Focused state: Hairline border glows `#7dd3fc` with an inner ring shadow of `0 0 0 1px #7dd3fc`. Monospaced helper hints embedded inside the field right-hand edge (e.g., `⌘K`).

### Architectural Diagram Modules
- Dedicated container for flowcharts, topology maps, and pipeline sequences.
- Styled with embedded SVG node boxes, blue-gray hairline interconnect paths, and animated cyan data-flow packets.
- Node containers share card styling with an added inset glow to denote active execution nodes.

### Code & Benchmark Blocks
- Integrated terminal framing featuring simulated traffic light control dots (`#EF4444`, `#F59E0B`, `#7dd3fc`) or simple tabbed file names (`JetBrains Mono`).
- Code syntax highlighting: Base text in cool white (`#d8e2fd`), keywords in pale blue (`#c5eaff`), strings in cool blue (`#a0cde5`), and function declarations in lavender (`#f1ddff`).