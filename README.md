# Brand Pages

<p align="center"><b>Motion</b> &nbsp;·&nbsp; <b>Scroll</b> &nbsp;·&nbsp; <b>Visuals</b> &nbsp;·&nbsp; <b>Story</b></p>

> Brand experiences you scroll *through*, not past.

A collection of contemporary, sleekly technical brand and landing pages. Each one treats the product as the hero of a short film you direct with the scroll wheel: a living backdrop, a signature object at the centre of every scene, and copy that arrives, holds and leaves on cue.

**Live:** [Draconis · No. 113](https://afrinhaque19-beep.github.io/brand-pages/draconis/) &nbsp;·&nbsp; [OFFGRID® · The Creative Afterhours Club](https://afrinhaque19-beep.github.io/brand-pages/offgrid/)

Every page is a self-contained static site in its own folder. There is no build step and no framework; open a folder, serve it, and it runs.

---

## The pages

| Page | Brand | What it is | Live | Folder |
| --- | --- | --- | --- | --- |
| **Draconis** | Draconis · No. 113 and No. 114 | A men's eau de parfum launched against the Flying Dragon Nebula (Sh 2-113). The bottle drifts through a live nebula, the fog parts under your cursor, and the sky shifts colour with each chapter, from hydrogen red to cobalt and violet. | [**View live →**](https://afrinhaque19-beep.github.io/brand-pages/draconis/) | [`/draconis`](./draconis) |
| **OFFGRID** | OFFGRID® · The Creative Afterhours Club | A creative club that looks like an underground design magazine that accidentally became a website. Giant outlined type rises in letter by letter over a glossy apple, stickers drift with your cursor and slap onto a board when you click, and print grain covers everything. | [**View live →**](https://afrinhaque19-beep.github.io/brand-pages/offgrid/) | [`/offgrid`](./offgrid) |

<p align="center">
  <img src="draconis/b113.webp" alt="Draconis No. 113 bottle" height="220">
  &nbsp;&nbsp;
  <img src="draconis/b114c.webp" alt="Draconis No. 114 Cobalt bottle" height="190">
  &nbsp;&nbsp;
  <img src="draconis/b114v.webp" alt="Draconis No. 114 Violet bottle" height="190">
</p>

<p align="center">
  <img src="offgrid/sticker-star.svg" alt="OFFGRID felt star sticker" height="90">
  &nbsp;&nbsp;
  <img src="offgrid/apple.svg" alt="The OFFGRID apple" height="200">
  &nbsp;&nbsp;
  <img src="offgrid/sticker-smile.svg" alt="OFFGRID smiley badge" height="80">
  &nbsp;&nbsp;
  <img src="offgrid/sticker-flower.svg" alt="OFFGRID gingham flower sticker" height="90">
</p>

---

## What the pages have in common

- **A living backdrop.** Never a flat colour. Draconis renders a real photograph through a WebGL shader, with drifting gas, twinkling stars, colour grading per chapter and fog that reacts to the pointer and the scroll. OFFGRID lays animated print grain over a risograph-style palette.
- **Choreographed scroll.** GSAP ScrollTrigger drives every scene. In Draconis, one timeline moves the camera, the sky and the product between hand-set poses; in OFFGRID, each section reveals on cue, with scribbles that draw themselves and words that pop in like stickers. Either way, each scene arrives, holds while you read, then hands over to the next.
- **Product as the main character.** Each page has one signature object: the Draconis bottle is a single fixed element that travels through every scene, so the page feels like one continuous shot, and the OFFGRID apple anchors the hero, floating and leaning toward your cursor with its stickers.
- **Built for every screen.** Desktop gets side-by-side compositions. Phones and portrait tablets get a layout of their own, with copy pinned low and the product sized to fit the space left above it.
- **Considerate by default.** Respects `prefers-reduced-motion`, works with touch, keeps type readable at every width, and degrades gracefully: Draconis falls back to a still image without WebGL, and OFFGRID stays fully readable and usable if its animation library doesn't load.

## Tech

- Plain HTML, CSS and JavaScript, one `index.html` per page
- WebGL 1 shaders, no Three.js (Draconis)
- Inline SVG artwork and sticker symbols (OFFGRID)
- [GSAP 3](https://gsap.com) with ScrollTrigger, loaded from cdnjs
- [Lenis](https://github.com/darkroomengineering/lenis) for smooth wheel scrolling on desktop
- Google Fonts

## Running a page locally

Serve each folder over HTTP rather than opening the file directly. Draconis reads its images into WebGL, which browsers block on `file://` URLs:

```bash
cd draconis
python3 -m http.server 8000
# then open http://localhost:8000
```

Any static server works (`npx serve`, VS Code Live Server, and so on).

## Publishing

Each folder can be deployed as-is to any static host: GitHub Pages, Netlify, Vercel, Cloudflare Pages or an S3 bucket. This repository is published with GitHub Pages, so each folder is served at `https://afrinhaque19-beep.github.io/brand-pages/<folder>/`.

## Adding a new brand page

1. Create a folder named after the brand, in lowercase (for example `/aurelia`).
2. Put the page's `index.html` and every asset it uses inside that folder, using relative paths.
3. Add a `README.md` in the folder describing the concept, the scenes and how to customise it.
4. Add a row to the table above.

## Notes

The brands, prices and product details on these pages are concept work, written to show the experience. Product photography and background imagery belong to their respective owners; see each page's README for credits.
