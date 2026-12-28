<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/night.webp">
    <img src="docs/screenshots/day.webp" alt="The SNT home page: the name TONNI at poster scale, with my self-portrait bursting out of it">
  </picture>
</p>
<p align="center"><img src="docs/ticker.svg" width="100%" alt="Sadia Noman Tonni / human-AI interaction / UX research / game UX / interactive animation / game art / interface design / drawing as Tortilla"></p>

<h1 align="center">SNT</h1>

<p align="center">
  <b>Research, design, games and art on one scrolling page.</b><br>
  My name at poster size, a drawing of me climbing out of it, and everything I make underneath.
</p>

<p align="center">
  <img alt="Astro 7" src="https://img.shields.io/badge/Astro-7-e0466d?logo=astro&logoColor=white&labelColor=191216">
  <img alt="GSAP ScrollTrigger" src="https://img.shields.io/badge/GSAP-ScrollTrigger-e0466d?logo=gsap&logoColor=white&labelColor=191216">
  <img alt="Client framework: none" src="https://img.shields.io/badge/client_framework-none-e0466d?labelColor=191216">
  <img alt="Hosted on GitHub Pages" src="https://img.shields.io/badge/GitHub-Pages-e0466d?logo=github&logoColor=white&labelColor=191216">
</p>

<p align="center">
  <a href="https://tonni19.github.io/SNT/"><b>Open the site</b></a> ·
  <a href="https://tortfolio-art.vercel.app/">Art portfolio</a> ·
  <a href="#the-programme">The programme</a> ·
  <a href="#adding-work">Adding work</a>
</p>

---

I study how people understand, trust and stay in control of AI, and I make the things that sit around that question: interfaces, game art, levels and animation. This site holds all of it in one place, built around my own drawings instead of a template.

## The programme

The page plays top to bottom, like a film.

| Reel | Section | What is showing |
|:---:|---|---|
| 01 | **Hero** | My name at poster scale, with my self-portrait standing in it |
| 02 | **About** | One sentence that reads itself in as you scroll, three short notes and a few honest counts |
| 03 | **Interests** | Seven research interests, from human-AI interaction to procedural content generation, beside the creative and game work I love |
| 04 | **Research** | Papers with their arXiv, code and BibTeX links |
| 05 | **Achievements** | Olympiads, a datathon, competitions and a game jam, in a set order |
| 06 | **Projects** | Shetu, *A Small Journey*, Tortfolio, Nestly, AppleDHD and UIUNest, with links to the live sites and code |
| 07 | **Toolkit** | The tools I use, grouped by what they are for |
| 08 | **Art** | My drawings on a strip of film. Each frame opens that piece on the art portfolio |
| 09 | **Say hello** | Email and profiles, and the name rising back up letter by letter |

A UI/UX lab for case studies is already built in. It stays hidden until its first entry exists.

## Stills

**The film strip.** It pans as you scroll, and every frame is a link.

![A strip of film holding drawings: a hut, a comic page, a logo and a character](docs/screenshots/film-strip.webp)

| Research, in day colours | Projects |
|---|---|
| ![The research section, with the paper on a cream card beside a rose panel of topics](docs/screenshots/research.webp) | ![The project list in large type, with live and code links](docs/screenshots/projects.webp) |

---

## Two switches, both remembered

| Switch | On one side | On the other |
|---|---|---|
| **Day / Night** | The original rose, cream and plum | Cream sections and the hero turn to a warm dark, and the name turns rose |
| **Motion** | Smooth scrolling, a panning film strip, words that read themselves in, numbers that count up | A calm page that scrolls normally, with nothing pinned or moving |

With motion on, a new theme grows out of the switch in a circle. Motion can be switched off without a reload, and the page stays where you are. It starts off for anyone whose system asks for reduced motion.

> The picture at the top of this README follows the same idea: it changes with your GitHub theme.

## Look and feel

