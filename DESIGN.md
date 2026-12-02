---
name: Sixty Years of Thilakasiri
colors:
  surface-canvas: '#fdf9f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3ed'
  surface-container: '#f1ede7'
  surface-darkroom: 'rgba(22, 20, 19, 0.94)'
  primary: '#99462a'
  primary-container: '#d97757'
  secondary: '#7d562d'
  secondary-container: '#ffca98'
  tertiary: '#7d5546'
  tertiary-container: '#b68776'
  outline-hairline: '#dbc1b9'
  on-surface-espresso: '#1c1c18'
  on-surface-umber: '#55433d'
  on-surface-muted: '#88726c'
  washi-terracotta: 'rgba(217, 119, 87, 0.45)'
  washi-gold: 'rgba(255, 202, 152, 0.65)'
  darkroom-corner: '#2c2724'
typography:
  display-hero:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Newsreader
    fontSize: 19px
    fontWeight: '400'
    lineHeight: 32px
  body-md:
    fontFamily: Newsreader
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 28px
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.12em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.06em
  script:
    fontFamily: Caveat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 28px
  sinhala:
    fontFamily: Noto Serif Sinhala
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 1.85
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-desktop: 2rem
  margin: 1.25rem
  margin-desktop: 3rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

# Design System Specification: Sixty Years of Thilakasiri — Polaroid Scrapbook Keepsake

## 1. Project Identity & Metadata

- **Site title**: `Sixty Years of Thilakasiri` — a private, multi-generational family keepsake marking Thilakasiri's (Thilak's) 60th birthday, framed as an archival heirloom album spanning six decades (1966–2026).
- **Positioning**: warm editorial scrapbook — tactile paper, washi tape, and darkroom photographic metaphors rather than a cold app shell.
- **Metadata** (`src/app/layout.tsx`): a root `metadata` export sets `title` and `description`. There is **no explicit `openGraph` object** — Next.js derives Open Graph / Twitter card tags from `title` + `description` automatically.
  - `title`: `Sixty Years of Thilakasiri`
  - `description`: `A private family keepsake celebrating sixty years of wisdom, love, and memories — 24 letters and 22 archival snapshots.`
  - ⚠️ *Note: the "24 letters / 22 snapshots" figures in the description predate the current dataset (40 tributes / 36 photos) and should be refreshed to match `tributes.length` / `photos.length`.*
- **Favicon & touch icon**: generated dynamically via the Next.js App Router icon conventions (the default `favicon.ico` has been removed so it cannot override them):
  - `src/app/icon.tsx` — 32×32 `image/png` wax-seal badge: deep terracotta circle, thin cream inner ring, bold serif "60".
  - `src/app/apple-icon.tsx` — 180×180 `image/png` with the same badge plus a finer double-ring archival stamp detail for home-screen bookmarks.
  - Both render through `ImageResponse` from `next/og`, use `#99462a` (primary) + `#f7f3ed` (`surface-container-low`) and load **Playfair Display 700** for the "60" (with a graceful fallback to the default Satori face if the font CDN is unavailable at build time).

---

## 2. Brand & Design Philosophy

An intimate, warm, multi-generational digital scrapbook. The design rejects cold digital interfaces in favor of authentic tactile paper metaphors, evoking an archival heirloom album passed down through generations.

### Tactile Metaphors & Craft Details
- **Archival Paper Canvas**: warm rag paper / textured linen (`surface-canvas #fdf9f3`).
- **Translucent Washi Tape Badges**: semi-transparent strips with irregular rotation anchoring card corners, section headers, photo mounts, and stamped labels.
- **Vintage Darkroom Photo Mounting Corners**: triangular archival corners (`#2c2724`) framing snapshot prints.
- **Polaroid Framing**: thick matte-white stock (`surface-container-lowest #ffffff`) with organic micro-rotations (`-1.5deg` to `+2.0deg`) for a lovingly arranged, non-rigid table spread.
- **Heirloom Touches**: airmail hatching, postal-edition badges, and an embossed terracotta wax-seal medallion.

---

