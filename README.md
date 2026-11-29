# Sixty Years of Thilakasiri

A vintage, archival-themed digital scrapbook and keepsake web application celebrating **Thilakasiri's 60th birthday**. Designed with a tactile paper aesthetic, it brings together heartfelt birthday tributes in English and Sinhala from family and friends around the world alongside a curated Polaroid photo gallery spanning six decades.

## Key Features

- **Archival Scrapbook Aesthetic:** Warm cream paper textures, mounted Polaroid snapshots with corner tabs, translucent decorative `WashiTape` accents in six curated colors (`terracotta`, `gold`, `blush`, `amber`, `emerald`, `pink`), and tactile SCSS styling (`Scrapbook.scss`, `_animations.scss`, `_mixins.scss`).
- **Bilingual Tributes Wall (`WishesSection.tsx`):** Displays heartfelt messages from loved ones across the globe with automatic English/Sinhala typography adjustments, line-break preservation (`whitespace-pre-line`), and randomized washi tape styling.
- **Curated Polaroid Gallery & Lightbox (`PhotoGallery.tsx`, `PolaroidCard.tsx`, `LightboxModal.tsx`):**
  - Responsive Polaroid grid powered by `next/image` with mobile-first `sizes` and GPU-composited transforms (`transform-gpu`) for smooth scrolling.
  - Interactive archival lightbox modal featuring a smooth cream shimmer loading state and fade-in transition (`onLoad`) to eliminate mobile load-time flashes.
- **Responsive Floating Navigation (`Header.tsx`):** Adaptive header navigation with mobile-specific scroll-stop offsets so wrapped two-row headers on mobile never obscure section headings.
- **Custom Archival Branding:** Dynamic Next.js `ImageResponse` wax-seal `"60"` stamp favicon (`icon.tsx`), Apple Touch Icon (`apple-icon.tsx`), and Open Graph metadata configured for rich social link previews.

## Tech Stack

- **Framework:** [Next.js 15](https://nextjs.org/) (App Router)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/) & SCSS (`styles/`)
- **Animations:** [Framer Motion](https://www.framer.com/motion/)
- **Package Manager:** [pnpm](https://pnpm.io/)
- **Image Optimization:** `next/image` with custom allowlisted quality tiers (`75`, `82`, `85`)

## Project Folder Structure

```text
polaroid-scrapbook/
├── .claude/
├── .next/
├── node_modules/
├── public/
│   ├── gallery/                 # Curated archival & Polaroid photographs (all gallery images)
│   ├── profilePicNew.jpg        # Featured portrait image
│   ├── file.svg
│   ├── globe.svg
│   ├── next.svg
│   ├── vercel.svg
│   └── window.svg
├── reference/
├── src/
│   ├── app/
│   │   ├── apple-icon.tsx       # Dynamic 180x180 Apple Touch Icon ("60" archival seal)
│   │   ├── globals.css          # Tailwind v4 imports, custom color tokens & global styles
│   │   ├── icon.tsx             # Dynamic 32x32 browser tab favicon ("60" archival seal)
│   │   ├── layout.tsx           # Root layout, Google Fonts & SEO / Open Graph metadata
│   │   └── page.tsx             # Main scrapbook entry page
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Footer.tsx       # Footer & closing dedication
│   │   │   └── Header.tsx       # Floating navigation bar & scroll handling
│   │   ├── sections/
│   │   │   ├── Hero.tsx         # Opening hero section
│   │   │   ├── PhotoGallery.tsx # Polaroid scrapbook gallery section
│   │   │   └── WishesSection.tsx# Bilingual birthday tributes wall
│   │   └── ui/
│   │       ├── LightboxModal.tsx# Archival lightbox modal with loading state
│   │       ├── PolaroidCard.tsx # Mounted Polaroid card component
│   │       └── WashiTape.tsx    # Decorative washi tape accent component
│   ├── data/
│   │   ├── photos.ts            # Gallery photo entries, titles, captions & metadata
│   │   └── tributes.ts          # Structured tributes dataset (names, messages, tape colors)
│   └── styles/
│       ├── components/
│       │   └── Scrapbook.scss   # Component-level scrapbook styles
│       ├── _animations.scss     # Animation keyframes and helpers
│       └── _mixins.scss         # Reusable SCSS mixins
├── .gitignore
├── AGENTS.md
├── CLAUDE.md
├── next-env.d.ts
├── next.config.ts               # Next.js config (allowlisted image qualities: [75, 82, 85])
├── package.json
└── tsconfig.json
```

## Getting Started

### Prerequisites

- **Node.js** `18.18+` or `20+`
- **pnpm** (`corepack enable` or `npm install -g pnpm`)

### Installation & Local Development

1. **Clone the repository:**

   ```bash
   git clone <your-repository-url>
   ```

   ```bash
   cd polaroid-scrapbook
   ```

2. **Install dependencies:**

   ```bash
   pnpm install
   ```

3. **Run the development server:**

   ```bash
   pnpm dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser to view the scrapbook.

## Content Management Guide

### Adding or Editing Tributes

Update `src/data/tributes.ts`. Each tribute entry supports:

- `\n` inside `message` strings for paragraph breaks—rendered cleanly via `whitespace-pre-line`.
- Tape colors: `"terracotta" | "gold" | "blush" | "amber" | "emerald" | "pink"`.

### Adding New Gallery Photos

1. Optimize photos before adding (recommended max dimension `1400px–1600px`, WebP or compressed JPEG at ~80% quality) and place them inside `public/gallery/`.
2. Register the new photo in `src/data/photos.ts` with its `src`, `title`, and `caption`.

### Image Quality Configuration

Custom `<Image quality={...} />` values used across the gallery and lightbox modal are explicitly configured in `next.config.ts`:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    qualities: [75, 82, 85],
  },
};

export default nextConfig;
```

## Production Build

To type-check/lint and build the production application:

```bash
pnpm build
```

```bash
pnpm start
```
