# Design System — Atlas Construction

## Rationale
Grounded in the construction world. The palette is the site itself (concrete grey, hi-vis safety orange, barrier tape) and the signature divider is hazard stripe — the one visual everyone associates with an active build, used as the site's material.

## Palette (7 vars)
| Token | Value | Use |
|---|---|---|
| `--paper` | `#eaebe7` | Warm concrete background |
| `--mist` | `#dfe0d9` | Raised surfaces, icon tiles, work section |
| `--line` | `#c8cac0` | Hairlines |
| `--ink` | `#20222a` | Body text |
| `--night` | `#16181f` | Dark sections (why/footer) |
| `--orange` | `#e4572e` | Safety-orange accent, interactive |
| `--orange-deep` | `#c0401a` | Hover / secondary accent |
| `--muted` | `#5c6069` | Secondary text |

Accent (safety orange) on interactive elements only. Dark sections use the ink-on-night scheme with an orange edge.

## Typography
- Display: **Archivo** (700/800/900) — headings, brand, stat numbers
- Body: **Public Sans** (400/500/600/700)
- Heading scale: `h2 = clamp(1.8rem, 3.4vw, 2.6rem)`; hero `clamp(2.4rem, 5.6vw, 4.1rem)`
- Body: `1rem`, line-height `1.62`

## Signature elements
1. **Hazard-stripe divider** — 14px `repeating-linear-gradient(45deg, orange 0 20px, night 20px 40px)`; under the hero, top of hero photo, bottom of why photo. Barrier-tape motif = the site's one signature.
2. **Brand mark** — dark square with orange grid "frame" (structure/site-plan motif).
3. **Hero photo** carries a hazard edge rather than a decorative frame.

## Layout
- Max-width 1180px, auto margins
- Section padding `clamp(4rem, 8vw, 6.5rem)` symmetric
- Breakpoints exactly **1024 / 900 / 600** (grids collapse 3→2→1)
- Mobile sticky call bar ≤900px

## Motion
- Scroll reveals: IntersectionObserver, 0.6s `cubic-bezier(.22,1,.36,1)`, transform+opacity only
- Card hover: `translateY(-4px)` 0.25s; gallery image zoom `scale(1.045)` 0.6s; counters on eased step
- `prefers-reduced-motion` disables reveals, hover transforms, gallery zoom

## A11y
- Skip link, `:focus-visible` orange outlines, labelled form fields, `aria-expanded` nav
- `prefers-reduced-motion` throughout

## To replace at go-live
- Counter "20/250/100" → real years/jobs; review names → real; coverage chips → confirmed list
- Form handler is demo (success message) → wire Web3Forms/Formspree
- Gallery photos → real site photos