## 3. Color System Tokens

The canonical tokens live in `src/app/globals.css` as a Tailwind CSS v4 `@theme` block (each `--color-*` becomes a `bg-`/`text-`/`border-` utility).

### Canvas & Surface Materials
| Token | Value | Role / Application |
| :--- | :--- | :--- |
| `surface-canvas` | `#fdf9f3` | Master antique linen ivory background |
| `surface-container-lowest` | `#ffffff` | Pure white polaroid photo stock & letter paper |
| `surface-container-low` | `#f7f3ed` | Milled oatmeal card backing, airmail hatch, placeholders |
| `surface-container` | `#f1ede7` | Neutral parchment recesses, dividers, pill backgrounds |
| `surface-darkroom` | `rgba(22, 20, 19, 0.94)` | Immersive darkroom lightbox backdrop |

### Accents & Ink
| Token | Value | Role / Application |
| :--- | :--- | :--- |
| `primary` | `#99462a` | Deep terracotta clay — CTAs, wax seal, active nav state |
| `primary-container` | `#d97757` | Warm terracotta tone — hero badges, ribbons, washi tape |
| `secondary` | `#7d562d` | Vintage honey gold / aged saddle leather |
| `secondary-container` | `#ffca98` | Sunlit parchment washi / warm highlights |
| `tertiary` | `#7d5546` | Warm dusty rosewood — familial warmth, anniversary tags |
| `tertiary-container` | `#b68776` | Soft blush washi / muted heart accents |
| `outline-hairline` | `#dbc1b9` | 1px delicate keepsake card hairline border |
| `on-surface-espresso` | `#1c1c18` | Deep espresso ink — headlines, titles, high-contrast text |
| `on-surface-umber` | `#55433d` | Narrative umber — body letters, memories, quotes |
| `on-surface-muted` | `#88726c` | Muted sepia — dates, timestamps, locations |

### Washi Tape Tones
| Tone | Formula (in `Scrapbook.scss`) | Ink |
| :--- | :--- | :--- |
| `terracotta` | `rgba(217, 119, 87, 0.45)` | white (badge) |
| `gold` | `rgba(255, 202, 152, 0.65)` | espresso |
| `blush` | `color-mix(in srgb, #b68776 70%, transparent)` | espresso |
| `amber` | `color-mix(in srgb, #fde68a 90%, transparent)` | espresso |
| `emerald` | `color-mix(in srgb, #a7f3d0 70%, transparent)` | espresso |
| `pink` | `color-mix(in srgb, #fbcfe8 80%, transparent)` | espresso |

- Each tone also has a `-solid` variant (more opaque) used for hero/badge applications.
- `WashiTone` (`terracotta | gold | blush | amber | emerald | pink`) is the shared union type in `src/data/photos.ts`.
- **Sinhala label legibility**: label ink is remapped per tone (`LABEL_TONE` in `WashiTape.tsx`) — deep espresso ink on the pale pastel tones, ivory only on the strong terracotta — with `font-semibold`, `antialiased`, `min-h-6 py-1`, and `leading-snug` for vertical diacritic headroom.

---

## 4. Typography & Multilingual Strategy

### Typeface Hierarchy
1. **High-Editorial Display** — `Playfair Display` (600, 700, 900): mastheads, hero banners, chapter roman numerals.
2. **Narrative Reading & Letters** — `Newsreader` (400, 400 italic, 500): long-form tributes, reflections, quotes, welcome letter.
3. **Stamps, Badges & Functional UI** — `Plus Jakarta Sans` (600, 700) with uppercase tracking (`0.08em–0.15em`): labels, metadata tags, quick-jump navigation.
4. **Handwritten Script** — `Caveat` (`.font-cursive`): intimate signatures, polaroid captions, annotations.

### Sinhala / Bilingual Support
- Strict UTF-8 across all data files and templates.
- Sinhala entries render with `Noto Serif Sinhala` and a generous line-height (`1.85`) applied via `:lang(si)` in `globals.css`; the font stack is `font-body: Newsreader, Noto Serif Sinhala, Georgia, serif`.
- The `Tribute.language` field (`"en" | "si"`) drives the rendered `lang` attribute.

