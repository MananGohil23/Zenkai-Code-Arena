# Zenkai Code Arena

A Dragon Ball Z–inspired marketing site for **Zenkai Code Arena**, a three-round,
ICPC-style coding competition. The experience opens with a retro **Dragon Radar**
boot sequence, asks you to choose a fighter, then themes the entire site around
that choice as you scroll through a layered, parallax single-page arena.

> **Fan-made aesthetic homage.** Not affiliated with Toei Animation, Bird Studio,
> or the Dragon Ball franchise. All character art and branding belong to their
> respective owners.

---

## Table of contents

- [What this project is](#what-this-project-is)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Page sections](#page-sections)
- [How it works](#how-it-works)
- [Customizing the site](#customizing-the-site)
- [Asset pipeline](#asset-pipeline)
- [Environment variables](#environment-variables)
- [Deployment](#deployment)
- [Accessibility & performance](#accessibility--performance)
- [Troubleshooting](#troubleshooting)
- [Credits & licenses](#credits--licenses)

---

## What this project is

- A **single-page Next.js 14 App Router site** built with React, TypeScript, and
  Tailwind CSS.
- A front-end marketing experience: event details, schedule, format, prizes,
  sponsors, team, FAQ, and a registration call-to-action.
- **Static by design.** There is no backend, database, auth, or API route.
  The "live" registration counter is simulated on the client, the countdown uses
  the configured finals date, and the mini-game keeps score in local component
  state.
- The registration buttons point at `EVENT.registerUrl` in
  `src/constants/content.ts` (currently the in-page `#register` anchor).

---

## Features

- **Boot / intro sequence** — a pixel-font "DRAGON RADAR" console with a
  typewriter monologue, blinking cursor, animated clouds, a bobbing Master Roshi,
  and a Skip control.
- **Fighter select** — four full-height character cards with hover-to-expand
  behaviour, transparent cut-out artwork, per-fighter colour schemes, and a
  spinning Dragon Ball.
- **Per-fighter theming** — picking a fighter writes the palette to CSS variables,
  instantly recolouring accents, glows, gradients, borders, the scroll-progress
  bar, and section highlights across the site.
- **Parallax hero** — five background planes (sky, mesas, mountains, hills, sand)
  plus ki embers, a floating Dragon Ball, and airborne Goku, Trunks, Krillin, and
  Frieza cut-outs that drift on scroll.
- **Layered scene backdrop** — three painted DBZ locales (Kame House, Namek, and
  the wasteland) cross-fade and parallax as you scroll, colour-graded toward the
  active fighter's palette under a blueprint grid and accent glow.
- **Scroll-driven timeline** — a sticky "Scouter" HUD with an animated power-level
  readout and page progress, with the Flying Nimbus riding the timeline spine.
- **Live-arena widgets** — a simulated registration counter, a countdown to the
  Grand Finals, and a "Guess the Saiyan" silhouette mini-game with score tracking.
- **Retro sound design** — original chiptune loops per fighter and UI sound
  effects (blip, confirm, boot, error), muted by default.
- **Polish** — CRT scanline/vignette overlay, GSAP section reveals, Lenis smooth
  scrolling, reduced-motion support, SEO metadata, `robots.txt`, and
  `sitemap.xml`.

---

## Tech stack

### Core

| Concern | Technology | Version |
| --- | --- | --- |
| Framework | [Next.js](https://nextjs.org) (App Router) | 14.2.35 |
| UI library | [React](https://react.dev) | 18.3.1 |
| Language | [TypeScript](https://www.typescriptlang.org) | 5.9.3 |
| Styling | [Tailwind CSS](https://tailwindcss.com) | 3.4.19 |
| PostCSS / Autoprefixer | postcss / autoprefixer | 8.5.28 / 10.5.6 |

### Animation & interaction

| Concern | Library | Version |
| --- | --- | --- |
| UI motion / micro-interactions | [Framer Motion](https://www.framer.com/motion/) | 13.2.0 |
| Scroll-linked timelines & reveals | [GSAP](https://gsap.com) + ScrollTrigger | ^3.15.0 |
| Smooth scrolling | [Lenis](https://lenis.darkroom.engineering/) | ^1.3.26 |
| Icons | [lucide-react](https://lucide.dev) | 1.44.0 |

### Audio

| Concern | Library | Version |
| --- | --- | --- |
| UI sound effects | [Howler.js](https://howlerjs.com) | ^2.2.4 |
| Howler types | @types/howler | ^2.2.13 |

Music uses a small native `Audio` singleton in `src/lib/music.ts`; SFX are loaded
lazily through Howler in `src/lib/sfx.ts`. Both are gated by the global mute flag.

### State & tooling

| Concern | Library | Version |
| --- | --- | --- |
| Global UI state (intro, mute, active section) | [Zustand](https://zustand.docs.pmnd.rs/) | ^5.0.15 |
| Image processing (asset pipeline + Next image optimization) | [sharp](https://sharp.pixelplumbing.com/) | ^0.35.4 |
| Linting | ESLint + eslint-config-next | 8.57.1 / 14.2.35 |

### Fonts

Loaded with `next/font/google` in `src/app/layout.tsx`:

| Token | Font | Usage |
| --- | --- | --- |
| `--font-display` | Saira Condensed | Headings, buttons |
| `--font-body` | Manrope | Body copy |
| `--font-pixel` | Press Start 2P | Pixel UI, labels, dialogue |
| `--font-terminal` | VT323 | Terminal/dialogue text |

---

## Quick start

**Prerequisites:** Node.js `>=18.17.0` and npm.

```bash
npm install
npm run dev
```

Open <http://localhost:3000>.

For a production check:

```bash
npm run build
npm run start
```

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run Next.js lint |
| `npx tsc --noEmit` | Type-check without emitting files |

> `npm run lint` may prompt for ESLint setup on first use because the repo does
> not ship a dedicated `.eslintrc` file. Type checking is covered by
> `npx tsc --noEmit`.

---

## Project structure

```text
.
├── .opencode/
│   └── skills/retro-pixel-event-website/SKILL.md  # design/build spec
├── public/
│   ├── audio/            # per-fighter theme loops (goku/vegeta/piccolo/gohan.wav)
│   ├── figures/          # transparent character cut-outs (*.webp)
│   ├── hero/             # desert parallax layers (sky/mesas/mountains/hills/sand)
│   ├── scenes/           # enhanced 1920×1080 scene backdrops (*.webp)
│   ├── sfx/              # UI sound effects (blip/confirm/boot/error.wav)
│   ├── Background1..3.jpg # painted scene source art
│   ├── *Figure*.jpg      # character source art
│   └── dragon_ball_logo.jpg
├── scripts/              # asset generators (Node ESM)
│   ├── enhance-backgrounds.mjs
│   ├── generate-sfx.mjs
│   ├── generate-themes.mjs
│   └── make-figures.mjs
├── src/
│   ├── app/              # layout, page, globals, robots, sitemap
│   ├── components/
│   │   ├── layout/       # Navbar, PageBackdrop, SmoothScroll, SectionWrapper
│   │   ├── sections/     # page sections + live-arena widgets
│   │   ├── shared/       # DragonBall, Nimbus, AuraFigure, EnergySphere, SectionHeading
│   │   └── ui/           # pixel UI kit (PixelButton, DialogueBox, CRTOverlay, …)
│   ├── constants/        # content.ts (copy/data) + fighters.ts (themes)
│   ├── context/          # ThemeContext (active fighter → CSS variables)
│   ├── hooks/            # useIntroGate, useSound, useTypewriter, useScrollReveal, …
│   ├── lib/              # animations, color, music, sfx, site
│   ├── store/            # useUiStore (Zustand)
│   └── types/            # shared TypeScript types
├── next.config.mjs
├── tailwind.config.ts
└── tsconfig.json
```

---

## Page sections

Rendered in this order by `src/app/page.tsx`:

| Section | Component | Highlights |
| --- | --- | --- |
| `#hero` | `Hero` | Parallax desert, airborne fighters, logo, primary CTAs |
| `#about` | `About` | Mission brief in a terminal-style dialogue box |
| `#stats` | `StatsSection` | Count-up statistics triggered in view |
| `#timeline` | `PowerLevelTimeline` | Sticky Scouter HUD, Nimbus, milestone cards |
| `#gallery` | `GalleryMarquee` | Infinite marquee of past-event captions |
| `#tracks` | `Tracks` | Team eligibility, contest format, tools, fair play |
| `#prizes` | `Prizes` | Prize tiers and perks |
| `#sponsors` | `SponsorsSection` | Sponsor tiers |
| `#live-arena` | `LiveArenaSection` | Registration counter, countdown, Guess the Saiyan |
| `#faq` | `ScouterFAQ` | Accordion FAQ |
| `#team` | `Team` | Organizing crew cards |
| `#register` | `RegisterCTA` | Registration CTA + countdown |
| — | `Footer` | Contact, social links, credits, disclaimer |

`Navbar` only appears after the intro is dismissed. A scroll-progress bar,
persistent mute toggle, and CRT overlay are mounted globally in
`src/app/layout.tsx`.

---

## How it works

### Boot sequence & fighter select

The full-screen experience lives in
`src/components/sections/DragonLoader.tsx` and is rendered whenever
`useIntroGate().showIntro` is true.

1. **`intro`** — the Dragon Radar console, typewriter monologue via
   `useTypewriter`, animated clouds, Master Roshi, and Skip. Body scroll is
   locked while the overlay is visible.
2. **`selection`** — four fighter cards. Hovering shrinks the others and expands
   the hovered card using `flex-basis` transitions. Selecting a fighter calls
   `setFighter`, starts that fighter's theme, reveals the quote line, and plays a
   confirm sound.
3. **`leaving`** — fades the overlay out, then marks the intro complete.

The intro is **intentionally not persisted**: a hard refresh replays it, while
in-page navigation does not. See `src/hooks/useIntroGate.ts`.

### Theming

`src/context/ThemeContext.tsx` stores the selected fighter in React state and
`sessionStorage` (`zenkai:fighter`). On change it writes:

- `--accent`
- `--accent-2`
- `--accent-soft`

to `:root`. Tailwind exposes `accent` and `accent-2` as colour utilities, and
components use `var(--accent-soft)` for glow shadows. Because the variables are
global, the Navbar, backdrop, hero, timeline, cards, and scroll bar all update
together.

### Hero parallax

`Hero.tsx` uses Framer Motion's `useScroll` + `useTransform` to map section
scroll progress to per-layer vertical offsets:

- sky stays fixed;
- mesas, mountains, hills, and sand sweep at increasing rates;
- airborne fighters drift up and outward;
- the hero copy fades and lifts out of view.

Ambient embers, a floating Dragon Ball, and a pulsing accent glow add motion
without scroll.

### Global backdrop

`src/components/layout/PageBackdrop.tsx` renders a fixed layer behind `<main>`:

- three painted scenes that cross-fade and parallax over the page;
- hue and soft-light overlays that grade the scenes toward the active palette;
- a darkening wash for text legibility;
- a faint blueprint grid and vignette;
- a blurred accent glow that animates to a different corner for each section.

The active section is tracked by an `IntersectionObserver` in `Navbar.tsx` and
written to the Zustand store.

### Scroll system

`src/components/layout/SmoothScroll.tsx` connects Lenis to GSAP's ticker and
ScrollTrigger:

- Lenis is paused until the intro is dismissed;
- ScrollTrigger is refreshed once scrolling re-enables;
- the entire smooth-scroll setup is skipped when the user prefers reduced motion.

GSAP section reveals and Framer Motion animations are also reduced or disabled
under `prefers-reduced-motion`.

### Audio

- **Music** — `src/lib/music.ts` is a singleton `Audio` manager exposed through
  `useThemeMusic()`. A theme starts on fighter selection (a user gesture, which
  satisfies autoplay policies) and can be toggled from the Hero.
- **SFX** — `src/lib/sfx.ts` lazily imports Howler, caches each `Howl`, and
  returns early when the global mute flag is set. `useSound()` is the only entry
  point components should use.
- **Mute** — sound is opt-in. `MuteToggle` is fixed to the bottom-right and
  defaults to muted.

### Live-arena widgets

- `RegistrationCounter` starts from the `STATS` value and simulates new
  registrations every four seconds.
- `CountdownTimer` reads `EVENT.finalsDateISO` and switches to a "finals have
  begun" state when the date passes.
- `GuessTheSaiyan` picks a random prompt, masks the cut-out into a silhouette,
  validates the answer locally, shakes on a miss, and tracks score/rounds.

---

## Customizing the site

### Event copy and data

Most structured content lives in **`src/constants/content.ts`**:

- `EVENT` — name, tagline, description, finals date, city, venue, contact
  details, and registration URL
- `ABOUT`, `STATS`, `TIMELINE`, `PRIZES`, `TEAM`
- `RULE_TRACKS`, `FAQ`, `SPONSORS`, `GALLERY`
- `SAIYAN_GUESSES` — mini-game prompts
- `FOOTER_LINKS`

Section headings and incidental UI copy are defined inline in the relevant
components, so update those if you change the editorial voice.

### Fighter themes

Fighter data lives in **`src/constants/fighters.ts`**:

| Fighter | Accent | Secondary | Theme track |
| --- | --- | --- | --- |
| Goku | `#ff7a1a` (orange) | `#2f6fed` | Saiyan Spirit |
| Vegeta | `#f5c518` (gold) | `#2a3f9e` | Prince's Pride |
| Piccolo | `#9b6bff` (violet) | `#12a06f` | Namekian Vigil |
| Gohan | `#ff8c3d` (amber) | `#9b4bff` | Scholar's Resolve |

The selectable list, card artwork, and Dragon Ball star counts are configured
separately in `DragonLoader.tsx`. To add a fighter, update:

1. `FighterId` and related types in `src/types/index.ts`
2. `FIGHTERS` and `FIGHTER_ORDER` in `src/constants/fighters.ts`
3. `SELECTABLE`, `IMAGE_SRC`, and `BALL_STARS` in `DragonLoader.tsx`
4. the matching `public/figures/*.webp` and `public/audio/*.wav` assets

### Visual tokens

- Global CSS variables, CRT effects, pixel primitives, and keyframes:
  `src/app/globals.css`
- Tailwind colours, fonts, shadows, and animations:
  `tailwind.config.ts`
- Font loading and site metadata: `src/app/layout.tsx`

---

## Asset pipeline

All generators are Node ESM scripts and write into `public/`. They require the
installed `sharp` dependency.

```bash
node scripts/generate-sfx.mjs         # -> public/sfx/*.wav
node scripts/generate-themes.mjs      # -> public/audio/*.wav
node scripts/make-figures.mjs         # -> public/figures/*.webp
node scripts/enhance-backgrounds.mjs  # -> public/scenes/*.webp
```

- **`make-figures.mjs`** flood-fills near-white backgrounds inward from the image
  border, preserving enclosed whites such as armour highlights. It erodes the
  anti-aliased fringe, strips any uniform edge frame, trims, and exports
  transparent WebP. It also keys out the Dragon Ball Z logo.
- **`generate-themes.mjs`** synthesises original chiptune loops (square, saw, and
  triangle oscillators; bass, arpeggio, drums; seamless loop wrapping) and writes
  16-bit PCM WAV files.
- **`generate-sfx.mjs`** synthesises the blip, confirm, boot, and error sounds.
- **`enhance-backgrounds.mjs`** Lanczos-upscales the painted scenes to 1920×1080
  with a mild unsharp mask so the browser stretches them less when they fill the
  viewport.

Source art is kept in the root of `public/`; generated derivatives come from
these scripts. Re-run a generator after replacing a source image.

---

## Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Recommended | Canonical URL used for `metadataBase`, OpenGraph, `robots.txt`, and `sitemap.xml`. Falls back to the Vercel deployment URL, then `http://localhost:3000`. |

Set it in a local `.env.local` for development or in your hosting provider's
environment settings for production:

```bash
NEXT_PUBLIC_SITE_URL=https://zenkaicode.example.com
```

---

## Deployment

The project deploys cleanly to Vercel because it uses the Next.js image optimizer
and `next/font`.

### Vercel dashboard

1. Push the repository to GitHub.
2. Open **vercel.com/new** and import the repository. Next.js is auto-detected.
3. Add `NEXT_PUBLIC_SITE_URL` with your production URL.
4. Deploy. Pushes to `main` auto-deploy; pull requests get preview URLs.
5. Add a custom domain under **Settings → Domains**, update
   `NEXT_PUBLIC_SITE_URL`, and redeploy.

### Vercel CLI

```bash
npm i -g vercel
vercel          # preview
vercel --prod   # production
```

For any other Node host, run `npm run build` followed by `npm run start`.
Static export is not configured, so hosts that only serve pre-built static files
will not get Next.js image optimization or the metadata routes as-is.

---

## Accessibility & performance

- Semantic `<nav>`, `<section>`, `<button>`, and `<a>` elements sit under the
  visual layer; the intro uses `role="dialog"` and `aria-modal`.
- The FAQ exposes `aria-expanded`; icon-only controls have `aria-label` text.
- `:focus-visible` outlines use the active accent colour.
- All CSS animation and GSAP/Lenis motion respect `prefers-reduced-motion`.
- Images go through `next/image` with AVIF/WebP formats and explicit sizes;
  above-the-fold hero art is `priority`-loaded.
- `sharp` powers local image optimization in production.
- Audio only starts after a user gesture and is muted by default.
- The site has no runtime data fetching, so the page is fully static apart from
  client-side state and animations.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `npm run lint` asks to configure ESLint | There is no `.eslintrc` in the repo. Add one, or use `npx tsc --noEmit` for type checks. |
| The intro keeps appearing on refresh | This is intentional. Change `useIntroGate` or the `useUiStore` default if you want it to persist. |
| No music or sound at first | Audio is opt-in and requires a user gesture. Toggle **SFX OFF → SFX ON**, then pick a fighter or press play in the Hero. |
| Build fails while loading Google Fonts | `next/font/google` fetches fonts at build time. Ensure the build environment has network access. |
| Generated images or scenes are missing | Run the corresponding script in `scripts/` and confirm the output paths under `public/`. |
| Images 404 after deploying on Linux | File names are case-sensitive on Linux. Match the exact casing used in the source. |
| Countdown shows the wrong date | Update `EVENT.finalsDateISO` in `src/constants/content.ts`. |
| Build errors about Node version | Use Node `>=18.17.0`. |

---

## Credits & licenses

- **Character art, logo, and scene backgrounds** (`public/*.jpg`): used as a
  fan-made homage. All rights belong to their respective owners.
- **Parallax hero layers** (`public/hero/*.png`): "2d Desert Platformer Pack" by
  KingCreator11, **CC0** (public domain), via
  [OpenGameArt](https://opengameart.org).
- **Music and SFX**: original compositions synthesised by the scripts in this
  repository.
- **Code**: built for this project. No open-source license file is included;
  add one before redistributing the code.
- **Design/build spec**: `.opencode/skills/retro-pixel-event-website/SKILL.md`.

---

Built for the DJSCE student technical council's Zenkai Code Arena. Pick your
fighter, raise your power level, and may your penalty time be low.
