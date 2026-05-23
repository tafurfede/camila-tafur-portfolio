# Camila Tafur Portfolio

## Project
Portfolio website for Camila Tafur — Architecture & Interior Design.
Domain: camilatafur.com

## Style Reference
ALWAYS read `STYLE_GUIDE.md` before making any design or UI decisions.
Key points:
- Bold monospace/slab headings, blue (#4FACD3) accent on numbers and lines
- White backgrounds, generous whitespace, editorial magazine layouts
- GSAP ScrollTrigger for all scroll animations (parallax, pinning, reveals)
- Lenis for smooth scrolling
- Dark sections only for full-bleed photography

## Tech Stack
- SvelteKit 2 + Svelte 5 (runes mode)
- Tailwind CSS 4 (via @tailwindcss/vite)
- GSAP + ScrollTrigger (scroll animations)
- Lenis (smooth scroll)
- svelte-motion (component animations)
- bits-ui + tailwind-variants (UI components)
- lucide-svelte (icons)
- Vercel deployment (adapter-vercel)

## Structure
- `src/routes/` — pages (home, about, projects, contact)
- `src/lib/components/` — reusable components
- `src/lib/assets/` — images, fonts
- `static/` — public static files (portfolio images, videos)

## Conventions
- Use Svelte 5 runes ($state, $derived, $effect) — no legacy stores
- TypeScript everywhere
- Tailwind utility classes, avoid custom CSS unless necessary
- Component files: PascalCase (e.g., ProjectCard.svelte)
- Keep animations performant: use transform/opacity only, will-change sparingly
