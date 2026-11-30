---
name: Obsidian Architectural Portfolio
colors:
  surface: '#0d1322'
  surface-dim: '#0d1322'
  surface-bright: '#33394a'
  surface-container-lowest: '#080e1d'
  surface-container-low: '#151b2b'
  surface-container: '#191f2f'
  surface-container-high: '#242a3a'
  surface-container-highest: '#2f3445'
  on-surface: '#dde2f8'
  on-surface-variant: '#c2c6d6'
  inverse-surface: '#dde2f8'
  inverse-on-surface: '#2a3040'
  outline: '#8c909f'
  outline-variant: '#424754'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e6a'
  primary-container: '#4d8eff'
  on-primary-container: '#00285d'
  inverse-primary: '#005ac2'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#2fd9f4'
  on-tertiary: '#00363e'
  tertiary-container: '#009fb4'
  on-tertiary-container: '#002f36'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#004395'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#a2eeff'
  tertiary-fixed-dim: '#2fd9f4'
  on-tertiary-fixed: '#001f25'
  on-tertiary-fixed-variant: '#004e5a'
  background: '#0d1322'
  on-background: '#dde2f8'
  surface-variant: '#2f3445'
typography:
  headline-xl:
    fontFamily: Geist
    fontSize: 56px
    fontWeight: '600'
    lineHeight: 64px
    letterSpacing: -0.03em
  headline-xl-mobile:
    fontFamily: Geist
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.025em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '500'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: Geist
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
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: -0.005em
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
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.08em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-lg: 2rem
  margin: 1.25rem
  margin-md: 2.5rem
  margin-lg: 4rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style
The brand personality embodies technical authority, architectural precision, and refined execution. Tailored for top-tier engineering leadership, international venture studios, and tech giants, the visual tone avoids gimmicks in favor of crisp systems-level clarity. 

The aesthetic sits at the intersection of **Technical Minimalism** and **Refined Glassmorphism**:
- Deep obsidian foundations reminiscent of developer-centric runtime environments.
- Structural hairline dividers, micro-grid backdrops, and schematic layouts that convey senior systems-level thinking.
- Electric sapphire and cyan highlights deployed with discipline—signaling status, runtime metrics, links, and high-priority interactions without visual fatigue.
- Restrained frosted glass overlays that create functional layering rather than decorative clutter.

## Colors
The palette is engineered specifically for deep dark mode, minimizing visual noise while optimizing contrast for complex technical deliverables and code samples.

- **Primary Canvas & Base Surfaces:** Deep obsidian (`#060913` to `#0B1120`) forms the foundation. Canvas elements never use pure black (`#000000`), maintaining depth and color fidelity under variable ambient lighting.
- **Surface Elevation:** Secondary cards and module panels rely on slate hues (`#111827`, `#1E293B`) with alpha transitions (`rgba(17, 24, 39, 0.7)` to `rgba(30, 41, 59, 0.6)`).
- **Accents:** Electric Sapphire (`#3B82F6`) provides focused primary affordances (CTA buttons, active tab indicators, commit points). Vibrant Cyan (`#06B6D4` / `#22D3EE`) serves as the architectural pulse, used for status indicators, active pipeline steps, metric callouts, and inline code links.
- **Borders & Rules:** Strict use of slate-800 (`#1E293B`) at 80% opacity or subtle semi-transparent white (`rgba(255, 255, 255, 0.08)`) to preserve structural clarity without overpowering content.
- **Text & Foreground:** Primary text renders in crisp ice white (`#F8FAFC`), secondary body text in muted cool slate (`#94A3B8`), and tertiary metadata/labels in slate (`#64748B`).

## Typography
Typography is treated as a core architectural asset. The combination balances technical density with readability:

- **Geist (Display & Headings):** Delivers clean geometry, precise horizontal metrics, and an unapologetically modern software aesthetic. Headlines command attention through tight letter-spacing and firm weights without feeling heavy.
- **Inter (Body & Content):** Selected for extended system write-ups, architecture breakdowns, and career summaries due to its tall x-height, neutral tone, and effortless multi-screen legibility.
- **JetBrains Mono (Code, Metrics, Chips, and Metadata):** Grounding technical elements—such as system latencies, commit hashes, tag indicators, and terminal demonstrations—in an authentic developer environment. Labels use upper or standard case with intentional tracking to provide schematic hierarchy.

## Layout & Spacing
The layout relies on a **12-column responsive fluid grid** bounded by an ultra-wide max container width of `1280px` to maintain strict visual alignment across high-resolution displays.

- **Breakpoints:** Mobile (`< 768px`), Tablet (`768px - 1024px`), Desktop (`> 1024px`).
- **Mobile Rules:** Grids collapse to a single or dual-column stream. Margins adjust down to `1.25rem` (`margin`), and internal card paddings scale from `space-lg` to `space-md` to preserve viewport efficiency.
- **Desktop Rules:** Complex multi-column arrangements allow technical project breakdowns to sit side-by-side with interactive architecture diagrams, code diffs, or benchmark telemetry.
- **Micro-Grid Backgrounds:** Primary sections incorporate an optional background SVG coordinate grid (subtle 32px or 64px repeat) masked with a radial gradient fade, echoing blueprint schematics without disrupting text legibility.

