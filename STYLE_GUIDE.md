# Camila Tafur Portfolio — Style Guide

Reference this file before any design or development decision.

---

## Who

**Camila Tafur** — Architecture & Interior Design student from Costa Rica.
- Studied Interior Design at Istituto Marangoni, Milan (2022–2023)
- Currently studying Architecture at Universidad Europea de Madrid (2023–2028)
- Professional experience at WR Arquitectos (Costa Rica) and Constructora Diseño Urbano
- Skills: AutoCAD, Rhino 3D, Grasshopper, 3D Max, Photoshop, InDesign, Illustrator, Midjourney AI
- Languages: Spanish (native), English (fluent)
- Contact: camitafur7@gmail.com | +34 672234591

---

## Typography

### Headings
- **Style:** Bold, uppercase, monospace/slab-serif — heavy, architectural weight
- **Treatment:** Project numbers in accent blue ("01."), project names in black
- **Sizes:** Oversized for hero/section titles. "CAMILA" and "TAFUR" rendered as giant vertical/horizontal display type
- **Hierarchy pattern:** Number (blue) + Title (black slab) + Subtitle (light weight, smaller)

### Body Text
- Clean, monospace feel for descriptions — left-aligned, narrow column width (~40ch)
- Small, readable, understated — the images do the talking

### Font Recommendations (web)
- Headings: `"Space Mono"`, `"IBM Plex Mono"`, or `"JetBrains Mono"` — bold weight
- Body: `"Inter"`, `"DM Sans"`, or `"IBM Plex Sans"` — regular weight
- Display/hero: Consider `"Bebas Neue"` or `"Oswald"` for the giant CAMILA TAFUR treatment

---

## Color Palette

| Role | Color | Hex | Usage |
|------|-------|-----|-------|
| Background | White | `#FFFFFF` | Primary canvas |
| Text | Black | `#1A1A1A` | Headings, body |
| Accent | Sky Blue | `#4FACD3` | Project numbers, underlines, hover states, links |
| Dark BG | Charcoal | `#1E1E1E` | Model photography backgrounds, dark sections |
| Muted | Light Gray | `#F5F5F5` | Section dividers, subtle backgrounds |
| Secondary | Warm Gray | `#E8E4E0` | Neutral tones matching architectural models |

### Rules
- Blue is ONLY for accents — numbers, lines, interactive elements
- Never use blue as a background
- White space is a design element — embrace it generously
- Dark sections only for full-bleed photography/renders

---

## Layout Principles

### Grid
- Editorial, magazine-style asymmetric layouts
- Text blocks narrow (left), images wide (right) — or vice versa
- Generous whitespace between sections
- Full-bleed images for renders and models

### Content Pattern (per project)
1. Large project number + title (hero)
2. Brief description paragraph (narrow column)
3. Process visuals: sketches, models, inspiration boards
4. Technical drawings: plans, sections, elevations
5. Final renders / photographs

### Scroll Behavior
- Smooth scroll with Lenis
- GSAP ScrollTrigger for:
  - Parallax image reveals
  - Pinned project hero sections
  - Horizontal scroll galleries for technical drawings
  - Text fade-in/slide-up on scroll
  - Image scale-up reveals (from 80% to 100%)
- Video transitions between projects (Higgsfield-generated)

---

## Visual Identity

### Photography Style
- Architectural models on dark backgrounds (dramatic lighting)
- Renders: realistic, nature-heavy, warm tones
- Collages: mixed-media, hand-drawn + digital + photography
- Plans/sections: clean line drawings, minimal annotation

### Signature Elements
- Circled/hand-drawn annotations on titles (like "Courtyards" circled in blue)
- Blue underlines beneath numbered headings
- Vertical text ("CONTENT", "CAMILA") as design elements
- Strong contrast: black type on white, or white type on dark renders

---

## Projects (7 main)

| # | Title | Category | Key Visuals |
|---|-------|----------|-------------|
| 01 | Cantilevered Courtyards | Residential (academic) | Physical models, plans, sections |
| 02 | Filling the Gap | Refugee shelter (competition) | Collages, nature illustrations, construction details |
| 03 | The Trees Memorial | Learning center (academic) | Shadow studies, topography models, landscape renders |
| 04 | The Interior Forest | Urban redensification (academic) | Urban plans, dwelling layouts, courtyard sections |
| 05 | Casa Valle del Sol | Residential (professional) | Professional renders, floor plans, material palettes |
| 06 | Retail Store (Moschino) | Interior design (academic) | Mood boards, floor plans, interior renders |
| 07 | Tropical Restaurant | Interior design (academic) | Collages, floor plans, section renders |

### Additional Projects (from portfolio folder)
- Through the Wire — Astronomical Observatory
- Study Area Design
- Interior Design (Bar)
- Redensifying Madrid (expanded)

---

## Website Pages

1. **Home** — Full-screen hero with her name, scroll-driven project previews
2. **Projects** — Index grid or list, links to individual project pages
3. **Project Detail** — Deep-dive per project with all visuals and descriptions
4. **About** — Bio, photo, skills, education, experience
5. **Contact** — Simple email/phone, possibly a form

---

## Motion & Animation Guidelines

- **Entrance:** Elements fade up (translateY: 40px -> 0, opacity: 0 -> 1) with 0.6s ease-out
- **Parallax:** Background images move at 0.3x scroll speed
- **Image reveal:** Clip-path or scale from center on scroll
- **Text:** Characters or words stagger in for hero headings (0.03s per char)
- **Page transitions:** Smooth crossfade between routes
- **Hover:** Images subtle scale (1.02), blue accent appears on project cards
- **Cursor:** Consider custom cursor on desktop

---

## Tech Stack

| Layer | Tool | Version |
|-------|------|---------|
| Framework | SvelteKit 2 + Svelte 5 (runes) | Latest |
| Styling | Tailwind CSS 4 | Latest |
| Scroll | GSAP + ScrollTrigger | ^3.15 |
| Smooth scroll | Lenis | ^1.3 |
| Motion | svelte-motion | ^0.12 |
| Icons | lucide-svelte | ^1.0 |
| UI | bits-ui + tailwind-variants | Latest |
| Deploy | Vercel (adapter-vercel) | Latest |
| Video | Higgsfield (generated transitions) | — |