---

## 5. Content & Archival Data

### `src/data/photos.ts`
- `Photo` interface: `id`, `imageUrl`, `title`, `caption`, `year`, optional `location`, `rotation` (Polaroid micro-tilt, degrees), `tapeTone` (a `WashiTone`).
- **36 curated gallery photos** served from `public/gallery/` (`.jpg`/`.jpeg`/`.png`), referenced by `/gallery/<n>` strings. An additional `public/profilePicNew.jpg` supplies the Hero portrait.

### `src/data/tributes.ts`
- `Tribute` interface: `id`, `author`, `relation`, `title`, `content`, optional `date`, `language`, optional `tapeText` / `tapeColor` / `tag` / `signature` / `authorImage` / `authorImageCaption`.
- **40 tributes**, bilingual English / Sinhala; `INITIAL_VISIBLE_TRIBUTE_COUNT = 6` (the initial core shown by default, the remainder revealed via the accordion).
- **Line breaks**: tribute `content` is rendered with `whitespace-pre-line`, so genuine `\n` newlines display as real paragraph breaks while normal word-wrapping is preserved. (`/n` and double-escaped `\\n` sequences are not present in the current data; the class is the sole mechanism.)

---

## 6. Responsive Navigation & Mobile Scroll Behavior

- **Floating pill nav** (`src/components/layout/Header.tsx`): a `sticky top-4` frosted pill with four quick links — *Tilakasiri's Story* (`#story`), *Wishes* (`#wishes`), *Photo Gallery* (`#gallery`), *Family Dedication* (`#dedication`) — plus badge counts.
- **Two-row wrap on mobile**: the pill wraps onto two rows below the `md` breakpoint, roughly 120–140 px tall including its `top-4` offset.
- **Mobile-only scroll-stop offset**: scroll is handled by native anchors + `html { scroll-behavior: smooth }`. Each target section carries `scroll-mt-[148px] md:scroll-mt-20`, widening the scroll-margin **only below `md`** so section headings and eyebrow badges clear the wrapped nav, while desktop offset (`scroll-mt-20`, 80px), padding, margins, and spacing remain unchanged.

---

## 7. Layout, Elevation & Responsive Behavior

### Mobile (390px fluid width)
- Wall of Wishes: single-column CSS multi-column stack of subtly tilted cards.
- Photo Gallery: single-column polaroid spread; touch-friendly 44px+ hit targets.

### Desktop
- Wall of Wishes: `columns-1 md:columns-2 lg:columns-3` masonry (cards use `break-inside-avoid mb-6`).
- Photo Album: `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4` polaroid spread.
- Hero: asymmetric two-column layout — oversized tilted portrait + welcome letter.

### Elevation & Shadows
- Card paper elevation: `0 1px 3px rgba(44,39,36,.06), 0 8px 24px -4px rgba(44,39,36,.08)`.
- Polaroid depth: `0 4px 12px rgba(44,39,36,.10), 0 1px 2px rgba(44,39,36,.06)`.
- Hairline accent: `1px solid #dbc1b9`.

---

## 8. Component Specifications

### 1. Hero & Masthead
- Editorial postal banner (header) with edition tag (`A Private Family Keepsake Edition • Vol. 1 • 1966 — 2026`) and airmail hatch strip.
- Tilted hero Polaroid with `★ The Best Smile` washi badge, portrait sourced from `public/profilePicNew.jpg`, and a dated caption.
- Welcome letter titled *"Celebrating 60 Years of Wisdom, Love & Memories"* with archival metadata ribbon (*Volume I • Milestone Archive*, date, and counts).

### 2. Polaroid Cards & Album Grid
- `PolaroidCard` anatomy: white frame (`p-3 pb-6`), corner washi tape, square `aspect-square` photo with darkroom mounting corners, year badge, handwritten `font-cursive` title + italic caption.
- Cards use Framer Motion `animate={{ rotate }}` micro-tilts with hover straighten/lift and press-scale.

