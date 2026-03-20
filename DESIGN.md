# Design System Document: The Editorial Developer

This design system is a comprehensive framework for creating a high-end, front-end developer portfolio. It moves beyond standard "template" aesthetics to embrace a "High-End Editorial" experience, characterized by intentional asymmetry, tonal depth, and sophisticated whitespace.

## 1. Overview & Creative North Star: "The Digital Curator"

The Creative North Star for this system is **The Digital Curator**. Unlike a standard portfolio that merely lists projects, this system treats code and design as fine art. We reject the "boxed-in" look of traditional grids in favor of an editorial layout that feels curated, breathable, and human-centric.

By leveraging significant contrast between the **Manrope** display faces and **Inter** body text, we create an authoritative yet approachable voice. The layout should feel like a high-end physical magazine: expensive, intentional, and quiet.

---

## 2. Colors & Tonal Architecture

We utilize a sophisticated palette of deep charcoals and crisp off-whites, punctuated by a vibrant Indigo (`primary: #3525cd`) that signifies technical precision.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Structural boundaries must be defined solely through background color shifts. For example, a `surface-container-low` section sitting on a `surface` background creates a "soft edge" that feels more premium than a hard line.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine cotton paper.
- **Base Layer:** `surface` (#fcf9f8)
- **Secondary Sectioning:** `surface-container-low` (#f6f3f2)
- **Floating Cards/Elements:** `surface-container-lowest` (#ffffff) for maximum "pop" or `surface-container-high` (#ebe7e7) for recessed depth.

### The "Glass & Gradient" Rule
To elevate the "Modern" requirement, use Glassmorphism for floating navigation or overlays. Use `surface` at 80% opacity with a `20px` backdrop-blur. 
- **Signature Texture:** For primary CTAs, use a subtle linear gradient from `primary` (#3525cd) to `primary_container` (#4f46e5) at a 135-degree angle. This adds "soul" and prevents the flat, default look.

---

## 3. Typography: The Editorial Voice

Hierarchy is established through a dramatic scale shift between the humanist Manrope and the functional Inter.

*   **Display (Manrope):** Use `display-lg` (3.5rem) for hero statements. Tighten letter-spacing to `-0.02em` for an authoritative, "tucked" look.
*   **Headlines (Manrope):** `headline-md` (1.75rem) serves as the primary anchor for project titles. Use semi-bold weights to command attention.
*   **Body (Inter):** `body-lg` (1rem) is the workhorse. Increase line-height to `1.6` to ensure the "human-friendly" readability requirement is met.
*   **Labels (Inter):** `label-md` (0.75rem) should always be in All-Caps with `0.05em` letter-spacing to act as "meta-data" accents.

---

## 4. Elevation & Depth

We achieve hierarchy through **Tonal Layering** rather than heavy shadows or structural lines.

*   **The Layering Principle:** Place a `surface-container-lowest` card on a `surface-container-low` section. This creates a soft, natural lift that mimics natural light hitting paper.
*   **Ambient Shadows:** If a floating effect is required (e.g., a "Back to Top" button), use a shadow with a blur of `32px` at `4%` opacity. The shadow color must be a tinted version of `on-surface` (#1c1b1b), never pure black.
*   **The "Ghost Border" Fallback:** If containment is strictly required for accessibility, use the `outline_variant` token at **15% opacity**. High-contrast, 100% opaque borders are strictly forbidden.
*   **Glassmorphism:** Use for persistent headers. It allows the rich content colors to bleed through, making the layout feel integrated rather than "pasted on."

---

## 5. Components

### Buttons
*   **Primary:** Indigo gradient (`primary` to `primary_container`), `md` roundedness (0.75rem), white text. No shadow; use a subtle scale-up (1.02x) on hover.
*   **Secondary:** `surface-container-high` background with `on-surface` text. 
*   **Tertiary:** Text-only with a `3px` underline in `primary` that expands on hover.

### Cards & Projects
*   **Layout:** Forbid divider lines. Use `spacing-8` (2.75rem) of vertical whitespace to separate project details.
*   **Image Containers:** Use `lg` roundedness (1rem). Images should have a subtle `0.5px` ghost border to define edges against light backgrounds.

### Inputs & Forms
*   **Style:** Minimalist. No background color; only a bottom "Ghost Border" that transitions to a `2px` `primary` indigo line on focus.
*   **Labels:** Use `label-md` floating above the input.

### Code Snippets (Developer Specific)
*   **Container:** Use `inverse_surface` (#313030) with `on_surface_variant` (#464555) for comments. This provides a high-contrast "pro" feel that stands out from the "human-friendly" light surfaces.

---

## 6. Do's and Don'ts

### Do
*   **Do** use asymmetrical margins. A project description might be offset by `spacing-12` (4rem) to create visual interest.
*   **Do** embrace "White Space as a Feature." If a section feels crowded, increase the spacing to `spacing-20` (7rem).
*   **Do** use `primary_fixed_dim` for subtle highlights in technical lists to keep the "Indigo" theme sophisticated.

### Don't
*   **Don't** use 1px solid borders to separate sections. Use background color shifts.
*   **Don't** use standard "drop shadows." Use Tonal Layering or Ambient Shadows (low opacity, high blur).
*   **Don't** center-align everything. Left-aligned editorial layouts feel more professional and intentional for a developer portfolio.
*   **Don't** use pure black (#000). Use `on_surface` (#1c1b1b) for a softer, more "human" reading experience.