## Elevation & Depth
This design system avoids traditional drop shadows in favor of **structural illumination and ambient optical diffusion**:

- **Low-Contrast Hairlines:** Elevation levels are primarily demarcated using hairline borders (`1px solid rgba(30, 41, 59, 0.8)` or `rgba(255, 255, 255, 0.08)`).
- **Glassmorphic Tiers:**
  - *Tier 0 (Base Canvas):* `#060913` to `#0B1120`.
  - *Tier 1 (Cards, Code Blocks, Panels):* `rgba(17, 24, 39, 0.65)` with `backdrop-filter: blur(12px)`.
  - *Tier 2 (Modals, Dropdowns, Sticky Header):* `rgba(11, 17, 32, 0.85)` with `backdrop-filter: blur(16px)` and a subtle inset highlight border (`1px solid rgba(255, 255, 255, 0.12)`).
- **Electric Glow & Conic Accents:** Key interaction nodes (featured systems, active buttons, live deployment cards) feature an ambient radial or conic glow: `0 0 24px -4px rgba(59, 130, 246, 0.25)`. Active status tags utilize cyan ambient glows (`0 0 12px rgba(6, 182, 212, 0.4)`).

## Shapes
A soft geometric radius (`roundedness: 1`) reflects industrial engineering standards: deliberate, stable, and disciplined.

- **Micro-elements & Badges:** `4px` (`0.25rem`) border radius maintains a sharp, technical stamp look.
- **Cards, Code Containers, & Modules:** `8px` (`0.5rem`, `rounded-lg`) creates an architectural panel appearance without excessive consumer-app roundness.
- **Overlays & Dialogs:** `12px` (`0.75rem`, `rounded-xl`) for elevated overlays and major project previews.
- **Pills (Strict Exception):** Terminal status dots and live pulse indicators remain strictly round (`50%`), whereas category tags remain boxed with gentle 4px edges.

## Components

### Buttons
- **Primary:** Background in Electric Sapphire (`#3B82F6`), text in `#FFFFFF`, font `Inter` 500, `rounded` (4px). On hover: shifts toward Cyan tint (`#2563EB`) with a subtle sapphire backlight glow.
- **Secondary / Outline:** Background in `rgba(17, 24, 39, 0.6)`, border `1px solid rgba(30, 41, 59, 0.9)`, text in `#F8FAFC`. On hover: border transitions to `rgba(59, 130, 246, 0.5)` and text shifts to `#22D3EE`.
- **Ghost / Code Action:** Monospace font (`JetBrains Mono`), transparent background, slate text (`#94A3B8`). On hover: text turns `#F8FAFC` with a background fill of `rgba(30, 41, 59, 0.4)`.

### Chips & Badges
- Built using `JetBrains Mono` at `label-sm` or `label-md`.
- Encased in a `1px` border of `rgba(30, 41, 59, 0.9)` with a tinted background (`rgba(17, 24, 39, 0.5)`).
- Tech stack chips (e.g., `Kubernetes`, `Go`, `TypeScript`, `Distributed Systems`) feature a subtle left-side dot indicator colored in sapphire or cyan.

### Cards & Project Showcases
- Surface: Glassmorphic slate (`rgba(17, 24, 39, 0.6)`), border `1px solid rgba(30, 41, 59, 0.8)`.
- Internal Layout: Card headers include a monospace breadcrumb path (e.g., `projects/engine/core.go`) or timestamp, a bold `headline-sm` title, structured metadata bullet metrics, and interactive link anchors.
- Interactive state: Gentle vertical translation (`translate-y(-2px)`) accompanied by border illumination (`rgba(59, 130, 246, 0.4)`).

### Input Fields & Search Bars
- Used for interactive demo toggles, repository filtering, or contact terminal prompts.
- Background: `#0B1120`, border `1px solid #1E293B`, text `#F8FAFC`, placeholder `#64748B`.
- Focused state: Hairline border glows `#3B82F6` with an inner ring shadow of `0 0 0 1px #3B82F6`. Monospaced helper hints embedded inside the field right-hand edge (e.g., `⌘K`).

### Architectural Diagram Modules
- Dedicated container for flowcharts, topology maps, and pipeline sequences.
- Styled with embedded SVG node boxes, slate hairline interconnect paths, and animated cyan data-flow packets (`@keyframes flow`).
- Node containers share card styling with an added inset glow to denote active execution nodes.

### Code & Benchmark Blocks
- Integrated terminal framing featuring simulated traffic light control dots (`#EF4444`, `#F59E0B`, `#10B981`) or simple tabbed file names (`JetBrains Mono`).
- Code syntax highlighting: Base text in slate ice (`#E2E8F0`), keywords in electric sapphire (`#60A5FA`), strings in emerald (`#34D399`), and function declarations in vibrant cyan (`#22D3EE`).