### 3. Progressive Disclosure Accordion
- Button: *"Reveal All N Tributes & Letters ♡"* (N computed from `tributes.length − 6`), toggling the remaining tributes with a rotating chevron; terracotta-on-white pill styling.

### 4. Darkroom Lightbox Modal
- Full-screen `surface-darkroom` backdrop with blur, `role="dialog"`.
- Keyboard navigation (`Escape`, `ArrowLeft`, `ArrowRight`), backdrop click-to-close, swipe gestures.
- Archival photo counter (`Photo X of <photos.length>`), year badge, title, caption, location.
- **Loading state**: a keyed `PhotoFrame` tracks `isImageLoading`; while loading, a warm `surface-container-low` placeholder shows a pulsing `Camera` icon + *"Developing…"* microcopy, and the photo fades in (`opacity-0 → opacity-100`, `transition-opacity duration-300`) on `onLoad`. The frame is sized from the decoded image's natural aspect ratio (`min-h-[240px] sm:min-h-[320px]`, max `60vh`), preventing zero-height collapse and layout shift.

### 5. Family Dedication Footer (Benediction)
- Oatmeal parchment card with dashed inner border and terracotta wax-seal heart.
- Title *"To the Heart of Our Family"*, a Newsreader benediction, a Caveat flourish, and the sign-off roster (*Chulani, Dewni, Ovini, Nipuna, Thisal & all of us*), with `Archived 2026 • Sri Lanka • Kept in Living Memory` baseline.

---

## 9. Image Pipeline & Scroll Performance

- **`next/image` everywhere relevant**: `PolaroidCard`, `WishesSection.AuthorPortrait`, and `LightboxModal.PhotoFrame` use `<Image>` (no raw `<img>` for content images).
- **Responsive `sizes`**: polaroid cards `(max-width: 640px) 90vw, (max-width: 1024px) 45vw, 25vw`; lightbox `(max-width: 768px) 95vw, 80vw`.
- **`quality`**: `82` for cards/portraits, `85` for the lightbox.
- **Allowlist**: `next.config.ts` includes `images: { qualities: [75, 82, 85] }` to silence `next-image-unconfigured-qualities` warnings.
- **Selective eager loading**: `priority={index < 2}` on the first two above-the-fold cards; the rest lazy-load.
- **GPU compositing**: `transform-gpu` on `PolaroidCard` promotes rotated cards + drop-shadows to their own layers during scroll.
- **Single-trigger reveals**: `whileInView` with `viewport={{ once: true, amount: 0.05 }}` (0.45s ease-out) so cards never re-animate or stall on fast scroll.

---

## 10. Styling Architecture & Folder Structure

- **Tailwind CSS v4** (CSS-first `@theme` in `src/app/globals.css`) supplies grid/flex, spacing, responsive utilities, and design-token colors.
- **SCSS partials** live under `src/styles/`:
  - `_mixins.scss` — responsive / flex / grid mixins.
  - `_animations.scss` — keyframe animations.
  - `components/Scrapbook.scss` — tactile craft effects (`.paper-shadow`, `.polaroid-shadow`, `.mounting-corner`, `.washi-tape` + tone/solid variants, `.airmail-hatch`), imported once in the root layout.
- **Directory layout**:
  - `src/app/` — `globals.css`, `layout.tsx`, `page.tsx`, `icon.tsx`, `apple-icon.tsx`.
  - `src/components/layout/` — `Header.tsx`, `Footer.tsx`.
  - `src/components/sections/` — `Hero.tsx`, `WishesSection.tsx`, `PhotoGallery.tsx`.
  - `src/components/ui/` — `PolaroidCard.tsx`, `LightboxModal.tsx`, `WashiTape.tsx`.
  - `src/data/` — `photos.ts`, `tributes.ts`.
  - `src/lib/` — utilities.
  - `public/gallery/` — archival photo assets (JPG/JPEG/PNG); `public/profilePicNew.jpg` — hero portrait.
  - `reference/` — `code.html` (master content source), `DESIGN.md` (this spec).