| Part | Choice |
|---|---|
| **Colour** | Rose `#e0466d`, cream `#f6f1e7`, plum `#191216`, shared with the art portfolio |
| **Type** | Anton for display, Space Grotesk for text, JetBrains Mono for labels |
| **Icons** | [Lucide](https://lucide.dev), as an inline sprite |
| **Art** | Linked from the art portfolio and never copied, so there is one source of truth |

---

## How it is built

The page is static HTML and CSS from [Astro](https://astro.build) 7, with typed content collections. There is no client framework. Small scripts add the motion ([GSAP ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) and [Lenis](https://github.com/darkroomengineering/lenis)) and the two switches.

```mermaid
flowchart LR
  content["src/content<br>papers, achievements, art.json"] --> check{"Schemas check<br>every entry"}
  data["src/data/site.ts<br>name, projects, tools, links"] --> build
  tort["Tortfolio repo"] -->|npm run sync-art| content
  check -->|a field is missing| stop["The build stops<br>and says why"]
  check -->|all good| build["Astro build"]
  build -->|push to main| pages["GitHub Pages"]
```

```
src/
├── components/   one file per section (Hero, Story, Research, Events, Built, ...)
├── content/      everything that grows: research, achievements, uiux, art.json
├── data/site.ts  everything that rarely changes: name, story, interests, projects, tools, links
├── layouts/      the page shell, fonts, and the theme and motion setup that runs before first paint
├── scripts/      motion.js (scroll scenes) and ui.js (header, switches, menu)
└── styles/       global.css with the design tokens and both themes
```

## Run it locally

You need Node.js 22.23 or newer.

```bash
npm install
npm run dev        # http://127.0.0.1:4321/SNT/ with live reload
```

| Command | What it does |
|---|---|
| `npm run build` | Builds the static site into `dist/` |
| `npm run preview` | Serves the built site |
| `npm run check` | Type-checks content and code |
| `npm run new` | Starts a new entry from a template |
| `npm run sync-art` | Reads `../tortfolio` and rebuilds `src/content/art.json` |

Every push to `main` builds and publishes the site through [`deploy.yml`](.github/workflows/deploy.yml). The `/SNT/` path comes from `base` in `astro.config.mjs`, and internal links go through `url()` in `src/lib/url.ts`, so renaming the repo means changing one line.

---

## Adding work

Everything that grows lives in `src/content/`. Each folder has a `_TEMPLATE.md` that explains every field, and files that start with `_` never appear on the site.

| To add | Do this |
|---|---|
| **A paper or poster** | `npm run new research my-paper`, fill it in and remove `draft: true`. Links such as `arxiv`, `pdf` and `bibtex` appear only once they exist |
| **An achievement** | `npm run new achievements event-name`. Set `order` to place it in the list. `learned`, `experience` and `verdict` add a written reflection to its page |
| **A UI/UX case study** | `npm run new uiux product-name` with `type: analysis`, `case-study` or `recreation`. The lab opens with the first one |
| **A piece of art** | Add it to the Tortfolio repo, then run `npm run sync-art`. Mark a piece `"featured": true` to lead the film strip or `"hidden": true` to leave it out |
| **A project, interest, tool or profile** | Edit the lists in `src/data/site.ts`. A profile with no link yet stays hidden until it has one |

<details>
<summary><b>Swapping the hero art</b></summary>
<br>

Change `heroArt.mascot` (the figure in the name; a transparent PNG or WebP works best) and `heroArt.sticker` in `src/data/site.ts`. Paths that start with `/art/` load from the art portfolio, and files in `public/` load from here.

</details>

## Accessibility

- Every control is a real button or link with a label, the whole site works from the keyboard, and a skip link jumps past the header.
- Without JavaScript every section still renders, and the film strip becomes a sideways-scrolling row.
- With motion off, nothing is pinned, scrubbed or autoplayed.

## Rights

Code © 2026 Sadia Noman Tonni. The artwork is my own, linked from my art portfolio, and may not be reused without permission. Icons are from Lucide under the ISC licence.

<p align="center"><sub>Fin. Then the name comes back up, letter by letter.</sub></p>
